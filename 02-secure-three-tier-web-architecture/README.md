# Secure Three-Tier Web Architecture on AWS

## System Design Question

Design a secure, scalable, and highly available three-tier web application on AWS with separate public, application, and database layers.

The architecture must prevent direct public access to application servers and databases while supporting secure communication, automatic scaling, database failover, and controlled outbound internet access.

## Architecture

![Secure Three-Tier Web Architecture](./secure-three-tier-web-architecture.png)

## Architecture Overview

This architecture separates the web application into three network tiers across two Availability Zones within an Amazon VPC.

Amazon Route 53 provides DNS resolution, while an internet-facing Application Load Balancer distributes incoming HTTPS requests across healthy EC2 instances.

Application servers operate inside private application subnets and are managed by an Auto Scaling Group.

Amazon RDS Multi-AZ operates inside dedicated private database subnets, providing database isolation and automatic failover.

NAT Gateways provide outbound internet connectivity for private application resources without exposing them to unsolicited incoming internet traffic.

Security groups enforce controlled communication between each architectural layer.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon Route 53 | DNS resolution |
| Amazon VPC | Isolated cloud networking |
| Internet Gateway | Public internet connectivity |
| NAT Gateway | Outbound internet access for private resources |
| Application Load Balancer | Application traffic distribution |
| Amazon EC2 | Application hosting |
| EC2 Auto Scaling | Dynamic scaling and instance replacement |
| Amazon RDS Multi-AZ | Highly available relational database |
| AWS Certificate Manager | TLS certificate management |
| Security Groups | Network access control |

## Application Traffic Flow

```text
Users
  ↓
Amazon Route 53 (DNS Resolution)
  ↓
Application Load Balancer
  ↓
Private Application Subnets
  ├── EC2 Instances (AZ A)
  └── EC2 Instances (AZ B)
             ↓
    Private Database Subnets
             ↓
        RDS Primary
             ↓
        RDS Standby
```

Route 53 resolves the application domain to the Application Load Balancer.

The load balancer receives incoming HTTPS connections and forwards application requests to healthy EC2 instances.

EC2 instances process business logic and communicate directly with the RDS primary database.

The database remains inaccessible directly from the public internet.

## Three-Tier Architecture

| Tier | Components | Responsibility |
|---|---|---|
| Public Tier | ALB, NAT Gateways | Application ingress and outbound connectivity |
| Application Tier | EC2, Auto Scaling Group | Application processing and business logic |
| Database Tier | RDS Primary, RDS Standby | Persistent application data |

Separating infrastructure into three tiers improves network isolation, security, scalability, and operational management.

In this design, the public-facing ALB represents the presentation entry point, while application processing takes place in the private application tier.

## Networking Architecture

The VPC spans two Availability Zones, with each Availability Zone containing three separate subnets.

```text
Amazon VPC
├── Availability Zone A
│   ├── Public Subnet
│   │   └── NAT Gateway A
│   ├── Private Application Subnet
│   │   └── EC2 Instances
│   └── Private Database Subnet
│       └── RDS Primary
│
└── Availability Zone B
    ├── Public Subnet
    │   └── NAT Gateway B
    ├── Private Application Subnet
    │   └── EC2 Instances
    └── Private Database Subnet
        └── RDS Standby
```

The Application Load Balancer spans both public subnets.

Application and database resources are deployed in separate private subnets to enforce layered network isolation.

### Resource Placement

| Resource | Placement |
|---|---|
| Internet Gateway | Attached to the VPC |
| Application Load Balancer | Public subnets across both AZs |
| NAT Gateway A | Public subnet in AZ A |
| NAT Gateway B | Public subnet in AZ B |
| EC2 Instances | Private application subnets |
| Auto Scaling Group | Application subnets across both AZs |
| RDS Primary | Private database subnet in AZ A |
| RDS Standby | Private database subnet in AZ B |

## Public Tier

```text
Internet
    ↓
Internet-Facing Application Load Balancer
    ↓
Private Application Tier
```

The public tier provides controlled access to the application.

The Application Load Balancer accepts incoming application traffic, while NAT Gateways provide outbound connectivity for private application instances.

No application servers or databases require public IP addresses.

The NAT Gateways are not part of the incoming application request flow.

## Application Tier

```text
Application Load Balancer
    ├── EC2 Instances (AZ A)
    └── EC2 Instances (AZ B)
```

