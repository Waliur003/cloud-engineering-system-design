# Multi-Region Application on AWS

## System Design Question

Design a highly available, scalable, and geographically distributed application on AWS that provides low-latency access to users worldwide and supports recovery if an entire AWS Region becomes unavailable.

The architecture must support regional traffic routing, health-based failover, independent application scaling, cross-region database replication, and centralized monitoring.

## Architecture

![Multi-Region Application](./multi-region-application.png)

## Architecture Overview

This architecture deploys application infrastructure across two geographically separated AWS Regions: the United States and Europe.

Amazon Route 53 uses latency-based routing to direct users toward a healthy regional application endpoint with favorable network latency.

Each Region contains an Application Load Balancer and EC2 instances managed by an independent Auto Scaling Group.

Amazon Aurora Global Database provides cross-region database replication between a primary database cluster in the United States and a secondary database cluster in Europe.

Amazon CloudWatch provides monitoring and operational visibility for both regional application environments.

The architecture uses an active-active application layer with a primary-writer and secondary-reader database model.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon Route 53 | Global DNS resolution and traffic routing |
| Route 53 Health Checks | Regional endpoint health monitoring |
| Application Load Balancer | Regional application traffic distribution |
| Amazon EC2 | Regional application hosting |
| EC2 Auto Scaling | Independent regional application scaling |
| Amazon Aurora Global Database | Cross-region database replication |
| Aurora Primary Cluster | Database write and read operations |
| Aurora Secondary Cluster | Regional database reads and recovery |
| Amazon CloudWatch | Regional monitoring and operational visibility |

## Global Application Traffic Flow

```text
                      Users Worldwide
                            ↓
                     Amazon Route 53
                 Latency-Based Routing
                     Health Checks
                      /           \
                     ↓             ↓
               US Region       Europe Region
                     ↓             ↓
                    ALB           ALB
                     ↓             ↓
                EC2 Auto       EC2 Auto
                 Scaling        Scaling
                     ↓             ↓
             Aurora Primary   Aurora Secondary
                     └────────────→┘
                 Cross-Region Replication
```

Route 53 resolves application requests to a healthy regional endpoint based on its configured routing policy.

Each regional Application Load Balancer distributes incoming traffic across healthy EC2 instances.

Application instances communicate with the appropriate Aurora database endpoints according to read and write requirements.

Aurora Global Database replicates database changes from the primary cluster to the secondary cluster.

## Multi-Region Architecture

```text
AWS Global Infrastructure
├── United States Region
│   ├── Application Load Balancer
│   ├── EC2 Auto Scaling Group
│   └── Aurora Primary Cluster
│
└── Europe Region
    ├── Application Load Balancer
    ├── EC2 Auto Scaling Group
    └── Aurora Secondary Cluster
```

Each Region operates its own application infrastructure independently.

This separation reduces dependency on a single geographic location and provides additional resilience against regional infrastructure failures.

Production deployments should also distribute application and database resources across multiple Availability Zones within each Region.

## Architecture Components

| Component | US Region | Europe Region |
|---|---|---|
| Application Load Balancer | Active | Active |
| EC2 Auto Scaling Group | Active | Active |
| Aurora Database Cluster | Primary | Secondary |
| Database Writes | Supported | Forwarded to primary where configured |
| Database Reads | Supported | Supported |
| CloudWatch Monitoring | Regional | Regional |

Both regional application environments can receive user traffic.

However, the Aurora Global Database uses one primary writer Region under normal operation.

## Global DNS Routing

```text
User
  ↓
Amazon Route 53
  ├── US Regional Endpoint
  └── Europe Regional Endpoint
```

Amazon Route 53 provides centralized DNS resolution for the application domain.

Latency-based routing selects a configured AWS Region based on observed network latency rather than geographic distance alone.

Example routing configuration:

| DNS Record | Routing Policy | Target |
|---|---|---|
| example.com | Latency-Based | US Application Load Balancer |
| example.com | Latency-Based | Europe Application Load Balancer |

