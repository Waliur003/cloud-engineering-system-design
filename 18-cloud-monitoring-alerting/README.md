# Cloud Monitoring and Alerting System on AWS

## System Design Question

Design a centralized, scalable, and reliable cloud monitoring and alerting architecture on AWS that collects infrastructure metrics and application logs, detects operational failures automatically, and notifies the operations team.

The architecture must support infrastructure monitoring, application log analysis, custom metrics, automated alarms, centralized dashboards, and reliable incident notifications.

## Architecture

![Cloud Monitoring and Alerting](./cloud-monitoring-alerting.png)

## Architecture Overview

This architecture uses Amazon CloudWatch to provide centralized operational monitoring for AWS infrastructure and application workloads.

Amazon EC2, AWS Lambda, Application Load Balancer, and Amazon RDS publish supported infrastructure and application metrics to CloudWatch.

CloudWatch Logs collects application and supported infrastructure logs.

CloudWatch Metric Filters identify specific patterns within incoming log events and convert matching events into custom CloudWatch metrics.

CloudWatch Alarms evaluate standard and custom metrics against configured thresholds.

Amazon SNS delivers notifications to the operations team when important alarm state changes occur.

CloudWatch Dashboards provide centralized visibility into application performance, infrastructure utilization, and service availability.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon CloudWatch Metrics | Infrastructure and application metrics |
| Amazon CloudWatch Logs | Centralized log collection |
| CloudWatch Metric Filters | Log-based metric generation |
| CloudWatch Custom Metrics | Application-specific monitoring |
| CloudWatch Alarms | Automated threshold and condition evaluation |
| CloudWatch Dashboards | Centralized operational dashboards |
| Amazon SNS | Automated notifications |
| Amazon EC2 | Virtual machine monitoring |
| AWS Lambda | Serverless application monitoring |
| Application Load Balancer | Application traffic monitoring |
| Amazon RDS | Database performance monitoring |
| AWS IAM | Monitoring access and permission management |

## Monitoring Architecture

```text
Amazon EC2 ─────────────────┐
AWS Lambda ─────────────────┤
Application Load Balancer ──┼──→ CloudWatch Metrics
Amazon RDS ─────────────────┘           │
                                        ├── CloudWatch Dashboards
                                        │
                                        └── CloudWatch Alarms
                                                   ↓
                                               Amazon SNS
                                                   ↓
                                             Operations Team
```

AWS services publish supported metrics to CloudWatch.

CloudWatch Dashboards visualize infrastructure and application health.

CloudWatch Alarms evaluate configured metrics and send notifications through Amazon SNS when relevant operational conditions occur.

## Log-Based Monitoring Architecture

```text
Applications and AWS Services
              ↓
      CloudWatch Logs
              ↓
        Metric Filter
              ↓
        Custom Metric
              ↓
       CloudWatch Alarm
              ↓
          Amazon SNS
              ↓
       Operations Team
```

CloudWatch Metric Filters detect important patterns in incoming application logs.

Matching log events generate custom metric data points.

CloudWatch Alarms evaluate these metrics and notify the operations team when configured thresholds are exceeded.

## Monitoring Components

| Component | Responsibility |
|---|---|
| Metrics | Numerical infrastructure and application measurements |
| Logs | Detailed application and operational event records |
| Metric Filters | Extract measurable information from log events |
| Custom Metrics | Represent application-specific operational conditions |
| Alarms | Evaluate metrics against defined conditions |
| Dashboards | Display operational information |
| SNS | Deliver notifications to configured subscribers |

These components provide complementary monitoring capabilities.

Metrics identify performance changes, while logs provide additional details for investigating the underlying cause.

## Amazon CloudWatch Metrics

CloudWatch Metrics provides time-series measurements for AWS resources and applications.

Examples include:

- CPU utilization
- Network throughput
- Request count
- Application latency
- Database connections
- Function execution duration
- Application error rates
- Storage utilization

Metrics are organized using namespaces, metric names, dimensions, timestamps, and statistical measurements.

## Metric Components

| Component | Description |
|---|---|
| Namespace | Logical container for related metrics |
| Metric Name | Identifies the measured value |
| Dimension | Identifies a specific resource or metric variation |
| Timestamp | Time associated with the measurement |
| Statistic | Aggregation applied to metric data |
| Period | Time interval used for evaluation |
| Unit | Measurement unit where applicable |

