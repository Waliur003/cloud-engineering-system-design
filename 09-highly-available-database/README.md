# Highly Available Database Architecture on AWS

## System Design Question

Design a highly available relational database architecture on AWS that can survive database instance failures and Availability Zone disruptions while minimizing application downtime and protecting persistent application data.

The architecture must support synchronous replication, automatic database failover, centralized monitoring, automated backups, and recovery without requiring manual database endpoint changes.

## Architecture

![Highly Available Database](./highly-available-database.png)

## Architecture Overview

This architecture uses Amazon RDS Multi-AZ to provide a highly available managed relational database.

The primary database operates in one Availability Zone, while a standby database operates in another Availability Zone.

Amazon RDS synchronously replicates data from the primary database to the standby database.

Applications communicate with the primary database through a single RDS endpoint.

If the primary database becomes unavailable, Amazon RDS automatically initiates failover and promotes the standby database to become the new primary.

Automated backups and database snapshots provide data recovery capabilities, while Amazon CloudWatch provides database monitoring and operational visibility.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon RDS | Managed relational database |
| RDS Multi-AZ | Database high availability |
| Amazon VPC | Isolated database networking |
| Availability Zones | Infrastructure fault isolation |
| RDS Automated Backups | Automated database backup and recovery |
| RDS Snapshots | Database recovery points |
| Amazon CloudWatch | Database monitoring and alerting |

## Database Traffic Flow

```text
Application
     ↓
RDS Database Endpoint
     ↓
RDS Primary (AZ A)
     ↓
Synchronous Replication
     ↓
RDS Standby (AZ B)
```

Applications connect to the RDS database through its managed DNS endpoint.

The primary database processes application read and write requests.

Database changes are synchronously replicated to the standby database in a different Availability Zone.

The standby database remains available for automatic failover but does not receive normal application queries in a traditional RDS Multi-AZ DB instance deployment.

## Database Architecture

```text
AWS Region
└── Amazon VPC
    ├── Availability Zone A
    │   └── Private Database Subnet
    │       └── RDS Primary
    │
    └── Availability Zone B
        └── Private Database Subnet
            └── RDS Standby
```

The database instances are distributed across two Availability Zones within the same AWS Region.

A DB subnet group identifies the subnets available for Amazon RDS deployment.

For secure production environments, both the primary and standby databases should operate inside private subnets.

## Resource Placement

| Resource | Placement |
|---|---|
| Application | Authorized application environment |
| RDS Primary | Private database subnet in AZ A |
| RDS Standby | Private database subnet in AZ B |
| DB Subnet Group | Database subnets across multiple AZs |
| Database Endpoint | Managed RDS DNS endpoint |
| Automated Backups | AWS-managed backup storage |
| Manual Snapshots | AWS-managed snapshot storage |

## Primary Database

```text
Application
     ↓
RDS Primary
    ├── Read Operations
    └── Write Operations
```

The primary database processes normal application database operations.

Its responsibilities include:

- Executing SQL queries
- Processing database transactions
- Reading persistent data
- Writing updated data
- Maintaining database consistency
- Replicating changes to the standby database

Amazon RDS manages underlying database infrastructure and supports operational capabilities such as backups, monitoring, and database maintenance.

## Standby Database

```text
RDS Primary (AZ A)
         ↓
Synchronous Replication
         ↓
RDS Standby (AZ B)
```

The standby database maintains a synchronized copy of the primary database.

Its responsibilities include:

- Receiving replicated database changes
- Providing infrastructure redundancy
- Supporting automatic failover
- Reducing dependency on a single Availability Zone

In a traditional Multi-AZ DB instance deployment, the standby database is not available for normal application read operations.

Applications should connect through the managed RDS endpoint rather than attempting to connect directly to the standby instance.

## Synchronous Replication

```text
Application Write Request
            ↓
       RDS Primary
            ↓
   Synchronous Replication
            ↓
       RDS Standby
```

Synchronous replication maintains database redundancy across Availability Zones.

Database changes are replicated as part of the synchronous storage or database replication process managed by Amazon RDS.

This reduces the risk of losing committed database changes during supported infrastructure failover scenarios.

The exact replication implementation depends on the selected database engine.

Synchronous replication can introduce additional write latency compared with a Single-AZ deployment.

## Database Endpoint

```text
Application
     ↓
database.example.rds.amazonaws.com
     ↓
Current RDS Primary
```

Amazon RDS provides a managed DNS endpoint for application database connectivity.

The application uses the same endpoint before and after automatic failover.

During failover, Amazon RDS updates the endpoint's DNS resolution to point to the new primary database.

Applications should avoid relying on hardcoded database IP addresses.

## Automatic Database Failover

```text
Normal Operation

Application
     ↓
RDS Endpoint
     ↓
Primary (AZ A)
     ↓
Standby (AZ B)
```

