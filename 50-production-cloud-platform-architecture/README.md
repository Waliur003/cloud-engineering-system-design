# Production Cloud Platform Architecture on AWS

## System Design Question

Design a secure, scalable, highly available, and production-ready cloud platform on AWS that supports containerized applications, automated infrastructure provisioning, continuous deployment, centralized security monitoring, observability, disaster recovery, and cost optimization.

## Architecture

![Production Cloud Platform Architecture](./production-cloud-platform-architecture.png)

## Architecture Overview

This architecture combines essential cloud engineering, cloud security, DevOps, Kubernetes, platform engineering, and FinOps concepts into a centralized production cloud platform.

Amazon EKS runs containerized applications across multiple Availability Zones. Amazon CloudFront, AWS WAF, and an Application Load Balancer provide secure application access.

GitHub Actions and Terraform enable automated deployments and infrastructure management.

AWS security, monitoring, backup, and cost management services provide centralized operational visibility and governance.

## Main AWS Services and Tools

| Category | Services and Tools |
|---|---|
| DNS and Content Delivery | Route 53, CloudFront |
| Application Protection | AWS WAF, ACM |
| Networking | VPC, ALB, Internet Gateway, NAT Gateway |
| Compute | Amazon EKS |
| Container Registry | Amazon ECR |
| Database | Amazon RDS Multi-AZ |
| Caching | Amazon ElastiCache |
| Object Storage | Amazon S3 |
| CI/CD | GitHub Actions |
| Infrastructure as Code | Terraform |
| Identity Management | AWS IAM |
| Encryption | AWS KMS |
| Credential Management | AWS Secrets Manager |
| Threat Detection | Amazon GuardDuty |
| Vulnerability Management | Amazon Inspector |
| Security Management | AWS Security Hub |
| Auditing and Compliance | CloudTrail, AWS Config |
| Monitoring | Amazon CloudWatch |
| Kubernetes Observability | Prometheus, Grafana |
| Event Routing | Amazon EventBridge |
| Notifications | Amazon SNS |
| Disaster Recovery | AWS Backup |
| Cost Management | Cost Explorer, AWS Budgets, Compute Optimizer |

## Application Traffic Flow

```text
Users
  ↓
Amazon Route 53
  ↓
Amazon CloudFront ← AWS WAF
  ↓
Application Load Balancer ← ACM
  ↓
Amazon EKS
  ├── Frontend Pods
  └── Backend Pods
```

Route 53 resolves the application domain.

CloudFront provides global content delivery, while AWS WAF protects against common web application threats.

The Application Load Balancer distributes incoming traffic across healthy Kubernetes workloads.

ACM provides TLS certificates for HTTPS communication at CloudFront and the load balancer.

## Networking Architecture

The production VPC spans two Availability Zones to provide high availability and fault isolation.

```text
Production VPC
├── Availability Zone A
│   ├── Public Subnet
│   ├── Private Application Subnet
│   └── Private Database Subnet
│
└── Availability Zone B
    ├── Public Subnet
    ├── Private Application Subnet
    └── Private Database Subnet
```

### Resource Placement

| Resource | Placement |
|---|---|
| Application Load Balancer | Public subnets across both AZs |
| NAT Gateways | Public subnets |
| EKS Worker Nodes | Private application subnets |
| RDS Primary and Standby | Private database subnets |
| ElastiCache Primary and Replica | Private database subnets |

The Internet Gateway provides internet connectivity for public subnets.

NAT Gateways allow private application resources to access external services without accepting unsolicited inbound internet connections.

## Kubernetes Application Layer

```text
Amazon EKS
    ├── Availability Zone A
    │      └── Worker Node
    │           ├── Frontend Pods
    │           └── Backend Pods
    │
    └── Availability Zone B
           └── Worker Node
                ├── Frontend Pods
                └── Backend Pods
```

Amazon EKS provides a managed Kubernetes control plane.

