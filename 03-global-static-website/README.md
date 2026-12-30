# Global Static Website on AWS

## System Design Question

Design a secure, scalable, and globally distributed static website on AWS that provides low-latency content delivery to users worldwide while preventing direct public access to the S3 origin.

The architecture must support HTTPS communication, edge caching, custom domain resolution, and protection against common web application threats.

## Architecture

![Global Static Website](./global-static-website.png)

## Architecture Overview

This architecture uses Amazon S3 as a private origin for storing static website content, including HTML, CSS, JavaScript, images, and other website assets.

Amazon CloudFront distributes content globally through its edge network, reducing latency and improving website performance.

Amazon Route 53 provides DNS resolution for the custom domain, while AWS Certificate Manager provides TLS certificates for HTTPS communication.

AWS WAF protects the CloudFront distribution against common web application threats and abusive requests.

Origin Access Control allows CloudFront to securely retrieve objects from the private S3 bucket without exposing the bucket directly to the internet.

## Main AWS Services

| Service | Purpose |
|---|---|
| Amazon Route 53 | DNS resolution and custom domain management |
| Amazon CloudFront | Global content delivery and edge caching |
| Amazon S3 | Static website file storage |
| Origin Access Control | Secure CloudFront access to the private S3 origin |
| AWS Certificate Manager | TLS certificate management |
| AWS WAF | Web application protection |

## Application Traffic Flow

```text
Users
  ↓
Amazon Route 53 (DNS Resolution)
  ↓
Amazon CloudFront ← AWS Certificate Manager
  ↑
AWS WAF
  │
  │ CloudFront retrieves content using OAC
  ↓
Private Amazon S3 Bucket
```

Route 53 resolves the website domain to the CloudFront distribution.

CloudFront receives incoming HTTPS requests and serves cached content when available.

AWS WAF evaluates incoming requests according to configured security rules.

When requested content is not cached, CloudFront retrieves the object from the private S3 origin using Origin Access Control.

## DNS Architecture

```text
User
  ↓
Amazon Route 53
  ↓
CloudFront Distribution Domain
```

Amazon Route 53 provides DNS resolution for the website's custom domain.

An alias record associates the custom domain with the CloudFront distribution.

Example DNS configuration:

| Record | Type | Target |
|---|---|---|
| example.com | A (Alias) | CloudFront Distribution |
| www.example.com | A (Alias) | CloudFront Distribution |

IPv6-enabled distributions can also use AAAA alias records.

Route 53 performs DNS resolution rather than directly forwarding website traffic.

## Static Website Storage

```text
Private Amazon S3 Bucket
├── index.html
├── error.html
├── css/
├── js/
├── images/
└── assets/
```

Amazon S3 stores all static website content.

The website does not require traditional application servers or database infrastructure.

S3 provides:

- Durable object storage
- Scalable storage capacity
- Managed infrastructure
- Object-level access control
- Encryption at rest
- Object versioning capabilities

The bucket uses the S3 REST endpoint as the CloudFront origin.

S3 static website hosting is not required for this architecture because Origin Access Control supports the S3 REST endpoint rather than the S3 website endpoint.

## Global Content Delivery

```text
Users Worldwide
       ↓
Amazon CloudFront
    ├── Edge Location A
    ├── Edge Location B
    └── Edge Location C
             ↓
      Private S3 Origin
```

Amazon CloudFront delivers website content through a globally distributed network of edge locations.

Users are directed to an appropriate CloudFront edge location based on network conditions.

CloudFront provides:

- Global content delivery
- Reduced application latency
- Edge caching
- HTTPS support
- Content compression
- Origin request reduction
- Integration with AWS WAF

## CloudFront Caching

CloudFront caches static website content to reduce repeated requests to the S3 origin.

### Cache Hit

```text
User
  ↓
CloudFront Edge Cache
  ↓
Cached Content Returned
```

If the requested object exists in the cache and remains valid, CloudFront returns it directly without retrieving the object from S3.

