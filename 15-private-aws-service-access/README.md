# Private AWS Service Access with VPC Endpoints

## System Design Question

Design a secure, scalable, and private AWS networking architecture that allows EC2 instances running inside private subnets to access supported AWS services without using the public internet, public IP addresses, or NAT Gateways.

The architecture must support private access to Amazon S3, Amazon DynamoDB, and AWS Systems Manager while enforcing secure network connectivity and least-privilege access controls.

## Architecture

![Private AWS Service Access](./private-aws-service-access.png)

## Architecture Overview

This architecture uses Amazon VPC Endpoints to establish private communication between EC2 instances and supported AWS services.

EC2 instances operate inside private subnets without public IP addresses or direct internet connectivity.

Gateway VPC Endpoints provide private access to Amazon S3 and Amazon DynamoDB through route table configurations.

Interface VPC Endpoints use AWS PrivateLink to provide private connectivity to AWS Systems Manager.

AWS IAM roles, endpoint policies, security groups, and resource policies provide layered access controls.

The architecture eliminates the need for NAT Gateways when communicating exclusively with supported AWS services through configured VPC Endpoints.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon VPC | Isolated cloud networking |
| Amazon EC2 | Private application compute |
| Gateway VPC Endpoint | Private access to S3 and DynamoDB |
| Interface VPC Endpoint | Private connectivity to supported AWS services |
| AWS PrivateLink | Private service connectivity technology |
| Amazon S3 | Object storage |
| Amazon DynamoDB | Managed NoSQL database |
| AWS Systems Manager | Secure infrastructure management |
| AWS IAM | Identity and permission management |
| Security Groups | Network access control |
| Route Tables | Network traffic routing |

## Application Traffic Flow

```text
Private EC2 Instances
    ├── Gateway Endpoint (S3)
    │           ↓
    │       Amazon S3
    │
    ├── Gateway Endpoint (DynamoDB)
    │           ↓
    │       Amazon DynamoDB
    │
    └── Interface VPC Endpoints
                ↓
        AWS Systems Manager
```

EC2 instances communicate privately with supported AWS services through their corresponding VPC Endpoints.

Gateway Endpoints use route table entries to direct traffic toward S3 and DynamoDB.

Interface Endpoints use private network interfaces and DNS resolution to establish private service connectivity.

Traffic does not require an Internet Gateway or NAT Gateway when accessing services through appropriately configured endpoints.

## Networking Architecture

```text
Amazon VPC
└── Private Subnet
    ├── EC2 Instance 1
    ├── EC2 Instance 2
    ├── EC2 Instance 3
    ├── Interface Endpoint Network Interfaces
    └── Private Route Table
         ├── Local Route
         ├── S3 Gateway Endpoint Route
         └── DynamoDB Gateway Endpoint Route
```

Amazon S3, Amazon DynamoDB, and AWS Systems Manager are managed AWS regional services.

They are accessed privately through the VPC Endpoints but are not deployed inside the customer's private subnet.

For production environments, application resources and interface endpoints can be distributed across multiple Availability Zones.

## Resource Placement

| Resource | Placement |
|---|---|
| EC2 Instances | Private subnets |
| Gateway Endpoints | Associated VPC route tables |
| Interface Endpoint ENIs | Selected private subnets |
| Amazon S3 | Managed AWS regional service |
| Amazon DynamoDB | Managed AWS regional service |
| AWS Systems Manager | Managed AWS regional service |
| IAM Roles | Associated with authorized EC2 instances |

Gateway Endpoints do not create dedicated network interfaces inside private subnets.

Interface Endpoints create elastic network interfaces with private IP addresses inside selected subnets.

## VPC Endpoint Architecture

Amazon VPC Endpoints establish private connectivity between resources inside a VPC and supported services.

Important capabilities include:

- Private AWS service access
- Reduced public network exposure
- Elimination of unnecessary internet routing
- Reduced dependence on NAT Gateways
- Support for resource access policies
- Integration with AWS IAM
- Regional service connectivity

VPC Endpoints do not automatically grant permission to access AWS resources.

IAM permissions and applicable resource policies must still authorize the requested operations.

## VPC Endpoint Types

