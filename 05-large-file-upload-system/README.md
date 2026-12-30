# Large File Upload System on AWS

## System Design Question

Design a secure, scalable, and serverless file upload architecture on AWS that allows authenticated users to upload very large files directly to Amazon S3 without transferring file contents through API Gateway or AWS Lambda.

The architecture must support temporary upload authorization, private object storage, multipart uploads, failure recovery, and operational monitoring.

## Architecture

![Large File Upload System](./large-file-upload-system.png)

## Architecture Overview

This architecture uses Amazon S3 presigned URLs to enable secure and direct file uploads from authenticated users.

Amazon Cognito provides user authentication and issues authentication tokens.

Amazon API Gateway receives upload authorization requests and validates user identity through a Cognito authorizer.

AWS Lambda generates temporary presigned URLs using its IAM execution role.

Users receive the presigned URLs and upload files directly to the private S3 bucket, eliminating the need to transfer large files through backend application services.

Amazon S3 Multipart Upload supports efficient large file transfers, while Amazon CloudWatch provides centralized monitoring and logging.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon Cognito | User authentication and token management |
| Amazon API Gateway | Upload authorization API |
| AWS Lambda | Presigned URL generation and authorization logic |
| Amazon S3 | Scalable object storage |
| AWS IAM | Secure resource access and permissions |
| Amazon CloudWatch | Monitoring and logging |
| S3 Presigned URL | Temporary object upload authorization |
| S3 Multipart Upload | Efficient large file transfers |

## Application Request Flow

```text
User
  ↓
Amazon Cognito
  ↓
Authentication Token
  ↓
Amazon API Gateway
  ↓
AWS Lambda ← IAM Execution Role
  ↓
Generate Presigned URL
  ↓
Return URL to User
  ↓
User Uploads Directly to Amazon S3
```

The user authenticates through Amazon Cognito and requests upload authorization through API Gateway.

API Gateway validates the authentication token and invokes Lambda.

Lambda generates a presigned URL for an authorized S3 object location.

The user receives the URL and uploads the file directly to Amazon S3.

The actual file contents do not pass through API Gateway or Lambda.

## User Authentication

```text
User
  ↓
Amazon Cognito User Pool
  ↓
Authentication Tokens
```

Amazon Cognito provides managed user authentication.

Authentication capabilities include:

- User registration
- User sign-in
- Password management
- Multi-factor authentication
- JWT token generation
- Token expiration
- Token refresh

Authenticated users include a valid token when requesting upload authorization.

## API Gateway Architecture

```text
Authenticated User
         ↓
Amazon API Gateway
         ↓
Cognito Authorizer
         ↓
AWS Lambda
```

API Gateway provides an authorized endpoint for requesting temporary upload URLs.

Its responsibilities include:

- Accepting upload authorization requests
- Validating authentication tokens
- Rejecting unauthorized requests
- Validating request structure
- Applying API throttling
- Invoking Lambda
- Returning upload authorization responses

API Gateway handles only small upload-related requests rather than actual file contents.

## Upload API

Example endpoint:

```http
POST /uploads/presigned-url
Authorization: Bearer <access-token>
Content-Type: application/json
```

Example request:

```json
{
  "fileName": "document.pdf",
  "contentType": "application/pdf"
}
```

Example response:

```json
{
  "uploadUrl": "<temporary-presigned-url>",
  "objectKey": "uploads/user-001/document.pdf",
  "expiresIn": 300
}
```

The upload URL is valid for a limited period, subject to the expiration of the underlying signing credentials.

Additional multipart endpoints can support larger uploads.

| Endpoint | Purpose |
|---|---|
| POST /uploads/presigned-url | Generate a single-object upload URL |
| POST /uploads/multipart/initiate | Start multipart upload |
| POST /uploads/multipart/presign | Generate part upload URLs |
| POST /uploads/multipart/complete | Complete multipart upload |
| POST /uploads/multipart/abort | Cancel an incomplete upload |

## Serverless Authorization Layer

```text
API Gateway
      ↓
AWS Lambda
      ↓
Validate Upload Request
      ↓
Generate Authorized Object Key
      ↓
Generate Presigned URL
      ↓
Return Upload Information
```

AWS Lambda executes the upload authorization logic.

Lambda responsibilities include:

- Validating upload metadata
- Retrieving the authenticated user's identity
- Generating authorized object keys
- Applying upload authorization rules
- Generating temporary presigned URLs
- Managing multipart upload operations
- Returning upload information
- Logging authorization failures

Lambda generates the signed URL using AWS credentials associated with its IAM execution role.

It does not need to receive or process the actual file contents.

## Presigned URL Architecture

```text
AWS Lambda
    ↓
Generate Signed S3 URL
    ↓
Return URL to User
    ↓
User → Amazon S3
```