Example CloudWatch metric:

```text
Namespace: AWS/EC2
Metric Name: CPUUtilization
Dimension: InstanceId
Statistic: Average
Period: 300 Seconds
Unit: Percent
```

CloudWatch metrics can represent individual resources or aggregated operational measurements.

## Standard Metrics vs. Custom Metrics

| Feature | Standard Metrics | Custom Metrics |
|---|---|---|
| Source | AWS Services | Applications or custom monitoring |
| Example | EC2 CPUUtilization | FailedLoginCount |
| Collection | Provided by supported AWS services | Explicitly configured or published |
| Purpose | Infrastructure monitoring | Application-specific monitoring |
| Configuration | Depends on service | Requires application or monitoring setup |

Standard metrics provide foundational operational visibility.

Custom metrics allow engineers to monitor business and application conditions that are not automatically available through AWS service metrics.

## Amazon EC2 Monitoring

```text
Amazon EC2
     ↓
CloudWatch Metrics
     ↓
CloudWatch Alarm
```

Amazon EC2 publishes infrastructure-level metrics to CloudWatch.

Important EC2 metrics include:

| Metric | Purpose |
|---|---|
| CPUUtilization | Instance CPU utilization |
| NetworkIn | Incoming network traffic |
| NetworkOut | Outgoing network traffic |
| StatusCheckFailed | Instance or system status check failures |
| StatusCheckFailed_Instance | Instance-level health problems |
| StatusCheckFailed_System | Underlying infrastructure health problems |
| DiskReadOps | Supported instance storage read operations |
| DiskWriteOps | Supported instance storage write operations |

CloudWatch alarms can detect excessive resource utilization and instance availability problems.

## EC2 Detailed Monitoring

EC2 basic monitoring generally provides metrics at five-minute intervals.

Supported detailed monitoring provides one-minute metric intervals for additional operational visibility.

Detailed monitoring can help identify performance changes more quickly.

Memory utilization and operating system filesystem usage are not included in the standard EC2 metrics by default.

The CloudWatch Agent can collect these additional measurements.

## CloudWatch Agent

```text
Amazon EC2
    ├── CPU and Network Metrics
    └── CloudWatch Agent
            ├── Memory Metrics
            ├── Filesystem Metrics
            └── Application Logs
                     ↓
                CloudWatch
```

The CloudWatch Agent collects additional operating system metrics and application logs from supported instances.

Common measurements include:

- Memory utilization
- Available filesystem space
- Swap utilization
- Process activity
- Application log files
- Operating system logs

The agent requires appropriate configuration, AWS connectivity, and IAM permissions.

## AWS Lambda Monitoring

```text
AWS Lambda
     ↓
CloudWatch Metrics and Logs
     ↓
CloudWatch Alarms
```

AWS Lambda publishes execution metrics and can generate application logs for operational monitoring.

Important Lambda metrics include:

| Metric | Purpose |
|---|---|
| Invocations | Number of function invocations |
| Errors | Function execution failures |
| Duration | Function execution time |
| Throttles | Invocation throttling |
| ConcurrentExecutions | Concurrent function executions |
| IteratorAge | Stream processing delay where applicable |

Monitoring Lambda metrics helps engineers identify execution failures, performance bottlenecks, and capacity-related problems.

## Lambda Error Rate

An application error rate can be calculated using CloudWatch metric math.

```text
Error Rate =
Lambda Errors / Lambda Invocations × 100
```

Example:

| Metric | Value |
|---|---|
| Invocations | 10,000 |
| Errors | 100 |
| Error Rate | 1% |

Error rate monitoring provides additional context compared with monitoring raw error counts alone.

The metric expression should account for periods with zero invocations.

Operational thresholds should be based on application reliability requirements.

## Application Load Balancer Monitoring

```text
Application Load Balancer
             ↓
      CloudWatch Metrics
             ↓
       CloudWatch Alarms
```

Application Load Balancer metrics provide visibility into application traffic and backend target health.

Important metrics include:

| Metric | Purpose |
|---|---|
| RequestCount | Incoming application requests |
| TargetResponseTime | Backend response latency |
| HealthyHostCount | Number of healthy targets |
| UnHealthyHostCount | Number of unhealthy targets |
| HTTPCode_ELB_5XX_Count | Load balancer-generated 5XX errors |
| HTTPCode_Target_5XX_Count | Backend-generated 5XX errors |
| ActiveConnectionCount | Active connections |
| TargetConnectionErrorCount | Failed backend connections |