| Feature | Gateway Endpoint | Interface Endpoint |
|---|---|---|
| Connectivity Method | Route Table | Private Network Interface |
| Technology | Gateway Routing | AWS PrivateLink |
| Supported Services | S3 and DynamoDB | Supported AWS services |
| Private IP Interface | No | Yes |
| Security Group | Not Attached Directly | Supported |
| Endpoint Policy | Supported | Supported by eligible services |
| DNS Integration | Uses normal service DNS with endpoint routing | Private DNS supported |
| Endpoint Charges | No additional gateway endpoint charge | Hourly and data processing charges generally apply |

This architecture uses both Gateway Endpoints and Interface Endpoints according to the connectivity requirements of each AWS service.

## Gateway Endpoint Architecture

```text
Private EC2 Instance
          ↓
Private Route Table
          ↓
Gateway VPC Endpoint
          ↓
Supported AWS Service
```

Gateway Endpoints provide private connectivity to Amazon S3 and Amazon DynamoDB.

A separate Gateway Endpoint is created for each service.

Gateway Endpoints are associated with selected VPC route tables.

AWS automatically adds service-specific routes to the associated route tables using AWS-managed prefix lists.

Traffic destined for the supported service follows the Gateway Endpoint route rather than requiring internet connectivity.

## Gateway Endpoint Routing

```text
Private Route Table

Destination              Target
-------------------------------------------
172.16.0.0/16            Local
S3 Managed Prefix List   S3 Gateway Endpoint
DynamoDB Prefix List     DynamoDB Gateway Endpoint
```

| Destination | Target | Purpose |
|---|---|---|
| VPC CIDR | Local | Private VPC communication |
| S3 Prefix List | S3 Gateway Endpoint | Private S3 access |
| DynamoDB Prefix List | DynamoDB Gateway Endpoint | Private DynamoDB access |

The VPC CIDR is illustrative.

AWS-managed prefix lists represent the supported regional service IP address ranges.

No default internet route is required for these service requests.

## Amazon S3 Private Access

```text
Private EC2 Instance
          ↓
S3 Service API Request
          ↓
Private Route Table
          ↓
S3 Gateway Endpoint
          ↓
Private S3 Bucket
```

The S3 Gateway Endpoint allows private EC2 instances to communicate with regional S3 endpoints without using a NAT Gateway or Internet Gateway.

Supported application operations include:

- Uploading objects
- Downloading objects
- Listing authorized objects
- Retrieving application configuration
- Storing application-generated files
- Accessing application artifacts

The EC2 instance uses its IAM instance profile to authorize S3 API operations.

## S3 Storage Architecture

```text
Private Amazon S3 Bucket
├── application-data/
├── documents/
├── configuration/
└── backups/
```

Amazon S3 provides durable and scalable object storage.

The bucket can remain private with Block Public Access enabled.

Private endpoint connectivity does not require the bucket to be publicly accessible.

Security controls include:

- IAM-based resource access
- S3 Bucket Policies
- Gateway Endpoint Policies
- S3 Block Public Access
- Server-side encryption
- Restricted object-level permissions

## S3 Bucket Policy

A bucket policy can restrict access to requests originating from an authorized VPC Endpoint.

Example policy condition:

```json
{
  "StringNotEquals": {
    "aws:SourceVpce": "vpce-0123456789abcdef0"
  }
}
```

This condition can be used in an appropriate explicit-deny statement to restrict requests that do not use the designated endpoint.

The endpoint identifier is illustrative.

A complete bucket policy must account for required administrative operations and legitimate AWS service integrations.

An overly restrictive endpoint-based bucket policy can unintentionally block console access, backup operations, or authorized service requests.

## Amazon DynamoDB Private Access

```text
Private EC2 Instance
          ↓
DynamoDB API Request
          ↓
Private Route Table
          ↓
DynamoDB Gateway Endpoint
          ↓
Amazon DynamoDB Table
```

The DynamoDB Gateway Endpoint enables private communication with Amazon DynamoDB.

Application instances can perform authorized operations without requiring internet access.

Supported database operations include:

- GetItem
- PutItem
- UpdateItem
- DeleteItem
- Query
- Scan where required

