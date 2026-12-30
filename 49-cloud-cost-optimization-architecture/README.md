# Cloud Cost Optimization Architecture on AWS

## System Design Question

Design a centralized cloud cost optimization architecture on AWS that monitors cloud spending, detects unexpected cost increases, identifies underutilized resources, automates approved resource optimization, and provides detailed cost reporting across multiple AWS accounts.

## Architecture

![Cloud Cost Optimization Architecture](./cloud-cost-optimization-architecture.png)

## Architecture Overview

This architecture combines AWS cost management, monitoring, automation, and analytics services to support centralized cloud financial operations (FinOps).

AWS Organizations provides consolidated billing across multiple accounts. AWS Cost Explorer analyzes spending, AWS Budgets monitors budget thresholds, and AWS Cost Anomaly Detection identifies unusual spending patterns.

AWS Compute Optimizer identifies resource optimization opportunities, while EventBridge and Lambda automate approved cost-saving operations.

AWS Data Exports, Amazon S3, AWS Glue Data Catalog, Amazon Athena, and Amazon QuickSight provide detailed cost reporting and visualization.

## Main AWS Services

| Service | Purpose |
|---|---|
| AWS Organizations | Centralized account and billing management |
| AWS Cost Explorer | Cost and usage analysis |
| AWS Budgets | Budget monitoring and alerts |
| AWS Cost Anomaly Detection | Unexpected spending detection |
| AWS Compute Optimizer | Resource rightsizing recommendations |
| Amazon CloudWatch | Resource utilization monitoring |
| Amazon EventBridge | Scheduled automation |
| AWS Lambda | Automated resource optimization |
| Amazon SNS | Cost alerts and notifications |
| AWS Data Exports | Detailed cost and usage reports |
| Amazon S3 | Cost report storage |
| AWS Glue Data Catalog | Cost report metadata |
| Amazon Athena | SQL-based cost analysis |
| Amazon QuickSight | Cost visualization and dashboards |

## Centralized Cost Management

```text
AWS Organizations
    ├── Production Account
    ├── Development Account
    └── Testing Account
              ↓
     Centralized Billing Data
              ↓
        AWS Cost Explorer
```

AWS Organizations consolidates billing information from multiple AWS accounts.

AWS Cost Explorer allows the FinOps team to analyze:

- Account-level spending
- Service-level spending
- Historical cost trends
- Monthly expenditures
- Forecasted costs
- Tag-based cost allocation

## Budget Monitoring

```text
AWS Budgets
     ↓
Budget Threshold Exceeded
     ↓
Amazon SNS
     ↓
Cloud Operations / FinOps Team
```

AWS Budgets monitors actual and forecasted spending against predefined budgets.

Example budget thresholds:

| Threshold | Alert Level |
|---|---|
| 50% | Informational |
| 80% | Warning |
| 100% | Critical |

Budget alerts notify the responsible team before cloud spending becomes difficult to control.

Budget alerts do not automatically enforce a spending limit.

## Cost Anomaly Detection

```text
AWS Cost Anomaly Detection
           ↓
Unexpected Spending Detected
           ↓
Amazon SNS
           ↓
FinOps Team
```

AWS Cost Anomaly Detection uses machine learning to identify unusual spending patterns.

Examples include:

- Unexpected EC2 spending
- Increased data transfer charges
- Excessive Lambda invocations
- Unexpected storage growth
- Increased database costs
- Unexpected resource provisioning

Cost anomaly detection complements budget monitoring by identifying unusual spending behavior even when the overall budget has not been exceeded.

## Resource Optimization

```text
AWS Resources
      ↓
CloudWatch Utilization Metrics
      ↓
AWS Compute Optimizer
      ↓
Rightsizing Recommendations
      ↓
Cloud Operations / FinOps Team
```

AWS Compute Optimizer analyzes supported resource configurations and utilization metrics to generate optimization recommendations.

Examples include:

- Underutilized EC2 instances
- Overprovisioned EC2 instances
- EBS volume optimization
- Lambda memory optimization
- ECS service optimization

The operations team reviews recommendations before modifying production resources.

## Automated Cost Optimization

```text
Amazon EventBridge (Scheduled Rule)
              ↓
          AWS Lambda
              ├── EC2 Instances
              ├── EBS Volumes
              └── EBS Snapshots
              ↓
          Amazon SNS
              ↓
           FinOps Team
```

EventBridge invokes Lambda according to a predefined schedule.

Lambda identifies resource optimization opportunities and executes approved actions using AWS APIs.

## Automation Examples

| Resource | Optimization Action |
|---|---|
| EC2 | Stop eligible development instances outside working hours |
| EBS | Identify unattached volumes |
| EBS Snapshots | Identify snapshots that exceed retention requirements |
| Development Resources | Identify idle or unused infrastructure |
| Untagged Resources | Report resources missing required ownership tags |