Application workloads run on worker nodes distributed across multiple Availability Zones.

Production Kubernetes capabilities include:

- Horizontal Pod Autoscaling
- Worker node autoscaling
- Rolling deployments
- Container health checks
- Automatic pod replacement
- Resource requests and limits
- Kubernetes namespace isolation
- Pod disruption budgets
- Workload identity management

The AWS Load Balancer Controller manages supported load balancer integrations with Kubernetes.

## Database Architecture

```text
Amazon EKS Workloads
          ↓
     RDS Primary
          ↓
 Synchronous Replication
          ↓
     RDS Standby
```

Amazon RDS Multi-AZ provides database high availability.

The primary database handles application requests, while the standby database provides failover capability.

In a traditional RDS Multi-AZ DB instance deployment, the standby is not used for application read traffic.

## Caching Architecture

```text
Amazon EKS Workloads
          ↓
 ElastiCache Primary
          ↓
 ElastiCache Replica
```

Amazon ElastiCache reduces database workload and improves application response times by caching frequently accessed data.

Multi-AZ and automatic failover can be configured for supported cache engines and deployments.

## Object Storage

```text
Amazon EKS → Amazon S3
```

Amazon S3 stores application objects such as:

- Images
- Documents
- Static files
- Generated reports
- Application artifacts

Separate S3 buckets can store application data, audit logs, and other operational data according to their security requirements.

## CI/CD Pipeline

```text
Developer
    ↓
GitHub Repository
    ↓
GitHub Actions
    ↓
Build → Test → Security Scan
    ↓
Amazon ECR
```

GitHub Actions automates application validation, container image creation, and deployment.

```text
GitHub Actions → Amazon EKS (Deployment)

Amazon EKS → Amazon ECR (Image Pull)
```

The pipeline performs the following operations:

1. Retrieve application source code.
2. Run application tests.
3. Build a container image.
4. Scan dependencies and container images.
5. Push the approved image to Amazon ECR.
6. Deploy the application to Amazon EKS.
7. Verify deployment health.
8. Initiate rollback if deployment fails.

## Secure CI/CD Authentication

```text
GitHub Actions
       ↓
IAM OIDC Federation
       ↓
Temporary AWS Credentials
```

GitHub Actions uses OpenID Connect federation to obtain temporary AWS credentials.

This eliminates the need to store permanent AWS access keys in GitHub.

IAM trust policies should restrict access to authorized repositories, branches, or deployment environments.

## Infrastructure as Code

```text
GitHub Repository
        ↓
   GitHub Actions
        ↓
     Terraform
        ↓
   AWS Infrastructure
```

Terraform automates infrastructure provisioning and configuration management.

Managed infrastructure includes:

- VPC and subnets
- Internet and NAT Gateways
- Security groups
- EKS cluster and worker nodes
- Container repositories
- RDS databases
- ElastiCache resources
- IAM roles
- Monitoring resources
- Backup policies

Production Terraform workflows should include remote state storage, state locking, plan review, and deployment approval.

## Centralized Security Monitoring

```text
Amazon GuardDuty ──┐
                   │
Amazon Inspector ──┼──→ AWS Security Hub
                   │           ↓
AWS Config ────────┘      EventBridge
                               ↓
                           Amazon SNS
                               ↓
                          Security Team
```

Amazon GuardDuty detects suspicious activities and potential threats.

Amazon Inspector identifies vulnerabilities in supported workloads and container images.

AWS Config evaluates resource configurations and compliance against configured rules.

AWS Security Hub centralizes supported security findings, including findings from configured AWS Config integrations and security controls.

EventBridge routes important findings to SNS for security team notifications.

## Audit Logging

```text
AWS Account Activity
         ↓
   AWS CloudTrail
         ↓
      Amazon S3
```

AWS CloudTrail records AWS API activity and provides audit history.

Audit logs support:

- Security investigations
- Change tracking
- Incident response
- Compliance reporting
- Unauthorized activity detection

Audit log storage should be encrypted and protected against unauthorized modification or deletion.

## Identity and Access Management

AWS IAM controls access to cloud infrastructure and application resources.

Important identity controls include:

- Least-privilege IAM policies
- IAM roles instead of permanent credentials
- Temporary security credentials
- GitHub Actions OIDC federation
- EKS Pod Identity or IAM Roles for Service Accounts
- Role-based access control within Kubernetes
- Separation of administrative and application permissions

## Encryption

```text
AWS KMS
    ├── Amazon RDS
    ├── Amazon EBS
    └── Amazon S3
```

AWS KMS provides encryption key management for supported AWS resources.

Data protection includes:

- Encryption at rest
- Encryption in transit
- Restricted key policies
- Controlled key access
- Key rotation where applicable

## Secrets Management

```text
Amazon EKS Workloads
          ↓
 AWS Secrets Manager
```

AWS Secrets Manager securely stores sensitive application information.

Examples include:

- Database credentials
- External API credentials
- Application secrets
- Authentication tokens

Kubernetes workloads retrieve authorized secrets through appropriate IAM roles and application integrations.

Sensitive credentials should not be stored directly in source code, container images, or unprotected Kubernetes manifests.

## Infrastructure Monitoring

```text
ALB ──────────┐
EKS ──────────┤
RDS ──────────┼──→ Amazon CloudWatch
ElastiCache ──┘            ↓
                    CloudWatch Alarms
                           ↓
                       Amazon SNS
                           ↓
                      Operations Team
```

CloudWatch provides centralized infrastructure monitoring through metrics, logs, and alarms.

Important metrics include:

- ALB request latency
- ALB HTTP 4XX and 5XX errors
- EKS CPU and memory utilization
- Worker node health
- RDS database connections
- RDS CPU utilization
- RDS available storage
- ElastiCache cache hit rate
- Application error rates

Relevant EKS workload and node monitoring must be configured to collect Kubernetes-specific metrics and logs.

## Kubernetes Observability

```text
EKS Workloads
      ↓
  Prometheus
      ↓
    Grafana
      ↓
Cloud Operations Team
```

Prometheus collects Kubernetes and application metrics.

Grafana provides dashboards for monitoring:

- Pod health
- Container resource utilization
- Node availability
- Application request rates
- Application latency
- Error rates
- Kubernetes deployment health

## Backup and Disaster Recovery

```text
Amazon RDS ───┐
              │
Amazon EBS ───┼──→ AWS Backup
              │         ↓
Amazon S3 ────┘    Primary Backup Vault
                        ↓
                 Cross-Region Copy
                        ↓
                Secondary Backup Vault
```

AWS Backup centralizes backup policies for supported AWS resources.

Backup configurations include:

- Automated backup schedules
- Backup retention policies
- Encrypted backup vaults
- Cross-region backup copies
- Backup access restrictions
- Periodic recovery testing

Cross-region backup copies protect against regional disruptions where supported.

A complete disaster recovery strategy must also include infrastructure reconstruction, application redeployment, data restoration, and traffic failover procedures.

## Recovery Objectives

| Objective | Description |
|---|---|
| RTO | Maximum acceptable recovery time |
| RPO | Maximum acceptable data loss |
| Backup Retention | Required backup storage duration |
| Recovery Testing | Periodic verification of restoration procedures |

Recovery objectives must be defined according to application and business requirements.

## Cost Management

```text
AWS Cost Explorer ────────────┐
                              │
AWS Budgets → Amazon SNS ─────┼──→ FinOps Team
                              │
AWS Compute Optimizer ────────┘
```

AWS Cost Explorer provides spending visibility.

AWS Budgets monitors actual and forecasted spending against configured thresholds.

AWS Compute Optimizer identifies optimization opportunities for supported resources.