### Cache Miss

```text
User
  ↓
CloudFront Edge Location
  ↓
Private S3 Origin
  ↓
Content Retrieved
  ↓
Content Cached
  ↓
Response Returned to User
```

If the requested content is unavailable or expired, CloudFront retrieves it from the origin and caches the response according to the configured cache behavior.

## Cache Configuration

| Content Type | Recommended Caching Strategy |
|---|---|
| HTML | Shorter TTL for frequent updates |
| CSS | Longer TTL with versioned filenames |
| JavaScript | Longer TTL with versioned filenames |
| Images | Longer TTL |
| Static Assets | Longer TTL where appropriate |

CloudFront cache policies determine how requests are cached and which request attributes contribute to the cache key.

Versioned filenames allow updated static assets to be deployed without invalidating every cached object.

## Origin Access Control

```text
Amazon CloudFront
        ↓
Signed Origin Request (OAC)
        ↓
Private Amazon S3 Bucket
```

Origin Access Control allows CloudFront to securely access objects stored inside the private S3 bucket.

CloudFront signs origin requests using AWS Signature Version 4.

The S3 bucket policy authorizes the CloudFront service principal and restricts access to the designated CloudFront distribution.

Important security controls include:

- Enable S3 Block Public Access.
- Disable unnecessary public bucket policies.
- Restrict object retrieval to the authorized CloudFront distribution.
- Use signed CloudFront origin requests.
- Prevent unauthorized direct public access to S3.

Origin Access Control is a CloudFront configuration rather than a separate network proxy.

## HTTPS and Certificate Management

```text
User
  ↓ HTTPS
CloudFront Distribution ← ACM Certificate
  ↓ HTTPS
Private S3 Origin
```

AWS Certificate Manager provides TLS certificates for the website's custom domain.

The certificate is associated with the CloudFront distribution.

ACM certificates used by CloudFront must be provisioned in the us-east-1 Region.

Recommended HTTPS configurations include:

- Redirect HTTP requests to HTTPS.
- Configure appropriate minimum TLS versions.
- Use an ACM-managed public certificate.
- Configure DNS certificate validation.
- Require HTTPS for signed origin communication.

These controls protect website traffic against unauthorized interception.

## Web Application Protection

```text
Incoming HTTP/HTTPS Requests
             ↓
       AWS WAF Web ACL
             ↓
      CloudFront Distribution
             ↓
         S3 Origin
```

AWS WAF evaluates incoming web requests according to configured security rules.

Requests that violate blocking rules can be rejected before they are served from the CloudFront cache or forwarded to the origin.

AWS WAF capabilities include:

- IP address filtering
- Rate-based rules
- AWS Managed Rules
- SQL injection detection
- Cross-site scripting detection
- Geographic restrictions
- Custom request inspection rules

WAF rules should be selected according to the website's actual risk profile and traffic patterns.

## DDoS Protection

Amazon CloudFront benefits from AWS Shield Standard protection against common network and transport-layer DDoS attacks.

```text
Internet Traffic
       ↓
CloudFront + Shield Standard
       ↓
AWS WAF Request Evaluation
       ↓
Authorized Content Delivery
```

CloudFront edge caching also reduces the number of requests that must reach the S3 origin.

AWS WAF rate-based rules can help mitigate abusive application-layer traffic.

AWS Shield Advanced can be considered for workloads requiring additional DDoS protection capabilities.

## Security Architecture

```text
Public Access
      ↓
Amazon CloudFront
      ↓
Origin Access Control
      ↓
Private Amazon S3 Bucket
```

The architecture separates public content delivery from private storage.

The following controls protect the website:

| Security Control | Purpose |
|---|---|
| S3 Block Public Access | Prevent public bucket exposure |
| Origin Access Control | Restrict CloudFront origin access |
| S3 Bucket Policy | Authorize the designated distribution |
| AWS WAF | Inspect and filter web requests |
| ACM | Secure HTTPS communication |
| AWS Shield Standard | Network-layer DDoS protection |
| IAM | Restrict administrative access |
| S3 Encryption | Protect stored website objects |

