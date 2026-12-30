# Asynchronous Job Processing System on AWS

## System Design Question

Design a scalable, reliable, and secure asynchronous job processing system on AWS that accepts job requests quickly, processes them in the background, tracks execution status, handles failures, and supports sudden increases in workload demand.

The architecture must separate job submission from job execution to prevent long-running processing operations from blocking application requests.

## Architecture

![Asynchronous Job Processing](./asynchronous-job-processing.png)

## Architecture Overview

This architecture uses Amazon API Gateway, AWS Lambda, Amazon SQS, and Amazon DynamoDB to provide a serverless asynchronous job processing platform.

Amazon API Gateway receives job requests and forwards them to the Job API Lambda function.

The Job API Lambda creates a job record in DynamoDB, publishes a processing message to Amazon SQS, and immediately returns a job identifier to the user after successful submission.

A separate Worker Lambda function retrieves queued messages and executes jobs asynchronously.

DynamoDB stores job status and execution results, while Amazon SNS provides completion notifications.

Messages that repeatedly fail processing are transferred to a Dead Letter Queue for investigation and recovery.

Amazon CloudWatch provides centralized monitoring, logging, and operational visibility.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon API Gateway | Job submission and status API |
| AWS Lambda | Job submission and background processing |
| Amazon SQS | Asynchronous job buffering |
| Amazon DynamoDB | Job records and processing status |
| Amazon SNS | Job completion notifications |
| SQS Dead Letter Queue | Failed job isolation |
| AWS IAM | Identity and permission management |
| Amazon CloudWatch | Monitoring, logging, and alerting |

## Application Request Flow

```text
User
  ↓
Amazon API Gateway
  ↓
Job API Lambda
  ├── DynamoDB (Create Job Record)
  └── Amazon SQS (Submit Job)
             ↓
        Worker Lambda
          ├── DynamoDB (Update Status)
          └── Amazon SNS (Notification)
```

The user submits a job through API Gateway.

The Job API Lambda validates the request, generates a unique job identifier, creates a job record, and publishes a processing message to SQS.

The user receives the job identifier without waiting for background processing to complete.

Worker Lambda processes queued jobs independently and updates their execution status.

## Job Submission Architecture

```text
User
  ↓
POST /jobs
  ↓
Amazon API Gateway
  ↓
Job API Lambda
  ├── Create Job Record
  ├── Set Initial Status
  ├── Publish SQS Message
  └── Return Job ID
```

The Job API Lambda handles job acceptance rather than executing the actual background task.

Its responsibilities include:

- Validating incoming requests
- Authorizing job submission
- Generating unique job identifiers
- Creating job records
- Storing job metadata
- Publishing processing messages
- Returning job submission responses

Separating submission from processing allows the API to respond quickly even when background jobs require significant processing time.

## REST API Operations

| HTTP Method | Endpoint | Operation |
|---|---|---|
| POST | /jobs | Submit a new job |
| GET | /jobs/{jobId} | Retrieve job status |
| GET | /jobs | Retrieve authorized job history |
| GET | /jobs/{jobId}/result | Retrieve completed job results |
| POST | /jobs/{jobId}/retry | Request an authorized job retry |

Example job submission request:

```json
{
  "jobType": "REPORT_GENERATION",
  "parameters": {
    "reportId": "report-123"
  }
}
```

Example response:

```json
{
  "jobId": "job-001",
  "status": "QUEUED",
  "message": "Job accepted for processing"
}
```

The API can return HTTP 202 Accepted to indicate that the request has been accepted but processing has not yet completed.

## Synchronous vs. Asynchronous Processing

| Feature | Synchronous Processing | Asynchronous Processing |
|---|---|---|
| API Response | Waits for processing | Returns after job acceptance |
| Execution | During the request | Background processing |
| Traffic Spikes | Directly affect backend | Buffered through queues |
| Processing Time | Limited by request timeout | Independent of API request |
| Failure Recovery | Client may need to retry | Queue-based retries |
| System Coupling | Higher | Lower |

This architecture uses asynchronous processing to improve responsiveness and workload isolation.

## Job Queue Architecture

```text
Job API Lambda
       ↓
   Amazon SQS
       ↓
Queued Processing Jobs
       ↓
Worker Lambda
```

Amazon SQS acts as a durable message buffer between job submission and background workers.

SQS provides:

- Asynchronous communication
- Message retention
- Independent producer and consumer scaling
- Visibility timeout
- Automatic retry support
- Dead Letter Queue integration

