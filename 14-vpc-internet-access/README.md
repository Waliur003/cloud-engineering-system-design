# VPC Internet Access Architecture on AWS

## System Design Question

Design a secure, highly available AWS VPC architecture that allows EC2 instances running inside private subnets to access the internet without making them directly accessible from the public internet.

The architecture must provide controlled outbound internet connectivity, network isolation, redundant NAT Gateways, and independent routing across multiple Availability Zones.

## Architecture

![VPC Internet Access](./vpc-internet-access.png)

## Architecture Overview

This architecture uses an Amazon VPC spanning two Availability Zones, with separate public and private subnets in each Availability Zone.

EC2 instances operate inside private subnets without public IP addresses.

Each Availability Zone contains a public NAT Gateway that provides outbound internet connectivity for private application instances.

Private subnet route tables direct internet-bound traffic to their corresponding NAT Gateway.

The NAT Gateways forward traffic through an Internet Gateway attached to the VPC.

This architecture allows private infrastructure to access external services while preventing unsolicited inbound internet connections.

## Main AWS Components

| Component | Purpose |
|---|---|
| Amazon VPC | Isolated cloud networking environment |
| Internet Gateway | Internet connectivity for the VPC |
| Public Subnets | Host public NAT Gateways |
| Private Subnets | Host private EC2 instances |
| NAT Gateways | Outbound internet connectivity |
| Elastic IP Addresses | Public IPv4 connectivity for NAT Gateways |
| Public Route Table | Routes internet traffic to the Internet Gateway |
| Private Route Tables | Route outbound traffic to NAT Gateways |
| Amazon EC2 | Private application compute |
| Availability Zones | Infrastructure fault isolation |
| Security Groups | Resource-level network access control |

## Network Architecture

```text
Amazon VPC
├── Availability Zone A
│   ├── Public Subnet A
│   │   └── NAT Gateway A
│   │
│   └── Private Subnet A
│       ├── Private Route Table A
│       ├── EC2 Instance 1
│       └── EC2 Instance 2
│
└── Availability Zone B
    ├── Public Subnet B
    │   └── NAT Gateway B
    │
    └── Private Subnet B
        ├── Private Route Table B
        ├── EC2 Instance 3
        └── EC2 Instance 4
```

A single Internet Gateway is attached to the VPC.

Each Availability Zone operates an independent NAT Gateway.

The private subnets use separate route tables to ensure outbound internet traffic flows through the NAT Gateway in the same Availability Zone.

## Example IP Address Configuration

| Network | Example CIDR |
|---|---|
| Amazon VPC | 172.16.0.0/16 |
| Public Subnet A | 172.16.1.0/24 |
| Private Subnet A | 172.16.2.0/24 |
| Public Subnet B | 172.16.3.0/24 |
| Private Subnet B | 172.16.4.0/24 |

These CIDR ranges are illustrative and represent non-overlapping subnet allocations within the VPC address space.

Production CIDR planning should account for future infrastructure growth, subnet capacity, and connectivity to other networks.

## Resource Placement

| Resource | Placement |
|---|---|
| Internet Gateway | Attached to the VPC |
| NAT Gateway A | Public Subnet A |
| NAT Gateway B | Public Subnet B |
| EC2 Instances 1 and 2 | Private Subnet A |
| EC2 Instances 3 and 4 | Private Subnet B |
| Public Route Table | Associated with both public subnets |
| Private Route Table A | Associated with Private Subnet A |
| Private Route Table B | Associated with Private Subnet B |

## Outbound Internet Traffic Flow

```text
Private EC2 Instance
          ↓
Private Subnet Route Table
          ↓
Public NAT Gateway
          ↓
Internet Gateway
          ↓
Internet
```

When an EC2 instance initiates an internet connection, the private subnet route table directs the traffic to its configured NAT Gateway.

The NAT Gateway translates the instance's private source address and port.

The Internet Gateway provides internet connectivity using the public NAT Gateway's associated Elastic IP address.

Response traffic returns through the same connection path to the private EC2 instance.

## Return Traffic Flow

```text
External Internet Service
           ↓
Internet Gateway
           ↓
NAT Gateway
           ↓
Address Translation
           ↓
Private EC2 Instance
```

The NAT Gateway maintains connection translation information for outbound connections.

When response traffic arrives, the NAT Gateway translates the destination back to the appropriate private instance.

Unsolicited inbound internet connections cannot be established directly through the NAT Gateway.

## Amazon VPC

Amazon VPC provides an isolated virtual networking environment for AWS resources.

VPC capabilities include:

- Private IP address allocation
- Subnet segmentation
- Route table management
- Internet connectivity
- Private resource communication
- Security group integration
- Network ACL integration
- VPC Endpoints
- Network monitoring

The VPC establishes the networking boundary for all application resources in this architecture.

## Public Subnets

```text
Public Subnet
    └── Public NAT Gateway
            ↓
      Internet Gateway
```

A public subnet contains a route that directs internet-bound traffic to an Internet Gateway.

In this architecture, public subnets host NAT Gateways.

A route to an Internet Gateway does not automatically make every resource publicly accessible.

Public IPv4 connectivity also requires appropriate public addressing and applicable network security configurations.

## Private Subnets

```text
Private Subnet
    ├── EC2 Instance
    └── EC2 Instance
             ↓
         NAT Gateway
```

Private subnets contain application instances that do not require public IP addresses.

The private subnet default route points to a NAT Gateway rather than directly to an Internet Gateway.

Private subnet benefits include:

- Reduced public network exposure
- Controlled outbound internet connectivity
- Network isolation
- Secure application hosting
- Private infrastructure communication

Private resources can initiate outbound connections without allowing unsolicited public internet connections.

## Internet Gateway

```text
Amazon VPC
     ↓
Internet Gateway
     ↓
Internet
```

An Internet Gateway is a managed VPC component that enables communication between appropriately configured VPC resources and the internet.

Its responsibilities include:

- Providing an internet routing target
- Supporting public IPv4 connectivity
- Supporting public IPv6 connectivity
- Enabling internet access for public NAT Gateways
- Performing IPv4 address translation for applicable public-addressed resources

An Internet Gateway is attached to the VPC rather than deployed inside an individual subnet.

A single Internet Gateway supports both Availability Zones in this architecture.

## NAT Gateway

```text
Private EC2
Private IP: 172.16.2.10
          ↓
Public NAT Gateway
          ↓
Elastic IP
          ↓
Internet
```

A public NAT Gateway provides outbound IPv4 internet connectivity for private resources.

It translates private source addresses and ports into an externally reachable public address when traffic passes through the Internet Gateway.

External internet services communicate with the NAT Gateway's public addressing rather than directly accessing the private EC2 instance.

NAT Gateways are managed AWS networking services and do not require operating system maintenance.

## Network Address Translation

Network Address Translation allows multiple private resources to share public internet connectivity.

Example outbound connection:

```text
Private EC2 Source:
172.16.2.10:49152

          ↓ NAT Translation

Public NAT Address:
Elastic-IP:Translated-Port

          ↓

External HTTPS Service:
Remote-IP:443
```

The NAT Gateway tracks connections and translates matching response traffic back to the originating private resource.

This enables outbound internet communication without assigning public IPv4 addresses to every EC2 instance.

## Elastic IP Addresses

```text
NAT Gateway A → Elastic IP A

NAT Gateway B → Elastic IP B
```

Each public NAT Gateway requires public IPv4 addressing through an associated Elastic IP address.

Elastic IP addresses provide stable public IPv4 identities for outbound internet connections.

This can be useful when external services require source IP allowlisting.

Because this architecture uses independent NAT Gateways, external services may need to authorize the public addresses associated with both Availability Zones.

## Public Route Table

The public subnets use a route table that directs internet-bound traffic through the Internet Gateway.

```text
Destination          Target
-------------------------------------
172.16.0.0/16        Local
0.0.0.0/0            Internet Gateway
```

| Destination | Target | Purpose |
|---|---|---|
| 172.16.0.0/16 | Local | Communication within the VPC |
| 0.0.0.0/0 | Internet Gateway | Outbound internet connectivity |

The public route table can be associated with both public subnets.

This allows each NAT Gateway to access the internet through the Internet Gateway attached to the VPC.

## Private Route Table A

```text
Destination          Target
-------------------------------------
172.16.0.0/16        Local
0.0.0.0/0            NAT Gateway A
```

Private Subnet A uses a dedicated route table.

| Destination | Target | Purpose |
|---|---|---|
| 172.16.0.0/16 | Local | Private VPC communication |
| 0.0.0.0/0 | NAT Gateway A | Outbound internet access |

EC2 instances inside Private Subnet A use NAT Gateway A for internet-bound connections.

## Private Route Table B

```text
Destination          Target
-------------------------------------
172.16.0.0/16        Local
0.0.0.0/0            NAT Gateway B
```

Private Subnet B uses a separate route table.

| Destination | Target | Purpose |
|---|---|---|
| 172.16.0.0/16 | Local | Private VPC communication |
| 0.0.0.0/0 | NAT Gateway B | Outbound internet access |