Public visitors access the website through CloudFront rather than directly accessing the S3 origin.

## Website Deployment

A static website can be deployed by uploading application assets to Amazon S3.

```text
Developer
    ↓
Static Website Files
    ↓
Amazon S3
    ↓
Amazon CloudFront
    ↓
Users Worldwide
```

A production deployment pipeline can automate:

- Website builds
- Application testing
- Static asset generation
- File uploads to S3
- CloudFront cache invalidation
- Deployment verification

GitHub Actions can be introduced as an optional CI/CD extension using IAM OIDC federation.

## Cache Invalidation

```text
Updated Website Files
          ↓
      Amazon S3
          ↓
CloudFront Invalidation
          ↓
Updated Content Delivered
```

When website files are updated, existing cached content may remain available until its TTL expires.

CloudFront invalidation removes specified cached objects so updated content can be retrieved from the origin.

Versioned filenames are generally preferred for frequently updated static assets, while targeted invalidations can be used for files such as index.html.

## Scalability

The architecture uses fully managed AWS services and does not require EC2 instance provisioning or manual infrastructure scaling.

Amazon S3 provides scalable object storage, while CloudFront handles geographically distributed content requests.

CloudFront caching reduces repeated origin requests and helps absorb sudden traffic increases.

The architecture can support traffic growth without introducing application servers, Auto Scaling Groups, or load balancers.

## High Availability

The architecture supports high availability through:

- Managed Route 53 DNS infrastructure
- Globally distributed CloudFront edge locations
- Managed Amazon S3 storage
- Distributed content caching
- Reduced dependency on traditional compute infrastructure

Amazon S3 Standard stores objects redundantly across multiple Availability Zones within an AWS Region.

CloudFront can continue serving valid cached content when origin access is temporarily interrupted.

However, uncached requests still depend on origin availability.

For additional regional resilience, a secondary S3 origin and CloudFront origin failover can be introduced.

## Monitoring and Observability

Amazon CloudWatch can provide operational monitoring for CloudFront and AWS WAF.

```text
Amazon CloudFront ──┐
AWS WAF ────────────┼──→ Amazon CloudWatch
Amazon S3 ──────────┘          ↓
                        CloudWatch Alarms
                               ↓
                           Amazon SNS
                               ↓
                          Operations Team
```

Important monitoring metrics include:

| Service | Metrics |
|---|---|
| CloudFront | Requests |
| CloudFront | BytesDownloaded |
| CloudFront | TotalErrorRate |
| CloudFront | 4xxErrorRate |
| CloudFront | 5xxErrorRate |
| CloudFront | CacheHitRate |
| AWS WAF | AllowedRequests |
| AWS WAF | BlockedRequests |
| Amazon S3 | BucketSizeBytes |
| Amazon S3 | NumberOfObjects |

Some CloudFront and S3 metrics require additional monitoring configurations.

CloudFront global metrics are accessed through CloudWatch in the us-east-1 Region.

CloudWatch alarms can notify the operations team when error rates or other operational metrics exceed predefined thresholds.

## Access Logging

```text
CloudFront Access Logs ──┐
AWS WAF Logs ────────────┼──→ Centralized Log Storage
S3 Audit Logs ───────────┘
```

Logging can provide visibility into website requests, security events, and storage activity.

Production logging capabilities include:

- CloudFront access logs
- AWS WAF request logs
- S3 server access logging
- CloudTrail S3 data events

Logs can support security investigations, website analytics, troubleshooting, and compliance requirements.

Logging destinations, access permissions, and retention policies should be configured according to security requirements.

## Backup and Disaster Recovery

Amazon S3 provides durable object storage, but additional data protection may be required.

Recommended configurations include:

- Enable S3 Versioning.
- Maintain website source files in version control.
- Configure lifecycle policies for previous object versions.
- Protect backup access using IAM policies.
- Enable cross-region replication where required.
- Test restoration of deleted or modified website files.

S3 versioning can help recover accidentally deleted or overwritten objects.

For critical websites requiring regional failover, replicated website content and a secondary CloudFront origin can provide additional resilience.

## Cost Optimization

The architecture avoids the operational costs associated with traditional compute infrastructure.

Cost optimization strategies include:

- Configure appropriate CloudFront cache policies.
- Enable content compression.
- Optimize image and static asset sizes.
- Use versioned asset filenames.
- Minimize unnecessary cache invalidations.
- Configure S3 lifecycle policies.
- Select appropriate CloudFront price classes.
- Configure access log retention.
- Monitor AWS WAF request processing costs.
- Use AWS Budgets for spending visibility.

CloudFront caching reduces repeated S3 origin requests and associated request charges.

Actual costs depend on storage volume, request frequency, data transfer, and security configurations.

## Security Considerations

- Enable S3 Block Public Access.
- Use Origin Access Control for the S3 origin.
- Restrict the bucket policy to the authorized CloudFront distribution.
- Require HTTPS communication.
- Protect the website using AWS WAF.
- Use least-privilege IAM permissions.
- Encrypt website objects at rest.
- Configure appropriate TLS security policies.
- Monitor blocked and suspicious requests.
- Protect logging destinations against unauthorized access.
- Avoid storing sensitive information in frontend application files.

## Reliability Considerations

- Use Amazon S3 Standard for frequently accessed website files.
- Configure appropriate cache expiration policies.
- Enable S3 Versioning.
- Maintain website source code in version control.
- Monitor CloudFront error rates.
- Configure deployment validation.
- Support website rollback through versioned assets.
- Test recovery from accidental file deletion.
- Consider secondary origins for regional resilience.

## AWS Well-Architected Framework

| Pillar | Architecture Implementation |
|---|---|
| Operational Excellence | Automated deployment, logging, CloudWatch |
| Security | OAC, private S3, WAF, ACM, IAM |
| Reliability | Managed DNS, durable storage, distributed content delivery |
| Performance Efficiency | CloudFront caching and content compression |
| Cost Optimization | Managed services, cache optimization, lifecycle policies |
| Sustainability | Reduced compute infrastructure and repeated origin requests |

## Key Design Decisions

- Amazon S3 provides scalable static website storage.
- The S3 bucket remains private.
- CloudFront provides globally distributed content delivery.
- Origin Access Control authorizes secure origin requests.
- Route 53 provides custom domain resolution.
- AWS Certificate Manager enables HTTPS communication.
- AWS WAF protects against common application-layer threats.
- CloudFront caching reduces latency and origin workload.
- Managed AWS services eliminate traditional server maintenance.
- Monitoring and logging provide additional operational visibility.

## Architecture Benefits

- Global website accessibility
- Low-latency content delivery
- Secure private object storage
- HTTPS protection
- Managed web application security
- Automatic scalability
- Reduced infrastructure maintenance
- High storage durability
- Cost-efficient content delivery
- Improved website performance

## Real-World Use Cases

- Personal portfolio websites
- Corporate websites
- Product landing pages
- Documentation websites
- Static blogs
- Marketing websites
- React, Angular, and Vue static frontends
- Educational content platforms
- Static frontend components of cloud-native applications

## Design Scope

This architecture represents a high-level AWS reference design for secure global static website hosting.

Route 53 provides DNS resolution, while AWS Certificate Manager, AWS WAF, and Origin Access Control are integrated with CloudFront rather than acting as separate application traffic proxies.

The S3 bucket uses a private REST origin instead of a public S3 website endpoint.

Monitoring, CI/CD automation, object versioning, backup configurations, and cross-region recovery are recommended production extensions beyond the simplified architecture diagram.

The proposed architecture is a system design exercise rather than a deployed and production-tested environment.
