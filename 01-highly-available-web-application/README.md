# Highly Available Web Application on AWS

## System Design Question

Design a highly available, scalable, and secure web application on AWS that can continue serving users if an EC2 instance or an entire Availability Zone fails.

The architecture must support automatic instance replacement, traffic distribution, dynamic scaling, and database failover.

## Architecture

![Highly Available Web Application](./highly-available-web-application.png)

## Architecture Overview

This architecture deploys a web application across two Availability Zones within an Amazon VPC to provide high availability and fault tolerance.

Amazon Route 53 provides DNS resolution, while an Application Load Balancer distributes incoming traffic across healthy EC2 instances.

EC2 Auto Scaling automatically adjusts application capacity according to workload demand and replaces unhealthy instances.

Amazon RDS Multi-AZ provides database high availability through synchronous replication and automatic failover.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon Route 53 | DNS resolution |
| Amazon VPC | Isolated cloud networking |
| Internet Gateway | Internet connectivity |
| Application Load Balancer | Application traffic distribution |
| Amazon EC2 | Application hosting |
| EC2 Auto Scaling | Dynamic scaling and instance replacement |
| Amazon RDS Multi-AZ | Highly available relational database |
| Security Groups | Network access control |

## Application Traffic Flow

```text
Users
  ↓
Amazon Route 53 (DNS Resolution)
  ↓
Application Load Balancer
  ├── EC2 Instances (AZ A)
  └── EC2 Instances (AZ B)
             ↓
        RDS Primary
             ↓
        RDS Standby
```

Route 53 resolves the application domain to the Application Load Balancer.

The load balancer distributes incoming requests across healthy EC2 instances located in multiple Availability Zones.

EC2 instances process application requests and communicate with the RDS primary database when database operations are required.

## Networking Architecture

The VPC spans two Availability Zones to provide infrastructure redundancy and fault isolation.

```text
Amazon VPC
├── Availability Zone A
│   ├── Public Subnet
│   └── Private Subnet
│       ├── EC2 Instances
│       └── RDS Primary
│
└── Availability Zone B
    ├── Public Subnet
    └── Private Subnet
        ├── EC2 Instances
        └── RDS Standby
```

### Resource Placement

| Resource | Placement |
|---|---|
| Application Load Balancer | Public subnets across both AZs |
| EC2 Instances | Private subnets |
| Auto Scaling Group | Private application subnets across both AZs |
| RDS Primary | Private subnet in AZ A |
| RDS Standby | Private subnet in AZ B |
| Internet Gateway | Attached to the VPC |

The Internet Gateway enables internet connectivity for public subnets.

Application servers and database resources remain in private subnets to reduce direct exposure to the internet.

Separate private database subnets can be introduced for stronger production network isolation.

## DNS Architecture

```text
User → Amazon Route 53 → ALB DNS Name
```

Amazon Route 53 provides DNS resolution for the application domain.

An alias record can associate the application domain with the Application Load Balancer.

Route 53 resolves the destination address but does not directly forward application requests.

## Application Load Balancer

```text
Application Load Balancer
    ├── EC2 Instance 1 (AZ A)
    ├── EC2 Instance 2 (AZ A)
    ├── EC2 Instance 3 (AZ B)
    └── EC2 Instance 4 (AZ B)
```

The Application Load Balancer distributes incoming HTTP and HTTPS traffic across registered application instances.

Important capabilities include:

- Application traffic distribution
- Target health checks
- Multi-AZ load balancing
- HTTPS termination
- Host-based routing
- Path-based routing
- Unhealthy target detection

The load balancer normally routes requests only to healthy application targets.

## Application Compute Layer

Amazon EC2 provides virtual servers for hosting the web application.

Application instances are distributed across multiple Availability Zones to reduce dependency on individual infrastructure components.

Each instance runs the application and communicates with the database when required.

Production EC2 configurations should include:

- Consistent instance configuration
- Automated application initialization
- Appropriate instance types
- IAM instance profiles
- Encrypted EBS volumes
- Operating system security updates
- Application health checks

Application instances should remain stateless where possible to allow requests to be processed by any healthy instance.

## Auto Scaling Architecture

```text
Application Demand
        ↓
Auto Scaling Group
    ├── EC2 Instances (AZ A)
    └── EC2 Instances (AZ B)
```

EC2 Auto Scaling maintains application capacity across the configured Availability Zones.

Auto Scaling can:

- Launch additional EC2 instances.
- Replace unhealthy instances.
- Maintain desired application capacity.
- Distribute instances across Availability Zones.
- Remove unnecessary instances when demand decreases.

### Example Capacity Configuration

| Capacity Setting | Example Value |
|---|---|
| Minimum Capacity | 2 Instances |
| Desired Capacity | 4 Instances |
| Maximum Capacity | 10 Instances |

These values are illustrative and should be adjusted according to application requirements.

EC2 launch templates define instance configurations and support consistent infrastructure provisioning.

## Horizontal Scalability

```text
Increased Application Traffic
             ↓
      Scaling Policy
             ↓
     Auto Scaling Group
             ↓
    Additional EC2 Instances
             ↓
   Application Load Balancer
```

The architecture supports horizontal scaling by increasing or decreasing the number of EC2 instances.

Scaling policies can use metrics such as:

- Average CPU utilization
- ALB request count per target
- Custom application metrics

Additional instances are registered with the load balancer and receive traffic after passing health checks.

When application demand decreases, unnecessary capacity can be removed to reduce costs.

## Database Architecture

```text
EC2 Application Instances
            ↓
       RDS Endpoint
            ↓
       RDS Primary
            ↓
   Synchronous Replication
            ↓
       RDS Standby
```

Amazon RDS Multi-AZ provides a highly available relational database environment.

The primary database handles application read and write operations.

A standby database is maintained in another Availability Zone using synchronous replication.

If the primary database becomes unavailable, Amazon RDS automatically initiates failover.

In a traditional RDS Multi-AZ DB instance deployment, the standby database is not used for normal application read traffic.

## Database Failover

```text
RDS Primary Failure
         ↓
Automatic Failover
         ↓
Standby Promoted to Primary
         ↓
Application Reconnection
```

Amazon RDS automatically detects supported infrastructure and database failures.

During failover, the standby database becomes the new primary database.

Applications continue using the same RDS endpoint, which resolves to the new primary.

Database connection retries and reconnection mechanisms are necessary because temporary interruptions may occur during failover.

## High Availability

The architecture provides high availability through:

- Multiple Availability Zones
- Redundant EC2 instances
- Multi-AZ Application Load Balancer
- Application health checks
- Automatic instance replacement
- RDS Multi-AZ deployment
- Automatic database failover

If an EC2 instance becomes unhealthy, the load balancer redirects traffic to available healthy instances.

If an entire Availability Zone becomes unavailable, application instances in the remaining Availability Zone can continue serving requests, provided sufficient capacity remains.

## Security Architecture

```text
Internet
    ↓ HTTPS
ALB Security Group
    ↓ Application Traffic
EC2 Security Group
    ↓ Database Traffic
RDS Security Group
```

Security groups control communication between the application layers.

| Security Group | Allowed Inbound Traffic |
|---|---|
| ALB Security Group | HTTPS from authorized internet clients |
| EC2 Security Group | Application traffic from ALB Security Group |
| RDS Security Group | Database traffic from EC2 Security Group |

Application instances should not accept direct public internet traffic.

The RDS database should only accept database connections from authorized application resources.

## Identity and Access Management

AWS IAM can provide controlled access to application infrastructure.

Recommended identity controls include:

- Least-privilege IAM policies
- EC2 IAM instance profiles
- Temporary AWS credentials
- Separation of administrative and application permissions
- Restricted infrastructure management permissions

Application instances should use IAM roles instead of storing permanent AWS access keys.

## Encryption and Secrets Management

Additional production security can be implemented using AWS KMS, AWS Certificate Manager, and AWS Secrets Manager.

```text
AWS KMS
    ├── EBS Volumes
    └── RDS Database
```

AWS KMS provides encryption key management for supported storage and database resources.

AWS Certificate Manager provides TLS certificates for encrypted HTTPS communication.

AWS Secrets Manager can securely store database credentials and application secrets.

Sensitive credentials should not be embedded directly in application source code.

## Monitoring and Observability

Amazon CloudWatch can provide centralized monitoring for application infrastructure.

```text
Application Load Balancer ──┐
Amazon EC2 ─────────────────┼──→ Amazon CloudWatch
Auto Scaling Group ─────────┤          ↓
Amazon RDS ─────────────────┘    CloudWatch Alarms
                                       ↓
                                   Amazon SNS
                                       ↓
                                  Operations Team
```

Important monitoring metrics include:

| Resource | Metrics |
|---|---|
| Application Load Balancer | RequestCount, TargetResponseTime |
| Application Load Balancer | HealthyHostCount, UnHealthyHostCount |
| Application Load Balancer | HTTP 4XX and 5XX Errors |
| Amazon EC2 | CPUUtilization, StatusCheckFailed |
| Auto Scaling | GroupDesiredCapacity, GroupInServiceInstances |
| Amazon RDS | CPUUtilization, DatabaseConnections |
| Amazon RDS | FreeStorageSpace, FreeableMemory |

CloudWatch alarms can notify the operations team when predefined thresholds are exceeded.

Application-level logs, memory utilization, and other guest operating system metrics can be collected through the CloudWatch Agent.

## Backup and Disaster Recovery

High availability reduces infrastructure downtime but does not eliminate the need for backups.

Recommended backup configurations include:

- RDS automated backups
- Database snapshots
- Point-in-time recovery
- EBS snapshots where required
- Appropriate backup retention
- Periodic recovery testing
- Cross-region backup copies where required

RDS Multi-AZ protects against supported Availability Zone failures but does not provide complete protection against an entire AWS Region failure.

Additional multi-region infrastructure and recovery procedures would be required for regional disaster recovery.

## Cost Optimization

- Select appropriate EC2 instance types.
- Configure suitable Auto Scaling capacity limits.
- Remove unnecessary application capacity during low traffic periods.
- Rightsize RDS database instances.
- Optimize EBS volume configurations.
- Remove unused resources after approval.
- Configure CloudWatch log retention.
- Use appropriate Savings Plans for predictable compute workloads.
- Monitor spending using AWS Cost Explorer and AWS Budgets.

Multi-AZ deployment introduces additional infrastructure costs but provides improved availability and reduced downtime.

## Security Considerations

- Deploy application instances in private subnets.
- Prevent direct public access to the database.
- Restrict communication using security groups.
- Require HTTPS communication.
- Apply least-privilege IAM permissions.
- Encrypt EBS volumes and RDS storage.
- Store sensitive credentials in Secrets Manager.
- Use Systems Manager for secure administrative access.
- Enable CloudTrail audit logging.
- Consider AWS WAF for application-layer protection.

## Reliability Considerations

- Distribute application instances across multiple Availability Zones.
- Configure appropriate ALB health checks.
- Enable load balancer health checks for the Auto Scaling Group.
- Maintain sufficient capacity in each Availability Zone.
- Implement stateless application design.
- Configure database connection retries.
- Monitor application and database health.
- Maintain automated database backups.
- Test infrastructure recovery procedures.
- Use infrastructure automation for consistent resource provisioning.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | CloudWatch monitoring and automated instance replacement |
| Security | Private subnets, security groups, IAM, encryption |
| Reliability | Multi-AZ deployment, Auto Scaling, RDS failover |
| Performance Efficiency | ALB traffic distribution and horizontal scaling |
| Cost Optimization | Dynamic capacity management and resource rightsizing |
| Sustainability | Efficient resource utilization and automatic scaling |

Monitoring, encryption, backup, and other supporting controls represent recommended production extensions to the core architecture.

## Key Design Decisions

- Route 53 provides application DNS resolution.
- The Internet Gateway enables public subnet internet connectivity.
- ALB distributes incoming traffic across healthy EC2 instances.
- Private subnets isolate application and database resources.
- EC2 instances operate across multiple Availability Zones.
- Auto Scaling adjusts application capacity according to demand.
- Health checks identify unhealthy application instances.
- RDS Multi-AZ provides database redundancy and automatic failover.
- Security groups restrict communication between architectural layers.
- CloudWatch provides operational monitoring when configured.

## Architecture Benefits

- High application availability
- Horizontal scalability
- Automatic instance replacement
- Availability Zone fault tolerance
- Managed database failover
- Secure network isolation
- Efficient application traffic distribution
- Reduced manual infrastructure management
- Improved operational reliability

## Real-World Use Cases

- E-commerce websites
- Enterprise web applications
- Customer-facing SaaS platforms
- Online booking systems
- Business management applications
- Customer service portals
- Cloud-based REST API backends
- Production web hosting environments

## Design Scope

This architecture represents a high-level AWS reference design for a highly available web application.

The intended traffic flow connects EC2 application instances to the RDS primary database rather than connecting the Application Load Balancer directly to the database. The Auto Scaling Group manages EC2 instances only.

Detailed route tables, IAM policies, security group configurations, monitoring alarms, backup policies, and infrastructure automation are outside the scope of the simplified architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
