# Secure IAM Architecture on AWS

## System Design Question

Design a secure and scalable IAM architecture for workloads running on Amazon EC2, AWS Lambda, and Amazon EKS without storing long-term AWS access keys inside application source code, configuration files, or container images.

The architecture must support workload-specific identities, temporary security credentials, least-privilege permissions, secure secrets management, and centralized auditing of AWS API activity.

## Architecture

![Secure IAM Architecture](./secure-iam-architecture.png)

## Architecture Overview

This architecture uses AWS Identity and Access Management (IAM) roles and temporary security credentials to provide secure access to AWS resources.

AWS Security Token Service (STS) provides temporary security credentials associated with authorized IAM roles.

Amazon EC2 instances use IAM roles through instance profiles to access Amazon S3.

AWS Lambda functions use execution roles to perform authorized operations against Amazon DynamoDB.

Amazon EKS workloads use EKS Pod Identity or IAM Roles for Service Accounts (IRSA) to obtain workload-specific permissions.

AWS Secrets Manager securely stores sensitive application credentials and secrets.

AWS CloudTrail records supported AWS API activity, providing centralized auditing, security investigation, and compliance visibility.

## Main AWS Services

| Service | Purpose |
|---|---|
| AWS IAM | Identity and permission management |
| AWS STS | Temporary security credential generation |
| Amazon EC2 | Virtual machine workloads |
| AWS Lambda | Serverless application workloads |
| Amazon EKS | Kubernetes container workloads |
| EKS Pod Identity | Kubernetes workload identity |
| IAM Roles for Service Accounts | OIDC-based Kubernetes workload identity |
| Amazon S3 | Object storage |
| Amazon DynamoDB | Managed NoSQL database |
| AWS Secrets Manager | Secure application secret storage |
| AWS CloudTrail | AWS API activity auditing |

## Workload Identity Architecture

```text
AWS IAM
    ├── EC2 Instance Role
    │        ↓
    │   Amazon S3
    │
    ├── Lambda Execution Role
    │        ↓
    │   Amazon DynamoDB
    │
    └── Pod-Specific IAM Role
             ↓
        AWS Secrets Manager
```

Each workload receives an independent IAM role containing the permissions required to perform its application responsibilities.

This architecture avoids sharing a single privileged IAM identity across unrelated workloads.

AWS services and workload identity mechanisms provide temporary credentials associated with the configured roles.

## Identity and Access Management

AWS IAM provides centralized identity management and authorization for AWS resources.

IAM capabilities include:

- IAM users
- IAM groups
- IAM roles
- Identity-based policies
- Resource-based policies
- Role trust policies
- Permissions boundaries
- Temporary security credentials
- Cross-account access
- Identity federation

The architecture primarily uses IAM roles rather than IAM users for application workloads.

## IAM Roles

An IAM role is an AWS identity that defines permissions and can be assumed by authorized principals.

IAM roles do not contain permanent access keys.

When an authorized workload assumes a role, it receives temporary security credentials.

```text
Authorized Workload
          ↓
      IAM Role
          ↓
Temporary Security Credentials
          ↓
Authorized AWS API Requests
```

Each role contains two important policy categories:

- Trust policies
- Permissions policies

The trust policy determines who can assume the role.

The permissions policy determines which AWS operations the assumed role can perform.

## IAM Trust Policies

A trust policy defines the principals that are authorized to assume an IAM role.

| Workload | Trusted Principal |
|---|---|
| Amazon EC2 | ec2.amazonaws.com |
| AWS Lambda | lambda.amazonaws.com |
| EKS Pod Identity | pods.eks.amazonaws.com |
| IRSA | Configured IAM OIDC Provider |

Example EC2 role trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

This policy allows the Amazon EC2 service to assume the role through the appropriate instance profile configuration.

A trust policy alone does not grant access to resources such as S3 or DynamoDB.

## IAM Permissions Policies

Permissions policies define the operations that an identity is authorized to perform.

Example components of an IAM permissions policy:

| Element | Purpose |
|---|---|
| Effect | Allow or Deny |
| Action | Authorized AWS API operations |
| Resource | Target AWS resources |
| Condition | Additional authorization requirements |

Permissions should be limited to the resources and actions required by each application workload.

## Temporary Security Credentials

```text
IAM Role
    ↓
AWS STS
    ↓
Temporary Security Credentials
    ├── Access Key ID
    ├── Secret Access Key
    ├── Session Token
    └── Expiration Time
```

AWS Security Token Service provides temporary security credentials for authorized role sessions.

Temporary credentials expire after a defined session duration.

Unlike long-term IAM user access keys, temporary credentials are intended for limited-duration access.

Supported AWS SDK credential providers automatically retrieve and refresh credentials when used with AWS-managed workload identity mechanisms.

Applications generally do not need to call STS directly when using their assigned EC2 or Lambda roles.

## Temporary vs. Long-Term Credentials

| Feature | Temporary Credentials | Long-Term Access Keys |
|---|---|---|
| Expiration | Automatic | Remain valid until disabled or deleted |
| Credential Rotation | Managed through supported providers | Requires management |
| Application Identity | Role-Based | Often IAM User-Based |
| Credential Exposure Risk | Limited by expiration and permissions | Potentially longer exposure |
| Recommended for Workloads | Yes | Generally avoid |

Temporary credentials reduce the risks associated with storing and distributing long-term access keys.

However, temporary credentials must still be protected against unauthorized access and misuse.

## EC2 Workload Identity

```text
Amazon EC2
    ↓
IAM Instance Profile
    ↓
EC2 IAM Role
    ↓
Temporary Credentials
    ↓
Amazon S3
```

Amazon EC2 instances obtain AWS permissions through IAM roles associated using instance profiles.

The application retrieves credentials through the supported EC2 credential provider.

AWS manages the delivery and rotation of temporary role credentials.

The application does not need to store AWS access keys inside source code, environment files, or instance configuration files.

## IAM Instance Profile

An instance profile acts as a container for an IAM role that can be associated with an EC2 instance.

```text
EC2 Instance
      ↓
Instance Profile
      ↓
IAM Role
      ↓
Permissions Policy
```

The instance profile provides the relationship between the EC2 instance and its IAM role.

The role's permissions determine which AWS API operations applications running on the instance can perform.

## EC2 Instance Metadata Service

```text
Application AWS SDK
          ↓
Instance Metadata Service (IMDSv2)
          ↓
Temporary Role Credentials
          ↓
Authorized S3 API Requests
```

The EC2 Instance Metadata Service provides instance metadata and temporary role credentials to authorized processes running on the instance.

IMDSv2 uses a session-oriented metadata access mechanism.

Recommended security configurations include:

- Require IMDSv2.
- Disable unnecessary metadata access.
- Configure an appropriate metadata response hop limit.
- Protect applications against server-side request forgery.
- Avoid exposing instance credentials in application logs.

Applications should use the AWS SDK credential provider chain instead of manually retrieving and storing role credentials.

## EC2 Access to Amazon S3

```text
Application on EC2
        ↓
AWS SDK
        ↓
Temporary Instance Role Credentials
        ↓
Amazon S3 Bucket
```

The EC2 workload uses its assigned IAM role to perform authorized S3 operations.

Example application requirements include:

- Reading application files
- Retrieving configuration objects
- Uploading authorized reports
- Accessing application artifacts

The IAM role should grant only the S3 operations required by the application.

## Example EC2 Permissions Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::application-bucket"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::application-bucket/config/*"
    }
  ]
}
```

This example allows the EC2 role to list the designated bucket and retrieve objects from its configuration prefix.

The role does not receive unnecessary S3 administrative or deletion permissions.

Additional prefix conditions can be applied to restrict list operations further.

## Lambda Workload Identity

```text
AWS Lambda
     ↓
Lambda Execution Role
     ↓
Temporary Credentials
     ↓
