# Event-Driven File Processing System on AWS

## System Design Question

Design a scalable, reliable, and serverless event-driven file processing system on AWS that automatically processes files uploaded to Amazon S3.

The architecture must support asynchronous processing, message buffering, automatic retries, failure isolation, processing status tracking, notifications, and centralized monitoring.

## Architecture

![Event-Driven File Processing](./event-driven-file-processing.png)

## Architecture Overview

This architecture uses Amazon S3, Amazon SQS, and AWS Lambda to provide an automated and asynchronous file processing pipeline.

Amazon S3 stores uploaded files and generates event notifications when new objects are created.

Amazon SQS receives these events and acts as a buffer between file storage and backend processing.

AWS Lambda retrieves messages through an SQS event source mapping, accesses the corresponding S3 objects, and performs file processing operations.

Amazon DynamoDB stores processing results and metadata, while Amazon SNS provides processing notifications.

Messages that repeatedly fail processing are transferred to a Dead Letter Queue for investigation and recovery.

Amazon CloudWatch provides centralized monitoring, logging, and operational visibility.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon S3 | File storage and event generation |
| Amazon SQS | Asynchronous message buffering |
| AWS Lambda | Serverless file processing |
| Amazon DynamoDB | Processing metadata and results storage |
| Amazon SNS | Processing notifications |
| SQS Dead Letter Queue | Failed message isolation |
| AWS IAM | Secure resource access and permissions |
| Amazon CloudWatch | Monitoring, logging, and alerting |

## Event Processing Flow

```text
User
  ↓
Amazon S3
  ↓
ObjectCreated Event
  ↓
Amazon SQS
  ↓
AWS Lambda
  ├── Amazon S3 (Retrieve File)
  ├── Amazon DynamoDB (Store Results)
  └── Amazon SNS (Notification)
```

The user uploads a file to Amazon S3.

S3 generates an ObjectCreated event and sends the event notification to Amazon SQS.

Lambda retrieves queued messages through an event source mapping and processes the corresponding S3 objects.

Processing results are stored in DynamoDB, and notifications can be published through Amazon SNS.

Successfully processed messages are automatically removed from the queue by the Lambda event source mapping.

## File Storage

```text
Amazon S3 Bucket
├── uploads/
│   ├── document.pdf
│   ├── image.png
│   └── data.csv
└── processed/
    ├── processed-document.json
    └── processed-image.png
```

Amazon S3 provides durable and scalable storage for uploaded files.

The bucket stores original files independently of the processing infrastructure.

Possible file types include:

- Documents
- Images
- CSV files
- JSON files
- Application logs
- Data exports

Processed files can optionally be stored in a separate bucket or a dedicated output prefix.

Event filters should prevent processed output files from recursively triggering the processing pipeline.

## S3 Event Notifications

```text
New Object Uploaded
         ↓
S3 ObjectCreated Event
         ↓
Amazon SQS
```

Amazon S3 automatically generates event notifications when configured object operations occur.

Supported object creation events include:

- ObjectCreated:Put
- ObjectCreated:Post
- ObjectCreated:Copy
- ObjectCreated:CompleteMultipartUpload

The event notification contains information about the uploaded object, including its bucket name and object key.

The actual file contents are not transferred through the SQS message.

S3 event notifications can be filtered using object key prefixes and suffixes.

## Asynchronous Message Processing

```text
Amazon S3
    ↓
Amazon SQS
    ↓
AWS Lambda
```

Amazon SQS separates file ingestion from backend processing.

Files can continue arriving even when processing workers are temporarily unavailable or operating at maximum capacity.

SQS provides:

- Durable message buffering
- Asynchronous communication
- Independent producer and consumer scaling
- Message retention
- Visibility timeout
- Automatic retry support
- Dead Letter Queue integration

An SQS Standard Queue is suitable for this architecture because direct S3 event notifications support Standard Queues rather than FIFO queues.

## Message Structure

An S3 event notification contains information required to identify the uploaded object.

Example simplified event:

```json
{
  "Records": [
    {
      "eventName": "ObjectCreated:Put",
      "s3": {
        "bucket": {
          "name": "file-processing-bucket"
        },
        "object": {
          "key": "uploads/document.pdf",
          "size": 1048576
        }
      }
    }
  ]
}
```

Lambda reads the bucket name and object key from the notification and retrieves the corresponding file from S3.

The Lambda event source mapping wraps S3 event notifications inside SQS message records.

Application logic must extract and parse each SQS message body before processing the S3 event.

## Serverless Processing Layer

```text
SQS Message
     ↓
AWS Lambda
     ↓
Retrieve File from Amazon S3
     ↓
Validate and Process File
     ↓
Store Processing Results
     ↓
Publish Notification
```

AWS Lambda performs file processing without requiring traditional application servers.

Processing responsibilities include:

- Parsing event notifications
- Retrieving uploaded objects
- Validating file contents
- Extracting metadata
- Transforming data
- Generating processing results
- Updating processing status
- Handling application errors
- Publishing notifications

Lambda is suitable for processing tasks that fit within its execution duration, memory, and temporary storage limits.

Long-running or computationally intensive file processing may require services such as AWS Batch, Amazon ECS, or AWS Step Functions.

## Lambda Event Source Mapping

```text
Amazon SQS
     ↓
Lambda Event Source Mapping
     ↓
Lambda Invocation
     ↓
Successful Processing
     ↓
Message Automatically Deleted
```

The Lambda service polls the SQS queue through an event source mapping.

Messages can be delivered to Lambda in batches.

When processing completes successfully, the Lambda service deletes the corresponding messages from SQS.

If processing fails, messages can become visible again and be retried.

Configuring partial batch responses allows successful messages to be acknowledged without unnecessarily retrying other successfully processed messages when one message in a batch fails.

## Processing Metadata

```text
AWS Lambda
     ↓
Amazon DynamoDB
```

Amazon DynamoDB stores processing metadata, results, and job status information.

Example data model:

| Attribute | Purpose |
|---|---|
| fileId | Unique processing identifier |
| bucketName | Source S3 bucket |
| objectKey | Uploaded object location |
| objectVersion | S3 object version where available |
| status | Current processing state |
| fileSize | Uploaded file size |
| createdAt | Processing creation timestamp |
| processedAt | Processing completion timestamp |
| errorMessage | Processing failure information |

Example DynamoDB record:

```json
{
  "fileId": "file-123",
  "bucketName": "file-processing-bucket",
  "objectKey": "uploads/document.pdf",
  "status": "COMPLETED",
  "fileSize": 1048576,
  "processedAt": "2026-01-01T12:00:00Z"
}
```

Large processing outputs should remain in S3, while DynamoDB stores their metadata and object references.

## Processing Lifecycle

```text
UPLOADED
    ↓
QUEUED
    ↓
PROCESSING
    ↓
COMPLETED
```

Possible failure states include:

- RETRY_PENDING
- PROCESSING_FAILED
- DLQ
- CANCELLED

These are application-defined processing states rather than native SQS message states.

The application can record relevant state transitions in DynamoDB to provide operational visibility.

Some states, such as final DLQ arrival, require additional monitoring or a dedicated DLQ consumer to update the database reliably.

## Processing Notifications

```text
AWS Lambda
     ↓
Amazon SNS
     ↓
Configured Subscribers
```

Amazon SNS provides asynchronous notifications after file processing completes.

Notifications can include:

- Successful processing
- Processing results
- Processing errors
- Invalid file detection
- Operational alerts

SNS can deliver notifications to supported subscribers such as email addresses, SQS queues, or HTTPS endpoints.

For terminal processing failures, a dedicated DLQ monitoring or notification mechanism should be configured.

Failure notifications should distinguish temporary retryable errors from permanent failures to avoid unnecessary alerts.

## Visibility Timeout

```text
SQS Message Available
         ↓
Lambda Receives Message
         ↓
Message Temporarily Hidden
         ↓
Successful Processing → Message Deleted
```

The visibility timeout temporarily hides received messages from other consumers while processing takes place.

If processing fails and the message is not deleted, it becomes available again after the visibility timeout expires.