Comparing load balancer-generated errors with backend-generated errors helps engineers identify the affected infrastructure layer.

## Amazon RDS Monitoring

```text
Amazon RDS
     ↓
CloudWatch Metrics
     ↓
Database Health Alarms
```

Amazon RDS publishes supported database infrastructure and performance metrics to CloudWatch.

Important database metrics include:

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
| ReplicaLag | Replication delay for supported replicas |

Metric availability depends on the selected database engine and deployment model.

Additional capabilities such as Enhanced Monitoring and CloudWatch Database Insights can provide deeper database performance visibility.

## CloudWatch Logs

```text
Applications and AWS Services
              ↓
      CloudWatch Log Groups
              ↓
         Log Streams
```

CloudWatch Logs collects and stores application logs and supported AWS service logs.

Application logs provide detailed information that complements numerical metrics.

Common log information includes:

- Request processing events
- Application exceptions
- Error messages
- Authentication events
- Dependency failures
- Database operation outcomes
- Execution details

Not every AWS service delivers its access logs directly to CloudWatch Logs.

For example, Application Load Balancer access logs are delivered to Amazon S3. An additional ingestion mechanism would be required to process those logs into CloudWatch Logs.

## Log Groups and Log Streams

```text
CloudWatch Logs
├── EC2 Application Log Group
│   ├── Instance A Log Stream
│   └── Instance B Log Stream
│
├── Lambda Log Group
│   ├── Execution Log Stream A
│   └── Execution Log Stream B
│
└── Database Log Group
    ├── Error Logs
    └── Supported Engine Logs
```

Log groups organize related log information.

Log streams contain sequences of log events from specific application or infrastructure sources.

Each log group's retention policy should reflect operational, security, and compliance requirements.

## Structured Application Logging

Structured logging improves the ability to search and analyze application events.

Example JSON log record:

```json
{
  "timestamp": "2026-01-01T12:00:00Z",
  "service": "payment-service",
  "environment": "production",
  "level": "ERROR",
  "requestId": "request-123",
  "message": "Database connection failed"
}
```

Structured log fields simplify filtering, aggregation, and correlation across multiple application components.

A consistent request identifier can help trace related activities across services.

## CloudWatch Metric Filters

```text
CloudWatch Logs
      ↓
Metric Filter
      ↓
Matching Log Event
      ↓
Custom CloudWatch Metric
```

Metric Filters identify specific patterns within incoming CloudWatch Logs events.

When a log event matches a configured filter pattern, CloudWatch publishes a corresponding metric value.

Metric Filters can detect:

- Application errors
- Failed authentication attempts
- Database connection failures
- Unauthorized access attempts
- Application timeout messages
- Payment processing failures
- Critical operational events

Metric Filters evaluate newly ingested log events and do not automatically process historical logs retroactively.

## Example Metric Filter

Example application log:

```json
{
  "level": "ERROR",
  "message": "Database connection failed"
}
```

Example JSON filter pattern:

```text
{ $.level = "ERROR" }
```

Example metric configuration:

| Setting | Example Value |
|---|---|
| Metric Namespace | Custom/Application |
| Metric Name | ApplicationErrorCount |
| Metric Value | 1 |
| Filter Pattern | JSON log level equals ERROR |

Each matching log event contributes a metric value of 1.

The resulting custom metric can be evaluated by a CloudWatch Alarm.

## Custom Application Metrics

```text
Application Logging
          ↓
CloudWatch Metric Filter
          ↓
Custom/Application Namespace
          ├── ApplicationErrorCount
          ├── FailedLoginCount
          └── DatabaseConnectionFailures
```

Custom metrics provide visibility into application-specific operational conditions.

Examples include:

- Failed order processing count
- Successful payment count
- Failed authentication count
- Database connection failure count
- Background processing duration
- Application queue processing rate

Other custom metrics can be published directly through CloudWatch APIs or supported Embedded Metric Format logging configurations.

High-cardinality dimensions should be used carefully because each unique dimension combination can create a separate custom metric.

## CloudWatch Alarms

```text
CloudWatch Metric
        ↓
Alarm Evaluation
        ↓
Configured Threshold
    ├── Within Threshold → OK
    └── Breached Threshold → ALARM
```

