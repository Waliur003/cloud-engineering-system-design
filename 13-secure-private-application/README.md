# Secure Private Application Architecture on AWS

## System Design Question

Design a secure, scalable, and highly available application architecture on AWS where backend application servers and databases are not publicly accessible.

The architecture must support controlled public application access, private infrastructure, secure outbound internet connectivity, bastionless administrative access, private AWS service communication, and centralized monitoring.

## Architecture

![Secure Private Application](./secure-private-application.png)

## Architecture Overview

This architecture separates publicly accessible infrastructure from private application and database resources within an Amazon VPC spanning two Availability Zones.

An internet-facing Application Load Balancer provides the public entry point for application requests.

EC2 application instances operate inside private subnets and are managed by an Auto Scaling Group.

Amazon RDS provides persistent relational database storage with Multi-AZ redundancy.

NAT Gateways provide controlled outbound internet connectivity for private application instances.

AWS Systems Manager Session Manager enables secure administrative access without exposing SSH or deploying a bastion host.

VPC Endpoints enable private communication with supported AWS services, while Amazon CloudWatch provides centralized monitoring and operational visibility.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon VPC | Isolated cloud networking |
| Internet Gateway | Public internet connectivity |
| Application Load Balancer | Controlled public application entry point |
| Amazon EC2 | Private application hosting |
| EC2 Auto Scaling | Application scaling and instance replacement |
| NAT Gateway | Outbound internet connectivity |
| Amazon RDS Multi-AZ | Highly available relational database |
| AWS Systems Manager | Secure infrastructure management |
| Session Manager | Bastionless administrative access |
| VPC Endpoints | Private AWS service connectivity |
| AWS IAM | Identity and permission management |
| Security Groups | Network access control |
| Amazon CloudWatch | Monitoring, logging, and alerting |

## Application Traffic Flow

```text
User
  ↓
Internet
  ↓
Internet Gateway
  ↓
Application Load Balancer
  ↓
Private EC2 Instances
  ↓
Amazon RDS Primary
```

The Application Load Balancer receives incoming application traffic through the public network layer.

The load balancer forwards requests to healthy EC2 instances using private network connectivity.

Application instances process user requests and communicate with the RDS database.

Neither the EC2 instances nor the RDS databases require direct public accessibility.

## Networking Architecture

The VPC spans two Availability Zones to improve infrastructure availability and fault isolation.

```text
Amazon VPC
├── Availability Zone A
│   ├── Public Subnet
│   │   └── NAT Gateway A
│   └── Private Subnet
│       ├── EC2 Instances
│       └── RDS Primary
│
└── Availability Zone B
    ├── Public Subnet
    │   └── NAT Gateway B
    └── Private Subnet
        ├── EC2 Instances
        └── RDS Standby
```

The Application Load Balancer spans both public subnets.

EC2 instances and relational database resources operate inside private subnets.

For stronger production isolation, dedicated private database subnets can be introduced separately from the application subnets.

## Resource Placement

| Resource | Placement |
|---|---|
| Internet Gateway | Attached to the VPC |
| Application Load Balancer | Public subnets across both AZs |
| NAT Gateway A | Public subnet in AZ A |
| NAT Gateway B | Public subnet in AZ B |
| EC2 Instances | Private subnets |
| Auto Scaling Group | Private subnets across both AZs |
| RDS Primary | Private subnet in AZ A |
| RDS Standby | Private subnet in AZ B |
| Interface VPC Endpoints | Selected VPC subnets |
| AWS Systems Manager | Managed AWS regional service |
| Amazon CloudWatch | Managed AWS regional service |

## Public Network Layer

```text
Internet
    ↓
Internet Gateway
    ↓
Application Load Balancer
```

The public network layer provides controlled application access and outbound connectivity for private resources.

Public subnets contain the Application Load Balancer and NAT Gateways.

The public layer is responsible for:

- Receiving external application requests
- Distributing application traffic
- Supporting HTTPS listeners
- Providing outbound internet connectivity through NAT Gateways
- Separating public access from private infrastructure

Application servers and database instances remain outside the public subnets.

## Private Application Layer

```text
Application Load Balancer
    ├── Private EC2 Instances (AZ A)
    └── Private EC2 Instances (AZ B)
```

Amazon EC2 hosts the application inside private subnets.

Application instances perform:

- Application request processing
- Business logic execution
- Application authentication and authorization
- Database communication
- External dependency communication
- Application response generation

EC2 instances do not require public IP addresses.

Incoming application connections are permitted only through authorized network paths, primarily the Application Load Balancer.

## Application Load Balancer

The Application Load Balancer provides a controlled public entry point for the application.

Important capabilities include:

- HTTP and HTTPS traffic distribution
- Multi-AZ load balancing
- Target health checks
- Automatic target registration
- Host-based routing
- Path-based routing
- TLS termination
- Unhealthy target detection

```text
Application Load Balancer
    ├── Healthy EC2 Instance 1
    ├── Healthy EC2 Instance 2
    ├── Healthy EC2 Instance 3
    └── Healthy EC2 Instance 4
```

The load balancer communicates directly with private application targets within the VPC.

A NAT Gateway is not required for communication between the Application Load Balancer and its registered EC2 targets.

## Internet Gateway

```text
Internet
    ↕
Internet Gateway
    ↕
Public Subnet Resources
```

The Internet Gateway enables internet connectivity for appropriately configured public subnet resources.

A public subnet has a route to the Internet Gateway.

The Internet Gateway does not automatically make every resource in the VPC publicly accessible.

Public connectivity also depends on address configuration, routing, and applicable security controls.

Private EC2 instances remain inaccessible directly from the public internet.

## NAT Gateway Architecture

```text
Private EC2 Instance
         ↓
NAT Gateway
         ↓
Internet Gateway
         ↓
Internet
```

NAT Gateways allow private application instances to initiate outbound internet connections without requiring public IP addresses.

Common use cases include:

- Operating system updates
- Software package downloads
- Application dependency installation
- External API communication
- Access to third-party services

NAT Gateways permit response traffic associated with connections initiated by private resources.

They do not accept unsolicited inbound internet connections.

## Highly Available NAT Architecture

```text
Availability Zone A
Private EC2 → NAT Gateway A → Internet Gateway
```

```text
Availability Zone B
Private EC2 → NAT Gateway B → Internet Gateway
```

A separate NAT Gateway is deployed in each Availability Zone.

Each private application subnet uses the NAT Gateway located in its corresponding Availability Zone.

This reduces cross-AZ dependency and improves outbound connectivity resilience.

If one Availability Zone becomes unavailable, application instances in the remaining Availability Zone can continue using their local NAT Gateway.

NAT Gateway redundancy introduces additional infrastructure costs but improves availability.

## Route Table Architecture

| Subnet Type | Destination | Target |
|---|---|---|
| Public Subnets | VPC CIDR | Local |
| Public Subnets | 0.0.0.0/0 | Internet Gateway |
| Private Subnet A | VPC CIDR | Local |
| Private Subnet A | 0.0.0.0/0 | NAT Gateway A |
| Private Subnet B | VPC CIDR | Local |
| Private Subnet B | 0.0.0.0/0 | NAT Gateway B |
| Dedicated Database Subnets | VPC CIDR | Local |

The local VPC route allows communication between authorized resources inside the VPC.

Security groups determine whether specific connections are permitted.

Dedicated database subnets generally do not require a default internet route.

In the simplified diagram, application and database resources share private subnet areas. Separate database subnets are recommended when stronger routing isolation is required.

## Private AWS Service Connectivity

```text
Private EC2 Instances
          ↓
     VPC Endpoint
          ↓
Supported AWS Service
```