An SQS Standard Queue is suitable for workloads that do not require strict processing order.

SQS FIFO Queues can be considered when ordered processing or queue-level message deduplication is required.

## Job Message Structure

Example SQS job message:

```json
{
  "jobId": "job-001",
  "userId": "user-001",
  "jobType": "REPORT_GENERATION",
  "parameters": {
    "reportId": "report-123"
  },
  "createdAt": "2026-01-01T12:00:00Z"
}
```

The queue message contains the information required to identify and execute the job.

Large payloads should be stored in an external storage service such as Amazon S3, with only object references included in the SQS message.

This keeps messages lightweight and avoids unnecessary message size overhead.

## Background Worker Architecture

```text
Amazon SQS
     ↓
Worker Lambda
     ↓
Retrieve Job Information
     ↓
Update Status to PROCESSING
     ↓
Execute Background Task
     ↓
Store Result
     ↓
Update Status to COMPLETED
```

The Worker Lambda function performs actual job execution independently of the job submission API.

Worker responsibilities include:

- Reading and validating queue messages
- Retrieving job metadata
- Claiming jobs for processing
- Updating job status
- Executing business logic
- Storing processing results
- Handling processing failures
- Publishing completion notifications

Processing workers operate independently from the Job API Lambda function.

## Lambda Event Source Mapping

```text
Amazon SQS
     ↓
Lambda Event Source Mapping
     ↓
Worker Lambda Invocation
     ↓
Successful Processing
     ↓
Message Automatically Deleted
```

The Lambda service polls Amazon SQS through an event source mapping.

Messages can be delivered to Worker Lambda in batches.

Successfully processed messages are automatically removed from the queue.

Messages that fail processing become available again after their visibility timeout expires.

Partial batch responses can prevent successfully processed messages from being retried when another message in the same batch fails.

## Job Status Management

```text
Job API Lambda ──→ Amazon DynamoDB

Worker Lambda ───→ Amazon DynamoDB
```

Amazon DynamoDB provides centralized job status tracking.

The Job API Lambda creates job records, while the Worker Lambda updates processing state and results.

Example job table:

| Attribute | Purpose |
|---|---|
| jobId | Unique job identifier |
| userId | Job owner |
| jobType | Requested processing operation |
| status | Current processing state |
| createdAt | Job submission timestamp |
| startedAt | Processing start timestamp |
| completedAt | Processing completion timestamp |
| result | Processing result or result reference |
| errorMessage | Failure information |
| attemptCount | Number of processing attempts |

Example DynamoDB record:

```json
{
  "jobId": "job-001",
  "userId": "user-001",
  "jobType": "REPORT_GENERATION",
  "status": "COMPLETED",
  "createdAt": "2026-01-01T12:00:00Z",
  "completedAt": "2026-01-01T12:02:00Z",
  "result": {
    "reportId": "report-123"
  }
}
```

A secondary index can support efficient retrieval of jobs associated with a specific user.

Large processing results can be stored in S3, while DynamoDB stores their metadata and object references.

## Job Lifecycle

```text
SUBMITTED
    ↓
QUEUED
    ↓
PROCESSING
    ↓
COMPLETED
```

Possible additional job states include:

- RETRY_PENDING
- FAILED
- CANCELLED
- DLQ

These are application-defined states stored in DynamoDB.

Conditional updates can help prevent invalid status transitions and conflicting worker operations.

A terminal DLQ state requires a monitoring or consumer mechanism to update the corresponding job records.

## Job Status Retrieval

```text
User
  ↓
GET /jobs/{jobId}
  ↓
Amazon API Gateway
  ↓
Job API Lambda
  ↓
Amazon DynamoDB
  ↓
Return Current Job Status
```

After receiving a job identifier, users can retrieve the current processing status through the API.

Example response:

```json
{
  "jobId": "job-001",
  "status": "PROCESSING"
}
```

Once processing completes, the API can return the result or an authorized result reference.

The API must verify that the requesting user is authorized to access the specified job.

## Completion Notifications

```text
Worker Lambda
      ↓
Update Job Status
      ↓
Amazon SNS
      ↓
Configured Subscribers
```

Amazon SNS provides asynchronous notifications when background processing completes.

Notification examples include:

- Job completed successfully
- Job processing permanently failed
- Processing result available
- Operational failure alert

SNS can deliver notifications through supported channels such as email, HTTPS endpoints, or SQS subscriptions.

The application should avoid repeatedly notifying users about temporary processing failures that will be retried.

## Visibility Timeout

