# Read-Heavy Database Architecture on AWS

## System Design Question

Design a scalable, highly available, and performance-optimized relational database architecture on AWS that can handle large volumes of read requests while reducing workload pressure on the primary database.

The architecture must support read-write separation, in-memory caching, asynchronous database replication, and centralized performance monitoring.

## Architecture

![Read-Heavy Database Architecture](./read-heavy-database-architecture.png)

## Architecture Overview

This architecture separates database write operations from read-heavy application workloads.

Amazon RDS serves as the primary relational database and handles application write operations.

Amazon ElastiCache stores frequently accessed data in memory, reducing repeated database queries and improving application response times.

When requested data is unavailable in the cache, the application retrieves it from an RDS Read Replica and populates the cache.

The primary database asynchronously replicates data to the Read Replica.

Amazon CloudWatch provides centralized monitoring for the database and caching infrastructure.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon RDS | Managed relational database |
| RDS Primary Database | Database write operations and consistency-sensitive reads |
| RDS Read Replicas | Read workload distribution |
| Amazon ElastiCache | In-memory caching |
| Amazon CloudWatch | Database and cache monitoring |

## Application Traffic Flow

```text
Application
    ├── Write Requests
    │        ↓
    │   RDS Primary
    │
    └── Read Requests
             ↓
        ElastiCache
         ├── Cache Hit → Return Cached Data
         └── Cache Miss
                  ↓
            Read Replica
                  ↓
             Update Cache
                  ↓
             Return Result
```

The application directs database writes to the primary RDS database.

Read requests first check ElastiCache for frequently accessed data.

If the requested information exists in the cache, the application retrieves it directly.

If the information is unavailable, the application queries an appropriate Read Replica and stores the result in the cache.

## Read-Write Separation

```text
Application
    ├── Writes ──→ RDS Primary
    └── Reads ───→ ElastiCache / Read Replica
```

The architecture separates database operations according to request type.

| Operation | Destination |
|---|---|
| INSERT | RDS Primary |
| UPDATE | RDS Primary |
| DELETE | RDS Primary |
| Frequently Accessed Reads | ElastiCache |
| Cache Miss Reads | RDS Read Replica |
| Consistency-Sensitive Reads | RDS Primary |

Read-write separation reduces unnecessary workload pressure on the primary database.

The application or a suitable database routing layer must explicitly select the correct database endpoint.

## Primary Database

```text
Application
     ↓
RDS Primary Database
     ├── INSERT
     ├── UPDATE
     ├── DELETE
     └── Consistency-Sensitive SELECT
```

Amazon RDS provides managed relational database storage.

The primary database acts as the authoritative source of persistent application data.

Its responsibilities include:

- Processing database transactions
- Executing write operations
- Maintaining data consistency
- Handling reads requiring current committed data
- Replicating database changes to Read Replicas

The primary database can be scaled vertically when workload requirements exceed its available compute, memory, or storage performance.

## Database Write Flow

```text
Application Write Request
            ↓
       RDS Primary
            ↓
     Database Transaction
            ↓
  Asynchronous Replication
            ↓
       Read Replica
```

Write operations are executed against the primary database.

Changes are subsequently replicated to the Read Replica using the replication mechanism supported by the selected database engine.

Applications should also invalidate or update related cached information after successful database writes.

## Read Replica Architecture

```text
              RDS Primary
                   ↓
       Asynchronous Replication
                   ↓
             Read Replica
                   ↑
          Application Queries
```

RDS Read Replicas provide additional database instances capable of handling read-only workloads.

Typical Read Replica use cases include:

- Product catalog retrieval
- Reporting queries
- Dashboard information
- Historical data retrieval
- Read-heavy application features
- Analytics queries that tolerate replication delay

Read Replicas reduce the number of read operations performed by the primary database.

## Asynchronous Database Replication

```text
RDS Primary
     ↓
Asynchronous Replication
     ↓
Read Replica
```

Amazon RDS replicates database changes from the primary instance to its Read Replicas asynchronously.