VPC Endpoints allow resources inside a VPC to communicate with supported AWS services without routing traffic through the public internet.

Benefits include:

- Private AWS service connectivity
- Reduced dependence on NAT Gateways
- Improved network isolation
- Controlled service access
- Reduced public network exposure

VPC Endpoints do not replace IAM authorization or other service-level access controls.

## VPC Endpoint Types

| Endpoint Type | Description | Example Services |
|---|---|---|
| Gateway Endpoint | Route table-based private service access | S3, DynamoDB |
| Interface Endpoint | Private network interfaces using AWS PrivateLink | Systems Manager, Secrets Manager, CloudWatch Logs |

Gateway Endpoints provide private connectivity to supported services through route table entries.

Interface Endpoints use private network interfaces inside selected VPC subnets.

Interface Endpoint security groups control access to the endpoint network interfaces.

## Bastionless Administrative Access

```text
Cloud Administrator
          ↓
AWS Systems Manager Session Manager
          ↓
Private Service Connectivity
          ↓
SSM Agent on Private EC2
```

AWS Systems Manager Session Manager enables authorized administrators to establish secure management sessions with private EC2 instances.

The architecture does not require:

- Public SSH access
- Open inbound port 22
- Public EC2 IP addresses
- Bastion hosts
- Traditional SSH key distribution for standard Session Manager access

The EC2 instance establishes outbound communication with the required Systems Manager service endpoints.

Authorized administrators initiate management sessions through the AWS Management Console or AWS CLI.

## Session Manager Requirements

Private EC2 instances require appropriate configurations to operate as Systems Manager managed nodes.

| Requirement | Purpose |
|---|---|
| SSM Agent | Establish communication with Systems Manager |
| IAM Instance Profile | Authorize managed instance operations |
| Systems Manager Connectivity | Communicate with required AWS service endpoints |
| VPC Interface Endpoints | Provide private connectivity when configured |
| Endpoint Security Groups | Permit authorized HTTPS communication |
| Administrator IAM Permissions | Authorize administrative sessions |

The Systems Manager agent must be installed, running, and appropriately configured.

The instance role can use the AmazonSSMManagedInstanceCore managed policy or an appropriate least-privilege equivalent.

## Systems Manager Interface Endpoints

```text
Private EC2 Instance
         ↓ HTTPS (443)
Interface VPC Endpoints
    ├── ssm
    ├── ssmmessages
    └── ec2messages (Where required and supported)
         ↓
AWS Systems Manager
```

Interface VPC Endpoints provide private Systems Manager connectivity without requiring the EC2 instance to use a NAT Gateway for the corresponding service communication.

Endpoint names and requirements depend on the AWS Region and SSM Agent configuration.

Private DNS should be configured appropriately to allow the instance to resolve supported AWS service names to private endpoint addresses.

Additional endpoints may be required for CloudWatch Logs, KMS, or S3 depending on session logging and management requirements.

## Session Manager vs. Bastion Host

| Feature | Session Manager | Traditional Bastion Host |
|---|---|---|
| Public SSH Port | Not Required | Commonly Required |
| Dedicated Management Server | Not Required | Required |
| Access Control | IAM-Based | SSH and operating system access |
| Credential Management | Temporary IAM credentials | SSH keys or certificates |
| Infrastructure Maintenance | Reduced | Bastion server maintenance |
| Session Logging | Supported for eligible session types | Requires additional configuration |

Session Manager reduces administrative infrastructure requirements and eliminates the need to expose a traditional SSH entry point.

## Administrative Session Logging

```text
Administrator
      ↓
Session Manager
      ↓
Private EC2 Instance
      ↓
Supported Session Logs
      ↓
CloudWatch Logs or Amazon S3
```

Session Manager can record supported session activity when logging is configured.

Administrative logging can support:

- Security investigations
- Operational auditing
- Administrative activity review
- Compliance requirements
- Incident response