CloudWatch Alarms evaluate metric data over configured time periods.

An alarm can notify an operational team or initiate a supported automated action when its state changes.

Important alarm settings include:

- Metric name
- Resource dimensions
- Statistical aggregation
- Evaluation period
- Threshold
- Datapoints to alarm
- Missing data treatment
- Alarm actions

Alarm thresholds should be based on application measurements and operational requirements rather than arbitrary values.

## CloudWatch Alarm States

| State | Description |
|---|---|
| OK | The evaluated condition is not breaching the configured threshold |
| ALARM | The configured alarm condition has been met |
| INSUFFICIENT_DATA | CloudWatch does not have sufficient information to evaluate the condition |

Notifications can be configured for supported alarm state changes.

Operational teams should distinguish actual failures from missing monitoring data.

## Example Alarm Configurations

| Resource | Metric | Illustrative Alarm Condition |
|---|---|---|
| EC2 | CPUUtilization | Greater than 80% |
| EC2 | StatusCheckFailed | Greater than or equal to 1 |
| Lambda | Errors | Greater than 5 per evaluation period |
| Lambda | Throttles | Greater than an acceptable threshold |
| ALB | HealthyHostCount | Below required healthy capacity |
| ALB | TargetResponseTime | Above application latency objective |
| RDS | CPUUtilization | Greater than 80% |
| RDS | FreeStorageSpace | Below required storage capacity |
| Application | ApplicationErrorCount | Greater than 10 per evaluation period |

The values are illustrative rather than universal recommended thresholds.

Each alarm should define a suitable statistic, evaluation period, resource dimension, and notification policy.

## Alarm Evaluation Periods

```text
Metric Threshold: CPU Utilization > 80%

Period 1: 85% → Breaching
Period 2: 90% → Breaching
Period 3: 82% → Breaching

Result: Alarm condition satisfied
```

CloudWatch supports M-out-of-N alarm evaluation.

For example, an alarm can require three breaching data points out of five evaluation periods.

This helps reduce unnecessary alerts caused by brief infrastructure fluctuations.

The evaluation configuration should balance detection speed against false-positive alert frequency.

## Missing Data Treatment

CloudWatch Alarms support different approaches to missing metric data.

| Configuration | Behavior |
|---|---|
| breaching | Treat missing data as breaching |
| notBreaching | Treat missing data as non-breaching |
| ignore | Retain the current state where applicable |
| missing | Treat missing data as missing |

The appropriate configuration depends on the monitored workload.

For example, an error metric emitted only when failures occur may treat missing data differently from a heartbeat metric expected to arrive continuously.

Incorrect missing data treatment can generate false alarms or hide genuine failures.

## Composite Alarms

```text
High Error Rate Alarm ──────┐
                            ├──→ Composite Alarm
High Latency Alarm ─────────┘          ↓
                                  Amazon SNS
```

Composite alarms combine the states of multiple underlying alarms using logical conditions.

Example:

```text
ALARM(ApplicationErrorRate)
AND
ALARM(ApplicationLatency)
```

Composite alarms can reduce alert noise by combining related operational conditions.

They are useful when multiple infrastructure symptoms indicate a single application-level incident.

## Anomaly Detection

CloudWatch Anomaly Detection can identify unusual metric behavior based on historical patterns.

```text
Historical Metric Behavior
             ↓
Anomaly Detection Model
             ↓
Expected Metric Range
             ↓
Unexpected Deviation
             ↓
CloudWatch Alarm
```

Anomaly detection can complement static threshold monitoring.

Possible use cases include:

- Unexpected request volume changes
- Unusual application latency
- Sudden error rate increases
- Irregular resource consumption
- Abnormal database activity

Anomaly detection is an optional monitoring enhancement beyond the core architecture.

## Amazon SNS Notification Architecture

```text
CloudWatch Alarm
        ↓
Amazon SNS Topic
    ├── Email Subscription
    ├── HTTPS Subscription
    ├── SQS Subscription
    └── Lambda Subscription
```

Amazon SNS provides managed publish-subscribe messaging.

CloudWatch Alarms publish notifications to an authorized SNS topic.

SNS delivers messages to configured subscribers.

Supported notification destinations can include email, HTTPS endpoints, SQS queues, and Lambda functions.