DynamoDB remains a managed regional database service rather than a database instance inside the application's VPC.

## DynamoDB Access Control

```text
EC2 IAM Role
      ↓
DynamoDB Gateway Endpoint Policy
      ↓
Authorized DynamoDB Table
```

DynamoDB access can be restricted through IAM policies, endpoint policies, and supported resource-based policies.

Permissions should be limited to required tables, indexes, and application operations.

Applications should use efficient partition key-based queries rather than unnecessary table scans.

## Interface Endpoint Architecture

```text
Private EC2 Instance
          ↓
Private DNS Resolution
          ↓
Interface Endpoint ENI
          ↓
AWS PrivateLink
          ↓
Supported AWS Service
```

Interface VPC Endpoints establish private connectivity to supported AWS services using AWS PrivateLink.

When an Interface Endpoint is created, AWS provisions endpoint network interfaces with private IP addresses inside selected subnets.

Application instances communicate with these private IP addresses using standard service API requests.

Interface Endpoints do not require service-specific Gateway Endpoint routes.

Traffic reaches the endpoint network interfaces through normal VPC local routing.

## AWS PrivateLink

AWS PrivateLink provides secure private connectivity between consumers and supported AWS or privately published services.

Important capabilities include:

- Private network interface-based connectivity
- Reduced public internet exposure
- Private service communication
- Security group integration
- Private DNS integration
- Support for services across supported network configurations

In this architecture, AWS PrivateLink enables private communication with AWS Systems Manager.

## Interface Endpoint Private DNS

```text
Private EC2 Instance
          ↓
Resolve AWS Service DNS Name
          ↓
Private Endpoint IP Address
          ↓
Interface Endpoint
          ↓
AWS Systems Manager
```

Private DNS allows applications to continue using standard AWS service domain names.

When enabled for a supported Interface Endpoint, service DNS requests can resolve to the private IP addresses of the endpoint network interfaces.

VPC DNS support and DNS hostnames must be appropriately configured.

Private DNS reduces the need to modify application SDK endpoint configurations.

## Interface Endpoint Security Groups

```text
Private EC2 Security Group
             ↓ HTTPS (443)
Interface Endpoint Security Group
             ↓
Supported AWS Service
```

Interface Endpoint network interfaces use security groups to control incoming connections.

Example security group configuration:

| Security Group | Direction | Rule |
|---|---|---|
| EC2 Security Group | Outbound | HTTPS to endpoint security group |
| Endpoint Security Group | Inbound | TCP 443 from EC2 security group |

Security group references restrict endpoint connectivity to authorized application resources.

Gateway Endpoints do not have dedicated endpoint security groups.

## AWS Systems Manager Architecture

```text
Cloud Administrator
          ↓
AWS Systems Manager
          ↓
Session Manager Service
          ↕
Interface VPC Endpoints
          ↕
SSM Agent on Private EC2
```

AWS Systems Manager provides managed administrative and operational capabilities for private EC2 instances.

The SSM Agent establishes outbound connections to the required AWS service endpoints.

Administrators can initiate authorized management sessions without connecting directly to EC2 public IP addresses.

Systems Manager capabilities include:

- Session Manager
- Run Command
- Inventory collection
- Patch management
- Automation workflows
- State management

Additional service connectivity may be required depending on the selected Systems Manager capabilities.

## Systems Manager Endpoint Configuration

```text
Private EC2 Instance
          ↓ HTTPS
Interface VPC Endpoints
    ├── ssm
    ├── ssmmessages
    └── ec2messages (Where required and supported)
          ↓
AWS Systems Manager
```

Systems Manager may require multiple service-specific Interface Endpoints.

| Endpoint | Purpose |
|---|---|
| ssm | Systems Manager API communication |
| ssmmessages | Session Manager and agent communication |
| ec2messages | Agent messaging where required and supported |

Endpoint requirements depend on AWS Region, SSM Agent version, and enabled management features.

Additional endpoints may be necessary for S3, CloudWatch Logs, or KMS integration.

## Bastionless Instance Management

```text
Administrator
      ↓
AWS Management Console or AWS CLI
      ↓
Systems Manager Session Manager
      ↕
Private EC2 Instance
```