```text
After Failover

Application
     ↓
Same RDS Endpoint
     ↓
New Primary (AZ B)
```

When the primary database becomes unavailable, Amazon RDS automatically initiates failover.

The failover process includes:

1. Detecting the database or infrastructure failure.
2. Promoting the standby database.
3. Updating the managed database endpoint.
4. Restoring database availability.
5. Allowing applications to reconnect to the new primary.

Amazon RDS manages standby replacement or reestablishment as required after recovery.

Existing database connections may be interrupted during failover.

Applications should implement connection retries and appropriate DNS caching behavior.

## Failover Conditions

Automatic failover can occur during supported events such as:

- Primary database instance failure
- Availability Zone disruption
- Underlying storage failure
- Certain network connectivity failures
- Database instance unresponsiveness
- Supported maintenance operations

The exact failover behavior depends on the database engine, deployment configuration, and failure conditions.

Multi-AZ reduces database downtime but does not guarantee uninterrupted application connections.

## Application Connectivity

```text
Application
     ↓
Database Connection Pool
     ↓
RDS Endpoint
     ↓
Current Primary Database
```

Applications should maintain database connectivity through the managed RDS endpoint.

Production application configurations should include:

- Database connection pooling
- Connection timeout configuration
- Retry mechanisms
- Exponential backoff
- Appropriate DNS caching
- Transaction failure handling
- Reconnection after database failover

Amazon RDS Proxy can be introduced for supported database engines to improve database connection management.

RDS Proxy can help reduce connection overhead and improve application resilience during supported failover scenarios.

## RDS Multi-AZ Deployment Models

Amazon RDS supports different high-availability deployment models.

| Deployment | Description |
|---|---|
| Single-AZ DB Instance | One database instance without a dedicated Multi-AZ standby |
| Multi-AZ DB Instance | Primary database and one non-readable standby |
| Multi-AZ DB Cluster | One writer and two readable instances across three AZs for supported engines |

This architecture uses the traditional Multi-AZ DB instance deployment model.

In this model, the standby instance provides high availability rather than read scalability.

## Multi-AZ vs. Read Replicas

| Feature | RDS Multi-AZ DB Instance | RDS Read Replicas |
|---|---|---|
| Primary Purpose | High availability | Read scalability |
| Replication | Synchronous | Asynchronous |
| Application Read Traffic | Primary database | Replica endpoints |
| Automatic Failover | Supported | Not inherent to a standard standalone Read Replica |
| Standby Read Access | Not supported | Supported |
| Main Benefit | Infrastructure failure recovery | Reduced primary read workload |

Read Replicas can complement Multi-AZ deployments when an application requires additional database read capacity.

However, standard Read Replicas are not a direct replacement for Multi-AZ automatic failover.

## Automated Backups

```text
Amazon RDS
     ↓
Automated Backup
     ├── Database Snapshots
     └── Transaction Logs
```

Amazon RDS automated backups provide database recovery capabilities.

Automated backups capture database storage and transaction logs according to the configured retention policy.

They support:

- Automated database snapshots
- Transaction log backup
- Point-in-time recovery
- Configurable backup retention
- Managed backup storage

For RDS DB instances, backup retention can generally be configured from 0 to 35 days, with a value of 0 disabling automated backups.

Production environments should enable automated backups with retention based on business and compliance requirements.

## Database Snapshots

```text
Amazon RDS Database
          ↓
     RDS Snapshot
          ↓
 Restore New RDS Database
```

RDS snapshots capture a database recovery point.

Snapshots can be used for:

- Database recovery
- Pre-maintenance backups
- Application testing
- Database migration
- Recovery from accidental data modification
- Long-term backup retention where appropriate

Manual snapshots remain available until explicitly deleted.

Restoring a snapshot creates a new RDS database instance rather than restoring data directly into the existing database instance.

RDS snapshots use AWS-managed backup storage. They are not ordinary objects stored inside a customer-managed S3 bucket.

## Point-in-Time Recovery

```text
Automated Backups
        +
Database Transaction Logs
        ↓
Select Available Recovery Time
        ↓
Restore New RDS Database
```

Point-in-time recovery allows database restoration to a selected recoverable time within the configured automated backup retention period.

Example recovery scenarios include:

- Accidental table deletion
- Incorrect database updates
- Application logic errors
- Corrupted application data
- Unauthorized data modification

Multi-AZ replication alone does not protect against these scenarios because unintended database changes may also be replicated to the standby.

## High Availability vs. Backup

| Feature | RDS Multi-AZ | Database Backup |
|---|---|---|
| Primary Purpose | Maintain availability | Recover historical data |
| Infrastructure Failure Protection | Yes | Recovery through restoration |
| Accidental Data Deletion Protection | Not directly | Yes, within available recovery points |
| Automatic Failover | Yes | No |
| Historical Recovery | No | Yes |
| Recovery Method | Promote standby | Restore database |