Amazon DynamoDB
```

AWS Lambda uses an IAM execution role to access authorized AWS resources.

The Lambda service assumes the configured execution role and makes temporary credentials available to the function execution environment.

The application can use the AWS SDK to communicate with AWS services without manually managing AWS access keys.

## Lambda Execution Role

An execution role defines the AWS permissions available to a Lambda function during execution.

Example responsibilities include:

- Reading application records
- Writing database records
- Publishing messages
- Retrieving secrets
- Writing application logs
- Accessing authorized AWS resources

Each Lambda function should receive permissions appropriate to its specific business responsibilities.

## Lambda Role Trust Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

This trust policy allows the Lambda service to assume the execution role.

The role must also contain appropriate permissions policies for the resources accessed by the function.

## Lambda Access to DynamoDB

```text
Lambda Function
       ↓
AWS SDK
       ↓
Execution Role Credentials
       ↓
Amazon DynamoDB Table
```

The Lambda function uses its assigned execution role to perform authorized database operations.

Example application capabilities include:

- Retrieving database items
- Creating new records
- Updating existing records
- Querying application data

Lambda should not receive unrestricted access to every DynamoDB table.

## Example Lambda Permissions Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem"
      ],
      "Resource": "arn:aws:dynamodb:us-east-1:123456789012:table/ApplicationTable"
    }
  ]
}
```

This illustrative policy authorizes specific database operations against a designated DynamoDB table.

Separate permissions are required for operations not included in the policy.

Appropriate CloudWatch Logs permissions should also be configured for operational logging.

## Lambda Execution Role vs. Resource Policy

| Policy Type | Purpose |
|---|---|
| Lambda Execution Role | Determines which AWS resources the function can access |
| Lambda Resource-Based Policy | Determines which authorized principals or services can invoke the function |

The execution role controls outbound AWS API authorization from the Lambda function.

A Lambda resource-based policy controls authorized invocation access.

These policies serve different security purposes and should not be confused.

## EKS Workload Identity

```text
Amazon EKS Cluster
    ↓
Kubernetes Pod
    ↓
Kubernetes Service Account
    ↓
Pod-Specific IAM Role
    ↓
Temporary Credentials
    ↓
AWS Secrets Manager
```

Amazon EKS supports workload-specific IAM identities for Kubernetes applications.

Instead of granting every application access through the worker node's IAM role, individual workloads can receive dedicated AWS permissions.

Supported approaches include:

- EKS Pod Identity
- IAM Roles for Service Accounts (IRSA)

Workload-specific identities reduce permission sharing between unrelated Kubernetes applications.

## EKS Pod Identity

```text
Kubernetes Pod
       ↓
Kubernetes Service Account
       ↓
EKS Pod Identity Association
       ↓
EKS Pod Identity Agent
       ↓
Temporary IAM Role Credentials
       ↓
Authorized AWS Service
```

EKS Pod Identity associates IAM roles with Kubernetes service accounts.

The EKS Pod Identity Agent retrieves credentials through the supported EKS authentication mechanism.

Applications use compatible AWS SDK credential providers to obtain temporary credentials.

EKS Pod Identity supports:

- Workload-specific IAM permissions
- Temporary credential delivery
- Reduced dependency on worker node permissions
- Centralized role associations
- Separation of Kubernetes application identities

The EKS Pod Identity Agent must be appropriately installed and configured on supported worker nodes.

## EKS Pod Identity Trust Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "pods.eks.amazonaws.com"
      },
      "Action": [
        "sts:AssumeRole",
        "sts:TagSession"
      ]
    }
  ]
}
```

This example allows the EKS Pod Identity service principal to provide role credentials to associated workloads.

Additional trust conditions and session tag-based restrictions can be applied to strengthen authorization.

The role must be associated with the appropriate EKS cluster, Kubernetes namespace, and service account.

## IAM Roles for Service Accounts

```text
Kubernetes Pod
       ↓
Kubernetes Service Account
       ↓
Projected OIDC Identity Token
       ↓
AWS STS AssumeRoleWithWebIdentity
       ↓
Temporary IAM Role Credentials
       ↓