AWS CloudTrail records supported Systems Manager API activity, including session initiation and termination.

Session content logging is not available for every session type, including standard SSH and port-forwarding sessions through Session Manager.

## Auto Scaling Architecture

```text
EC2 Auto Scaling Group
    ├── Private EC2 Instances (AZ A)
    └── Private EC2 Instances (AZ B)
```

EC2 Auto Scaling maintains application capacity across multiple Availability Zones.

Auto Scaling responsibilities include:

- Launching additional instances
- Replacing unhealthy instances
- Maintaining desired capacity
- Distributing application instances
- Removing unnecessary capacity

EC2 launch templates provide consistent instance configurations.

New instances can automatically register with the Application Load Balancer and begin receiving traffic after passing health checks.

## Database Architecture

```text
Private EC2 Instances
          ↓
      RDS Endpoint
          ↓
      RDS Primary
          ↓
Synchronous Replication
          ↓
      RDS Standby
```

Amazon RDS provides persistent relational database storage.

In the intended Multi-AZ deployment, the primary database handles application database operations.

The standby database provides redundancy and automatic failover capability.

Database resources remain privately accessible within the VPC.

The traditional Multi-AZ standby does not handle normal application read traffic.

## Database Failover

```text
RDS Primary Failure
         ↓
Automatic Failover
         ↓
Standby Promoted to Primary
         ↓
Application Reconnects
```

Amazon RDS can automatically initiate failover when supported database or infrastructure failures occur.

The application continues using the managed RDS endpoint.

Database connectivity may be interrupted temporarily during failover.

Application retry and reconnection mechanisms help restore normal database operations.

## Security Group Architecture

```text
Internet
    ↓ HTTPS
ALB Security Group
    ↓ Application Port
EC2 Security Group
    ↓ Database Port
RDS Security Group
```

Security groups enforce controlled communication between architectural layers.

### Security Group Configuration

| Security Group | Authorized Inbound Source | Example Port |
|---|---|---|
| ALB Security Group | Authorized internet clients | TCP 443 |
| EC2 Security Group | ALB Security Group | TCP 80 or 443 |
| RDS Security Group | EC2 Security Group | TCP 3306 or 5432 |
| Interface Endpoint Security Group | EC2 Security Group | TCP 443 |

Application and database ports depend on the selected software and database engine.

Security group references allow infrastructure access to be controlled according to authorized resource identities rather than individual private IP addresses.

EC2 instances do not require inbound SSH rules when managed through Session Manager.

## Network Access Control

Additional network security can be implemented using Network Access Control Lists.

| Feature | Security Groups | Network ACLs |
|---|---|---|
| Application Level | Network Interface | Subnet |
| Stateful | Yes | No |
| Allow Rules | Supported | Supported |
| Deny Rules | Not Supported | Supported |
| Response Traffic | Automatically Allowed | Explicit Rules Required |

Security groups provide the primary resource-level network access control.

Network ACLs can provide additional subnet-level traffic filtering when required.

## Identity and Access Management

```text
EC2 IAM Instance Profile
    ├── Systems Manager Access
    ├── Authorized AWS Service Access
    └── CloudWatch Logs Permissions
```

AWS IAM provides controlled access to AWS services and infrastructure management capabilities.

Important IAM controls include:

- Least-privilege policies
- EC2 IAM instance profiles
- Temporary AWS credentials
- Restricted administrative permissions
- Controlled Session Manager access
- Resource-level authorization
- Separation of administrative and application roles

Administrative IAM permissions should restrict which managed instances users can access.

Resource tags can be used in applicable IAM policies to restrict management access to authorized environments.

## HTTPS and Certificate Management

```text
User
  ↓ HTTPS (443)
Application Load Balancer ← ACM Certificate
  ↓
Private EC2 Instances
```

AWS Certificate Manager can provide TLS certificates for the public application endpoint.