An S3 presigned URL provides temporary authorization to perform a specific S3 operation against an authorized object.

Presigned URLs are generated using AWS Signature Version 4.

Important properties include:

- Specific S3 bucket
- Specific object key
- Authorized HTTP operation
- Defined expiration time
- Required signed request headers where configured

The user does not receive permanent AWS credentials or unrestricted access to the S3 bucket.

A presigned URL should be treated as a sensitive bearer credential because anyone possessing a valid URL may perform its authorized operation.

## Direct File Upload

```text
User ─────────── File Contents ──────────→ Amazon S3

User → API Gateway → Lambda
       (Authorization Requests Only)
```

The direct upload architecture separates authorization requests from file transfer operations.

This avoids routing large files through API Gateway or Lambda.

Benefits include:

- Reduced backend processing overhead
- Avoidance of API payload limitations
- Reduced Lambda execution duration
- Independent file transfer scalability
- Improved upload performance
- Simplified backend infrastructure

The client must use the HTTP method and signed headers associated with the presigned URL.

## Private S3 Storage

```text
Private Amazon S3 Bucket
└── uploads/
    ├── user-001/
    │   ├── document.pdf
    │   └── video.mp4
    │
    ├── user-002/
    │   └── image.png
    │
    └── user-003/
        └── archive.zip
```

Amazon S3 provides durable and scalable object storage.

The S3 bucket remains private with Block Public Access enabled.

User-specific object prefixes provide logical separation between uploaded files.

Lambda should generate object keys using the validated Cognito user identifier.

User-supplied filenames should be sanitized, and unique object identifiers can be used to prevent accidental file replacement.

## Multipart Upload Architecture

Large files can be divided into smaller parts using S3 Multipart Upload.

```text
Large File
    ↓
Split into Multiple Parts
    ├── Part 1 → Amazon S3
    ├── Part 2 → Amazon S3
    ├── Part 3 → Amazon S3
    └── Part 4 → Amazon S3
                ↓
       Complete Multipart Upload
                ↓
           Final S3 Object
```

Multipart Upload provides:

- Parallel part uploads
- Improved transfer performance
- Independent part retries
- Efficient handling of large files
- Recovery from temporary network interruptions

A failed part can be uploaded again without restarting the entire transfer.

## Multipart Upload Lifecycle

```text
User
  ↓
API Gateway
  ↓
Lambda Initiates Multipart Upload
  ↓
S3 Returns Upload ID
  ↓
Lambda Generates Presigned Part URLs
  ↓
User Uploads Parts Directly to S3
  ↓
User Submits Part Numbers and ETags
  ↓
Lambda Completes Multipart Upload
  ↓
Final Object Available in S3
```

The multipart workflow consists of the following operations:

1. Initiate a multipart upload.
2. Receive a unique upload ID.
3. Generate presigned URLs for individual parts.
4. Upload parts directly to S3.
5. Collect the required part numbers and ETags.
6. Complete the multipart upload.
7. Verify that the final object exists.

Incomplete uploads can be explicitly aborted.

The backend should verify that the authenticated user owns the object key and upload ID before issuing part URLs or completing an upload.

## Multipart Upload Limits

| Parameter | Supported Limit |
|---|---|
| Maximum Number of Parts | 10,000 |
| Minimum Part Size | 5 MiB, except the final part |
| Maximum Part Size | 5 GiB |

Part sizes should be selected according to the expected file size, network reliability, and available client resources.

Multipart Upload is required for objects exceeding the maximum size supported by a single PUT request.

## File Validation

Lambda can validate metadata before generating a presigned URL.

Example validation rules include:

- Authorized file destination
- Allowed filename extensions
- Expected content type
- Declared file size
- Application upload quotas
- User ownership
- Upload request frequency

A presigned PUT URL alone does not enforce every application-level file validation requirement.

For uploads requiring strict content-length enforcement, presigned POST policies can include content-length-range conditions where appropriate.

Actual object size, file content, and integrity should also be verified after upload.

Uploaded files should not automatically be trusted based only on filename extensions or client-supplied content types.

## Browser Upload Configuration

Browser-based direct uploads may require an S3 Cross-Origin Resource Sharing configuration.

```text
Web Application
       ↓
Browser CORS Preflight
       ↓
Amazon S3
       ↓
Authorized Upload Request
```

CORS configuration should restrict:

- Allowed application origins
- Required HTTP methods
- Required request headers
- Exposed response headers

Multipart browser uploads may require exposing the ETag response header.

CORS controls browser cross-origin behavior but does not replace IAM permissions or presigned URL authorization.

## Identity and Access Management

```text
AWS Lambda
    ↓
IAM Execution Role
    └── Authorized S3 Bucket and Object Prefixes
```

AWS IAM controls the S3 operations that Lambda can authorize.

Example permissions include:

| IAM Permission | Purpose |
|---|---|
| s3:PutObject | Upload object and multipart operations |
| s3:AbortMultipartUpload | Cancel incomplete uploads |
| s3:ListMultipartUploadParts | Retrieve uploaded part information |
| s3:GetObject | Retrieve uploaded objects when required |

Permissions should be restricted to the designated bucket and required object prefixes.

Lambda's execution role should also contain appropriate CloudWatch Logs permissions.

Application logic must validate each user's object ownership because a shared Lambda execution role can have access to multiple user prefixes.

## Upload Security

```text
Authenticated User
         ↓
Authorized Upload Request
         ↓
Temporary Presigned URL
         ↓
Specific Object Key
         ↓
Private S3 Bucket
```

The architecture separates user authentication from temporary storage authorization.

Security controls include:

- Cognito user authentication
- API Gateway token validation
- Least-privilege IAM permissions
- Short-lived presigned URLs
- User-specific object prefixes
- S3 Block Public Access
- HTTPS communication
- Server-side encryption
- Upload request validation

Presigned URLs should not be recorded in application logs or exposed to unauthorized users.

Because valid presigned URLs may be reused until expiration, unique object keys and suitable conditional-write controls can help prevent unintended overwrites.

## Encryption

```text
User
  ↓ HTTPS
Amazon S3
  ↓
Server-Side Encryption
```

HTTPS protects files during transmission.

Amazon S3 provides default server-side encryption for newly uploaded objects.

AWS KMS can be introduced when customer-managed encryption keys or additional key access controls are required.

For SSE-KMS uploads, the IAM role and KMS key policy must authorize the required encryption operations.

## Upload Integrity

S3 supports checksum verification to help ensure that uploaded data has not been corrupted during transmission.

Production upload validation can include:

- Expected object size verification
- Checksum verification
- Content type inspection
- File format validation
- Multipart completion verification

Multipart ETags should not be treated as universal MD5 checksums of the complete file.

## Upload Failure Recovery

```text
Multipart Upload
    ├── Part 1 → Successful
    ├── Part 2 → Successful
    ├── Part 3 → Failed
    └── Part 4 → Successful
             ↓
       Retry Part 3
             ↓
    Complete Multipart Upload
```

Multipart Upload supports independent retry operations for failed parts.

If a presigned URL expires, the authenticated user can request another authorized URL.

The application should track upload progress and retain the upload ID when resumable uploads are required.

Interrupted uploads can be resumed or aborted according to application requirements.

## Incomplete Upload Management

Incomplete multipart uploads can continue consuming S3 storage until they are completed or aborted.

```text
Incomplete Multipart Upload
             ↓
      S3 Lifecycle Rule
             ↓
      Abort Expired Uploads
```

S3 lifecycle rules can automatically abort incomplete multipart uploads after a configured number of days.

This reduces unnecessary storage costs and removes abandoned upload parts.

## Scalability

The architecture scales independently across authorization and file storage operations.

```text
Upload Authorization Requests
             ↓
        API Gateway
             ↓
      Concurrent Lambda Executions

Actual File Transfers
             ↓
         Amazon S3
```

API Gateway and Lambda handle upload authorization traffic.

Amazon S3 handles the actual file transfers and storage workload.

Because large file contents bypass backend services, authorization infrastructure does not need to scale according to total uploaded file size.

Production considerations include:

- API Gateway throttling
- Lambda concurrency limits
- S3 request scaling
- Controlled multipart upload concurrency
- User upload quotas
- Efficient object key design

## High Availability

The architecture uses managed AWS regional services without relying on individual application servers.

High availability is supported through:

- Managed API Gateway infrastructure
- Distributed Lambda execution infrastructure
- Managed Cognito authentication
- Durable S3 Standard storage across Availability Zones
- Independent multipart upload retries

The architecture eliminates dependency on individual compute instances and manually managed load balancers.

## Monitoring and Observability

Amazon CloudWatch provides operational monitoring for API Gateway, Lambda, and S3.

```text
Amazon API Gateway ──┐
AWS Lambda ──────────┼──→ Amazon CloudWatch
Amazon S3 ───────────┘          ↓
                         CloudWatch Alarms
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
| AWS Lambda | Invocations, Errors |
| AWS Lambda | Duration, Throttles |
| Amazon S3 | BucketSizeBytes |
| Amazon S3 | NumberOfObjects |
| Amazon S3 | PutRequests, 4xxErrors, 5xxErrors |

S3 request-level metrics require additional monitoring configuration.

Application-specific metrics can also track:

- Presigned URL generation failures
- Upload authorization failures
- Multipart upload initiation failures
- Multipart completion failures
- Abandoned uploads
- Upload validation failures

Direct upload progress and failures may need to be reported by the client because actual file transfers bypass Lambda.

## Audit Logging

AWS CloudTrail S3 data events can be enabled to record supported object-level operations.

Audit records can support:

- Upload activity investigation
- Unauthorized access detection
- Incident response
- Object modification tracking
- Compliance reporting

S3 data events require explicit configuration and can introduce additional logging costs.

Application logs should avoid recording presigned URLs, authentication tokens, and sensitive file contents.

## Post-Upload Processing

Event-driven processing can be introduced as an optional production extension.

```text
Successful S3 Upload
         ↓
