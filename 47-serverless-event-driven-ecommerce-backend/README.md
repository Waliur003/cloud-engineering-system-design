# Serverless Event-Driven E-Commerce Backend on AWS

## System Design Question

Design a scalable, secure, and event-driven serverless e-commerce backend on AWS that supports customer authentication, product browsing, shopping cart management, order creation, payment processing, inventory management, and customer notifications.

The architecture must support asynchronous processing, independent service scaling, and failure handling without managing traditional servers.

## Architecture

![Serverless Event-Driven E-Commerce Backend](./serverless-event-driven-ecommerce-backend.png)

## Architecture Overview

This architecture uses Amazon API Gateway and AWS Lambda to provide serverless backend services.

Amazon DynamoDB stores product, cart, order, and inventory information.

Amazon EventBridge enables event-driven communication between independent services, while Amazon SQS provides reliable asynchronous message processing.

Amazon Cognito handles customer authentication, AWS Secrets Manager protects payment credentials, and Amazon CloudWatch provides operational monitoring.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon Cognito | Customer authentication |
| Amazon API Gateway | Backend API management |
| AWS Lambda | Serverless business logic |
| Amazon DynamoDB | Application data storage |
| Amazon EventBridge | Event routing |
| Amazon SQS | Asynchronous message processing |
| SQS Dead-Letter Queue | Failed message isolation |
| Amazon SNS | Customer notifications |
| AWS Secrets Manager | Payment credential management |
| Amazon CloudWatch | Monitoring and logging |
| AWS IAM | Identity and permission management |

## Customer Authentication

```text
Customer → Amazon Cognito → Authentication Token
```

Customers authenticate using Amazon Cognito.

The authentication token is included in API requests and validated through the API Gateway authorizer.

## Backend API Architecture

```text
Customers
    ↓
Amazon API Gateway
    ├── Product Lambda → Products DynamoDB
    ├── Cart Lambda → Cart DynamoDB
    └── Order Lambda → Orders DynamoDB
```

Each Lambda function handles an independent business capability.

## Product Service

The Product Lambda function retrieves product information from DynamoDB.

Responsibilities include:

- Listing products
- Retrieving product details
- Retrieving product prices

## Shopping Cart Service

The Cart Lambda function manages customer shopping carts.

Responsibilities include:

- Adding products
- Removing products
- Updating quantities
- Retrieving shopping cart information

Shopping cart information is stored in DynamoDB.

## Order Service

```text
Order Lambda
    ├── Orders DynamoDB
    └── EventBridge (OrderCreated)
```

When a customer places an order, the Order Lambda function:

1. Validates the order.
2. Creates an order record.
3. Sets the initial order status to PENDING.
4. Publishes an OrderCreated event.
5. Returns the order ID to the customer.

## Asynchronous Payment Processing

```text
EventBridge (OrderCreated)
          ↓
Payment SQS Queue
          ↓
Payment Lambda
    ├── AWS Secrets Manager
    └── External Payment Provider
```

The payment queue separates order creation from payment processing.

Payment Lambda retrieves payment credentials from Secrets Manager and communicates with an external payment provider.

After successful payment, the function publishes a PaymentSucceeded event to EventBridge.

## Inventory Processing

```text
EventBridge (PaymentSucceeded)
          ↓
Inventory SQS Queue
          ↓
Inventory Lambda
          ↓
Inventory DynamoDB
```

Inventory Lambda performs the following operations:

- Checks product availability.
- Updates available quantities.
- Uses conditional writes to prevent overselling.
- Publishes an InventoryUpdated event.

If inventory reservation fails after payment, a compensating refund workflow should be initiated.

## Order Confirmation

```text
EventBridge (InventoryUpdated)
          ↓
Order Confirmation Lambda
    ├── Orders DynamoDB
    └── Amazon SNS
              ↓
           Customer
```

The Order Confirmation Lambda function updates the order status and publishes a confirmation notification.

Amazon SNS can deliver notifications through an appropriate configured delivery channel.

## Event-Driven Communication

Amazon EventBridge routes business events between independently operating services.