Email subscriptions must be confirmed before notifications can be delivered.

## Alert Severity Classification

Operational alerts can be organized according to their impact.

| Severity | Example Condition | Operational Response |
|---|---|---|
| Informational | Scaling activity or recovery event | Review if required |
| Warning | Increasing CPU or storage utilization | Investigate potential issue |
| High | Elevated application error rate | Prompt investigation |
| Critical | Application unavailable or database failure | Immediate incident response |

Severity definitions should be aligned with the organization's incident management procedures.

Not every infrastructure metric threshold requires an emergency notification.

## Incident Notification Flow

```text
Infrastructure or Application Failure
                  ↓
CloudWatch Metric or Log Event
                  ↓
CloudWatch Alarm
                  ↓
Amazon SNS Notification
                  ↓
Operations Team Investigation
                  ↓
Remediation and Recovery
```

The monitoring architecture provides automated failure detection and notification.

Cloud engineers can use the related metrics and application logs to investigate the underlying problem.

Alert messages should provide useful information such as:

- Affected resource
- Alarm name
- Alarm state
- Evaluated metric
- Threshold condition
- AWS Region
- Operational severity

## Recovery Notifications

```text
Application Issue Resolved
            ↓
Metric Returns to Normal
            ↓
CloudWatch Alarm Changes to OK
            ↓
Amazon SNS Recovery Notification
```

CloudWatch Alarms can send notifications when the monitored condition returns to an acceptable state.

Recovery notifications help engineers verify that operational symptoms have improved.

An alarm returning to OK does not necessarily prove that the underlying incident has been fully resolved.

## CloudWatch Dashboards

```text
EC2 Metrics ─────────┐
Lambda Metrics ──────┤
ALB Metrics ─────────┼──→ CloudWatch Dashboard
RDS Metrics ─────────┤
Custom Metrics ──────┘
```

CloudWatch Dashboards provide centralized visualization of application and infrastructure metrics.

Dashboard widgets can display:

- CPU utilization
- Application request rates
- Error rates
- Backend response latency
- Database performance
- Resource availability
- Alarm states
- Custom application metrics

Dashboards provide a consolidated operational view without requiring engineers to navigate through individual service consoles.

## Dashboard Organization

| Dashboard Section | Information |
|---|---|
| Application Health | Request rates, latency, errors |
| Compute Infrastructure | EC2 CPU and instance health |
| Serverless Workloads | Lambda errors, duration, concurrency |
| Load Balancing | Healthy targets, response times, HTTP errors |
| Database Health | Connections, CPU, storage, latency |
| Operational Alarms | Current alarm states and critical conditions |

Dashboards should prioritize actionable measurements rather than displaying every available AWS metric.

## CloudWatch Logs Insights

CloudWatch Logs Insights provides interactive searching and analysis of supported CloudWatch log groups.

Example query:

```text
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 50
```

This query retrieves recent log events containing the specified error pattern.

Logs Insights can support:

- Error investigation
- Request correlation
- Application performance analysis
- Log aggregation
- Operational troubleshooting

Logs Insights queries are used for interactive investigation, while Metric Filters generate continuous metrics from matching incoming logs.

## Metrics, Logs, and Traces

| Observability Signal | Purpose | Example |
|---|---|---|
| Metrics | Measure system behavior | CPU utilization |
| Logs | Record detailed events | Database connection failure |
| Traces | Track distributed requests | API Gateway to Lambda to DynamoDB |

The architecture primarily focuses on metrics and logs.

AWS X-Ray or OpenTelemetry-based tracing can be introduced as an optional extension for distributed application observability.

These capabilities help engineers correlate application requests across multiple services.

## Service Level Monitoring

Operational monitoring can be aligned with application reliability objectives.

| Measurement | Description |
|---|---|
| SLI | Service Level Indicator measuring actual system behavior |
| SLO | Service Level Objective defining a desired reliability target |
| SLA | Service Level Agreement defining agreed service commitments |

Example application indicators include:

- Successful request percentage
- Application response latency
- Service availability
- Background job completion time

Alarms should prioritize conditions that affect users and application reliability, rather than relying exclusively on infrastructure utilization metrics.

## Identity and Access Management

```text
AWS IAM
    ├── Application Log Publishing Roles
    ├── CloudWatch Monitoring Roles
    ├── Alarm Management Roles
    └── Operations Team Read Access
```