The FinOps team reviews recommendations and approves appropriate optimization actions.

## Cost Optimization Strategies

- Rightsize EC2 worker nodes.
- Configure Kubernetes autoscaling.
- Optimize application resource requests and limits.
- Select appropriate RDS instance sizes.
- Configure S3 lifecycle policies.
- Remove unused resources after approval.
- Use appropriate Savings Plans where suitable.
- Optimize NAT Gateway traffic and data transfer.
- Configure CloudWatch log retention.
- Apply consistent cost allocation tags.

## High Availability

The architecture supports high availability through:

- Multiple Availability Zones
- Application Load Balancer health checks
- Distributed Kubernetes workloads
- Multiple NAT Gateways
- RDS Multi-AZ deployment
- ElastiCache replication and failover
- Kubernetes automatic workload recovery
- Automated infrastructure provisioning

## Security Considerations

- Protect public application endpoints using AWS WAF.
- Restrict direct access to the ALB origin where appropriate.
- Require HTTPS communication.
- Deploy application workloads in private subnets.
- Isolate database resources in private subnets.
- Apply least-privilege IAM permissions.
- Encrypt sensitive data using AWS KMS.
- Store credentials in Secrets Manager.
- Scan container images for vulnerabilities.
- Enable centralized security monitoring.
- Protect CloudTrail audit logs.
- Enforce Kubernetes network policies and RBAC.
- Restrict administrative access to the EKS API.
- Require deployment approval for production changes.

## Reliability Considerations

- Distribute workloads across Availability Zones.
- Configure application readiness and liveness probes.
- Implement graceful application shutdown.
- Configure autoscaling according to workload requirements.
- Use database failover mechanisms.
- Implement application retry and timeout policies.
- Maintain automated backup schedules.
- Test disaster recovery procedures.
- Monitor critical application dependencies.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | Terraform, CI/CD, CloudWatch |
| Security | IAM, WAF, GuardDuty, Security Hub, KMS |
| Reliability | Multi-AZ infrastructure, autoscaling, backups |
| Performance Efficiency | EKS, CloudFront, ElastiCache |
| Cost Optimization | Cost Explorer, Budgets, Compute Optimizer |
| Sustainability | Rightsizing, efficient resource utilization, autoscaling |

## Key Design Decisions

- Route 53 provides application DNS resolution.
- CloudFront improves global application accessibility.
- AWS WAF protects public application endpoints.
- ALB distributes application traffic.
- Private subnets isolate application and database resources.
- Amazon EKS provides container orchestration.
- RDS Multi-AZ improves database availability.
- ElastiCache improves application performance.
- Amazon ECR stores container images.
- GitHub Actions automates application deployments.
- Terraform provides infrastructure automation.
- IAM and KMS provide foundational security controls.
- Secrets Manager protects application credentials.
- Security Hub centralizes security findings.
- CloudTrail provides AWS API audit history.
- CloudWatch, Prometheus, and Grafana provide observability.
- AWS Backup supports centralized backup management.
- FinOps services provide cost visibility and optimization.

## Architecture Benefits

- Highly available infrastructure
- Scalable containerized applications
- Secure network isolation
- Automated infrastructure provisioning
- Automated application deployment
- Centralized security monitoring
- Comprehensive operational visibility
- Improved disaster recovery readiness
- Cost-efficient resource management
- Reduced manual operational activities

## Real-World Use Cases

- Enterprise SaaS platforms
- Financial technology applications
- E-commerce platforms
- Kubernetes-based microservices
- Internal developer platforms
- Enterprise cloud migration
- Large-scale web applications
- Cloud-native application platforms

## Design Scope

This architecture represents a high-level AWS production platform reference design.

The diagram uses simplified, color-coded service components to represent logical relationships between AWS services.

Detailed routing configurations, IAM policies, Kubernetes manifests, security group rules, recovery procedures, and Terraform configurations are outside the scope of this architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.