Session Manager provides secure interactive administrative access to managed EC2 instances.

The architecture does not require:

- Public EC2 IP addresses
- Public SSH access
- Inbound TCP port 22
- Traditional bastion hosts
- An Internet Gateway for the instance
- A NAT Gateway for configured private management connectivity

The administrator initiates sessions through authorized AWS APIs.

The instance maintains outbound communication with the required Systems Manager endpoints.

## Session Manager Requirements

| Requirement | Purpose |
|---|---|
| Running SSM Agent | Managed instance communication |
| IAM Instance Profile | Authorize instance operations |
| Interface Endpoints | Private Systems Manager connectivity |
| Private DNS | Resolve service endpoints privately |
| Endpoint Security Groups | Permit HTTPS connectivity |
| Administrator IAM Permissions | Authorize session access |

The AmazonSSMManagedInstanceCore managed policy or an appropriate least-privilege equivalent can provide required instance permissions.

Administrator permissions should restrict session access to authorized resources and environments.

## Identity and Access Management

```text
EC2 IAM Instance Profile
    ├── Authorized S3 Operations
    ├── Authorized DynamoDB Operations
    └── Systems Manager Operations
```

AWS IAM provides identity-based authorization for application access to AWS services.

EC2 instances should use IAM instance profiles instead of permanent AWS access keys.

Example permissions include:

| Service | Example IAM Permissions |
|---|---|
| Amazon S3 | s3:GetObject, s3:PutObject |
| Amazon S3 | s3:ListBucket |
| Amazon DynamoDB | dynamodb:GetItem, dynamodb:PutItem |
| Amazon DynamoDB | dynamodb:UpdateItem, dynamodb:Query |
| AWS Systems Manager | Required managed instance permissions |
| CloudWatch Logs | Required log publishing permissions |

Permissions should be restricted to the resources and operations required by the application.

## VPC Endpoint Policies

Endpoint policies provide an additional layer of authorization for requests passing through supported VPC Endpoints.

```text
Application Request
         ↓
IAM Authorization
         +
VPC Endpoint Policy
         +
Applicable Resource Policy
         ↓
Authorized AWS Operation
```

Endpoint policies can restrict:

- Authorized AWS principals
- Supported AWS actions
- Specific S3 buckets
- Specific DynamoDB tables
- Authorized service resources
- Applicable request conditions

An endpoint policy does not independently grant access to a resource.

A request must also satisfy the applicable IAM and resource authorization requirements.

## Example S3 Endpoint Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:ListBucket",
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::example-application-bucket",
        "arn:aws:s3:::example-application-bucket/*"
      ]
    }
  ]
}
```

This illustrative endpoint policy restricts traffic passing through the endpoint to read operations against the specified bucket.

The requesting identity must still have appropriate permissions.

Production policies should be adapted according to application requirements.

## Layered Access Control

| Security Layer | Responsibility |
|---|---|
| Private Subnet | Limits direct network exposure |
| Route Table | Determines gateway endpoint routing |
| Interface Endpoint Security Group | Restricts endpoint network connections |
| IAM Policy | Controls identity-based AWS operations |
| Endpoint Policy | Restricts requests through the endpoint |
| S3 Bucket Policy | Controls access to bucket resources |
| DynamoDB Resource Policy | Provides supported resource-level authorization |
| KMS Key Policy | Controls access to encryption keys |

Combining network controls and identity-based authorization provides stronger protection than relying on private connectivity alone.

## Internet-Isolated Architecture

```text
Private EC2 Instances
    ├── S3 Gateway Endpoint
    ├── DynamoDB Gateway Endpoint
    └── Systems Manager Interface Endpoints