EC2 instances inside Private Subnet B use NAT Gateway B for internet-bound connections.

Separate private route tables ensure each Availability Zone uses its local NAT Gateway.

## Route Table Associations

```text
Public Route Table
    ├── Public Subnet A
    └── Public Subnet B

Private Route Table A
    └── Private Subnet A

Private Route Table B
    └── Private Subnet B
```

Every subnet is associated with a route table.

Correct route table associations are essential for internet access and private network communication.

A subnet associated with an incorrect route table may lose internet connectivity or use an unintended network path.

## Local VPC Routing

```text
EC2 Instance (Private Subnet A)
              ↓
          Local Route
              ↓
EC2 Instance (Private Subnet B)
```

The local route permits communication between resources within the VPC address space.

Traffic between private resources does not need to pass through NAT Gateways or the Internet Gateway.

Security groups and Network ACLs determine whether specific network connections are permitted.

The VPC local route is more specific than the default internet route and is preferred according to longest-prefix route matching.

## Multi-AZ NAT Gateway Architecture

```text
Availability Zone A
Private EC2
    ↓
NAT Gateway A
    ↓
Internet Gateway
    ↓
Internet
```

```text
Availability Zone B
Private EC2
    ↓
NAT Gateway B
    ↓
Internet Gateway
    ↓
Internet
```

Independent NAT Gateways provide redundant outbound connectivity across Availability Zones.

Each NAT Gateway supports private resources in its corresponding Availability Zone.

This design reduces cross-AZ dependencies and avoids unnecessary cross-AZ NAT traffic.

## Single NAT Gateway vs. Multiple NAT Gateways

| Feature | Single NAT Gateway | Multiple NAT Gateways |
|---|---|---|
| NAT Gateway Count | One | One per Availability Zone |
| Infrastructure Cost | Lower fixed gateway cost | Higher fixed gateway cost |
| Availability Zone Dependency | Shared dependency | Independent AZ connectivity |
| Cross-AZ Traffic | May occur | Reduced with local routing |
| Fault Isolation | Limited | Improved |
| Suitable Environment | Development or cost-sensitive workloads | Highly available production workloads |

Although a NAT Gateway is managed and resilient within its Availability Zone, a single zonal NAT Gateway creates an additional dependency when used by workloads in other Availability Zones.

This architecture uses one NAT Gateway per Availability Zone for improved fault isolation.

## NAT Gateway Failure Handling

```text
Availability Zone A Failure
           ↓
NAT Gateway A Unavailable
           ↓
Availability Zone B Remains Operational
           ↓
Private EC2 Instances in AZ B
           ↓
NAT Gateway B
           ↓
Internet
```

If one Availability Zone becomes unavailable, resources in the healthy Availability Zone can continue using their local NAT Gateway.

Private route tables do not automatically switch from one zonal NAT Gateway to another simply because a NAT Gateway becomes unavailable.

Additional route failover automation may be required if surviving resources must use an alternative NAT Gateway.

## Security Architecture

```text
Private EC2 Instances
          ↓
Security Group Outbound Rules
          ↓
NAT Gateway
          ↓
Internet Gateway
          ↓
Authorized External Services
```

The architecture prevents direct public internet access to private EC2 instances.

Security controls include:

- Private subnet placement
- No public EC2 IP addresses
- Restricted security group rules
- Appropriate Network ACL configurations
- Controlled route table associations
- NAT-based outbound connectivity

A NAT Gateway provides address translation and connection handling, but it is not a complete network firewall.

## Security Groups

Security groups control allowed network traffic for EC2 instances and other supported network interfaces.

Example EC2 security group configuration:

| Direction | Protocol | Destination or Source |
|---|---|---|
| Outbound | HTTPS TCP 443 | Authorized external destinations |
| Inbound | None | No public inbound administration |
| Inbound | Application Port | Authorized internal sources where required |

Security groups are stateful.

Response traffic for permitted outbound connections is automatically allowed.

Public NAT Gateways do not have security groups attached directly to them. Security controls are applied through associated workload security groups, subnet Network ACLs, routing, and optional inspection services.

## Network ACLs

Network Access Control Lists provide subnet-level traffic filtering.

| Feature | Security Groups | Network ACLs |
|---|---|---|
| Scope | Network Interface | Subnet |
| Stateful | Yes | No |
| Allow Rules | Supported | Supported |
| Deny Rules | Not Supported | Supported |
| Return Traffic | Automatically Allowed | Must Be Permitted |

Network ACL configurations must permit the necessary request and response traffic, including applicable ephemeral port ranges.