The primary database does not wait for all replica instances to apply each change before acknowledging every transaction.

This helps separate primary database write performance from replica processing.

However, asynchronous replication introduces the possibility of replication lag.

## Replication Lag

Replication lag represents the delay between a database change on the primary instance and its availability on a Read Replica.

```text
Primary Database Updated
           ↓
Replication Delay
           ↓
Read Replica Updated
```

For example, an application may successfully update a record on the primary database while a Read Replica temporarily contains the previous value.

Applications must account for this delay when retrieving recently modified information.

CloudWatch can monitor replication lag through supported RDS metrics such as ReplicaLag.

## Database Consistency

| Read Requirement | Recommended Destination |
|---|---|
| Frequently accessed public content | ElastiCache |
| Read-heavy queries accepting eventual consistency | Read Replica |
| Read immediately after a write | Primary Database |
| Financial transaction verification | Primary Database |
| Current inventory availability | Primary Database |
| Historical reporting | Read Replica |

Applications should not direct every read operation to a replica.

Consistency-sensitive workloads may require the primary database to avoid returning stale information.

## Horizontal Read Scaling

```text
              RDS Primary
                   ↓
        Asynchronous Replication
        ├── Read Replica 1
        ├── Read Replica 2
        └── Read Replica 3
```

Additional Read Replicas can be created as database read demand increases.

This distributes eligible read workloads across multiple database instances.

Applications can implement read distribution through:

- Multiple database connection pools
- Application-level database routing
- Appropriate database proxy configurations
- Dedicated reporting endpoints

Traditional RDS Read Replicas have their own database endpoints.

The application must implement appropriate read routing rather than assuming automatic load balancing across independent replica endpoints.

## ElastiCache Architecture

```text
Application
     ↓
Amazon ElastiCache
    ├── Cache Hit → Return Cached Data
    └── Cache Miss
             ↓
        Read Replica
             ↓
        Populate Cache
```

Amazon ElastiCache provides managed in-memory caching for frequently accessed application data.

Supported engines include Valkey, Redis OSS, and Memcached, depending on the selected deployment model.

ElastiCache reduces database workload by storing data that is repeatedly requested.

Common cached data includes:

- Product catalog information
- Public user profiles
- Frequently accessed application configuration
- Database query results
- Public content metadata
- Temporary application data

## Cache-Aside Pattern

The cache-aside pattern allows the application to control cache retrieval and population.

```text
Application
     ↓
Check ElastiCache
     ├── Data Available
     │       ↓
     │   Return Cached Result
     │
     └── Data Unavailable
             ↓
       Query Read Replica
             ↓
        Populate Cache
             ↓
         Return Result
```

The application checks ElastiCache before querying the database.

When cached information exists, the application returns it immediately.

When information is unavailable, the application retrieves it from the appropriate database endpoint and populates the cache.

ElastiCache does not automatically execute relational database queries on cache misses. The application performs this logic.

## Cache Hit Flow

```text
User Request
     ↓
Application
     ↓
ElastiCache
     ↓
Cached Data Returned
```

A cache hit occurs when the requested data is available and valid in ElastiCache.

The application returns the cached result without querying the database.

Benefits include:

- Reduced database CPU utilization
- Reduced database connections
- Lower application response latency
- Reduced repeated database queries
- Improved application throughput

## Cache Miss Flow

```text
User Request
     ↓
Application
     ↓
ElastiCache (Cache Miss)
     ↓
Application Queries Read Replica
     ↓
Database Result Returned
     ↓
Application Updates ElastiCache
     ↓
Response Returned to User
```

A cache miss occurs when the requested information is unavailable in ElastiCache.

The application retrieves the requested data from a Read Replica or the primary database, depending on consistency requirements.

The application can then store the result in ElastiCache for subsequent requests.

## Cache Key Strategy

Cache keys identify stored application information.

Example cache keys:

```text
product:1001
product:1002
category:electronics
report:monthly-sales
profile:public:123
```