No Public IP Addresses
No Default Internet Route
No NAT Gateway Required
```

The architecture allows private instances to communicate with the configured AWS services without general internet access.

However, VPC Endpoints provide connectivity only to their associated supported services.

Internet-hosted software repositories, third-party APIs, and external websites remain inaccessible without an additional authorized network path.

Applications must identify all required dependencies before adopting a fully internet-isolated architecture.

## VPC Endpoint vs. NAT Gateway

| Feature | VPC Endpoint | NAT Gateway |
|---|---|---|
| Primary Purpose | Private service connectivity | Outbound network connectivity |
| General Internet Access | No | Yes, with appropriate public configuration |
| Public IP Required on EC2 | No | No |
| AWS Service Access | Private endpoint path | Public service endpoint path |
| Security Controls | Endpoint policies and applicable network controls | Workload security groups, routing, and network controls |
| Cost | Depends on endpoint type | Gateway and data processing charges |
| External Website Access | Not Supported | Supported |

VPC Endpoints are preferred when workloads only require private access to supported AWS services.

NAT Gateways remain useful when applications require general external internet connectivity.

## Encryption

```text
Private EC2
     ↓ HTTPS
VPC Endpoint
     ↓
AWS Service
     ↓
Encrypted Resource Storage
```

Private network connectivity and encryption address separate security requirements.

VPC Endpoints provide private communication paths, while TLS protects transmitted application data.

Encryption at rest can be implemented through:

- Amazon S3 server-side encryption
- DynamoDB encryption at rest
- AWS KMS customer-managed keys where required
- Encrypted application storage
- Encrypted administrative logs

Additional KMS Interface Endpoints can provide private connectivity when applications need to call KMS APIs directly.

## High Availability

The architecture can support high availability through:

- Private application subnets across multiple Availability Zones
- Interface Endpoint network interfaces across multiple Availability Zones
- Managed Gateway Endpoint infrastructure
- Regional S3 and DynamoDB services
- Distributed EC2 application instances
- Managed Systems Manager infrastructure

Gateway Endpoints do not require separate zonal network interfaces.

For Interface Endpoints, deploying endpoint network interfaces in multiple Availability Zones improves availability and reduces dependency on a single endpoint subnet.

The simplified diagram represents one private subnet. Multi-AZ deployment is a recommended production extension.

## Scalability

VPC Endpoints support private AWS service connectivity as application workloads grow.

Scaling considerations include:

- Application instance capacity
- Interface Endpoint throughput
- Available subnet IP addresses
- VPC Endpoint quotas
- S3 request patterns
- DynamoDB capacity configuration
- Service API throttling

Gateway Endpoints provide managed connectivity without requiring manually provisioned endpoint compute resources.

Interface Endpoint capacity and service quotas should be evaluated according to expected production workloads.

## Monitoring and Observability

Amazon CloudWatch and VPC Flow Logs can provide operational visibility into private AWS service communication.

```text
Private EC2 Instances ─────────┐
Interface VPC Endpoints ───────┼──→ Monitoring and Logging
AWS Service Metrics ───────────┘              ↓
                                        CloudWatch
                                             ↓
                                      Operations Team
```

Important monitoring information includes:

- EC2 network utilization
- Interface Endpoint traffic
- Failed application API requests
- IAM authorization failures
- DynamoDB throttling
- S3 request failures
- Systems Manager managed node status

Supported Interface Endpoint metrics can help monitor endpoint usage and connectivity.

## Network Traffic Logging

```text
EC2 Network Interfaces
          +
Interface Endpoint ENIs
          ↓
VPC Flow Logs
          ↓
CloudWatch Logs or Amazon S3
```

VPC Flow Logs provide visibility into supported network traffic metadata.

Network logging can support:

- Investigating rejected HTTPS connections
- Identifying endpoint connectivity problems
- Reviewing network access patterns
- Monitoring unexpected network communication
- Investigating incorrect security group configurations

For fully isolated environments, appropriate private connectivity must also be considered for application log shipping and monitoring integrations.

## Audit Logging

```text
AWS API Activity
       ↓
AWS CloudTrail
       ↓