AWS IAM provides controlled access to monitoring resources.

Example permission categories include:

| Identity | Example Permissions |
|---|---|
| Application Workload | Publish authorized application logs |
| CloudWatch Agent | Publish configured metrics and logs |
| Operations Team | Read metrics, logs, dashboards, and alarms |
| Monitoring Administrator | Manage authorized alarms and dashboards |
| Security Team | Investigate authorized security-related logs |

IAM permissions should be restricted to the resources and operations required by each identity.

SNS topic policies must also permit the configured CloudWatch alarm integration.

## Encryption and Log Protection

CloudWatch Logs and supported SNS configurations can use AWS KMS customer-managed encryption keys.

Recommended data protection controls include:

- Encryption at rest
- HTTPS communication
- Restricted encryption key permissions
- Controlled access to application logs
- Protected SNS topic policies
- Appropriate log retention
- Prevention of sensitive credential logging

Database passwords, AWS credentials, authentication tokens, and confidential customer information should not be included unnecessarily in logs or alert notifications.

## Centralized Multi-Account Monitoring

The architecture can be extended to monitor resources across multiple AWS accounts.

```text
Production Account ───┐
Development Account ──┼──→ Central Monitoring Account
Testing Account ──────┘              ↓
                              CloudWatch Dashboards
                                      ↓
                               Operations Team
```

CloudWatch cross-account observability supports centralized access to eligible telemetry from source accounts.

A dedicated monitoring account can help separate operational visibility from workload administration.

Cross-region dashboards can also provide consolidated metric visibility across multiple AWS Regions.

These capabilities require additional account linking and permission configuration.

## Scalability

The architecture uses managed AWS monitoring and notification services.

Monitoring capacity can grow as additional applications and infrastructure resources are introduced.

Scalability considerations include:

- CloudWatch metric ingestion quotas
- Log ingestion volume
- Metric Filter configurations
- Custom metric cardinality
- Alarm evaluation requirements
- Dashboard management
- SNS notification frequency
- Log retention requirements

Automated monitoring configuration through Infrastructure as Code can simplify the management of large cloud environments.

## High Availability

The architecture uses managed regional AWS services to provide reliable monitoring and alert delivery.

High availability is supported through:

- Managed CloudWatch infrastructure
- Managed SNS messaging infrastructure
- Independent metric collection
- Centralized application logging
- Automated metric evaluation
- Multiple operational notification channels where configured

For critical multi-region applications, regional monitoring and notifications should be configured independently or aggregated through an appropriate centralized monitoring strategy.

A monitoring system should not rely exclusively on the application it is responsible for monitoring.

## Monitoring System Reliability

The monitoring architecture itself must remain operational and observable.

Reliability controls include:

- Monitoring expected metric arrival
- Detecting missing application logs
- Monitoring SNS notification failures
- Testing alarm actions
- Confirming notification subscriptions
- Reviewing outdated alarm configurations
- Monitoring service quotas
- Validating CloudWatch Agent configurations

A failure in the monitoring infrastructure should be detectable through independent health checks or monitoring controls where necessary.

## Alert Fatigue Prevention

Excessive alerts can reduce operational response effectiveness.

Recommended alert management practices include:

- Configure meaningful operational thresholds.
- Use appropriate evaluation periods.
- Combine related conditions with composite alarms.
- Prioritize user-impacting application incidents.
- Separate warnings from critical alerts.
- Remove obsolete alarms.
- Review recurring false positives.
- Include useful investigation context in notifications.

Alerts should be actionable and assigned to the appropriate operational owners.

## Log Retention and Data Protection

Recommended configurations include:

- Appropriate CloudWatch Logs retention periods
- Long-term log archiving in S3 where required
- Protected monitoring infrastructure configurations
- Version-controlled dashboard definitions
- Version-controlled alarm definitions
- Restricted log deletion permissions
- Audit logging for monitoring configuration changes

Example retention configuration:

| Log Category | Illustrative Retention |
|---|---|
| Development Logs | 7 Days |
| Production Application Logs | 30 Days |
| Operational Security Logs | 90 Days |
| Compliance Audit Logs | According to business requirements |

Retention periods depend on operational requirements and applicable data protection policies.

CloudWatch Logs retention is not a substitute for a dedicated long-term archive when historical retention requirements exceed the operational logging strategy.

## Cost Optimization