Cache keys should be structured consistently to support retrieval, update, and invalidation operations.

For user-specific information, cache keys must include appropriate user or tenant identifiers to prevent unauthorized data exposure.

Sensitive information should only be cached when appropriate security controls are implemented.

## Cache Expiration

ElastiCache can use Time-to-Live values to control how long cached information remains available.

Example cache configuration:

| Cached Information | Example TTL |
|---|---|
| Frequently Updated Inventory | 10 Seconds |
| Public Product Information | 5 Minutes |
| Application Configuration | 15 Minutes |
| Historical Reports | 1 Hour |

These values are illustrative and depend on business requirements and data consistency expectations.

Shorter TTL values reduce stale data risk but increase database requests.

Longer TTL values improve cache efficiency but may increase the duration of stale responses.

## Cache Invalidation

```text
Application Updates Data
           ↓
      RDS Primary
           ↓
Successful Database Transaction
           ↓
Invalidate Related Cache Entry
           ↓
Next Read Retrieves Updated Data
```

Cache invalidation removes or updates cached information when the underlying database data changes.

Common strategies include:

- Explicit cache deletion
- Time-based expiration
- Cache updates after database writes
- Versioned cache keys
- Event-driven invalidation

Because Read Replicas can experience replication lag, immediately repopulating an invalidated cache from a replica may reintroduce stale information.

Consistency-sensitive cache refresh operations should use the primary database or another appropriate version-aware strategy.

## Cache Scalability

Amazon ElastiCache supports different scaling mechanisms depending on the selected engine and deployment model.

Available approaches include:

- Vertical node scaling
- Additional read replicas
- Data sharding
- Cluster-mode deployments
- Serverless caching

Production configurations should be based on:

- Cache memory requirements
- Request throughput
- Network utilization
- Data access patterns
- Frequently accessed keys
- Availability requirements

Larger or distributed caches can support increased application demand without proportionally increasing database workload.

## Cache Reliability

A cache failure should not necessarily cause a complete application failure.

```text
ElastiCache Unavailable
          ↓
Application Cache Bypass
          ↓
Controlled Database Access
          ↓
Temporary Degraded Performance
```

Applications can implement controlled fallback to the database when the cache is unavailable.

Reliability controls include:

- Connection timeouts
- Limited retries
- Circuit breakers
- Request throttling
- Supported cache replication and failover
- Cache recovery procedures

Database capacity must be protected during cache failures because a sudden increase in uncached requests can overwhelm the primary database or Read Replicas.

## Cache Stampede Prevention

A cache stampede occurs when many requests simultaneously retrieve the same expired or missing cached item.

```text
Popular Cache Entry Expires
             ↓
Many Concurrent Cache Misses
             ↓
Repeated Database Queries
             ↓
Increased Database Load
```

Mitigation strategies include:

- Randomized cache expiration durations
- Request coalescing
- Distributed locking where appropriate
- Proactive cache refresh
- Background cache population
- Database request throttling

These controls help maintain stable database performance during sudden cache expiration events.

## Database Performance Optimization

Database performance should be optimized alongside caching and replica scaling.

Important strategies include:

- Appropriate database indexes
- Efficient SQL queries
- Connection pooling
- Reduced unnecessary full-table scans
- Query execution analysis
- Efficient data models
- Appropriate database instance classes
- Storage throughput optimization

Amazon RDS Proxy can be introduced for supported engines to improve database connection management.

Caching and Read Replicas should complement efficient database design rather than compensate indefinitely for inefficient queries.

## High Availability

Read Replicas improve read capacity but do not automatically provide the same failover capabilities as RDS Multi-AZ.

A more resilient production database deployment can combine both features.

```text
                 RDS Primary
                 ├── Synchronous Replication
                 │           ↓
                 │      Multi-AZ Standby
                 │
                 └── Asynchronous Replication
                             ↓
                        Read Replicas
```

High availability recommendations include:

- Enable RDS Multi-AZ for the primary database.
- Distribute Read Replicas across Availability Zones where appropriate.
- Configure supported ElastiCache replication and failover.
- Implement application retry mechanisms.
- Provide controlled cache bypass.
- Monitor database and replica availability.

## Scalability

The architecture scales read capacity through multiple complementary mechanisms.

| Component | Scaling Mechanism |
|---|---|
| ElastiCache | Node scaling, replication, or sharding |
| RDS Read Replicas | Additional read-capable database instances |
| RDS Primary | Vertical scaling and database optimization |
| Application | Independent horizontal scaling |

```text
Increased Read Traffic
          ↓
ElastiCache Absorbs Repeated Queries
          ↓
Read Replicas Handle Cache Misses
          ↓
Reduced Load on RDS Primary
```

Read Replicas and caching primarily address read-heavy workloads.

They do not automatically increase the write throughput of the primary database.

## Security Architecture

```text
Application Security Group
    ├── ElastiCache Security Group
    ├── RDS Primary Security Group
    └── Read Replica Security Group
```

Database and cache resources should operate inside private subnets.

Security groups restrict communication to authorized application resources.

| Security Group | Authorized Source |
|---|---|
| RDS Primary Security Group | Application Security Group |
| Read Replica Security Group | Application Security Group |
| ElastiCache Security Group | Application Security Group |

Database replication is managed through the supported RDS deployment configuration.

Database and cache endpoints should not require direct public internet exposure.

## Encryption and Secrets Management

Additional security controls can be implemented using AWS KMS and AWS Secrets Manager.

```text
AWS KMS
    ├── RDS Primary
    ├── RDS Read Replicas
    ├── Database Backups
    └── ElastiCache Where Supported
```

Recommended encryption controls include:

- Database encryption at rest
- Encrypted Read Replicas
- Encrypted database communication
- Cache encryption where supported
- Restricted encryption key policies

AWS Secrets Manager can securely store database credentials.

Application servers should retrieve database credentials using authorized IAM roles instead of storing permanent secrets inside application source code.

## Monitoring and Observability

Amazon CloudWatch provides centralized database and cache monitoring.

```text
RDS Primary ───────┐
                   │
RDS Read Replicas ─┼──→ Amazon CloudWatch
                   │           ↓
Amazon ElastiCache ┘    CloudWatch Alarms
                               ↓
                           Amazon SNS
                               ↓
                       Database Operations Team
```

Important monitoring metrics include:

| Resource | Metrics |
|---|---|
| RDS Primary | CPUUtilization |
| RDS Primary | DatabaseConnections |
| RDS Primary | ReadLatency, WriteLatency |
| RDS Primary | FreeableMemory |
| RDS Primary | FreeStorageSpace |
| RDS Read Replicas | ReplicaLag |
| RDS Read Replicas | ReadIOPS, CPUUtilization |
| Amazon ElastiCache | CacheHits, CacheMisses |
| Amazon ElastiCache | Evictions |
| Amazon ElastiCache | CurrConnections |
| Amazon ElastiCache | DatabaseMemoryUsagePercentage |

Cache metrics vary according to the selected engine and deployment type.

CloudWatch alarms can notify engineers when database utilization, replication lag, cache memory usage, or other resource metrics exceed predefined thresholds.

## Cache Hit Ratio

The cache hit ratio measures the proportion of cache requests successfully served from cached data.

```text
Cache Hit Ratio =
Cache Hits / (Cache Hits + Cache Misses) × 100
```

Example:

| Metric | Value |
|---|---|
| Cache Hits | 9,000 |
| Cache Misses | 1,000 |
| Cache Hit Ratio | 90% |

A higher cache hit ratio generally indicates that fewer repeated requests are reaching the database.

However, the target ratio depends on the workload and the amount of data suitable for caching.

Cache efficiency should be evaluated alongside response latency, data freshness, and database workload.

## Backup and Disaster Recovery

Recommended database protection configurations include:

- RDS automated backups
- Manual database snapshots
- Point-in-time recovery
- Cross-region backup copies where required
- Periodic database restoration testing