The application tier hosts the application and business logic on EC2 instances.

Application responsibilities include:

- Processing incoming requests
- Application authentication and authorization
- Business logic execution
- Database communication
- Application response generation

EC2 instances remain inside private application subnets.

Only authorized traffic from the Application Load Balancer is permitted to reach application listeners.

## Database Tier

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

The database tier stores persistent application data inside dedicated private database subnets.

Amazon RDS Multi-AZ maintains a primary database and a standby database across separate Availability Zones.

The primary database processes normal application database operations.

The standby database provides failover capability if the primary database becomes unavailable.

In a traditional RDS Multi-AZ DB instance deployment, the standby database is not used for normal read traffic.

## Internet Gateway

The Internet Gateway provides internet connectivity for resources with appropriate public addressing and routing.

```text
Internet
    ↕
Internet Gateway
    ↕
Public Subnets
```

Public subnet route tables contain a default route pointing to the Internet Gateway.

Private application and database subnets do not use the Internet Gateway as a direct default route.

## NAT Gateway Architecture

```text
EC2 Private Subnet (AZ A)
           ↓
     NAT Gateway A
           ↓
     Internet Gateway
           ↓
        Internet
```

```text
EC2 Private Subnet (AZ B)
           ↓
     NAT Gateway B
           ↓
     Internet Gateway
           ↓
        Internet
```

NAT Gateways allow private application instances to initiate outbound internet connections.

Common use cases include:

- Downloading operating system updates
- Installing application dependencies
- Accessing external APIs
- Retrieving software packages
- Communicating with external services

NAT Gateways do not accept unsolicited inbound connections from the internet.

Using one NAT Gateway per Availability Zone reduces cross-AZ dependency and improves outbound connectivity availability.

## Route Table Architecture

| Subnet Type | Destination | Target |
|---|---|---|
| Public Subnet | VPC CIDR | Local |
| Public Subnet | 0.0.0.0/0 | Internet Gateway |
| Private Application Subnet A | VPC CIDR | Local |
| Private Application Subnet A | 0.0.0.0/0 | NAT Gateway A |
| Private Application Subnet B | VPC CIDR | Local |
| Private Application Subnet B | 0.0.0.0/0 | NAT Gateway B |
| Private Database Subnet | VPC CIDR | Local |

The database subnets do not require a default internet route for normal application database operations.

This separation ensures that database traffic remains isolated within the VPC.

## Application Load Balancer

The Application Load Balancer distributes application requests across healthy EC2 instances.

Important capabilities include:

- HTTP and HTTPS listeners
- Target health checks
- Multi-AZ traffic distribution
- TLS termination
- Host-based routing
- Path-based routing
- Unhealthy target detection

The load balancer communicates directly with registered EC2 targets through private network connectivity.

NAT Gateways are not required for communication between the load balancer and EC2 instances inside the VPC.

## HTTPS and Certificate Management

```text
User
  ↓ HTTPS (443)
Application Load Balancer ← AWS Certificate Manager
  ↓
EC2 Application Instances
```

AWS Certificate Manager provides TLS certificates for encrypted HTTPS communication.

The certificate is associated with the HTTPS listener on the Application Load Balancer.

HTTP requests can be redirected to HTTPS.

Communication between the load balancer and application instances can also use HTTPS when required by the application's security requirements.

## Auto Scaling Architecture

```text
EC2 Auto Scaling Group
    ├── EC2 Instances (AZ A)
    └── EC2 Instances (AZ B)
```

The Auto Scaling Group manages application instances across both Availability Zones.

Its responsibilities include:

- Maintaining desired application capacity
- Launching additional EC2 instances
- Replacing unhealthy instances
- Distributing instances across Availability Zones
- Removing unnecessary capacity

Application instances are created using consistent configurations defined in EC2 launch templates.

ALB health checks can be enabled as part of Auto Scaling health evaluation.

## Scalability

```text
Increased Application Demand
              ↓
       Scaling Policy
              ↓
      Auto Scaling Group
              ↓
     Additional EC2 Instances
              ↓
    Load Balancer Registration
```

The application tier supports horizontal scaling based on workload demand.

Scaling policies can use:

- Average CPU utilization
- ALB request count per target
- Custom CloudWatch metrics

The load balancer automatically distributes traffic across available healthy targets.

Application session information should be stored externally when necessary so instances can scale independently.

## Security Group Architecture