Both records use the same application domain but associate traffic with different regional endpoints.

Route 53 resolves DNS requests rather than acting as an application traffic proxy.

## Route 53 Health Checks

```text
Amazon Route 53
    ├── US Application Health
    └── Europe Application Health
```

Route 53 can evaluate regional endpoint health using configured health checks or alias target health evaluation where supported.

Health checks can help detect:

- Application endpoint unavailability
- Regional load balancer failures
- Application response failures
- Infrastructure disruptions

When a regional endpoint becomes unhealthy, Route 53 can return a healthy alternative endpoint according to its configured routing policy.

Health checks should reflect whether the regional application can actually serve requests, including access to required dependencies.

DNS caching and health check detection intervals can introduce delays before all clients switch to the healthy Region.

## United States Region

```text
Regional Application Load Balancer
                ↓
        EC2 Auto Scaling Group
                ↓
        Aurora Primary Cluster
```

The United States Region hosts an active application environment and the primary Aurora database cluster.

Its responsibilities include:

- Processing regional application requests
- Executing application business logic
- Handling database writes
- Serving database read operations
- Replicating database changes to the secondary Region
- Scaling application capacity independently

The primary Aurora cluster contains the writer instance responsible for normal database write operations.

## Europe Region

```text
Regional Application Load Balancer
                ↓
        EC2 Auto Scaling Group
                ↓
        Aurora Secondary Cluster
```

The Europe Region hosts another active application environment and a secondary Aurora database cluster.

Its responsibilities include:

- Processing regional application requests
- Providing low-latency regional database reads
- Scaling application capacity independently
- Maintaining replicated database information
- Supporting database recovery during primary Region failure

The secondary cluster serves supported read workloads locally.

Write operations must be directed to the primary writer Region or use supported Aurora global write forwarding when configured.

## Regional Application Load Balancing

```text
Regional Application Load Balancer
    ├── EC2 Instance 1
    ├── EC2 Instance 2
    └── Additional EC2 Instances
```

Each Region has its own Application Load Balancer.

The load balancer distributes incoming requests across registered healthy EC2 targets.

Important capabilities include:

- HTTP and HTTPS listeners
- Target health checks
- Multi-AZ traffic distribution
- Auto Scaling integration
- Host-based routing
- Path-based routing
- Unhealthy target detection

Regional load balancers operate independently, allowing application infrastructure to remain available when another Region experiences disruption.

## Independent Regional Scaling

```text
US Traffic Increase
         ↓
US Auto Scaling Group
         ↓
Additional US EC2 Instances
```

```text
Europe Traffic Increase
         ↓
Europe Auto Scaling Group
         ↓
Additional Europe EC2 Instances
```

Each Region maintains its own Auto Scaling Group and application capacity.

Regional scaling policies can respond to:

- CPU utilization
- ALB request count per target
- Application demand
- Custom CloudWatch metrics
- Predictable traffic patterns

Scaling one Region does not require automatically increasing compute capacity in the other Region.

However, both Regions may still share database-level dependencies.

## Global Database Architecture

```text
             Amazon Aurora Global Database
                          |
                  US Primary Cluster
                          |
              Cross-Region Replication
                          ↓
                Europe Secondary Cluster
```

Amazon Aurora Global Database provides managed cross-region replication for supported Aurora database engines.

The primary database cluster accepts application writes and supports read operations.

The secondary cluster maintains a replicated copy of database information and can serve regional read requests.

Aurora Global Database supports geographically distributed applications without requiring applications to manage cross-region database replication directly.

## Database Write Architecture

```text
US Application
      ↓
Aurora Primary Writer
      ↓
Cross-Region Replication
      ↓
Europe Secondary Cluster
```

Under normal operation, database writes are processed by the primary Aurora writer.

Write operations include:

- Creating application records
- Updating existing information
- Deleting records
- Processing database transactions

Database changes are replicated asynchronously to the secondary Region.