Multi-AZ and backups address different reliability requirements.

A production database architecture should include both high availability and recovery capabilities.

## Database Security Architecture

```text
Authorized Application
          ↓
Application Security Group
          ↓
Database Security Group
          ↓
Private RDS Database
```

Security groups control network access to the database.

The RDS security group should allow incoming database connections only from authorized application security groups or other approved sources.

Example database ports:

| Database Engine | Default Port |
|---|---|
| MySQL | TCP 3306 |
| PostgreSQL | TCP 5432 |
| MariaDB | TCP 3306 |
| Microsoft SQL Server | TCP 1433 |
| Oracle Database | TCP 1521 |

The database should not be publicly accessible unless explicitly required and properly secured.

## Identity and Access Management

AWS IAM can control administrative access to Amazon RDS resources.

Important identity controls include:

- Least-privilege IAM policies
- Restricted database administration permissions
- Separation of application and administrative roles
- Temporary AWS credentials
- IAM database authentication where supported
- Restricted snapshot management permissions
- Controlled backup and restore operations

Database users and roles must also enforce permissions within the database engine itself.

IAM permissions for managing RDS resources do not automatically grant unrestricted SQL access.

## Encryption

```text
AWS KMS
    ├── RDS Primary Storage
    ├── RDS Standby Storage
    ├── Automated Backups
    └── Database Snapshots
```

AWS KMS provides encryption key management for encrypted Amazon RDS deployments.

Database encryption protects supported storage, backups, snapshots, and replicated storage associated with the encrypted database.

TLS communication protects data transmitted between authorized application clients and the database.

Recommended encryption controls include:

- Enable database encryption at rest.
- Require encrypted database connections where supported.
- Restrict KMS key permissions.
- Protect backup encryption keys.
- Configure appropriate key rotation policies.
- Prevent unauthorized snapshot sharing.

## Database Secrets Management

```text
Application
     ↓
AWS Secrets Manager
     ↓
Authorized Database Credentials
     ↓
Amazon RDS Endpoint
```

AWS Secrets Manager can securely store database credentials.

Applications retrieve authorized credentials using appropriate IAM roles.

Secrets management provides:

- Centralized credential storage
- Controlled secret access
- Credential rotation where configured
- Reduced hardcoded password exposure

Database credentials should not be stored directly in application source code or unprotected configuration files.

## Monitoring and Observability

Amazon CloudWatch provides database monitoring and operational visibility.

```text
Amazon RDS
     ↓
Amazon CloudWatch
     ↓
CloudWatch Alarms
     ↓
Amazon SNS
     ↓
Operations Team
```

Important database monitoring metrics include:

| Metric | Purpose |
|---|---|
| CPUUtilization | Database CPU utilization |
| DatabaseConnections | Active database connections |
| FreeableMemory | Available memory |
| FreeStorageSpace | Available storage capacity |
| ReadIOPS | Database read operations |
| WriteIOPS | Database write operations |
| ReadLatency | Read operation latency |
| WriteLatency | Write operation latency |
| DiskQueueDepth | Pending storage operations |

Metric availability depends on the selected database engine, instance type, and deployment configuration.

The traditional Multi-AZ standby is not monitored as an independently accessible Read Replica.

## Database Performance Monitoring

Additional monitoring capabilities can provide deeper database performance visibility.

Examples include:

- RDS Enhanced Monitoring
- CloudWatch Database Insights
- Database engine logs
- Slow query analysis
- Database connection monitoring
- Query execution analysis
- Resource utilization analysis

These capabilities help engineers identify performance bottlenecks and database resource constraints.

## Database Event Notifications

```text
Amazon RDS Events
       ↓
Amazon EventBridge or RDS Event Subscription
       ↓
Amazon SNS
       ↓
Database Operations Team
```

Amazon RDS can generate operational events for database changes and infrastructure activities.

Examples include:

- Database failover
- Backup completion
- Database maintenance
- Configuration changes
- Database instance availability events

Operational notifications allow engineers to investigate database issues and verify recovery activities.

## High Availability

The architecture supports database high availability through:

- Deployment across separate Availability Zones
- Synchronous database replication
- Managed standby database
- Automatic failover
- Stable managed DNS endpoint
- Managed database infrastructure

If the primary database becomes unavailable, Amazon RDS can promote the standby database without requiring the application to change its configured endpoint.

Application-level high availability must also be implemented independently to ensure that the complete system remains available.

## Disaster Recovery

```text
Primary AWS Region
     ↓
RDS Automated Backups and Snapshots
     ↓
Supported Cross-Region Backup Copy
     ↓
Secondary AWS Region
     ↓
Restore Database When Required
```

