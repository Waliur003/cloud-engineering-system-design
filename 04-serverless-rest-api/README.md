# Serverless REST API on AWS

## System Design Question

Design a scalable, secure, and highly available serverless REST API on AWS that supports CRUD operations, user authentication, authorization, application monitoring, and automatic scaling without managing traditional servers.

## Architecture

![Serverless REST API](./serverless-rest-api.png)

## Architecture Overview

This architecture uses Amazon API Gateway, AWS Lambda, and Amazon DynamoDB to provide a fully managed serverless backend.

Amazon Cognito handles user authentication and issues authentication tokens.

API Gateway acts as the centralized API entry point and uses a Cognito authorizer to validate incoming requests.

AWS Lambda executes backend business logic and performs database operations against Amazon DynamoDB.

AWS IAM provides controlled access to AWS resources, while AWS WAF protects the API from malicious and abusive requests.

Amazon CloudWatch provides centralized logging, monitoring, and operational visibility.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon Cognito | User authentication and token management |
| Amazon API Gateway | REST API management |
| AWS Lambda | Serverless backend processing |
| Amazon DynamoDB | Application data storage |
| AWS IAM | Identity and permission management |
| AWS WAF | API protection and request filtering |
| Amazon CloudWatch | Monitoring, logging, and alerting |

## Application Request Flow

```text
User
  ↓
Amazon Cognito (Authentication)
  ↓
Authentication Token
  ↓
Amazon API Gateway ← AWS WAF
  ↓
Cognito Authorizer (Token Validation)
  ↓
AWS Lambda ← IAM Execution Role
  ↓
Amazon DynamoDB
```

The user authenticates through Amazon Cognito and receives an authentication token.

The token is included in API requests through the Authorization header.

API Gateway validates the token using its configured Cognito authorizer.

Authorized requests are forwarded to AWS Lambda, which performs backend processing and communicates with DynamoDB.

The response is returned to the user through API Gateway.

## User Authentication

```text
User
  ↓
Amazon Cognito User Pool
  ↓
Credential Verification
  ↓
Authentication Tokens
```

Amazon Cognito provides managed user authentication and identity management.

Authentication capabilities include:

- User registration
- User sign-in
- Password management
- Multi-factor authentication
- JWT token generation
- Token expiration
- Token refresh
- Federated identity integration

Cognito User Pools eliminate the need to develop and maintain a custom authentication infrastructure.

## Authentication Tokens

Amazon Cognito can issue three types of tokens after successful authentication.

| Token | Purpose |
|---|---|
| ID Token | Contains authenticated user identity and profile claims |
| Access Token | Authorizes access to protected resources |
| Refresh Token | Obtains new tokens without requiring another login |

For APIs using OAuth scopes, access tokens provide scoped authorization.

Refresh tokens should be sent to the appropriate authentication endpoint rather than to application API endpoints.

## API Authorization

```text
Client Request + JWT
          ↓
Amazon API Gateway
          ↓
Cognito Authorizer
          ↓
Token Validation
     ├── Valid → Lambda
     └── Invalid → Request Rejected
```

API Gateway uses a Cognito User Pool authorizer to validate incoming tokens.

Authorization checks include:

- Token signature validation
- Token expiration
- Token issuer
- Configured token requirements
- Required OAuth scopes where applicable

Invalid, expired, or unauthorized requests are rejected before reaching backend Lambda functions.

Application-level authorization is still required to ensure users can access only their own resources.

## API Gateway Architecture

Amazon API Gateway provides a managed REST API entry point.

API Gateway capabilities include:

- REST API endpoint management
- HTTP method routing
- Authentication and authorization
- Request validation
- Request throttling
- Lambda integration
- API version management
- CORS configuration
- Access logging
- Custom domain support

API Gateway forwards authorized requests to the appropriate backend integration.

## API Operations

The architecture supports standard CRUD operations.

| HTTP Method | Endpoint | Operation |
|---|---|---|
| POST | /items | Create an item |
| GET | /items | Retrieve items |
| GET | /items/{id} | Retrieve a specific item |
| PUT | /items/{id} | Update an item |
| DELETE | /items/{id} | Delete an item |

Example request:

```http
GET /items/123
Authorization: Bearer <access-token>
```