Destructive operations require approval, dependency verification, and retention checks.

Production resources should be excluded from automatic cleanup unless explicitly authorized.

## Cost Reporting and Analytics

```text
AWS Data Exports (CUR 2.0)
              ↓
          Amazon S3
              ↓
        Amazon Athena
              ↓
       Amazon QuickSight
              ↓
          FinOps Team
```

AWS Data Exports delivers detailed cost and usage information to Amazon S3.

AWS Glue Data Catalog stores table definitions and metadata, allowing Amazon Athena to query exported billing data.

```text
Amazon Athena
    ├── AWS Glue Data Catalog (Metadata)
    └── Amazon S3 (Cost Data)
```

Amazon QuickSight uses Athena as a data source to visualize cloud spending.

## Cost Dashboards

QuickSight dashboards can display:

- Total monthly AWS spending
- Cost by AWS service
- Cost by AWS account
- Cost by environment
- Historical spending trends
- Daily spending
- Resource-level costs where available
- Cost allocation by project or department

## Budget Monitoring vs. Cost Anomaly Detection

| Feature | AWS Budgets | Cost Anomaly Detection |
|---|---|---|
| Primary Purpose | Monitor budget thresholds | Detect unusual spending |
| Detection Method | Defined budget limits | Machine learning |
| Alert Trigger | Actual or forecasted threshold | Abnormal spending pattern |
| Notification | SNS or email | SNS or email |
| Main Benefit | Budget control | Unexpected cost identification |

## Cost Allocation Tags

Cost allocation tags help organizations identify resource ownership and spending.

Example tags:

| Tag Key | Example Value |
|---|---|
| Environment | Production |
| Department | Engineering |
| Project | WebApplication |
| CostCenter | CC1001 |
| Owner | CloudOperations |

Relevant cost allocation tags must be activated in the AWS billing configuration.

## Security Considerations

- Apply least-privilege IAM permissions.
- Use cross-account IAM roles for centralized automation.
- Restrict access to billing and cost reports.
- Encrypt cost reports stored in Amazon S3.
- Enable S3 Block Public Access.
- Protect SNS topics using appropriate access policies.
- Require approval before destructive operations.
- Record automated resource modifications using CloudTrail.

## Automation Safety

- Exclude critical production resources.
- Use resource tags to determine automation eligibility.
- Implement report-only or dry-run modes.
- Verify resource dependencies before deletion.
- Respect backup retention requirements.
- Record automation results.
- Notify responsible resource owners.
- Implement error handling and retries.

## Monitoring and Alerting

Important operational metrics include:

- EC2 CPU utilization
- EC2 network utilization
- EBS volume utilization
- Lambda execution errors
- Lambda execution duration
- Failed automation operations
- Budget threshold violations
- Detected cost anomalies

CloudWatch monitors infrastructure and automation performance, while AWS Budgets and Cost Anomaly Detection provide financial alerts.

## FinOps Lifecycle

```text
Cost Visibility
      ↓
Cost Analysis
      ↓
Optimization Recommendations
      ↓
Approved Optimization Actions
      ↓
Cost Reporting
      ↓
Continuous Improvement
```

This lifecycle enables continuous improvement in cloud resource efficiency and financial accountability.

## Key Design Decisions

- AWS Organizations centralizes multi-account billing.
- Cost Explorer provides spending visibility.
- AWS Budgets monitors spending thresholds.
- Cost Anomaly Detection identifies unexpected spending.
- CloudWatch provides resource utilization metrics.
- Compute Optimizer recommends resource rightsizing.
- EventBridge schedules optimization workflows.
- Lambda automates approved optimization operations.
- SNS delivers cost and automation notifications.
- Data Exports provides detailed billing information.
- S3 stores cost and usage reports.
- Glue Data Catalog manages report metadata.
- Athena enables SQL-based cost analysis.
- QuickSight provides centralized FinOps dashboards.

## Architecture Benefits

- Centralized cost visibility
- Automated budget monitoring
- Early detection of unexpected spending
- Improved resource utilization
- Reduced unnecessary cloud spending
- Multi-account cost management
- Automated cost optimization
- Detailed financial reporting
- Improved operational accountability

## Real-World Use Cases

- Enterprise AWS cost management
- Multi-account FinOps platforms
- Cloud resource rightsizing
- Development environment cost optimization
- Department-level cost allocation
- Automated idle resource detection
- Cloud spending dashboards
- Infrastructure cost governance

## Design Scope

This diagram represents a high-level logical FinOps architecture. Detailed IAM policies, cross-account role configurations, approval workflows, and automation safety controls are documented as production considerations rather than individual diagram components.