Authorized AWS Service
```

IAM Roles for Service Accounts provides an alternative workload identity mechanism using an IAM OIDC provider associated with the EKS cluster.

IRSA uses a projected Kubernetes service account token to obtain temporary AWS credentials through AWS STS.

An IAM role trust policy restricts role assumption to the appropriate service account identity and token audience.

This prevents workloads using unrelated service accounts from automatically assuming the role.

## EKS Pod Identity vs. IRSA

| Feature | EKS Pod Identity | IRSA |
|---|---|---|
| Identity Integration | EKS Pod Identity Association | IAM OIDC Provider |
| Kubernetes Identity | Service Account | Service Account |
| Credential Delivery | Pod Identity Agent | STS Web Identity Federation |
| Cluster IAM OIDC Provider | Not Required | Required |
| IAM Role Trust Principal | pods.eks.amazonaws.com | IAM OIDC Provider |
| Temporary Credentials | Supported | Supported |
| Workload-Specific Permissions | Supported | Supported |

Both approaches support secure AWS access for EKS workloads without storing long-term AWS access keys.

The selected mechanism depends on cluster infrastructure, workload compatibility, and organizational requirements.

## Kubernetes Workload Permission Isolation

```text
Amazon EKS Cluster
    ├── Application Pod A
    │       └── IAM Role A → Secrets Manager
    │
    ├── Application Pod B
    │       └── IAM Role B → Amazon S3
    │
    └── Application Pod C
            └── IAM Role C → DynamoDB
```

Each workload can use a dedicated Kubernetes service account and associated IAM role.

This prevents unrelated application workloads from automatically receiving the same AWS permissions.

Worker node IAM roles should contain only the permissions required for node-level operations.

Production environments should also restrict unnecessary pod access to EC2 instance metadata and enforce Kubernetes workload isolation controls.

## Kubernetes RBAC vs. AWS IAM

| Feature | Kubernetes RBAC | AWS IAM |
|---|---|---|
| Primary Purpose | Kubernetes API authorization | AWS API authorization |
| Protected Resources | Pods, Deployments, Secrets, Services | S3, DynamoDB, Secrets Manager, AWS resources |
| Identity Mechanism | Kubernetes Users and Service Accounts | IAM Users, Roles, Federated Identities |
| Policy Mechanism | Roles and ClusterRoles | IAM Policies |
| Scope | Kubernetes Cluster | AWS Resources |

Kubernetes RBAC controls access to Kubernetes resources.

AWS IAM controls access to AWS resources.

A secure EKS architecture requires appropriate configurations for both authorization systems.

## AWS Secrets Manager

```text
EKS Application Pod
        ↓
Pod-Specific IAM Role
        ↓
AWS Secrets Manager
        ↓
Authorized Application Secret
```

AWS Secrets Manager securely stores sensitive application information.

Examples include:

- Database passwords
- External API credentials
- Application authentication secrets
- Third-party service tokens
- Sensitive service configuration

Authorized workloads retrieve secrets using the AWS SDK and their assigned temporary IAM credentials.

Secrets should not be stored directly in application source code or container images.

## Example Secrets Manager Permissions Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:application/database-*"
    }
  ]
}
```

This illustrative policy restricts access to application database secrets matching the specified ARN pattern.

Production environments should use the narrowest resource ARN appropriate for each workload.

Additional KMS permissions may be required when retrieving secrets encrypted with a customer-managed KMS key.

## Secret Rotation

```text
AWS Secrets Manager
         ↓
Configured Rotation Mechanism
         ↓
Update Application Credential
         ↓
Application Retrieves Current Secret
```

Secrets Manager supports credential rotation for supported secret types and configured rotation workflows.

Secret rotation reduces the duration for which sensitive credentials remain unchanged.

Applications should support updated credentials without requiring insecure manual distribution.

Temporary IAM credential rotation and application secret rotation are separate security mechanisms.

## Principle of Least Privilege

Least privilege ensures that each identity receives only the permissions required to perform its responsibilities.

