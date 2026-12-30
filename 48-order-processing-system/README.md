# Order Processing System on AWS

## System Design Question

Design a reliable and scalable order processing system on AWS that validates customer orders, reserves inventory, processes payments, arranges shipping, and sends order confirmation notifications.

The system must support centralized workflow orchestration, automatic retries, failure handling, and compensating transactions using the Saga pattern.

## Architecture

![Order Processing System](./order-processing-system.png)

## Architecture Overview

This architecture uses AWS Step Functions to orchestrate a multi-stage order processing workflow.

Amazon API Gateway receives customer requests, AWS Lambda executes individual business operations, and Amazon DynamoDB stores order and inventory information.

External payment and shipping providers handle payment processing and shipping arrangements.

Amazon SNS delivers customer notifications, AWS Secrets Manager protects external service credentials, and Amazon CloudWatch provides operational monitoring.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon API Gateway | Receive customer order requests |
| AWS Lambda | Execute business operations |
| AWS Step Functions | Centralized workflow orchestration |
| Amazon DynamoDB | Order and inventory storage |
| Amazon SNS | Customer notifications |
| AWS Secrets Manager | Secure credential management |
| Amazon CloudWatch | Monitoring and logging |
| AWS IAM | Identity and permission management |

## Order Submission

```text
Customer
    ↓
Amazon API Gateway
    ↓
Order Lambda
    ├── Orders DynamoDB
    └── AWS Step Functions
```

The Order Lambda function:

- Receives the customer order.
- Generates a unique order ID.
- Creates an order record in DynamoDB.
- Sets the initial order status to PENDING.
- Starts the Step Functions workflow.

## Order Processing Workflow

```text
AWS Step Functions
        ↓
Validate Order Lambda
        ↓
Reserve Inventory Lambda
        ↓
Process Payment Lambda
        ↓
Arrange Shipping Lambda
        ↓
Confirm Order Lambda
        ↓
Amazon SNS
        ↓
Customer
```

AWS Step Functions controls the execution order, retries, state transitions, and failure-handling logic.

## Order Validation

The Validate Order Lambda function verifies:

- Order information
- Product information
- Requested quantities
- Customer details
- Order eligibility

Invalid orders are rejected before inventory reservation begins.

## Inventory Reservation

```text
Reserve Inventory Lambda
           ↓
    Inventory DynamoDB
```

The Reserve Inventory Lambda function checks product availability and reserves the requested quantity.

DynamoDB conditional writes can prevent concurrent orders from overselling available inventory.

## Payment Processing

```text
Process Payment Lambda
    ├── AWS Secrets Manager
    └── External Payment Provider
```

The Process Payment Lambda function retrieves payment provider credentials securely and submits the payment request.

The workflow proceeds only after payment is confirmed.

Payment idempotency keys should be used to prevent duplicate charges.

## Shipping Arrangement

```text
Arrange Shipping Lambda
           ↓
    Shipping Provider
```

The Arrange Shipping Lambda function communicates with an external shipping provider.

Responsibilities include:

- Creating shipment requests
- Retrieving tracking information
- Verifying shipping arrangements
- Returning shipping status

## Order Confirmation

```text
Confirm Order Lambda
    ├── Orders DynamoDB
    └── Amazon SNS
              ↓
           Customer
```

The Confirm Order Lambda function updates the order status to CONFIRMED and publishes a notification to Amazon SNS.

SNS delivers the notification through a configured customer notification channel.

## Order Cancellation

```text
Cancel Order Lambda
          ↓
   Orders DynamoDB
```

When an order cannot be completed, the Cancel Order Lambda function updates the corresponding order record.

The customer can then receive a failure or cancellation notification.

## Saga Pattern

The Saga pattern maintains data consistency across distributed services using compensating transactions.

Instead of relying on a single distributed database transaction, each completed operation can be compensated if a subsequent operation fails.

The following compensation workflows extend the simplified architecture diagram.

### Inventory Reservation Failure

```text
Inventory Reservation Failed
            ↓
      Cancel Order
            ↓
    Notify Customer
```

### Payment Failure