- Configure appropriate CloudWatch Logs retention.
- Avoid unnecessary application debug logging.
- Reduce unnecessary custom metrics.
- Limit high-cardinality metric dimensions.
- Use suitable metric collection intervals.
- Configure detailed EC2 monitoring only where required.
- Optimize CloudWatch Logs Insights queries.
- Use composite alarms where operationally appropriate.
- Remove obsolete alarms and dashboards.
- Archive eligible historical logs to S3.
- Monitor CloudWatch and SNS usage through AWS Cost Explorer and AWS Budgets.

Monitoring costs depend on metric volume, log ingestion, storage, query activity, alarms, and notification usage.

Operational visibility should be balanced against monitoring infrastructure costs.

## Security Considerations

- Apply least-privilege IAM permissions.
- Restrict access to application and infrastructure logs.
- Protect CloudWatch and SNS configurations.
- Encrypt sensitive log information.
- Avoid logging passwords and authentication tokens.
- Restrict notification topic access.
- Protect monitoring administration permissions.
- Enable CloudTrail auditing for administrative changes.
- Monitor suspicious operational activity.
- Separate application monitoring and security monitoring permissions where required.
- Protect historical monitoring information from unauthorized deletion.

## Reliability Considerations

- Configure alarms for critical application dependencies.
- Monitor both infrastructure metrics and application errors.
- Use suitable alarm evaluation periods.
- Configure appropriate missing data treatment.
- Monitor notification delivery failures.
- Test alarm and notification integrations.
- Maintain consistent application log formats.
- Use custom metrics for important application operations.
- Monitor user-facing reliability indicators.
- Reduce unnecessary alert noise.
- Maintain centralized operational dashboards.
- Regularly review monitoring coverage.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | Centralized metrics, logs, dashboards, automated alerting |
| Security | IAM, encryption, protected logging and notification resources |
| Reliability | Automated failure detection, health monitoring, incident notifications |
| Performance Efficiency | Resource utilization monitoring and application performance analysis |
| Cost Optimization | Log retention, metric optimization, efficient monitoring configurations |
| Sustainability | Resource utilization visibility and identification of inefficient infrastructure |

## Key Design Decisions

- CloudWatch provides centralized infrastructure and application monitoring.
- EC2, Lambda, ALB, and RDS publish supported operational metrics.
- CloudWatch Logs stores application and supported infrastructure logs.
- Metric Filters convert matching log events into custom metrics.
- Custom metrics monitor application-specific failure conditions.
- CloudWatch Alarms evaluate standard and custom metrics.
- Alarm evaluation periods reduce unnecessary transient alerts.
- Amazon SNS delivers incident and recovery notifications.
- CloudWatch Dashboards provide consolidated operational visibility.
- Logs Insights supports interactive investigation.
- IAM provides controlled access to monitoring resources.
- Managed monitoring services reduce infrastructure maintenance.
- Monitoring configurations should reflect application reliability objectives.

## Architecture Benefits

- Centralized infrastructure monitoring
- Automated failure detection
- Application-specific monitoring
- Near-real-time operational visibility
- Automated incident notifications
- Centralized log analysis
- Infrastructure performance tracking
- Improved incident response
- Reduced manual monitoring
- Better resource utilization visibility
- Improved application reliability
- Scalable cloud operations monitoring

## Real-World Use Cases

- Enterprise cloud operations platforms
- Production application monitoring
- Serverless application observability
- Database performance monitoring
- Infrastructure availability monitoring
- DevOps operational dashboards
- Site Reliability Engineering platforms
- Cloud security event monitoring
- Multi-account AWS operations
- Automated incident detection
- High-availability application environments

## Design Scope

This architecture represents a high-level AWS reference design for centralized cloud monitoring and automated operational alerting.

Standard CloudWatch Metrics and custom metrics generated through Metric Filters can both be evaluated by CloudWatch Alarms.

CloudWatch Dashboards visualize operational information but do not independently process application traffic or perform incident remediation.

Application Load Balancer access logs require their supported S3 delivery path and additional ingestion if they must be analyzed through CloudWatch Logs.

Detailed CloudWatch Agent configurations, alarm thresholds, metric dimensions, SNS permissions, composite alarms, cross-account monitoring, anomaly detection, distributed tracing, and long-term log archival are recommended production considerations beyond the simplified architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