| Workload | Required Access | Unnecessary Access |
|---|---|---|
| EC2 Application | Read authorized S3 objects | Full S3 administration |
| Lambda Function | Read and update designated table | All DynamoDB tables |
| EKS Application | Retrieve application secret | All Secrets Manager secrets |
| Administrator | Approved management operations | Unrestricted permanent access |

Least-privilege permissions reduce the potential impact of compromised workloads and accidental configuration changes.

## IAM Policy Evaluation

```text
AWS API Request
       ↓
Evaluate Applicable Policies
       ↓
Check Explicit Deny
       ↓
Check Required Authorization
       ↓
Allow or Deny Request
```

AWS evaluates applicable authorization policies when a principal performs an AWS API request.

Important policy types include:

- Identity-based policies
- Resource-based policies
- Session policies
- Permissions boundaries
- Service Control Policies
- VPC Endpoint Policies

AWS policy evaluation follows an implicit-deny model.

An applicable explicit deny overrides an allow.

The effective permissions depend on the principal, resource, account configuration, and applicable policy evaluation rules.

## Permissions Boundaries

Permissions boundaries define the maximum permissions that identity-based policies can grant to an IAM user or role.

```text
IAM Role Permissions
          +
Permissions Boundary
          ↓
Effective Authorized Permissions
```

Permissions boundaries do not independently grant IAM permissions.

They are useful for delegated IAM administration and restricting the permissions available to newly created roles.

Their effect should be evaluated alongside applicable resource-based policies and other authorization controls.

## Service Control Policies

AWS Organizations Service Control Policies can provide organization-level permission guardrails.

```text
AWS Organizations
       ↓
Service Control Policy
       ↓
Member Account IAM Roles
```

Service Control Policies define permission limits for applicable principals within member accounts.

They can help prevent unauthorized actions even when an IAM identity has an identity-based policy allowing those actions.

Service Control Policies do not independently grant permissions.

SCPs are an optional enterprise governance extension beyond the core workload identity architecture.

## Cross-Account Access

```text
Workload IAM Role (Account A)
              ↓
AWS STS AssumeRole
              ↓
Authorized Role (Account B)
              ↓
AWS Resources
```

Temporary credentials can also support controlled cross-account access.

Cross-account role assumption generally requires:

- Permission for the source identity to assume the target role
- A target role trust policy authorizing the source principal
- Appropriate permissions attached to the target role
- Applicable organizational and resource policy authorization

Cross-account access avoids distributing permanent account-specific credentials to application workloads.

## AWS CloudTrail Auditing

```text
EC2 AWS API Calls ──────┐
Lambda AWS API Calls ───┼──→ AWS CloudTrail
EKS AWS API Calls ──────┘          ↓
                            Audit Log Storage
                                   ↓
                           Security Investigation
```

AWS CloudTrail records supported AWS API activity performed by users, IAM roles, and AWS services.

CloudTrail provides information about:

- Calling identity
- Assumed role session
- Requested AWS operation
- Target resource
- Request time
- Source information
- AWS Region
- Authorization outcome

CloudTrail supports auditing and investigation of workload access to AWS resources.

It does not participate directly in workload authentication or API request forwarding.

## CloudTrail Event Structure

Example simplified CloudTrail event:

```json
{
  "eventSource": "secretsmanager.amazonaws.com",
  "eventName": "GetSecretValue",
  "userIdentity": {
    "type": "AssumedRole",
    "arn": "arn:aws:sts::123456789012:assumed-role/ApplicationRole/session"
  },
  "awsRegion": "us-east-1"
}
```

CloudTrail event information helps engineers identify which assumed role performed a supported AWS operation.

The event structure above is illustrative.

Actual CloudTrail events contain additional fields depending on the operation and service.

## Management Events vs. Data Events

| Event Type | Examples |
|---|---|
| Management Events | CreateRole, UpdateAssumeRolePolicy, AttachRolePolicy |
| STS Activity | AssumeRole, AssumeRoleWithWebIdentity |
| S3 Data Events | GetObject, PutObject |
| DynamoDB Data Events | Supported item-level operations |

CloudTrail management events provide auditing for supported administrative operations.

S3 object-level operations and supported DynamoDB item-level operations require appropriate CloudTrail data event configuration.