The visibility timeout must be long enough to accommodate Lambda execution, batching, and retry behavior.

An insufficient visibility timeout can result in unnecessary duplicate processing.

## Retry Mechanism

```text
SQS Message
     ↓
Lambda Processing
     ↓
Processing Failure
     ↓
Visibility Timeout Expires
     ↓
Message Available Again
     ↓
Retry Processing
```

Temporary processing failures can be retried without requiring the user to upload the original file again.

Examples of retryable failures include:

- Temporary S3 access failures
- DynamoDB throttling
- Lambda execution errors
- Temporary dependency failures
- Network interruptions

Permanent failures should be identified where possible to avoid unnecessary processing attempts.

## Dead Letter Queue

```text
Amazon SQS Processing Queue
             ↓
Repeated Processing Failures
             ↓
Maximum Receive Count Reached
             ↓
       Dead Letter Queue
```

A Dead Letter Queue isolates messages that repeatedly fail processing.

The source queue uses a redrive policy to define the maximum receive count before transferring a message to the DLQ.

Example configuration:

| Configuration | Example Value |
|---|---|
| Source Queue | File Processing Queue |
| Dead Letter Queue | File Processing DLQ |
| Maximum Receive Count | 5 |
| DLQ Retention | 14 Days |

These values are illustrative and should be adjusted according to workload requirements.

The DLQ preserves failed event messages for investigation, while the original files remain stored in S3 as long as their retention policies allow.

## Failed Message Recovery

```text
Dead Letter Queue
        ↓
Investigate Failed Message
        ↓
Identify and Fix Root Cause
        ↓
Redrive to Processing Queue
        ↓
Lambda Reprocesses File
```

Cloud engineers can investigate failed messages and identify the underlying processing problem.

Recovery activities may include:

- Inspecting the original event
- Reviewing Lambda logs
- Verifying S3 object availability
- Checking IAM permissions
- Correcting application logic
- Resolving dependency failures
- Redriving messages after remediation

Messages should not be automatically redriven repeatedly without addressing the underlying failure.

## Idempotent Processing

Amazon SQS Standard Queues and S3 event notifications provide at-least-once delivery behavior.

The same event may therefore be processed more than once.

```text
Incoming Processing Event
           ↓
Check Processing Identifier
     ├── Already Completed → Skip
     └── New Event → Process File
```

Lambda functions should implement idempotency to prevent duplicate processing and duplicate application records.

DynamoDB conditional writes can help establish a processing record and prevent conflicting operations.

A processing identifier can incorporate:

- S3 bucket name
- Object key
- S3 version ID where available
- Event sequencer or another stable event identifier

Processing logic should also account for interrupted processing and expired processing locks.

Notification delivery should be designed to tolerate duplicate publication where necessary.

## Event Ordering

S3 events and SQS Standard messages do not guarantee strict processing order.

Multiple events relating to the same object may arrive out of sequence.

Applications requiring ordered processing should compare appropriate object versions or event sequencer values.

If strict queue ordering is required, an alternative architecture can use Amazon EventBridge to route S3 events to an SQS FIFO queue with suitable grouping and deduplication logic.

## Identity and Access Management

```text
AWS Lambda
    ↓
IAM Execution Role
    ├── Read S3 Objects
    ├── Receive and Delete SQS Messages
    ├── Write DynamoDB Records
    ├── Publish SNS Notifications
    └── Write CloudWatch Logs
```

AWS IAM controls Lambda's access to application resources.

Example required permissions include:

| AWS Service | Example Permissions |
|---|---|
| Amazon S3 | s3:GetObject |
| Amazon SQS | sqs:ReceiveMessage |
| Amazon SQS | sqs:DeleteMessage |
| Amazon SQS | sqs:GetQueueAttributes |
| Amazon DynamoDB | dynamodb:PutItem, dynamodb:UpdateItem |
| Amazon SNS | sns:Publish |
| CloudWatch Logs | logs:CreateLogStream, logs:PutLogEvents |

Permissions should be restricted to the designated bucket, queue, DynamoDB table, SNS topic, and log group.

The Lambda event source mapping uses the execution role to access the SQS queue.