```text
Payment Failed
      ↓
Release Reserved Inventory
      ↓
Cancel Order
      ↓
Notify Customer
```

### Shipping Failure

```text
Shipping Failed
      ↓
Refund Payment
      ↓
Release Reserved Inventory
      ↓
Cancel Order
      ↓
Notify Customer
```

External payment and shipping outcomes must be verified before executing compensation when the operation's result is uncertain.

## Step Functions Error Handling

AWS Step Functions provides workflow-level error handling through:

- Retry policies
- Catch states
- Choice states
- Task timeouts
- Exponential backoff
- Compensation workflows

Temporary failures can be retried, while permanent failures trigger the appropriate recovery or cancellation workflow.

Failed compensation operations should be recorded and escalated for investigation.

## Database Architecture

| DynamoDB Table | Stored Information |
|---|---|
| Orders | Order ID, customer ID, order status and payment status |
| Inventory | Product ID, available quantity and reserved quantity |

All order-processing functions use the same logical Orders table.

## Order Lifecycle

```text
PENDING
   ↓
VALIDATED
   ↓
INVENTORY_RESERVED
   ↓
PAYMENT_SUCCEEDED
   ↓
SHIPPING_ARRANGED
   ↓
CONFIRMED
```

Possible failure states include:

- VALIDATION_FAILED
- INVENTORY_UNAVAILABLE
- PAYMENT_FAILED
- SHIPPING_FAILED
- REFUND_PENDING
- REFUNDED
- CANCELLED

## Security Considerations

- Apply least-privilege IAM execution roles.
- Authenticate and authorize API requests.
- Protect external service credentials using Secrets Manager.
- Encrypt DynamoDB data at rest.
- Require HTTPS communication.
- Validate incoming customer requests.
- Avoid storing sensitive payment card information.
- Prevent unauthorized access to order information.

## Monitoring and Observability

Amazon CloudWatch provides centralized monitoring for Lambda functions and Step Functions workflows.

Important metrics include:

- Step Functions failed executions
- Step Functions execution duration
- Lambda invocation errors
- Lambda execution duration
- Lambda throttling
- DynamoDB throttling
- Payment processing failures
- Inventory reservation failures
- Compensation failures

CloudWatch alarms can notify the operations team when failures exceed configured thresholds.

## Reliability Considerations

- Use Step Functions Standard Workflows for durable orchestration.
- Configure retries for transient failures.
- Implement idempotent Lambda functions.
- Use conditional writes for inventory reservations.
- Configure appropriate task timeouts.
- Implement compensating transactions.
- Prevent duplicate orders and payment charges.
- Track failed compensation operations.

## Cost Optimization

- Use serverless infrastructure.
- Optimize Lambda memory and execution duration.
- Reduce unnecessary workflow state transitions.
- Select appropriate DynamoDB capacity modes.
- Configure CloudWatch log retention.
- Avoid unnecessary retries.

## Orchestration vs. Choreography

| Feature | Orchestration | Choreography |
|---|---|---|
| Primary AWS Service | Step Functions | EventBridge |
| Workflow Control | Centralized | Distributed |
| Communication | Workflow states | Events |
| Execution Visibility | Centralized | Distributed |
| Failure Handling | Retry and Catch states | Event-driven recovery |
| Suitable For | Sequential business workflows | Loosely coupled services |

This architecture uses centralized orchestration to simplify order processing and failure recovery.

## Key Design Decisions

- API Gateway provides the order submission endpoint.
- Step Functions orchestrates the business workflow.
- Lambda separates individual processing responsibilities.
- DynamoDB provides scalable order and inventory storage.
- The Saga pattern supports distributed transaction recovery.
- Secrets Manager protects external service credentials.
- SNS provides customer notifications.
- CloudWatch provides operational visibility.

## Architecture Benefits

- Centralized workflow orchestration
- Serverless infrastructure
- Automated failure recovery
- Improved operational visibility
- Independent business functions
- Distributed data consistency
- Secure credential management
- Reduced infrastructure maintenance

## Real-World Use Cases

- E-commerce order processing
- Online retail platforms
- Food delivery systems
- Travel booking systems
- Supply chain management
- Subscription processing
- Logistics and fulfillment platforms