## Cross-Region Write Requests

Applications running in Europe may also require database write operations.

```text
Europe Application
        ↓
Primary Aurora Writer (US)
        ↓
Cross-Region Replication
        ↓
Europe Aurora Secondary
```

Applications can direct write requests to the primary database writer endpoint.

For supported Aurora engines and versions, global write forwarding can provide an alternative approach.

```text
Europe Application
        ↓
Secondary Aurora Cluster
        ↓
Global Write Forwarding
        ↓
US Primary Writer
```

Cross-region writes still depend on the primary writer Region and introduce additional network latency.

Aurora Global Database does not provide independent simultaneous writes to multiple primary Regions in this architecture.

## Regional Database Reads

```text
US Application
      ↓
US Aurora Database Endpoint
```

```text
Europe Application
        ↓
Europe Aurora Reader Endpoint
```

Regional database reads improve application responsiveness by allowing eligible queries to execute closer to users.

Suitable regional read workloads include:

- Product catalog retrieval
- Dashboard information
- Historical reports
- Public content metadata
- Read-heavy application operations

Applications should direct consistency-sensitive reads to the current primary writer when necessary.

## Cross-Region Replication

```text
Primary Aurora Cluster
          ↓
Committed Database Changes
          ↓
Asynchronous Cross-Region Replication
          ↓
Secondary Aurora Cluster
```

Aurora Global Database replicates database changes across AWS Regions using managed storage-level replication.

Cross-region replication provides:

- Geographically distributed database copies
- Regional read scalability
- Improved disaster recovery readiness
- Reduced dependency on a single Region

Replication is asynchronous, so the secondary database may temporarily lag behind the primary database.

Replication performance depends on workload characteristics and operational conditions.

## Database Consistency

| Operation | Recommended Destination |
|---|---|
| Database Writes | Primary writer |
| Local Read-Heavy Queries | Regional reader |
| Immediate Read-After-Write | Primary writer or supported consistency configuration |
| Historical Reporting | Regional reader |
| Consistency-Sensitive Transactions | Primary writer |

Applications must account for cross-region replication lag.

Recently committed changes may not immediately appear in the secondary Region.

Supported global write forwarding consistency settings can help address some consistency requirements when using that feature.

## Active-Active Application Architecture

```text
Users
  ↓
Route 53
  ├── Active US Application
  └── Active Europe Application
```

Both regional application environments can process user requests simultaneously.

Benefits include:

- Regional traffic distribution
- Reduced user latency
- Independent application scaling
- Improved regional resilience
- Better infrastructure utilization

Although both application environments are active, the database architecture maintains a single primary writer Region.

## Regional Application Failover

```text
US Application Unavailable
             ↓
Route 53 Detects Unhealthy Endpoint
             ↓
DNS Resolves to Europe Endpoint
             ↓
Europe Application Continues Serving Traffic
```

Route 53 can redirect new DNS resolutions toward a healthy regional application endpoint.

The remaining Region must have sufficient application capacity and access to required dependencies.

If the primary database Region is also unavailable, database recovery must be performed separately.

Regional traffic failover alone does not automatically promote an Aurora secondary cluster.

## Global Database Failover

```text
US Primary Database Unavailable
               ↓
Initiate Aurora Global Database Failover
               ↓
Europe Secondary Becomes Primary
               ↓
Application Writer Connection Updated
               ↓
Database Write Operations Resume
```

Aurora Global Database supports managed failover operations for supported configurations.

During an unplanned primary Region failure, an eligible secondary cluster can be promoted to become the new primary writer.

The recovery process should include:

- Verifying primary Region availability
- Evaluating replication lag
- Initiating an authorized global database failover
- Promoting the secondary database cluster
- Updating or reconnecting to the appropriate writer endpoint
- Verifying application functionality
- Restoring cross-region replication

Because cross-region replication is asynchronous, unplanned failover may involve some data loss depending on replication progress.