```text
Message Available in SQS
           ↓
Worker Receives Message
           ↓
Message Temporarily Hidden
           ↓
Job Successfully Processed
           ↓
Message Deleted
```

The visibility timeout temporarily prevents other consumers from receiving a message while it is being processed.

If the Worker Lambda fails before successful completion, the message becomes available again after the visibility timeout expires.

The timeout should accommodate Lambda execution duration, batching, and retry behavior.

Insufficient visibility timeouts can cause duplicate processing.

## Retry Mechanism

```text
Worker Lambda
      ↓
Processing Failure
      ↓
Message Remains in SQS
      ↓
Visibility Timeout Expires
      ↓
Job Processing Retried
```

Amazon SQS supports retrying failed processing operations.

Temporary failure examples include:

- DynamoDB throttling
- External service unavailability
- Network interruptions
- Lambda execution errors
- Dependency failures

The Worker Lambda should distinguish retryable errors from permanent failures where possible.

## Dead Letter Queue

```text
Amazon SQS Job Queue
         ↓
Repeated Processing Failures
         ↓
Maximum Receive Count Reached
         ↓
   Dead Letter Queue
```

The Dead Letter Queue isolates jobs that repeatedly fail processing.

A redrive policy defines when the source queue transfers failed messages to the DLQ.

Example configuration:

| Configuration | Example Value |
|---|---|
| Main Queue | Job Processing Queue |
| Dead Letter Queue | Job Processing DLQ |
| Maximum Receive Count | 5 |
| DLQ Retention Period | 14 Days |

These configurations are illustrative and should be adjusted according to job execution requirements.

The DLQ prevents repeatedly failing messages from remaining indefinitely in the normal processing workflow.

## Failed Job Recovery

```text
Dead Letter Queue
        ↓
Cloud Engineer Investigation
        ↓
Identify Root Cause
        ↓
Apply Remediation
        ↓
Redrive to Main Queue
        ↓
Worker Lambda Reprocesses Job
```

Failed jobs can be inspected and recovered after the underlying problem is resolved.

Recovery operations may include:

- Reviewing failed message contents
- Examining CloudWatch logs
- Checking IAM permissions
- Correcting application errors
- Restoring external dependencies
- Reviewing DynamoDB job records
- Redriving failed messages

The application should reconcile job status when a message is transferred to a DLQ or redriven for processing.

## Idempotent Job Processing

Amazon SQS Standard Queues provide at-least-once message delivery.

A message may therefore be delivered more than once.

```text
Incoming Job Message
          ↓
Check Job Status in DynamoDB
    ├── COMPLETED → Skip Processing
    └── Eligible Job → Claim and Process
```

Worker Lambda should implement idempotency to prevent duplicate job execution and duplicate application side effects.

DynamoDB conditional writes can help prevent multiple workers from claiming the same job simultaneously.

Important idempotency controls include:

- Unique job identifiers
- Conditional job status updates
- Processing leases or expiration timestamps
- Duplicate request detection
- Idempotent external service operations
- Duplicate notification handling

Checking job status alone is insufficient if multiple workers can read and update the same job concurrently.

## Reliable Job Submission

The Job API Lambda performs operations against two independent services:

```text
Job API Lambda
    ├── Create DynamoDB Job Record
    └── Publish SQS Message
```

A failure between these operations can leave a job record without a corresponding queue message.

For production environments, a transactional outbox pattern can improve submission reliability.

```text
Job API Lambda
       ↓
DynamoDB Transaction
    ├── Job Record
    └── Outbox Record
             ↓
       DynamoDB Streams
             ↓
       Event Publisher
             ↓
         Amazon SQS
```

The outbox record and job record are created in the same DynamoDB transaction.

A separate publisher delivers the job message to SQS and tracks publication status.

This approach reduces the risk of losing submitted jobs between database updates and message publication.

The transactional outbox pattern is an optional production extension beyond the simplified architecture diagram.

## Identity and Access Management

Separate IAM execution roles provide permission isolation between the submission and processing functions.

```text
Job API Lambda Execution Role
    ├── Create and Retrieve DynamoDB Records
    └── Send SQS Messages
```

```text
Worker Lambda Execution Role
    ├── Receive SQS Messages
    ├── Delete SQS Messages
    ├── Retrieve Queue Attributes
    ├── Update DynamoDB Records
    └── Publish SNS Notifications
```

### Example IAM Permissions