The application API uses the authenticated user's identity to enforce ownership and access permissions.

## Serverless Application Layer

```text
Amazon API Gateway
        ↓
    AWS Lambda
        ↓
Amazon DynamoDB
```

AWS Lambda executes backend application logic without requiring server provisioning or infrastructure management.

Lambda responsibilities include:

- Processing API requests
- Validating application input
- Enforcing resource ownership
- Executing business logic
- Performing database operations
- Handling application errors
- Returning API responses
- Generating application logs

Lambda functions execute on demand and automatically scale according to incoming requests within configured service quotas.

## Lambda Integration

API Gateway can invoke Lambda through a Lambda proxy integration.

```text
HTTP Request
      ↓
API Gateway
      ↓
Lambda Event
      ↓
Business Logic
      ↓
Lambda Response
      ↓
HTTP Response
```

Lambda receives request information such as:

- HTTP method
- Request headers
- Request body
- Path parameters
- Query parameters
- Authorizer claims

Lambda returns an appropriate status code, response headers, and response body.

Example response:

```json
{
  "statusCode": 200,
  "headers": {
    "Content-Type": "application/json"
  },
  "body": "{\"message\":\"Request successful\"}"
}
```

## Database Architecture

```text
AWS Lambda
    ↕
Amazon DynamoDB
```

Amazon DynamoDB provides fully managed NoSQL storage for application data.

DynamoDB supports:

- Low-latency data access
- Automatic data replication across Availability Zones
- On-demand capacity
- Provisioned capacity
- Conditional writes
- Secondary indexes
- Point-in-time recovery
- Encryption at rest

DynamoDB eliminates the need to provision and manage traditional relational database servers.

## Example Data Model

A user-specific items table can use the authenticated user's identifier as the partition key.

| Attribute | Type | Purpose |
|---|---|---|
| userId | String | Partition key and resource owner |
| itemId | String | Sort key and unique item identifier |
| name | String | Item name |
| description | String | Item information |
| createdAt | String | Creation timestamp |
| updatedAt | String | Modification timestamp |

Example DynamoDB item:

```json
{
  "userId": "user-001",
  "itemId": "item-123",
  "name": "Example Item",
  "description": "Example application data",
  "createdAt": "2026-01-01T12:00:00Z"
}
```

The Lambda function should derive the user identifier from validated authorizer claims rather than trusting a user-supplied identifier.

## CRUD Processing

```text
Create Item → PutItem

Retrieve Item → GetItem

Retrieve User Items → Query

Update Item → UpdateItem

Delete Item → DeleteItem
```

DynamoDB operations support independent application data management.

Conditional writes can prevent accidental overwrites, enforce update requirements, and protect against conflicting operations.

Query operations should be preferred over unnecessary full-table scans.

## Identity and Access Management

```text
AWS Lambda
    ↓
IAM Execution Role
    ├── Authorized DynamoDB Operations
    └── CloudWatch Logs Permissions
```

AWS IAM controls the AWS resources that Lambda can access.

The Lambda execution role can grant permissions for required DynamoDB operations, including:

- dynamodb:GetItem
- dynamodb:PutItem
- dynamodb:UpdateItem
- dynamodb:DeleteItem
- dynamodb:Query

Permissions should be restricted to the application's DynamoDB table and required indexes.

The execution role also requires appropriate permissions to publish application logs to CloudWatch.

API Gateway uses an appropriate Lambda resource-based permission to invoke the function.

Permanent AWS access keys are not required inside Lambda functions.

## Web Application Protection

```text
Incoming API Requests
         ↓
     AWS WAF
         ↓
Amazon API Gateway
         ↓
     AWS Lambda
```

AWS WAF protects the API Gateway REST API stage from common application-layer threats.

AWS WAF capabilities include:

- IP address filtering
- Rate-based rules
- SQL injection detection
- Cross-site scripting detection
- AWS Managed Rules
- Malicious request filtering
- Custom request inspection

Requests that match configured blocking rules are rejected before reaching backend application processing.

WAF protection complements authentication and application-level input validation.

## API Throttling

API Gateway supports throttling to control incoming request rates and protect backend resources.

```text
Incoming Requests
        ↓
API Gateway Throttling
    ├── Within Limits → Lambda
    └── Exceeds Limits → HTTP 429
```