Data event logging is not automatically enabled for every resource.

## Audit Log Protection

Recommended CloudTrail configurations include:

- Centralized trail configuration
- Multi-region event collection
- Protected S3 log storage
- Encryption at rest
- Restricted deletion permissions
- Log file integrity validation
- Appropriate log retention
- Organization trails where applicable

Audit log protection helps preserve reliable security evidence during investigations.

## IAM Access Analyzer

IAM Access Analyzer can help identify unintended resource access and improve IAM policy management.

Supported security capabilities include:

- Identifying external resource access
- Detecting unused access where configured
- Validating IAM policies
- Generating policies from observed access activity
- Reviewing supported resource sharing configurations

IAM Access Analyzer is a recommended security extension beyond the simplified architecture diagram.

## Security Monitoring

```text
AWS CloudTrail
       ↓
Amazon EventBridge
       ↓
Security Alerting Workflow
       ↓
Amazon SNS
       ↓
Security Team
```

Security monitoring can identify suspicious IAM and workload activity.

Examples include:

- Unexpected role assumption
- Unauthorized resource access attempts
- Unexpected IAM policy changes
- Access key creation
- Permission escalation attempts
- Unusual secret retrieval activity

Amazon GuardDuty can provide additional threat detection capabilities for supported AWS activity.

EventBridge and SNS can be configured to notify security teams about relevant events.

## Credential Compromise Protection

Temporary credentials reduce credential persistence but do not eliminate security risks.

A compromised workload may expose temporary credentials that remain usable until expiration or effective access revocation.

Important protection mechanisms include:

- Least-privilege IAM roles
- Short-lived credentials
- Secure application configuration
- IMDSv2 enforcement
- Restricted role trust policies
- Kubernetes workload isolation
- Secure software dependencies
- Credential exposure monitoring

During a suspected compromise, engineers should isolate the affected workload, restrict its permissions, investigate CloudTrail activity, and revoke or block affected sessions where supported.

## Workload Identity Comparison

| Workload | Identity Mechanism | Credential Source | Example Resource |
|---|---|---|---|
| Amazon EC2 | IAM Instance Profile | EC2 Role Credential Provider | Amazon S3 |
| AWS Lambda | Execution Role | Lambda Execution Environment | DynamoDB |
| Amazon EKS | EKS Pod Identity | Pod Identity Credential Provider | Secrets Manager |
| Amazon EKS | IRSA | STS Web Identity Federation | Supported AWS Services |

Each workload uses a native AWS identity mechanism rather than manually maintained access keys.

## Scalability

The architecture supports application growth without requiring manual credential distribution.

As workloads scale:

- New EC2 instances inherit their configured instance profiles.
- Lambda execution environments receive execution role credentials.
- New Kubernetes pods receive credentials through their associated workload identities.
- AWS SDK credential providers manage credential retrieval and refresh.
- IAM policies remain centrally manageable.

Independent workload identities simplify permission management across distributed applications.

## High Availability

AWS IAM and STS provide managed identity capabilities for AWS workloads.

Application reliability depends on appropriate credential retrieval, role configuration, and service connectivity.

Recommended considerations include:

- Use supported AWS SDK credential providers.
- Avoid manually caching expired credentials.
- Use appropriate regional STS endpoints when applications call STS directly.
- Maintain required service endpoint connectivity.
- Configure EKS Pod Identity Agent availability.
- Monitor repeated authentication and authorization failures.

Private workload environments may require supported VPC Endpoints for STS, Secrets Manager, EKS authentication, or other AWS service communications.

## Cost Optimization

- Use native IAM roles instead of custom credential management systems.
- Avoid unnecessary credential distribution infrastructure.
- Configure appropriate CloudTrail data event logging.
- Apply suitable audit log retention policies.
- Remove unused roles and policies.
- Review unused Secrets Manager secrets.
- Configure secret rotation according to security requirements.
- Monitor KMS request usage where customer-managed keys are used.

IAM roles and standard STS credential operations do not generally introduce separate service charges.