Global database failover and DNS traffic failover must be coordinated through documented recovery procedures or separately configured automation.

## Planned Database Switchover

```text
US Primary
     ↓
Planned Switchover
     ↓
Europe Becomes Primary
     ↓
US Becomes Secondary
```

Aurora Global Database supports managed planned switchovers for eligible deployments.

A planned switchover allows database writer responsibilities to move between Regions under controlled operational conditions.

Possible use cases include:

- Planned regional maintenance
- Disaster recovery exercises
- Geographic workload migration
- Infrastructure maintenance
- Business continuity testing

A successful planned switchover is designed to avoid data loss, unlike an unplanned failover where replication lag may affect recovery.

## Switchover vs. Failover

| Feature | Planned Switchover | Unplanned Failover |
|---|---|---|
| Trigger | Planned operational change | Unexpected primary Region failure |
| Database Availability | Primary normally accessible | Primary may be unavailable |
| Replication Coordination | Controlled | Depends on available replicated data |
| Data Loss | Designed to avoid data loss | Possible |
| Main Purpose | Planned writer relocation | Disaster recovery |

## Networking Architecture

Each Region should have an independent VPC for application and database resources.

```text
US Region VPC
├── Public Subnets
│   └── Application Load Balancer
├── Private Application Subnets
│   └── EC2 Instances
└── Private Database Subnets
    └── Aurora Primary Cluster
```

```text
Europe Region VPC
├── Public Subnets
│   └── Application Load Balancer
├── Private Application Subnets
│   └── EC2 Instances
└── Private Database Subnets
    └── Aurora Secondary Cluster
```

Production networking should include:

- Multiple Availability Zones per Region
- Private application and database subnets
- Restricted security group communication
- Appropriate outbound connectivity
- Secure cross-region application-to-database connectivity where required

Aurora-managed cross-region replication does not require applications to establish VPC peering for the replication mechanism itself.

Cross-region application access to private database endpoints may require appropriate private networking or an alternative supported connectivity design.

## Application State Management

Both regional application environments should be designed to operate independently.

Recommended application design principles include:

- Stateless application instances
- Consistent application versions
- Externalized persistent application state
- Geographically accessible authentication services
- Appropriate session management
- Database connection retry mechanisms
- Region-aware configuration management

Application sessions should not depend exclusively on the local memory of a single EC2 instance.

## Security Architecture

```text
Internet
    ↓ HTTPS
Regional Application Load Balancer
    ↓
Private Application Instances
    ↓
Private Aurora Database Cluster
```

Security controls should be applied independently in both Regions.

Recommended controls include:

- HTTPS communication
- Restricted security group rules
- Private database connectivity
- Private application subnets
- Least-privilege IAM permissions
- Encrypted database storage
- Secure administrative access

AWS WAF and AWS Shield can be introduced as additional production protection mechanisms.

## Encryption and Secrets Management

```text
AWS KMS
    ├── US Aurora Cluster
    ├── Europe Aurora Cluster
    └── Database Backups
```

AWS KMS provides encryption key management for supported database resources.

Encryption keys must be configured appropriately for each AWS Region.

AWS Secrets Manager can store database credentials and replicate supported secrets across Regions where required.

Production security considerations include:

- Database encryption at rest
- TLS-encrypted database connections
- Regional encryption key availability
- Secure database credential retrieval
- Credential rotation
- Restricted KMS key policies

## Monitoring and Observability

Amazon CloudWatch provides monitoring capabilities for the application and database infrastructure in both Regions.

```text
US Application Resources ─────┐
US Aurora Cluster ────────────┤
Europe Application Resources ─┼──→ Regional CloudWatch Metrics
Europe Aurora Cluster ────────┘             ↓
                                  Cross-Region Dashboard
                                             ↓
                                      Operations Team
```

CloudWatch metrics and alarms operate regionally.

Cross-region dashboards and centralized operational views can be configured to provide visibility across both application environments.

## Important Monitoring Metrics