Throttling configurations can include:

- Request rate limits
- Burst limits
- Stage-level throttling
- Method-level throttling
- Usage plan throttling where appropriate

Clients should implement exponential backoff with jitter when retrying throttled requests.

API keys and usage plans are not replacements for user authentication.

## API Error Handling

The API returns appropriate HTTP status codes according to request outcomes.

| Status Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource successfully created |
| 204 | Successful operation with no response body |
| 400 | Invalid request |
| 401 | Authentication required or invalid |
| 403 | Access forbidden |
| 404 | Resource not found |
| 409 | Conflicting operation |
| 429 | Request throttled |
| 500 | Internal application error |
| 502 | Invalid or failed backend integration response |
| 504 | Backend integration timeout |

Application error responses should provide useful information without exposing internal implementation details, credentials, or sensitive data.

## Scalability

```text
Increased API Traffic
          ↓
    API Gateway
          ↓
Concurrent Lambda Executions
          ↓
    Amazon DynamoDB
```

The architecture uses managed serverless services that scale according to application demand.

API Gateway handles incoming API traffic within configured limits.

Lambda increases concurrent executions as request volume grows.

DynamoDB supports scalable read and write workloads through on-demand or provisioned capacity modes.

Production scaling considerations include:

- Lambda concurrency quotas
- Reserved concurrency
- API Gateway throttling
- DynamoDB capacity management
- Efficient partition key design
- Avoidance of hot partitions
- Lambda execution timeout configuration

Serverless scaling is automatic but remains subject to service quotas and workload-specific limitations.

## High Availability

The architecture uses AWS managed regional services without requiring individual server or Availability Zone management.

High availability is supported through:

- Managed API Gateway infrastructure
- Distributed Lambda execution infrastructure
- DynamoDB replication across Availability Zones
- Managed Cognito authentication infrastructure
- Automatic infrastructure scaling

The application does not depend on a single EC2 instance or manually managed application server.

This architecture provides regional resilience but does not automatically provide cross-region disaster recovery.

## Encryption

Data protection can be implemented through encryption at rest and encryption in transit.

```text
Client
  ↓ HTTPS
API Gateway
  ↓ AWS Service Integration
Lambda
  ↓ HTTPS
DynamoDB
```

DynamoDB encrypts stored data at rest.

AWS KMS customer-managed keys can be used when additional encryption key control is required.

Additional encryption considerations include:

- HTTPS communication for API requests
- Secure storage of authentication tokens
- Restricted encryption key access
- Encryption of sensitive application logs where required
- Secure handling of application secrets

Sensitive credentials should be stored securely rather than hardcoded into Lambda functions.

## Monitoring and Observability

Amazon CloudWatch provides centralized monitoring for API Gateway and AWS Lambda.

```text
Amazon API Gateway ───┐
AWS Lambda ───────────┼──→ Amazon CloudWatch
Amazon DynamoDB ──────┤          ↓
AWS WAF ──────────────┘    CloudWatch Alarms
                                 ↓
                             Amazon SNS
                                 ↓
                            Operations Team
```

Important monitoring metrics include:

| Service | Metrics |
|---|---|
| API Gateway | Count, Latency, IntegrationLatency |
| API Gateway | 4XXError, 5XXError |
| AWS Lambda | Invocations, Errors, Duration |
| AWS Lambda | Throttles, ConcurrentExecutions |
| DynamoDB | ConsumedReadCapacityUnits |
| DynamoDB | ConsumedWriteCapacityUnits |
| DynamoDB | ReadThrottleEvents, WriteThrottleEvents |
| AWS WAF | AllowedRequests, BlockedRequests |

CloudWatch alarms can notify the operations team when API errors, execution failures, or throttling exceed predefined thresholds.

## Application Logging

```text
API Gateway Access Logs ──┐
                          ├──→ CloudWatch Logs
Lambda Application Logs ──┘
```

API Gateway access logging provides visibility into incoming API requests when enabled.

Lambda application logs provide details about backend execution and application failures.

Useful logging information includes:

- Request identifiers
- HTTP methods
- Response status codes
- Execution duration
- Application error messages
- Database operation outcomes