Secrets Manager, CloudTrail data events, KMS, and associated logging services may generate usage-based costs.

## Security Considerations

- Avoid permanent AWS access keys inside applications.
- Use IAM roles for workload identities.
- Apply least-privilege permissions.
- Restrict role trust policies.
- Require IMDSv2 for EC2 instances.
- Use dedicated Lambda execution roles.
- Use EKS Pod Identity or IRSA for Kubernetes workloads.
- Restrict unnecessary worker node permissions.
- Protect Kubernetes service account associations.
- Store sensitive credentials in Secrets Manager.
- Rotate application credentials where appropriate.
- Restrict iam:PassRole permissions.
- Monitor unauthorized role assumption attempts.
- Prevent credentials and secrets from appearing in logs.
- Enable appropriate CloudTrail auditing.
- Periodically review unused and excessive permissions.

## Reliability Considerations

- Use supported AWS SDK credential providers.
- Allow automatic temporary credential refresh.
- Maintain appropriate role trust configurations.
- Verify IAM policy changes before production deployment.
- Monitor AccessDenied errors.
- Maintain required AWS service connectivity.
- Protect Secrets Manager availability.
- Validate secret rotation workflows.
- Monitor EKS workload identity components.
- Test cross-account role assumption where applicable.
- Maintain IAM configuration through Infrastructure as Code.
- Protect audit logs and security monitoring infrastructure.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | Centralized IAM management, CloudTrail auditing, automated credential delivery |
| Security | Least privilege, temporary credentials, workload identities, secrets management |
| Reliability | Managed identity services, automatic credential refresh, independent workload roles |
| Performance Efficiency | Native AWS SDK credential providers and managed service access |
| Cost Optimization | Reduced custom identity infrastructure and appropriate logging configurations |
| Sustainability | Efficient managed identity services and reduced administrative infrastructure |

## Key Design Decisions

- AWS IAM provides centralized identity and authorization management.
- AWS STS provides temporary role-based security credentials.
- EC2 instances use IAM instance profiles.
- Lambda functions use dedicated execution roles.
- EKS workloads use Pod Identity or IRSA.
- Each workload receives independent least-privilege permissions.
- Applications use native AWS SDK credential providers.
- Long-term AWS access keys are not stored inside workloads.
- Secrets Manager protects sensitive application credentials.
- CloudTrail records supported AWS API activity.
- IAM trust policies restrict authorized role assumption.
- IAM permissions policies restrict resource access.
- Workload-specific identities reduce unnecessary permission sharing.
- Temporary credentials reduce persistent credential exposure.

## Architecture Benefits

- No permanent AWS access keys inside applications
- Automatic temporary credential rotation
- Workload-specific access control
- Reduced credential exposure
- Strong permission isolation
- Centralized identity management
- Secure application secret retrieval
- Improved Kubernetes workload security
- Reduced manual credential management
- Centralized API auditing
- Improved security investigation capabilities
- Scalable application identity management

## Real-World Use Cases

- EC2 applications accessing S3
- Serverless applications accessing DynamoDB
- Kubernetes workloads retrieving application secrets
- Secure cloud-native microservices
- Enterprise AWS identity management
- Multi-account cloud environments
- Zero-trust cloud architectures
- Secure DevOps and application deployment pipelines
- Financial technology application infrastructure
- Security-sensitive enterprise workloads

## Design Scope

This architecture represents a high-level AWS reference design for secure workload identity management using IAM roles and temporary security credentials.

IAM roles represent authorization identities rather than network intermediaries through which application traffic flows.

EC2, Lambda, and EKS workloads obtain temporary credentials through their respective AWS-supported credential delivery mechanisms and use those credentials to make authenticated AWS API requests.

CloudTrail records supported API activity rather than participating in workload authentication or resource access. S3 and DynamoDB data event logging requires appropriate additional configuration.

Detailed IAM policies, trust policy restrictions, permissions boundaries, Service Control Policies, Kubernetes identity configuration, VPC Endpoints, secret rotation, and security monitoring are recommended production considerations beyond the simplified architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