ElastiCache can generally be treated as a recoverable performance layer.

Persistent business data should remain in the authoritative database or another durable storage service.

Read Replicas do not replace backups because unintended database modifications can also be replicated.

## Cost Optimization

- Cache frequently accessed data.
- Configure appropriate cache expiration policies.
- Select suitable ElastiCache node types.
- Add Read Replicas according to measured workload requirements.
- Remove unnecessary replicas after approval.
- Optimize database queries and indexes.
- Rightsize the primary database.
- Monitor cache memory utilization.
- Configure appropriate backup retention.
- Consider appropriate RDS and ElastiCache reserved nodes or instances where applicable.
- Monitor costs using AWS Cost Explorer and AWS Budgets.

Additional Read Replicas and cache nodes introduce infrastructure costs.

Their capacity should be justified by measured performance improvements and reduced primary database workload.

## Security Considerations

- Deploy database and caching resources inside private subnets.
- Restrict access using security groups.
- Prevent direct public database connectivity.
- Encrypt database traffic.
- Enable supported cache encryption.
- Apply least-privilege IAM permissions.
- Store credentials in AWS Secrets Manager.
- Prevent unauthorized cache access.
- Avoid caching sensitive information unnecessarily.
- Enforce tenant isolation within application cache keys.
- Monitor unusual database and network activity.
- Protect database backups and snapshots.

## Reliability Considerations

- Enable RDS Multi-AZ where required.
- Monitor Read Replica replication lag.
- Route consistency-sensitive queries to the primary database.
- Implement reliable cache invalidation.
- Prevent cache stampedes.
- Configure supported cache failover mechanisms.
- Implement controlled database fallback.
- Use database connection pooling.
- Monitor database resource utilization.
- Test database recovery procedures.
- Protect persistent data through automated backups.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | CloudWatch monitoring, database performance analysis |
| Security | Private networking, security groups, IAM, encryption |
| Reliability | Multi-AZ extensions, cache recovery, database backups |
| Performance Efficiency | ElastiCache, Read Replicas, read-write separation |
| Cost Optimization | Cache efficiency, database rightsizing, optimized replica capacity |
| Sustainability | Reduced repeated database processing and efficient resource utilization |

## Key Design Decisions

- Amazon RDS provides authoritative relational database storage.
- The primary database handles write operations.
- Read Replicas handle eligible read-heavy workloads.
- Asynchronous replication distributes database changes to replicas.
- ElastiCache reduces repeated database queries.
- The cache-aside pattern provides application-controlled caching.
- Cache invalidation helps maintain data freshness.
- Consistency-sensitive reads are directed to the primary database.
- Independent read scaling reduces pressure on the primary database.
- CloudWatch monitors database performance and cache efficiency.
- Multi-AZ deployment can provide additional database high availability.

## Architecture Benefits

- Improved application response times
- Reduced primary database workload
- Horizontal database read scaling
- Efficient in-memory caching
- Improved application throughput
- Reduced repeated database queries
- Independent read and write workload management
- Improved support for traffic growth
- Centralized performance visibility
- Cost-efficient resource utilization

## Real-World Use Cases

- High-traffic e-commerce product catalogs
- Social media applications
- Content management systems
- News and publishing platforms
- Analytics dashboards
- Customer-facing reporting systems
- Product search applications
- Online reservation platforms
- Read-intensive SaaS applications
- Large-scale database-driven web applications

## Design Scope

This architecture represents a high-level AWS reference design for optimizing read-heavy relational database workloads.

The intended cache-aside implementation requires the application to query ElastiCache, retrieve missing information from an appropriate database endpoint, and populate the cache. ElastiCache does not directly query RDS on a cache miss.

The RDS primary database asynchronously replicates data to its Read Replicas.

CloudWatch receives operational metrics rather than participating in database replication or application request processing.

Multi-AZ deployment, additional Read Replicas, cache replication, private network configurations, encryption, connection management, and disaster recovery are recommended production considerations beyond the simplified architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