```text
Internet
    ↓ HTTPS (443)
ALB-SG
    ↓ Application Port
APP-SG
    ↓ Database Port
RDS-SG
```

Security groups enforce layered access control between the public, application, and database tiers.

### Security Group Configuration

| Security Group | Inbound Source | Example Port |
|---|---|---|
| ALB-SG | Internet | TCP 443 |
| APP-SG | ALB-SG | TCP 80 or 443 |
| RDS-SG | APP-SG | TCP 3306 or 5432 |

Application and database ports depend on the selected software and database engine.

Security group references allow access from resources associated with authorized security groups instead of relying on individual instance IP addresses.

Security groups are stateful, allowing response traffic for permitted connections automatically.

## Network Isolation

The architecture enforces network isolation through:

- Separate public and private subnets
- Dedicated application subnets
- Dedicated database subnets
- Restricted security group communication
- No public IP addresses on application instances
- No public accessibility for RDS
- Controlled outbound connectivity through NAT Gateways
- No direct internet route for database subnets

This layered model reduces the attack surface and limits unnecessary communication between infrastructure components.

## Identity and Access Management

AWS IAM can provide secure access to application and infrastructure resources.

Recommended identity controls include:

- Least-privilege IAM policies
- EC2 IAM instance profiles
- Temporary AWS credentials
- Restricted administrative permissions
- Separation of application and infrastructure roles

Application servers should use IAM roles rather than permanent AWS access keys.

AWS Systems Manager Session Manager can provide administrative access without exposing SSH to the internet.

## Encryption and Secrets Management

```text
AWS KMS
    ├── Amazon EBS
    └── Amazon RDS
```

AWS KMS provides encryption key management for supported application storage and database resources.

AWS Secrets Manager can securely store database credentials and external API secrets.

```text
EC2 Application Instances
            ↓
    AWS Secrets Manager
```

Applications can retrieve authorized credentials using IAM instance profiles.

Additional data protection includes:

- HTTPS communication
- Encrypted database connections
- Encrypted EBS volumes
- Encrypted RDS storage
- Restricted KMS key policies
- Database credential rotation

These services represent recommended production security extensions to the core architecture.

## High Availability

The architecture supports high availability through:

- Multiple Availability Zones
- Application Load Balancer across both AZs
- Redundant EC2 instances
- Automatic instance replacement
- Multi-AZ Auto Scaling Group
- Independent NAT Gateways
- RDS Multi-AZ deployment
- Automatic database failover

If one Availability Zone becomes unavailable, resources in the remaining Availability Zone can continue supporting application traffic, provided sufficient capacity remains.

## Database Failover

```text
RDS Primary Failure
         ↓
Automatic RDS Failover
         ↓
Standby Promoted to Primary
         ↓
Application Reconnection
```

Amazon RDS automatically initiates failover when supported database or infrastructure failures occur.

The application continues using the same RDS endpoint, which resolves to the new primary database.

Application database connections may be interrupted temporarily during failover.

Connection retries and reconnection mechanisms should be implemented to support automatic application recovery.

## Monitoring and Observability

Amazon CloudWatch can provide centralized operational monitoring.