| Execution Role | Required Permissions |
|---|---|
| Job API Lambda | dynamodb:PutItem, dynamodb:GetItem |
| Job API Lambda | sqs:SendMessage |
| Worker Lambda | sqs:ReceiveMessage, sqs:DeleteMessage |
| Worker Lambda | sqs:GetQueueAttributes |
| Worker Lambda | dynamodb:GetItem, dynamodb:UpdateItem |
| Worker Lambda | sns:Publish |
| Both Functions | Required CloudWatch Logs permissions |

Permissions should be restricted to the specific queues, DynamoDB tables, SNS topics, and log groups required by each function.

## API Security

The public API should be protected through authentication and authorization.

Recommended production controls include:

- Amazon Cognito authorizers
- IAM-based API authorization where appropriate
- HTTPS communication
- API Gateway request validation
- API throttling
- User-level job ownership verification
- AWS WAF for applicable REST API endpoints

Users should only be able to submit, retrieve, cancel, or retry jobs for which they have appropriate authorization.

## Encryption

```text
AWS KMS
    ├── Amazon SQS
    ├── Amazon DynamoDB
    └── Amazon SNS
```

AWS KMS can provide customer-managed encryption keys for supported storage and messaging services.

Data protection includes:

- Encryption of queue messages
- DynamoDB encryption at rest
- SNS topic encryption where required
- HTTPS communication
- Restricted KMS key access

Sensitive job parameters should not be unnecessarily exposed in messages, logs, or notifications.

## Scalability

```text
10,000 Job Requests
         ↓
    API Gateway
         ↓
    Job API Lambda
         ↓
      Amazon SQS
         ↓
  Queued Background Jobs
         ↓
Concurrent Worker Lambda Executions
```

Job submission and background processing scale independently.

Amazon SQS buffers large numbers of jobs when worker capacity is temporarily insufficient.

Lambda event source mappings increase worker processing concurrency according to queue activity and configured limits.

Important scaling considerations include:

- API Gateway throttling
- Lambda concurrency quotas
- Worker maximum concurrency
- SQS batch size
- Queue message age
- Job execution duration
- DynamoDB capacity
- Downstream service limitations

Reserved concurrency and event source mapping maximum concurrency can help prevent background processing from affecting other workloads.

## Long-Running Job Processing

AWS Lambda supports execution durations of up to 15 minutes per invocation.

Jobs that exceed Lambda's execution limits may require alternative processing services.

| Service | Suitable Workload |
|---|---|
| AWS Lambda | Short-duration background jobs |
| Amazon ECS / Fargate | Longer-running containerized jobs |
| AWS Batch | Large-scale computational jobs |
| AWS Step Functions | Multi-stage workflow orchestration |

The asynchronous submission and queueing architecture can remain while the worker implementation changes according to processing requirements.

## High Availability

The architecture uses managed AWS regional services without requiring manually managed application servers.

High availability is supported through:

- Managed API Gateway infrastructure
- Distributed Lambda execution infrastructure
- Durable SQS message storage
- Multi-AZ DynamoDB replication
- Managed SNS infrastructure
- Queue-based failure recovery

Temporary worker failures do not necessarily prevent users from submitting new jobs because job execution is separated from the submission API.

## Monitoring and Observability

Amazon CloudWatch provides centralized operational monitoring for the complete architecture.

```text
API Gateway ────────┐
Job API Lambda ─────┤
Amazon SQS ─────────┤
Worker Lambda ──────┼──→ Amazon CloudWatch
Amazon DynamoDB ────┤          ↓
Dead Letter Queue ──┘    CloudWatch Alarms
                                ↓
                            Amazon SNS
                                ↓
                           Operations Team
```

Important monitoring metrics include:

| Service | Metrics |
|---|---|
| API Gateway | Count, Latency |
| API Gateway | 4XXError, 5XXError |
| Job API Lambda | Invocations, Errors, Duration |
| Worker Lambda | Errors, Duration, Throttles |
| AWS Lambda | ConcurrentExecutions |
| Amazon SQS | ApproximateNumberOfMessagesVisible |
| Amazon SQS | ApproximateAgeOfOldestMessage |
| Amazon DynamoDB | ReadThrottleEvents, WriteThrottleEvents |
| Dead Letter Queue | ApproximateNumberOfMessagesVisible |
| Amazon SNS | NumberOfNotificationsFailed |

CloudWatch alarms can notify the operations team when processing queues grow, messages remain unprocessed for extended periods, or failed jobs accumulate.

## Application Logging

```text
Job API Lambda ──┐
                 ├──→ CloudWatch Logs
Worker Lambda ───┘
```