| Service | Metrics |
|---|---|
| Application Load Balancer | RequestCount, TargetResponseTime |
| Application Load Balancer | HealthyHostCount, HTTP 5XX Errors |
| Amazon EC2 | CPUUtilization, StatusCheckFailed |
| Auto Scaling | GroupDesiredCapacity, GroupInServiceInstances |
| Aurora | CPUUtilization, DatabaseConnections |
| Aurora | ReadLatency, WriteLatency |
| Aurora | FreeableMemory |
| Aurora Global Database | AuroraGlobalDBReplicationLag |
| Route 53 | HealthCheckStatus |

Metric availability depends on the selected database engine and deployment configuration.

CloudWatch alarms can notify the operations team when regional infrastructure, database performance, or replication health exceeds configured thresholds.

## Operational Alerting

```text
Regional CloudWatch Alarms
            ↓
        Amazon SNS
            ↓
Cloud Operations Team
```

Operational alerts can include:

- Regional application failure
- Increased application error rates
- Unhealthy load balancer targets
- Insufficient compute capacity
- High database utilization
- Excessive cross-region replication lag
- Database availability events

Centralized notifications should remain accessible even when one application Region becomes unavailable.

## High Availability

The architecture supports high availability through:

- Multiple AWS Regions
- Health-aware DNS routing
- Independent regional load balancers
- Independent EC2 Auto Scaling Groups
- Multi-AZ regional deployments
- Aurora database replication
- Managed database recovery capabilities
- Regional infrastructure isolation

Regional redundancy improves resilience but requires appropriate capacity planning and coordinated application and database recovery procedures.

## Disaster Recovery Strategy

```text
Primary Region Failure
           ↓
Detect Regional Unavailability
           ↓
Recover Database Writer in Secondary Region
           ↓
Verify Secondary Application Health
           ↓
Route Traffic to Healthy Region
           ↓
Restore Application Operations
```

The architecture supports a multi-site application deployment with cross-region database disaster recovery.

Recovery activities include:

- Detecting regional failures
- Confirming application dependency availability
- Evaluating database replication status
- Performing database failover where necessary
- Updating application database connectivity
- Redirecting user traffic
- Verifying application functionality
- Reestablishing regional redundancy

Recovery procedures should be tested periodically.

## Recovery Objectives

| Objective | Description |
|---|---|
| Recovery Time Objective (RTO) | Maximum acceptable application downtime |
| Recovery Point Objective (RPO) | Maximum acceptable data loss |
| DNS Recovery | Time required for traffic redirection |
| Database Recovery | Time required to restore writer availability |
| Application Recovery | Time required to restore application functionality |

Actual recovery times depend on health check detection, DNS caching, database replication lag, failover execution, and application reconnection behavior.

Recovery objectives should be established according to business requirements.

## Backup and Data Protection

Aurora Global Database replication provides regional redundancy but does not replace database backups.

Recommended data protection configurations include:

- Automated Aurora backups
- Manual database snapshots
- Point-in-time recovery
- Appropriate backup retention
- Cross-region backup copies where required
- Encrypted backup storage
- Periodic restoration testing
- Infrastructure as Code

Unintended database changes can also replicate across Regions.

Historical recovery points remain necessary to protect against accidental deletion and application-level data corruption.

## Multi-Region vs. Multi-AZ

| Feature | Multi-AZ | Multi-Region |
|---|---|---|
| Infrastructure Scope | Multiple AZs within one Region | Multiple AWS Regions |
| Primary Purpose | Regional high availability | Geographic resilience and disaster recovery |
| User Latency Improvement | Limited geographically | Improved regional accessibility |
| Regional Failure Protection | No | Yes, with appropriate recovery design |
| Infrastructure Complexity | Lower | Higher |
| Cost | Generally lower | Generally higher |

Multi-AZ and multi-region architectures complement each other.

A production multi-region platform should also provide appropriate high availability within each individual Region.

## Cost Optimization