Recommended HTTPS configurations include:

- HTTPS listeners on the load balancer
- HTTP-to-HTTPS redirection
- Appropriate TLS security policies
- Managed certificate renewal
- Encrypted backend communication where required

ACM integration is a recommended security extension beyond the simplified architecture diagram.

## Encryption and Secrets Management

```text
AWS KMS
    ├── EC2 EBS Volumes
    ├── Amazon RDS
    └── Supported Log Storage
```

AWS KMS provides encryption key management for supported application resources.

AWS Secrets Manager can securely store database credentials and other application secrets.

```text
Private EC2 Instance
          ↓
Secrets Manager VPC Endpoint
          ↓
Authorized Application Secret
```

Private application instances can retrieve authorized secrets without requiring public internet connectivity when the appropriate interface endpoint is configured.

Production data protection includes:

- EBS encryption
- RDS encryption
- TLS-encrypted database communication
- Secure secret retrieval
- Credential rotation
- Restricted KMS key access

Sensitive credentials should not be embedded in application source code or unprotected instance configuration files.

## Monitoring and Observability

Amazon CloudWatch provides operational visibility for networking, application, and database infrastructure.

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
| EC2 Auto Scaling | GroupDesiredCapacity, GroupInServiceInstances |
| NAT Gateway | ErrorPortAllocation, PacketsDropCount |
| Amazon RDS | CPUUtilization, DatabaseConnections |
| Amazon RDS | FreeStorageSpace, FreeableMemory |

CloudWatch alarms can notify engineers when availability, utilization, or application performance exceeds configured thresholds.

## Network Monitoring

```text
Amazon VPC
    ↓
VPC Flow Logs
    ↓
CloudWatch Logs or Amazon S3
```

VPC Flow Logs can capture supported IP traffic metadata for network interfaces, subnets, or the VPC.

Network monitoring supports:

- Investigating rejected connections
- Reviewing network communication patterns
- Identifying unexpected network traffic
- Investigating security group configuration problems
- Supporting network troubleshooting

VPC Flow Logs provide connection metadata rather than full application packet contents.

## Audit Logging

```text
AWS Account Activity
         ↓
AWS CloudTrail
         ↓
Protected Log Storage
```

AWS CloudTrail records AWS API activity and supports security auditing.

Audit events can include:

- Security group modifications
- Route table changes
- IAM role changes
- Systems Manager session activity
- EC2 configuration changes
- RDS resource modifications

Audit logs should be protected against unauthorized access, modification, and deletion.

## High Availability

The architecture supports high availability through:

- Multiple Availability Zones
- Multi-AZ Application Load Balancer
- Redundant private EC2 instances
- EC2 Auto Scaling
- Independent NAT Gateways
- RDS Multi-AZ deployment
- Managed database failover
- Redundant interface endpoint deployment where required

Interface VPC Endpoints can be deployed across multiple Availability Zones to improve private service connectivity resilience.

## Backup and Disaster Recovery

Recommended data protection configurations include:

- RDS automated backups
- Database snapshots
- Point-in-time recovery
- EBS snapshots where required
- Version-controlled application configurations
- Infrastructure as Code
- Appropriate backup retention
- Periodic recovery testing

The architecture provides redundancy across Availability Zones within a single Region.

Additional cross-region infrastructure and backup replication would be required for regional disaster recovery.

## Cost Optimization

- RightSize EC2 and RDS instances.
- Configure appropriate Auto Scaling capacity.
- Monitor NAT Gateway traffic and processing costs.
- Use gateway endpoints for eligible S3 and DynamoDB traffic.
- Compare interface endpoint costs against NAT Gateway usage.
- Remove unused infrastructure after approval.
- Configure appropriate CloudWatch log retention.
- Consolidate unnecessary logging where appropriate.
- Use suitable pricing commitments for predictable workloads.
- Monitor spending through AWS Cost Explorer and AWS Budgets.