Protected Audit Log Storage
```

AWS CloudTrail records supported API operations and infrastructure changes.

Relevant audit events include:

- VPC Endpoint creation and deletion
- Endpoint policy modifications
- IAM policy changes
- Security group modifications
- Systems Manager session activity
- Supported S3 and DynamoDB data operations

S3 and DynamoDB object-level or item-level data events require appropriate CloudTrail data event configuration.

Audit logs should be encrypted and protected against unauthorized modification.

## Cost Optimization

- Use Gateway Endpoints for S3 and DynamoDB traffic.
- Avoid unnecessary NAT Gateway deployment.
- Create Interface Endpoints only for required services.
- Evaluate endpoint placement across Availability Zones.
- Monitor Interface Endpoint data processing charges.
- Reduce unnecessary cross-AZ traffic.
- Remove unused endpoints after approval.
- Configure appropriate CloudWatch log retention.
- Monitor spending through AWS Cost Explorer and AWS Budgets.

Gateway Endpoints do not introduce additional endpoint hourly or data processing charges.

Interface Endpoints generally incur hourly charges for endpoint Availability Zone deployments and data processing charges.

Interface Endpoint costs should be evaluated against NAT Gateway costs, availability requirements, and security objectives.

## Security Considerations

- Deploy application instances inside private subnets.
- Avoid assigning public IP addresses.
- Use service-specific Gateway and Interface Endpoints.
- Apply least-privilege IAM instance profiles.
- Restrict endpoint policies to required resources.
- Enable S3 Block Public Access.
- Restrict bucket access using appropriate resource policies.
- Configure endpoint security groups.
- Enable private DNS where appropriate.
- Require HTTPS communication.
- Encrypt stored application data.
- Use Session Manager instead of public SSH.
- Protect administrative and application logs.
- Avoid unnecessary internet routing.

## Reliability Considerations

- Associate Gateway Endpoints with the required route tables.
- Deploy Interface Endpoints across multiple Availability Zones where required.
- Verify private DNS configurations.
- Maintain sufficient private subnet IP address capacity.
- Configure appropriate endpoint security groups.
- Ensure required SSM Agent connectivity.
- Identify all application service dependencies.
- Monitor application API failures and service throttling.
- Implement appropriate retry mechanisms.
- Maintain consistent endpoint configurations using Infrastructure as Code.
- Test private service connectivity before removing alternative network paths.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | Systems Manager, CloudWatch, audit logging |
| Security | Private connectivity, IAM, endpoint policies, resource policies |
| Reliability | Managed endpoints and multi-AZ interface connectivity |
| Performance Efficiency | Direct private AWS service communication |
| Cost Optimization | Gateway Endpoints and reduced NAT Gateway dependency |
| Sustainability | Managed connectivity and reduced unnecessary networking infrastructure |

## Key Design Decisions

- EC2 instances operate inside private subnets.
- Public IP addresses are not required.
- S3 and DynamoDB use separate Gateway Endpoints.
- Gateway Endpoints provide route table-based private connectivity.
- Systems Manager uses appropriate Interface Endpoints.
- AWS PrivateLink provides private interface-based service connectivity.
- Private DNS simplifies service endpoint access.
- IAM roles provide temporary AWS credentials.
- Endpoint policies restrict permitted service operations.
- Resource policies provide additional authorization controls.
- Session Manager eliminates the need for public SSH access.
- NAT Gateways are unnecessary for the configured private service connections.

## Architecture Benefits

- Private AWS service connectivity
- Reduced public attack surface
- No direct internet connectivity required
- Reduced NAT Gateway dependency
- Secure bastionless administration
- Layered access authorization
- Reduced exposure of AWS credentials
- Managed networking infrastructure
- Improved resource isolation
- Cost-efficient access to S3 and DynamoDB
- Improved operational security

## Real-World Use Cases

- Internet-isolated application environments
- Secure enterprise cloud infrastructure
- Private EC2 application hosting
- Private Kubernetes environments
- Financial technology workloads
- Security-sensitive data processing
- Private database-backed applications
- Secure document storage systems
- Restricted cloud management environments
- Compliance-oriented AWS architectures

## Design Scope

This architecture represents a high-level AWS reference design for private AWS service access using VPC Endpoints.

Amazon S3 and Amazon DynamoDB are managed regional services accessed through separate Gateway Endpoints rather than resources deployed directly inside the private subnet.

Interface Endpoint network interfaces are deployed inside selected VPC subnets and provide private connectivity to supported AWS services through AWS PrivateLink.

Systems Manager requires appropriate service-specific Interface Endpoints, agent configuration, IAM permissions, and private DNS settings.

Detailed endpoint policies, security group rules, DNS configurations, multi-AZ deployment, encryption, and monitoring are recommended production considerations beyond the simplified architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