## SQS Queue Policy

```text
Amazon S3 Bucket
        ↓
Authorized SendMessage Operation
        ↓
Amazon SQS Queue
```

The SQS resource policy must allow Amazon S3 to publish event notifications to the queue.

The policy should restrict access using:

- Authorized S3 bucket ARN
- Expected AWS account
- Required SQS actions
- AWS service principal restrictions

This prevents unauthorized resources from publishing messages to the processing queue.

## Scalability

```text
10,000 File Uploads
         ↓
     Amazon S3
         ↓
     Amazon SQS
         ↓
Buffered Processing Jobs
         ↓
Concurrent Lambda Executions
         ↓
Independent File Processing
```

Amazon SQS buffers incoming processing jobs when many files are uploaded simultaneously.

Lambda event source mappings scale processing concurrency according to queue activity and configured limits.

Scalability considerations include:

- Lambda concurrency quotas
- Event source mapping maximum concurrency
- SQS batch size
- SQS message age
- Lambda execution duration
- DynamoDB capacity
- Downstream service quotas

Concurrency controls can prevent processing workers from overwhelming DynamoDB or other dependencies.

## High Availability

The architecture uses managed AWS regional services without requiring traditional application servers.

High availability is supported through:

- Durable S3 Standard storage
- Managed SQS infrastructure
- Distributed Lambda execution
- Multi-AZ DynamoDB replication
- Managed SNS infrastructure
- Automatic message retries
- Dead Letter Queue isolation

Temporary processing disruptions do not necessarily prevent new files from being uploaded because storage and processing are decoupled.

## Encryption

```text
AWS KMS
    ├── Amazon S3
    ├── Amazon SQS
    ├── Amazon DynamoDB
    └── Amazon SNS
```

AWS KMS can provide customer-managed encryption keys for supported storage and messaging services.

Recommended encryption controls include:

- S3 server-side encryption
- SQS message encryption
- DynamoDB encryption at rest
- SNS topic encryption where required
- HTTPS communication
- Restricted encryption key policies

When customer-managed KMS keys are used, the relevant service integrations and IAM roles must have the required key permissions.

## Monitoring and Observability

Amazon CloudWatch provides centralized operational monitoring.

```text
Amazon SQS ─────────┐
AWS Lambda ─────────┤
Amazon DynamoDB ────┼──→ Amazon CloudWatch
Amazon SNS ─────────┤          ↓
Dead Letter Queue ──┘    CloudWatch Alarms
                                ↓
                            Amazon SNS
                                ↓
                           Operations Team
```

Important monitoring metrics include:

| Service | Metrics |
|---|---|
| Amazon SQS | ApproximateNumberOfMessagesVisible |
| Amazon SQS | ApproximateNumberOfMessagesNotVisible |
| Amazon SQS | ApproximateAgeOfOldestMessage |
| AWS Lambda | Invocations, Errors |
| AWS Lambda | Duration, Throttles |
| AWS Lambda | ConcurrentExecutions |
| Amazon DynamoDB | ConsumedWriteCapacityUnits |
| Amazon DynamoDB | WriteThrottleEvents |
| Amazon SNS | NumberOfMessagesPublished |
| Amazon SNS | NumberOfNotificationsFailed |
| Dead Letter Queue | ApproximateNumberOfMessagesVisible |

CloudWatch alarms can notify the operations team when queue depth increases, processing errors occur, or failed messages accumulate in the DLQ.

## Application Logging

```text
Lambda Processing Events
          ↓
     CloudWatch Logs
          ↓
     Operational Analysis
```

Useful application logs include:

- Processing identifiers
- Source bucket and object key
- Processing start and completion times
- Processing duration
- Validation outcomes
- Database operation results
- Processing errors
- Retry information

Sensitive file contents, credentials, and confidential application data should not be included in logs.

## Backup and Disaster Recovery

Recommended data protection configurations include:

- Enable S3 Versioning.
- Configure appropriate S3 lifecycle policies.
- Enable DynamoDB point-in-time recovery.
- Maintain Lambda source code in version control.
- Store infrastructure configurations using infrastructure as code.
- Configure queue message retention according to recovery requirements.
- Test replay and recovery procedures.