S3 Event Notification
         ↓
AWS Lambda
         ↓
File Validation or Processing
```

Post-upload operations can include:

- File format validation
- Malware scanning
- Metadata extraction
- Image processing
- Document processing
- Upload status updates

For systems accepting untrusted files, uploaded objects can be quarantined until validation and security scanning are completed.

This processing pipeline is separate from the core file upload architecture.

## Backup and Data Protection

Recommended storage protection configurations include:

- S3 Versioning
- Appropriate lifecycle policies
- Restricted object deletion permissions
- Cross-region replication where required
- Backup retention policies
- Periodic restoration testing

S3 Object Lock can be considered for workloads requiring immutable object retention.

Data protection and recovery requirements should depend on the importance and sensitivity of uploaded files.

## Cost Optimization

- Upload files directly to Amazon S3.
- Avoid processing large files through Lambda.
- Reduce unnecessary API Gateway requests.
- Select appropriate multipart part sizes.
- Abort incomplete multipart uploads.
- Configure S3 lifecycle policies.
- Transition eligible files to appropriate storage classes.
- Configure CloudWatch log retention.
- Monitor S3 request and storage costs.
- Track spending through AWS Budgets and Cost Explorer.

Direct uploads reduce backend compute overhead, but S3 storage, API requests, multipart operations, and related monitoring can still generate costs.

## Security Considerations

- Authenticate users through Amazon Cognito.
- Validate authentication tokens at API Gateway.
- Generate presigned URLs only for authorized users.
- Restrict uploads to authorized object keys.
- Use short-lived presigned URLs.
- Apply least-privilege IAM permissions.
- Enable S3 Block Public Access.
- Require HTTPS communication.
- Encrypt stored objects.
- Validate actual uploaded file content.
- Prevent unauthorized object overwrites.
- Restrict browser CORS configurations.
- Avoid logging sensitive upload URLs.
- Scan untrusted files before making them available.

## Reliability Considerations

- Use Multipart Upload for large files.
- Retry failed upload parts independently.
- Track upload IDs and part completion.
- Allow authorized URL regeneration.
- Validate multipart completion requests.
- Verify uploaded object integrity.
- Implement upload request throttling.
- Prevent duplicate upload initialization where necessary.
- Abort abandoned multipart uploads.
- Monitor authorization and storage errors.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | CloudWatch monitoring and upload lifecycle management |
| Security | Cognito, IAM, private S3, presigned URLs, encryption |
| Reliability | Multipart retries, managed services, durable S3 storage |
| Performance Efficiency | Direct uploads and parallel multipart transfers |
| Cost Optimization | Reduced backend processing and S3 lifecycle policies |
| Sustainability | Managed serverless architecture and efficient resource usage |

## Key Design Decisions

- Cognito provides managed user authentication.
- API Gateway receives upload authorization requests.
- Lambda generates temporary presigned URLs.
- IAM execution roles provide controlled S3 permissions.
- User-specific object keys provide logical ownership separation.
- File contents are uploaded directly to Amazon S3.
- The S3 bucket remains private.
- Multipart Upload supports efficient large file transfers.
- Failed upload parts can be retried independently.
- CloudWatch provides operational monitoring.
- S3 lifecycle policies can remove incomplete multipart uploads.

## Architecture Benefits

- Secure temporary upload authorization
- Direct large file transfers
- Fully managed serverless infrastructure
- Independent authorization and storage scaling
- Reduced API processing overhead
- Reduced Lambda execution overhead
- Efficient multipart uploads
- Improved upload failure recovery
- Secure private object storage
- Reduced infrastructure maintenance

## Real-World Use Cases

- Cloud file storage platforms
- Document management systems
- Video upload applications
- Image hosting platforms
- Medical document portals
- Secure file transfer systems
- Media processing pipelines
- Enterprise backup applications
- Machine learning dataset uploads
- User-generated content platforms

## Design Scope

This architecture represents a high-level AWS reference design for secure and scalable large file uploads.

The presigned URL represents temporary upload authorization rather than a separate AWS networking service.

API Gateway and Lambda manage authentication, authorization, and upload metadata. Actual file contents travel directly from the client to Amazon S3.

Multipart session management, upload validation, malware scanning, lifecycle policies, encryption configurations, and disaster recovery are recommended production considerations beyond the simplified architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