VPC Endpoints and NAT Gateways have different pricing characteristics.

Interface endpoints are not automatically less expensive than NAT Gateways in every workload. Network architecture should consider availability, security, data volume, and service connectivity requirements.

## Security Considerations

- Expose only the required public application endpoint.
- Deploy EC2 instances inside private subnets.
- Prevent public RDS accessibility.
- Restrict inbound traffic using security groups.
- Avoid public SSH access.
- Use Systems Manager Session Manager for administrative sessions.
- Apply least-privilege IAM permissions.
- Use private VPC Endpoints where appropriate.
- Require HTTPS communication.
- Encrypt application and database storage.
- Store credentials in AWS Secrets Manager.
- Monitor network traffic using VPC Flow Logs.
- Enable CloudTrail auditing.
- Restrict unnecessary outbound connectivity.
- Review administrative permissions regularly.

## Reliability Considerations

- Distribute application resources across Availability Zones.
- Configure independent NAT Gateways.
- Deploy required interface endpoints across multiple AZs.
- Configure Application Load Balancer health checks.
- Maintain sufficient application capacity.
- Implement automatic instance replacement.
- Use RDS Multi-AZ deployment.
- Configure application database connection retries.
- Monitor Systems Manager managed node connectivity.
- Maintain automated database backups.
- Test private service connectivity and recovery procedures.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | Systems Manager, CloudWatch, automated infrastructure management |
| Security | Private subnets, security groups, IAM, Session Manager, VPC Endpoints |
| Reliability | Multi-AZ infrastructure, redundant NAT Gateways, RDS failover |
| Performance Efficiency | Load balancing, Auto Scaling, private connectivity |
| Cost Optimization | Dynamic scaling, endpoint optimization, resource rightsizing |
| Sustainability | Efficient resource utilization and reduced management infrastructure |

## Key Design Decisions

- The Application Load Balancer provides controlled public application access.
- EC2 instances remain inside private subnets.
- RDS databases are not publicly accessible.
- NAT Gateways provide outbound internet connectivity.
- Independent NAT Gateways improve Availability Zone resilience.
- Systems Manager eliminates the need for a traditional bastion host.
- Session Manager provides IAM-based administrative access.
- VPC Endpoints enable private communication with supported AWS services.
- Security groups enforce layered network access controls.
- Auto Scaling maintains application availability and capacity.
- RDS Multi-AZ provides database redundancy and failover.
- CloudWatch provides centralized operational visibility.

## Architecture Benefits

- Reduced public attack surface
- Secure private application infrastructure
- Bastionless administrative access
- No public SSH exposure
- Controlled outbound internet connectivity
- Private AWS service communication
- Highly available application infrastructure
- Managed database failover
- Horizontal application scalability
- Layered security controls
- Improved operational visibility
- Reduced administrative infrastructure maintenance

## Real-World Use Cases

- Secure enterprise web applications
- Financial technology platforms
- Internal application backends
- Healthcare application infrastructure
- Secure e-commerce platforms
- Enterprise SaaS applications
- Private application hosting
- Security-sensitive database applications
- Corporate cloud infrastructure
- Zero-trust-oriented application environments

## Design Scope

This architecture represents a high-level AWS reference design for secure application hosting with private compute and database resources.

The intended application traffic flows directly from the Application Load Balancer to private EC2 instances and from EC2 instances to the RDS primary database.

NAT Gateways provide outbound internet access rather than forwarding incoming application traffic.

Systems Manager communicates with managed EC2 instances through the SSM Agent and supported AWS service endpoints. The VPC Endpoint represents private service connectivity rather than an independently managed administrative server.

CloudWatch receives infrastructure metrics and logs rather than participating in application traffic processing.

Dedicated database subnets, detailed route tables, IAM policies, encryption configurations, interface endpoint requirements, security group rules, and backup policies are recommended production considerations beyond the simplified architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