- Rightsize EC2 instances independently in each Region.
- Configure appropriate regional Auto Scaling policies.
- Select suitable Aurora instance classes.
- Monitor cross-region replication costs.
- Optimize cross-region application data transfer.
- Configure appropriate database backup retention.
- Remove unnecessary infrastructure after approval.
- Use suitable CloudWatch log retention policies.
- Consider appropriate EC2 and RDS pricing commitments for predictable workloads.
- Monitor regional spending through AWS Cost Explorer and AWS Budgets.

Multi-region deployments introduce additional compute, database, networking, and operational costs.

These costs should be evaluated against latency requirements, availability objectives, and the business impact of regional downtime.

## Security Considerations

- Require HTTPS communication in both Regions.
- Deploy application and database resources in private subnets.
- Restrict access using security groups.
- Apply least-privilege IAM permissions.
- Encrypt database storage and network communication.
- Protect regional database credentials.
- Restrict cross-region database connectivity.
- Enable CloudTrail auditing.
- Protect database backups and snapshots.
- Apply consistent security policies across Regions.
- Consider centralized WAF and threat monitoring capabilities.

## Reliability Considerations

- Maintain independent application capacity in each Region.
- Distribute regional workloads across Availability Zones.
- Configure health-aware Route 53 routing.
- Monitor cross-region replication lag.
- Implement database connection retries.
- Account for asynchronous replication consistency.
- Coordinate DNS and database failover procedures.
- Maintain sufficient capacity in the surviving Region.
- Synchronize application versions across Regions.
- Maintain automated database backups.
- Test regional failover and recovery procedures.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | Regional CloudWatch monitoring, recovery procedures, automation |
| Security | Private networking, IAM, encryption, secure database access |
| Reliability | Multi-region deployment, health-based routing, Aurora Global Database |
| Performance Efficiency | Latency-based routing, regional reads, independent scaling |
| Cost Optimization | Regional rightsizing, Auto Scaling, resource utilization monitoring |
| Sustainability | Demand-based regional capacity and efficient resource utilization |

## Key Design Decisions

- Route 53 provides global DNS resolution and health-aware regional routing.
- Latency-based routing improves geographic application accessibility.
- Each Region maintains an independent Application Load Balancer.
- EC2 Auto Scaling provides independent regional application capacity.
- Both application environments can actively serve user requests.
- Aurora Global Database provides cross-region database replication.
- The primary Aurora cluster handles normal database writes.
- The secondary Aurora cluster provides regional reads and recovery capability.
- Regional database reads reduce read latency.
- Database and DNS failover require coordinated recovery procedures.
- CloudWatch provides centralized operational visibility through regional monitoring.
- Multi-region deployment improves geographic fault isolation.

## Architecture Benefits

- Global application accessibility
- Reduced geographic application latency
- Independent regional scalability
- Improved regional fault tolerance
- Cross-region database replication
- Regional database read scalability
- Improved disaster recovery readiness
- Health-based traffic redirection
- Reduced dependency on one AWS Region
- Centralized operational visibility

## Real-World Use Cases

- Global e-commerce platforms
- International SaaS applications
- Financial technology platforms
- Global customer portals
- Online booking systems
- International enterprise applications
- Worldwide content platforms
- Business-critical database applications
- Geographically distributed microservices
- Disaster recovery-enabled cloud platforms

## Design Scope

This architecture represents a high-level AWS reference design for a geographically distributed multi-region application.

The EC2 Auto Scaling Groups represent application compute resources rather than database infrastructure. Aurora clusters operate independently of the Auto Scaling Group boundaries.

Both regional application environments are active, while Aurora Global Database maintains a primary writer Region and a secondary reader Region during normal operation.

Cross-region database replication is asynchronous. Route 53 traffic failover does not automatically initiate Aurora Global Database failover.

Detailed VPC configurations, application state management, cross-region connectivity, database failover automation, encryption settings, security policies, and backup configurations are recommended production considerations beyond the simplified architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