Application logs provide visibility into job submission and execution.

Useful logging information includes:

- Job identifier
- Job submission timestamp
- Processing start and completion times
- Execution duration
- Job status transitions
- Processing attempts
- Application errors
- Notification outcomes

A consistent job identifier should be included in logs to correlate requests across the submission and worker functions.

Sensitive job parameters should not be included in application logs.

## Backup and Disaster Recovery

Recommended data protection configurations include:

- DynamoDB point-in-time recovery
- On-demand DynamoDB backups
- Version-controlled Lambda source code
- Infrastructure as Code
- Appropriate SQS message retention
- Periodic recovery testing

Job records can help reconstruct processing requests when required.

SQS queues and Dead Letter Queues have limited message retention and should not be considered permanent backup storage.

For regional disaster recovery, additional database replication, regional deployments, and job recovery procedures would be necessary.

## Cost Optimization

- Use serverless compute instead of continuously running workers.
- Optimize Lambda memory and execution duration.
- Configure efficient SQS batch sizes.
- Enable partial batch responses.
- Select suitable DynamoDB capacity modes.
- Avoid unnecessary database scans.
- Reduce unnecessary retry attempts.
- Configure job record retention with DynamoDB TTL where appropriate.
- Store large results in cost-efficient object storage.
- Configure CloudWatch log retention.
- Monitor spending using AWS Budgets and Cost Explorer.

Asynchronous processing allows infrastructure to consume resources according to actual job demand.

## Security Considerations

- Authenticate and authorize job submission requests.
- Validate job parameters.
- Enforce user-level job ownership.
- Apply separate least-privilege IAM execution roles.
- Restrict SQS queue access.
- Encrypt queue messages and database records.
- Require HTTPS communication.
- Protect sensitive job parameters.
- Apply API request throttling.
- Restrict SNS topic permissions.
- Avoid logging credentials or confidential data.
- Monitor unusual job submission patterns.

## Reliability Considerations

- Separate job submission from job execution.
- Use durable message buffering.
- Configure appropriate visibility timeouts.
- Implement idempotent processing.
- Use conditional job status updates.
- Configure Dead Letter Queues.
- Enable partial batch responses.
- Implement reliable job publication mechanisms.
- Monitor queue depth and message age.
- Control worker concurrency.
- Test failed job recovery and redrive workflows.
- Maintain automated database backups.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | CloudWatch monitoring, structured logging, job tracking |
| Security | IAM, API authorization, encryption, ownership validation |
| Reliability | SQS buffering, retries, idempotency, Dead Letter Queues |
| Performance Efficiency | Asynchronous processing and independent scaling |
| Cost Optimization | Serverless compute, batching, efficient storage |
| Sustainability | Demand-based execution and reduced idle infrastructure |

## Key Design Decisions

- API Gateway provides a centralized job submission endpoint.
- Job API Lambda handles submission instead of long-running processing.
- DynamoDB stores job records and execution status.
- Amazon SQS separates job submission from job execution.
- Worker Lambda processes jobs asynchronously.
- Separate Lambda functions support independent scaling.
- Separate IAM roles enforce permission isolation.
- SNS provides completion notifications.
- Dead Letter Queues isolate repeatedly failed jobs.
- Idempotency prevents duplicate processing.
- CloudWatch provides centralized operational visibility.

## Architecture Benefits

- Fast API responses
- Asynchronous background processing
- Independent component scaling
- Reliable workload buffering
- Automatic processing retries
- Failed job isolation
- Centralized job status tracking
- Reduced application coupling
- Reduced infrastructure maintenance
- Cost-efficient serverless execution
- Improved operational reliability

## Real-World Use Cases

- Automated report generation
- Background document processing
- Image and media processing
- Email notification systems
- Data import and export operations
- Batch payment processing
- Search index updates
- Machine learning preprocessing
- Asynchronous application workflows
- Automated cloud infrastructure operations

## Design Scope

This architecture represents a high-level AWS reference design for serverless asynchronous job processing.

The intended processing flow connects the Job API Lambda directly to DynamoDB and Amazon SQS. The Worker Lambda consumes messages through an SQS event source mapping and updates the same logical DynamoDB job table.

The SQS Dead Letter Queue is associated with the source processing queue through a redrive policy.

CloudWatch provides monitoring and logging rather than participating in the job execution path.

Authentication, transactional outbox processing, idempotency controls, advanced notification handling, and disaster recovery are recommended production extensions beyond the simplified architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