```text
Application Load Balancer ──┐
EC2 Instances ──────────────┤
NAT Gateways ───────────────┼──→ Amazon CloudWatch
Amazon RDS ─────────────────┘          ↓
                                CloudWatch Alarms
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
| Amazon EC2 | CPUUtilization, StatusCheckFailed |
| Auto Scaling | GroupDesiredCapacity, GroupInServiceInstances |
| NAT Gateway | ErrorPortAllocation, PacketsDropCount |
| Amazon RDS | CPUUtilization, DatabaseConnections |
| Amazon RDS | FreeStorageSpace, FreeableMemory |

CloudWatch alarms can notify the operations team when infrastructure or application performance exceeds configured thresholds.

VPC Flow Logs can provide visibility into network traffic, while CloudTrail can record AWS API activity for auditing and investigation.

## Backup and Disaster Recovery

Amazon RDS Multi-AZ provides database high availability but does not replace backup and disaster recovery.

Recommended backup configurations include:

- RDS automated backups
- Database snapshots
- Point-in-time recovery
- EBS snapshots where required
- Appropriate backup retention
- Encrypted backup storage
- Periodic recovery testing
- Cross-region backup copies where required

The architecture provides redundancy across Availability Zones within a single AWS Region.

A separate multi-region recovery strategy would be required to protect against complete regional failure.

## Cost Optimization

- Select appropriate EC2 and RDS instance types.
- Configure suitable Auto Scaling capacity limits.
- Monitor NAT Gateway traffic and processing charges.
- Use gateway VPC endpoints for supported S3 and DynamoDB traffic.
- Optimize application resource utilization.
- Configure CloudWatch log retention.
- Remove unused infrastructure after approval.
- Consider appropriate Savings Plans for predictable compute workloads.
- Monitor cloud spending using AWS Budgets and Cost Explorer.

Deploying one NAT Gateway per Availability Zone increases infrastructure costs but improves availability and reduces cross-AZ dependency.

## High Availability and Security Trade-Offs

| Design Decision | Benefit | Trade-Off |
|---|---|---|
| Three-Tier Network Isolation | Reduced attack surface | Increased networking complexity |
| Multi-AZ Deployment | Availability Zone fault tolerance | Additional infrastructure costs |
| Multiple NAT Gateways | Independent outbound connectivity | Higher networking costs |
| Private Application Subnets | Reduced public exposure | Controlled outbound access required |
| Private Database Subnets | Stronger database isolation | Restricted connectivity |
| RDS Multi-AZ | Automatic database failover | Increased database costs |
| Security Group Segmentation | Controlled network communication | Additional configuration management |

## Security Considerations

- Expose only the Application Load Balancer to public application traffic.
- Deploy EC2 instances inside private application subnets.
- Deploy RDS inside private database subnets.
- Restrict traffic using security group references.
- Require HTTPS communication.
- Apply least-privilege IAM permissions.
- Encrypt application and database storage.
- Store database credentials in Secrets Manager.
- Avoid public SSH access.
- Monitor network activity using VPC Flow Logs.
- Enable CloudTrail auditing.
- Consider AWS WAF for application-layer protection.
- Review security group configurations regularly.

## Reliability Considerations

- Distribute resources across multiple Availability Zones.
- Configure independent NAT Gateways.
- Enable load balancer health checks.
- Maintain sufficient application capacity.
- Implement stateless application design.
- Configure Auto Scaling policies.
- Use database connection retry mechanisms.
- Enable automated database backups.
- Test database failover and recovery procedures.
- Automate infrastructure provisioning where possible.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | CloudWatch monitoring, health checks, automation |
| Security | Network isolation, security groups, IAM, encryption |
| Reliability | Multi-AZ deployment, redundant NAT Gateways, RDS failover |
| Performance Efficiency | Load balancing and application Auto Scaling |
| Cost Optimization | Dynamic scaling, resource rightsizing, VPC endpoints |
| Sustainability | Efficient resource utilization and automatic capacity management |

## Key Design Decisions

- Route 53 provides centralized application DNS resolution.
- The Application Load Balancer acts as the public application entry point.
- Public, application, and database tiers are separated.
- EC2 instances remain inside private application subnets.
- RDS databases operate inside isolated database subnets.
- NAT Gateways provide controlled outbound internet connectivity.
- Separate NAT Gateways reduce Availability Zone dependencies.
- Security groups restrict communication between architectural layers.
- Auto Scaling maintains application availability and scalability.
- RDS Multi-AZ provides managed database failover.
- ACM enables encrypted application communication.
- CloudWatch provides operational visibility when configured.

## Architecture Benefits

- Strong network isolation
- Reduced public attack surface
- High application availability
- Horizontal application scalability
- Availability Zone fault tolerance
- Controlled outbound internet access
- Automatic compute recovery
- Managed database failover
- Layered security controls
- Improved operational reliability

## Real-World Use Cases

- Enterprise web applications
- E-commerce platforms
- Financial technology applications
- Customer management systems
- Healthcare application platforms
- Banking application backends
- Enterprise SaaS platforms
- Database-driven business applications

## Design Scope

This architecture represents a high-level secure three-tier AWS reference design.

The intended application traffic flows directly from the Application Load Balancer to EC2 instances and from EC2 instances to the RDS primary database.

NAT Gateways are used exclusively for appropriate outbound connectivity and are not part of the inbound application traffic path. The Auto Scaling Group manages EC2 instances rather than database resources.

Detailed IAM policies, subnet CIDR allocations, security group rules, monitoring configurations, encryption settings, and backup policies are documented as production considerations.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