Incorrect Network ACL rules can interrupt outbound internet connectivity even when route tables are configured correctly.

## Secure Administrative Access

```text
Cloud Administrator
          ↓
AWS Systems Manager Session Manager
          ↓
Private EC2 Instance
```

AWS Systems Manager Session Manager can provide administrative access without assigning public IP addresses or exposing SSH ports.

Recommended administrative controls include:

- SSM Agent
- Authorized IAM instance profiles
- Temporary administrative credentials
- Required Systems Manager connectivity
- IAM-based session permissions
- Supported administrative session logging

Session Manager is a recommended production extension beyond the simplified architecture diagram.

## VPC Endpoints

```text
Private EC2
    ├── NAT Gateway → External Internet Services
    └── VPC Endpoint → Supported AWS Services
```

VPC Endpoints can reduce unnecessary NAT Gateway usage for supported AWS service communication.

Gateway Endpoints provide private access to services such as Amazon S3 and DynamoDB.

Interface Endpoints support private connectivity to services such as Systems Manager, Secrets Manager, and CloudWatch Logs.

VPC Endpoints provide:

- Private AWS service access
- Reduced internet routing dependencies
- Improved network isolation
- Optional service access policies
- Potential NAT Gateway cost reduction

## NAT Gateway vs. VPC Endpoint

| Feature | NAT Gateway | VPC Endpoint |
|---|---|---|
| Primary Purpose | Outbound external connectivity | Private service connectivity |
| Internet Access | Supported | Not provided by the endpoint itself |
| Public Internet Dependency | Used for internet-bound traffic | Not required for endpoint traffic |
| External Websites | Accessible | Not supported |
| AWS Service Access | Through public service endpoints | Through supported private endpoints |
| Cost Model | Gateway and data processing charges | Depends on endpoint type |

Both networking components can operate together within the same VPC.

## IPv4 and IPv6 Internet Access

This architecture primarily demonstrates IPv4 outbound internet connectivity.

For IPv6-enabled private workloads, an Egress-Only Internet Gateway can provide outbound IPv6 internet access while preventing unsolicited inbound IPv6 connections.

```text
IPv4 Private EC2
       ↓
Public NAT Gateway
       ↓
Internet Gateway
```

```text
IPv6 Private EC2
       ↓
Egress-Only Internet Gateway
       ↓
Internet
```

NAT Gateways can also support NAT64 in combination with DNS64 for applicable IPv6-to-IPv4 connectivity scenarios.

IPv6 networking is an optional extension beyond the original diagram.

## Monitoring and Observability

Amazon CloudWatch can provide operational monitoring for EC2 instances and NAT Gateways.

```text
Private EC2 Instances ──┐
                        ├──→ Amazon CloudWatch
NAT Gateways ───────────┘          ↓
                            CloudWatch Alarms
                                   ↓
                               Amazon SNS
                                   ↓
                              Operations Team
```

Important monitoring metrics include:

| Resource | Metrics |
|---|---|
| NAT Gateway | BytesInFromSource |
| NAT Gateway | BytesOutToDestination |
| NAT Gateway | ActiveConnectionCount |
| NAT Gateway | ConnectionAttemptCount |
| NAT Gateway | ErrorPortAllocation |
| NAT Gateway | PacketsDropCount |
| NAT Gateway | IdleTimeoutCount |
| Amazon EC2 | NetworkIn, NetworkOut |
| Amazon EC2 | StatusCheckFailed |

CloudWatch alarms can notify engineers when network errors, connection limits, packet drops, or other connectivity problems exceed configured thresholds.

## Network Traffic Logging

```text
Amazon VPC
    ↓
VPC Flow Logs
    ↓
CloudWatch Logs or Amazon S3
```

VPC Flow Logs can provide visibility into supported network interface traffic metadata.

Network logging can help engineers investigate:

- Rejected network connections
- Unexpected outbound communication
- Security group configuration problems
- Network ACL restrictions
- Unusual traffic patterns
- Connectivity failures

VPC Flow Logs record supported network traffic metadata rather than complete packet contents.

## High Availability

The architecture supports high availability through:

- Multiple Availability Zones
- Independent public and private subnet infrastructure
- One NAT Gateway per Availability Zone
- Separate private route tables
- Managed Internet Gateway infrastructure
- Distributed EC2 instances
- Reduced cross-AZ network dependencies

Application-level failover and persistent data availability must be designed separately from outbound internet connectivity.

## Scalability

The architecture supports increasing application workloads without requiring a dedicated public IPv4 address for every EC2 instance.

NAT Gateways automatically scale within supported service limits.

Scaling considerations include:

- NAT Gateway throughput limits
- Concurrent connection limits
- Source port allocation
- External destination traffic patterns
- EC2 network capacity
- Application connection pooling

Large numbers of connections to the same destination may require additional NAT Gateway IP addressing or workload distribution.

CloudWatch metrics can help identify connection and network capacity constraints.

## Cost Optimization

- Use one NAT Gateway per Availability Zone when availability requirements justify the cost.
- Monitor NAT Gateway data processing charges.
- Avoid unnecessary cross-AZ NAT traffic.
- Use S3 and DynamoDB gateway endpoints where appropriate.
- Evaluate interface endpoints for frequently accessed AWS services.
- Minimize unnecessary internet data transfers.
- Release unused Elastic IP addresses.
- Remove unused NAT Gateways after approval.
- Configure appropriate network log retention.
- Monitor spending through AWS Cost Explorer and AWS Budgets.

NAT Gateway costs depend on deployment duration, processed data volume, public IPv4 addressing, and applicable network transfer charges.

Production cost optimization should balance availability requirements against networking expenses.

## Security Considerations

- Deploy application instances inside private subnets.
- Avoid assigning public IP addresses to private EC2 instances.
- Restrict incoming traffic using security groups.
- Configure appropriate Network ACL rules.
- Route private IPv4 internet traffic through NAT Gateways.
- Prevent unintended direct Internet Gateway routes.
- Use Session Manager for administrative access.
- Apply least-privilege IAM permissions.
- Monitor network traffic through VPC Flow Logs.
- Use VPC Endpoints where appropriate.
- Restrict unnecessary outbound communication.
- Consider AWS Network Firewall for advanced traffic inspection requirements.

## Reliability Considerations

- Deploy independent NAT Gateways across Availability Zones.
- Associate private subnets with the appropriate route tables.
- Route each private subnet through its local NAT Gateway.
- Monitor NAT Gateway connection and packet-drop metrics.
- Maintain sufficient subnet IP address capacity.
- Avoid unnecessary cross-AZ dependencies.
- Implement application connection retries.
- Configure appropriate request timeouts.
- Monitor external service dependencies.
- Test outbound connectivity during infrastructure failure scenarios.
- Maintain consistent network configurations using Infrastructure as Code.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | CloudWatch monitoring, VPC Flow Logs, network automation |
| Security | Private subnets, security groups, controlled internet access |
| Reliability | Multi-AZ deployment and independent NAT Gateways |
| Performance Efficiency | Local AZ routing and managed networking |
| Cost Optimization | VPC Endpoints, optimized NAT usage, reduced cross-AZ traffic |
| Sustainability | Efficient managed networking and reduced infrastructure maintenance |

## Key Design Decisions

- Amazon VPC provides isolated cloud networking.
- Public and private subnets are separated across Availability Zones.
- EC2 instances remain inside private subnets without public IP addresses.
- NAT Gateways provide outbound IPv4 internet connectivity.
- Each Availability Zone uses an independent NAT Gateway.
- The Internet Gateway provides public internet connectivity.
- Public route tables direct internet traffic to the Internet Gateway.
- Private route tables direct internet traffic to local NAT Gateways.
- Local VPC routes handle communication between private resources.
- Security groups restrict network communication.
- VPC Endpoints can provide private AWS service connectivity.
- CloudWatch and VPC Flow Logs provide operational visibility when configured.

## Architecture Benefits

- Secure outbound internet connectivity
- No direct public EC2 access
- Reduced public attack surface
- Multi-AZ networking resilience
- Independent Availability Zone connectivity
- Controlled network routing
- Private application hosting
- Managed network address translation
- Reduced manual networking maintenance
- Improved network fault isolation

## Real-World Use Cases

- Private EC2 application environments
- Secure enterprise application hosting
- Private Kubernetes worker nodes
- ECS workloads in private subnets
- Application software update infrastructure
- Secure external API communication
- Multi-tier web applications
- Private development environments
- Cloud infrastructure with controlled internet egress
- Security-sensitive application platforms

## Design Scope

This architecture represents a high-level AWS reference design for private resource internet access using public NAT Gateways.

The intended outbound traffic flow is from private EC2 instances through their local NAT Gateway and then through the Internet Gateway.

The route table entries in the diagram are simplified. Actual route tables must contain valid CIDR destinations and appropriate routing targets.

The example architecture focuses on IPv4 connectivity using one zonal NAT Gateway per Availability Zone.

Security group configurations, Network ACL rules, VPC Endpoints, Session Manager, CloudWatch monitoring, IPv6 connectivity, and advanced network inspection are recommended production extensions beyond the simplified architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