Sensitive authentication tokens, passwords, and confidential application data should not be recorded in logs.

AWS X-Ray can be introduced as an optional production extension for distributed request tracing.

## Backup and Disaster Recovery

DynamoDB provides backup and recovery capabilities for protecting persistent application data.

Recommended configurations include:

- Enable DynamoDB point-in-time recovery.
- Configure on-demand backups where required.
- Maintain Lambda source code in version control.
- Manage API configuration using infrastructure as code.
- Test application and database restoration.
- Use DynamoDB Global Tables where multi-region availability is required.

A complete multi-region architecture would also require regional API Gateway endpoints, Lambda deployments, and an appropriate user identity strategy.

## Cost Optimization

The architecture uses serverless services with usage-based pricing models.

Cost optimization strategies include:

- Select appropriate Lambda memory configurations.
- Optimize Lambda execution duration.
- Use suitable DynamoDB capacity modes.
- Avoid unnecessary DynamoDB Scan operations.
- Configure API throttling.
- Reduce unnecessary Lambda invocations.
- Configure CloudWatch log retention.
- Monitor AWS WAF request processing costs.
- Use API Gateway caching when appropriate.
- Monitor spending through AWS Budgets and Cost Explorer.

Authenticated response caching must be configured carefully to prevent data from being shared between users.

## Security Considerations

- Authenticate users through Amazon Cognito.
- Validate tokens using API Gateway authorizers.
- Enforce resource-level authorization in Lambda.
- Apply least-privilege IAM execution roles.
- Restrict direct access to DynamoDB resources.
- Validate all incoming application requests.
- Protect public API endpoints using AWS WAF.
- Configure appropriate request throttling.
- Require HTTPS communication.
- Protect authentication tokens.
- Avoid logging sensitive application data.
- Encrypt stored application data.
- Configure restrictive CORS policies where applicable.
- Use conditional writes for sensitive database updates.

## Reliability Considerations

- Configure appropriate Lambda timeouts.
- Monitor Lambda concurrency and throttling.
- Use efficient DynamoDB partition keys.
- Implement client retry logic with exponential backoff.
- Use idempotency for operations that may be retried.
- Prevent duplicate resource creation.
- Handle database throttling gracefully.
- Configure consistent API error responses.
- Enable automated database backups.
- Maintain service quota awareness.
- Monitor API and backend failure rates.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | CloudWatch logging, monitoring, API management |
| Security | Cognito, IAM, WAF, encryption |
| Reliability | Managed regional services, DynamoDB replication, backups |
| Performance Efficiency | Serverless compute and low-latency database operations |
| Cost Optimization | Usage-based pricing and efficient resource consumption |
| Sustainability | On-demand execution and reduced idle infrastructure |

## Key Design Decisions

- Cognito provides managed user authentication.
- API Gateway provides a centralized REST API entry point.
- Cognito authorizers validate authentication tokens.
- AWS Lambda executes backend application logic.
- DynamoDB provides scalable NoSQL storage.
- IAM execution roles provide controlled AWS resource access.
- AWS WAF protects the public API endpoint.
- API Gateway throttling protects backend resources.
- CloudWatch provides centralized operational visibility.
- Serverless architecture eliminates traditional server management.

## Architecture Benefits

- Fully managed serverless infrastructure
- Automatic application scaling
- Secure user authentication
- Centralized API authorization
- Low-latency database operations
- Reduced infrastructure maintenance
- Managed regional high availability
- Application-level security controls
- Usage-based pricing
- Centralized monitoring and logging

## Real-World Use Cases

- Mobile application backends
- SaaS application APIs
- User management systems
- Task management applications
- Inventory management systems
- Serverless e-commerce backends
- Customer portals
- Cloud-native CRUD applications
- Lightweight microservices

## Design Scope

This architecture represents a high-level AWS reference design for a secure serverless REST API.

The Cognito authorizer is configured within API Gateway, while the IAM execution role is associated with AWS Lambda. AWS WAF protects the API Gateway REST API stage.

CloudWatch receives logs and metrics from API Gateway, Lambda, and other supported services rather than participating in application request processing.

Additional components such as AWS KMS, SNS notifications, X-Ray tracing, automated backups, and multi-region recovery are recommended production extensions beyond the simplified architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