| Event | Producer | Consumer |
|---|---|---|
| OrderCreated | Order Lambda | Payment SQS |
| PaymentSucceeded | Payment Lambda | Inventory SQS |
| InventoryUpdated | Inventory Lambda | Order Confirmation Lambda |

The EventBridge icons in the architecture represent logical event-routing stages and can use the same event bus.

## Failure Handling

```text
Payment SQS Queue → Payment DLQ

Inventory SQS Queue → Inventory DLQ
```

Messages that repeatedly fail processing are transferred to their corresponding dead-letter queues.

Dead-letter queues allow engineers to:

- Investigate failed messages.
- Identify processing errors.
- Correct application problems.
- Redrive messages after remediation.

## Data Storage

| DynamoDB Table | Stored Information |
|---|---|
| Products | Product ID, name, description and price |
| Cart | Customer ID, product ID and quantity |
| Orders | Order ID, customer ID and order status |
| Inventory | Product ID and available quantity |

The Order Lambda and Order Confirmation Lambda functions access the same logical Orders table.

## Order Lifecycle

```text
PENDING
   ↓
PAYMENT_PROCESSING
   ↓
PAYMENT_SUCCEEDED
   ↓
INVENTORY_RESERVED
   ↓
CONFIRMED
```

Possible failure states include:

- PAYMENT_FAILED
- INVENTORY_FAILED
- REFUND_PENDING
- REFUNDED
- CANCELLED

## Security Considerations

- Authenticate customers through Amazon Cognito.
- Validate authentication tokens at API Gateway.
- Apply least-privilege IAM execution roles.
- Store payment credentials in Secrets Manager.
- Encrypt DynamoDB tables and SQS queues.
- Require HTTPS communication.
- Validate customer input.
- Enforce customer-level access to orders and shopping carts.
- Avoid storing sensitive payment card information.

## Reliability Considerations

- Use SQS for asynchronous processing.
- Configure dead-letter queues and retry policies.
- Implement idempotent Lambda functions.
- Use conditional DynamoDB writes to prevent overselling.
- Prevent duplicate payment processing using idempotency keys.
- Use a transactional outbox pattern for reliable event publishing.
- Implement compensating transactions for failed orders.
- Configure appropriate SQS visibility timeouts.

These are production considerations beyond the simplified architecture diagram.

## Monitoring and Observability

Amazon CloudWatch provides centralized monitoring for the backend architecture.

Important metrics include:

- API Gateway request latency
- API Gateway 4XX and 5XX errors
- Lambda invocation errors
- Lambda execution duration
- Lambda throttling
- SQS queue depth
- Age of oldest SQS message
- Dead-letter queue message count
- EventBridge failed invocations
- DynamoDB throttling

CloudWatch alarms can notify the operations team when predefined thresholds are exceeded.

## Scalability

- API Gateway handles incoming API requests.
- Lambda scales independently for each business function.
- DynamoDB supports scalable application storage.
- SQS buffers sudden increases in traffic.
- EventBridge decouples independent application services.

## Cost Optimization

- Use serverless pay-per-use services.
- Configure appropriate Lambda memory and timeout settings.
- Select suitable DynamoDB capacity modes.
- Enable SQS long polling.
- Configure CloudWatch log retention.
- Avoid unnecessary event processing.

## Key Design Decisions

- API Gateway provides a centralized API entry point.
- Cognito handles customer authentication.
- Lambda separates business responsibilities.
- DynamoDB provides scalable NoSQL storage.
- EventBridge enables loosely coupled communication.
- SQS absorbs traffic spikes and supports asynchronous processing.
- Dead-letter queues isolate failed messages.
- Secrets Manager protects payment credentials.
- SNS delivers customer notifications.
- CloudWatch provides operational visibility.

## Architecture Benefits

- Serverless infrastructure
- Independent service scaling
- Event-driven communication
- Loose coupling
- Asynchronous processing
- Improved fault isolation
- Secure credential management
- Reduced infrastructure maintenance
- Cost-efficient resource utilization

## Real-World Use Cases

- Online retail platforms
- Digital marketplaces
- Subscription-based businesses
- Food delivery applications
- Online booking platforms
- Digital product stores
- High-traffic e-commerce applications