RDS Multi-AZ protects against supported instance and Availability Zone failures within one AWS Region.

It does not provide complete protection against an entire AWS Region becoming unavailable.

Additional disaster recovery strategies include:

- Cross-region snapshot copies
- Cross-region automated backup replication where supported
- Cross-region Read Replicas where supported
- Infrastructure as Code
- Automated application deployment
- Periodic recovery testing

A complete regional recovery strategy must include both database restoration and application infrastructure recovery.

## Recovery Objectives

| Objective | Description |
|---|---|
| Recovery Time Objective (RTO) | Maximum acceptable database downtime |
| Recovery Point Objective (RPO) | Maximum acceptable data loss |
| Backup Retention | Duration for maintaining recoverable backups |
| Failover Testing | Verification of automatic recovery behavior |
| Restore Testing | Verification that backups can be restored successfully |

Multi-AZ replication is designed to minimize data loss and downtime during supported failover scenarios.

Actual recovery duration and recoverable data depend on the database engine, workload, failure conditions, and recovery method.

## Cost Optimization

- Select an appropriate RDS instance class.
- Monitor database CPU and memory utilization.
- Configure suitable storage capacity and performance.
- Optimize database queries and indexes.
- Configure backup retention according to requirements.
- Remove unnecessary manual snapshots after approval.
- Review database connection utilization.
- Consider appropriate RDS Reserved Instances for predictable workloads.
- Use supported storage autoscaling where appropriate.
- Monitor spending using AWS Cost Explorer and AWS Budgets.

Multi-AZ deployment introduces additional costs for standby infrastructure and replicated storage.

The additional cost should be evaluated against the business impact of database downtime.

## Security Considerations

- Deploy RDS inside private subnets.
- Disable unnecessary public database accessibility.
- Restrict database access using security groups.
- Require encrypted database connections.
- Enable encryption at rest.
- Protect database credentials using Secrets Manager.
- Apply least-privilege IAM permissions.
- Restrict database user permissions.
- Protect backup and snapshot access.
- Prevent unauthorized snapshot sharing.
- Monitor database logs and administrative activity.
- Apply supported database engine security updates.

## Reliability Considerations

- Deploy primary and standby databases across Availability Zones.
- Use the managed RDS endpoint.
- Avoid hardcoded database IP addresses.
- Implement application connection retries.
- Use appropriate database connection pooling.
- Test automatic database failover.
- Maintain automated backups.
- Perform periodic point-in-time recovery tests.
- Monitor database storage and performance.
- Protect backup retention policies.
- Maintain a documented disaster recovery strategy.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | CloudWatch monitoring, managed database operations, event notifications |
| Security | Private subnets, IAM, encryption, Secrets Manager |
| Reliability | Multi-AZ deployment, synchronous replication, automatic failover, backups |
| Performance Efficiency | Database monitoring, query optimization, connection management |
| Cost Optimization | Database rightsizing, storage optimization, backup retention |
| Sustainability | Efficient database utilization and managed infrastructure |

## Key Design Decisions

- Amazon RDS provides managed relational database infrastructure.
- The database operates across multiple Availability Zones.
- The primary database processes application read and write operations.
- Synchronous replication maintains a standby database.
- The standby database provides automatic failover capability.
- Applications connect through a single managed RDS endpoint.
- Automated backups support database recovery.
- Manual snapshots provide additional recovery points.
- CloudWatch provides database monitoring and operational visibility.
- Private networking and security groups protect database access.
- Multi-AZ and backup mechanisms address separate reliability requirements.

## Architecture Benefits

- High database availability
- Automatic database failover
- Reduced dependency on a single Availability Zone
- Managed synchronous replication
- Reduced manual database operations
- Consistent application connectivity endpoint
- Automated backup capabilities
- Point-in-time recovery
- Improved database reliability
- Centralized operational monitoring

## Real-World Use Cases

- E-commerce transaction databases
- Financial application databases
- Enterprise business applications
- SaaS relational databases
- Customer relationship management systems
- Online banking applications
- Inventory management platforms
- Healthcare application databases
- Online reservation systems
- Business-critical application backends

## Design Scope

This architecture represents a high-level AWS reference design for a highly available relational database using a traditional RDS Multi-AZ DB instance deployment.

Application traffic is directed only to the current primary database through the managed RDS endpoint. The standby instance is reserved for failover and does not serve normal application queries.

The snapshot symbol represents AWS-managed RDS backup storage rather than a directly accessible customer S3 bucket.

CloudWatch provides database monitoring and does not participate in database replication or application query processing.

Private subnet configurations, IAM policies, encryption settings, application retry logic, backup retention, and cross-region recovery are recommended production considerations beyond the simplified architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