SQS and DLQ messages have limited retention periods and should not be treated as permanent backups.

The original S3 objects provide a durable source from which processing jobs can be reconstructed when appropriate.

## Cost Optimization

- Use event-driven processing instead of continuously running servers.
- Configure suitable Lambda memory and timeout values.
- Process SQS messages in efficient batches.
- Use partial batch responses to reduce unnecessary retries.
- Select appropriate DynamoDB capacity modes.
- Store large processing outputs in S3.
- Configure S3 lifecycle policies.
- Set appropriate CloudWatch log retention.
- Avoid recursive S3 event triggers.
- Investigate repeated processing failures promptly.
- Monitor spending using AWS Budgets and Cost Explorer.

The architecture uses usage-based managed services, reducing the need to maintain idle application infrastructure.

## Security Considerations

- Keep uploaded files private in S3.
- Enable S3 Block Public Access.
- Apply least-privilege Lambda execution roles.
- Restrict SQS queue policies to authorized producers.
- Encrypt stored objects and queue messages.
- Validate uploaded file contents.
- Quarantine untrusted files where appropriate.
- Protect DynamoDB metadata from unauthorized access.
- Restrict SNS topic permissions.
- Avoid exposing sensitive information in notifications.
- Enable appropriate audit logging.
- Monitor unusual processing activity.

## Reliability Considerations

- Use SQS to decouple file uploads from processing.
- Configure appropriate message visibility timeouts.
- Implement idempotent Lambda processing.
- Enable partial batch failure responses.
- Configure Dead Letter Queues.
- Monitor queue depth and message age.
- Protect downstream resources through concurrency limits.
- Avoid recursive S3 processing events.
- Handle duplicate and out-of-order events.
- Retain original uploaded files according to recovery requirements.
- Test failed message recovery and redrive procedures.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | CloudWatch monitoring, structured logging, DLQ investigation |
| Security | IAM, private S3 storage, queue policies, encryption |
| Reliability | SQS buffering, retries, idempotency, Dead Letter Queues |
| Performance Efficiency | Asynchronous processing, Lambda scaling, batching |
| Cost Optimization | Serverless execution, efficient database operations, lifecycle policies |
| Sustainability | Event-driven resource utilization and reduced idle infrastructure |

## Key Design Decisions

- Amazon S3 provides durable file storage and event generation.
- Amazon SQS separates file ingestion from backend processing.
- Asynchronous processing prevents upload operations from depending on worker availability.
- AWS Lambda provides scalable serverless file processing.
- Lambda event source mappings manage queue polling and message acknowledgement.
- DynamoDB stores processing results and metadata.
- SNS provides asynchronous notifications.
- Dead Letter Queues isolate repeatedly failed messages.
- Idempotency prevents duplicate processing.
- IAM provides controlled access to AWS resources.
- CloudWatch provides centralized operational visibility.
- Original files remain available for reprocessing according to storage retention policies.

## Architecture Benefits

- Fully managed serverless infrastructure
- Automated file processing
- Asynchronous communication
- Independent component scaling
- Reliable message buffering
- Automatic processing retries
- Failed message isolation
- Reduced infrastructure maintenance
- Processing status visibility
- Secure resource access
- Cost-efficient event-driven execution

## Real-World Use Cases

- Document processing systems
- Image resizing pipelines
- Automated file validation
- CSV and JSON data processing
- Application log processing
- Metadata extraction
- File format conversion
- Invoice processing
- Security file scanning
- Automated data ingestion pipelines

## Design Scope

This architecture represents a high-level AWS reference design for asynchronous event-driven file processing.

Amazon SQS stores event notifications rather than complete uploaded files. AWS Lambda retrieves file contents directly from Amazon S3 during processing.

The Lambda service polls the SQS queue through an event source mapping, while CloudWatch receives operational metrics and logs without participating in the processing workflow.

Additional services and configurations such as customer-managed KMS keys, post-upload security scanning, partial batch responses, backup policies, idempotency controls, and automated DLQ alerting are recommended production considerations.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
