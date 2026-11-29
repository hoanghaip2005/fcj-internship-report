# FLASHRUSH Serverless Flash Sale

## Problem statement

A Flash Sale receives bursts of purchase requests against limited inventory. Naive read-then-write processing can oversell; client retries and duplicate queue messages can create repeated orders or stock decrements. The project separates request acceptance from fulfillment, protects stock with conditional transactions, and makes failures observable.

## Proposed Solution

Deploy a guest purchase workflow manually through AWS Management Console in US East (N. Virginia), us-east-1, under flashrush-manual-*.

| Component | Purpose |
|---|---|
| React, private S3 and CloudFront OAC | Serve the website over HTTPS without exposing the S3 bucket |
| API Gateway HTTP API | Route six public product, campaign and order operations to Lambda |
| Lambda API | Validate campaign and purchase input, enforce idempotency, record PENDING and enqueue work |
| Standard SQS queue and DLQ | Buffer processing, allow retries and isolate repeatedly failing messages |
| Lambda Worker | Process queue messages, handle duplicates and update order/stock atomically |
| DynamoDB Products, Orders and Campaigns | Store catalog, inventory, order state, campaign rules and idempotency-related data |
| IAM | Separate least-privilege API and Worker execution roles |
| CloudWatch and SNS | Record logs, monitor queue age/errors/DLQ and notify a confirmed subscriber |

Both Lambda functions use the pinned source modules documented in workshop section 5.2. Public routes are GET /products, GET /products/{productId}, GET /campaigns, GET /campaigns/{campaignId}, POST /orders and GET /orders/{orderId}. Configure PRODUCTS_TABLE, ORDERS_TABLE, CAMPAIGNS_TABLE and QUEUE_URL consistently.

## End to end workflow

1. Browser loads React through CloudFront. CloudFront retrieves objects from private S3 using OAC; the bucket remains private.
2. React calls API Gateway directly over HTTPS to read products and campaigns. API CORS permits the exact website origin.
3. A guest submits a purchase with an idempotency key. The basic workshop campaign limits a purchase to one unit, although backend validation supports a broader quantity range.
4. Lambda API validates product/campaign rules, records PENDING and sends a message to the main SQS queue. HTTP 202 means accepted, not fulfilled.
5. Lambda Worker receives SQS work and checks the authoritative order. A terminal duplicate produces no additional stock decrement.
6. DynamoDB conditional/transactional writes enforce inventory and persist CONFIRMED or OUT_OF_STOCK.
7. The browser polls GET /orders/{orderId} with X-Order-Token and displays the terminal result. Replaying the same key/payload returns the same intent.
8. Technical failures are retried through partial batch response. The main queue uses a 90-second visibility timeout and maxReceiveCount=5 before DLQ isolation.
9. CloudWatch monitors Worker Errors, main-queue oldest-message age and DLQ visible messages. Alarm actions publish to SNS, which delivers to the confirmed email subscriber.
10. Preserve test evidence and remove only the workshop-owned resources after the exercise.

The order write and SQS send are separate operations; PENDING/enqueue-state investigation is required when intake is interrupted. DLQ arrival does not automatically change an order to FAILED. Sequential manual tests do not demonstrate concurrent-load capacity.

## Additional (Optional)

Acceptance checks cover a confirmed order with matching stock change, same-key replay, conflicting input, duplicate queue delivery and a controlled low-stock fixture. Retry/DLQ and CloudWatch Alarm-to-SNS-to-email tests require their own matching logs and results. Direct SNS Publish only proves the topic-to-email path.

The guest track excludes customer login infrastructure, admin features, real payment/shipping and production operations. Those capabilities in the larger repository are separate extensions. No EC2 or NAT Gateway is required for the guest architecture.

The accompanying editable architecture is FLASHRUSH-architecture.xml. It shows website delivery, browser-to-API requests, intake, queue processing, all three tables, IAM roles and monitoring. It is a design diagram, not evidence that resources are currently deployed.

## Cost

### Workload and Calculator result

An AWS Pricing Calculator estimate was saved on 29 November 2026:

https://calculator.aws/#/estimate?id=929706ba9f5983af8953421381f1cd5e360af29a

The saved estimate displays **USD 0.67/month**, **USD 0.00 upfront**, and **USD 8.04 for 12 months**, excluding tax. It uses the Calculator's selected service allowances, including Lambda Free Tier and one CloudFront Free flat-rate plan. Eligibility and actual usage must be checked for the target account. This is an estimate, not a bill or a deployment verification.

| Service | Saved Calculator input | Displayed USD/month |
|---|---|---:|
| API Gateway | 10,000 HTTP API requests/month; 34 KB average request | 0.01 |
| CloudFront | One Free flat-rate plan; target workload 1 GB website transfer/month | 0.00 |
| CloudWatch | 0.5 GB standard log ingest/month; three standard-resolution alarm metrics | 0.55 |
| Lambda | 11,000 invocations/month; 256 MB; 200 ms; Free Tier selected | 0.00 |
| DynamoDB | On-demand; 0.1 GB total storage; 1 KB average item; 11,000 standard writes and 20,000 eventually consistent reads/month | 0.04 |
| S3 | 0.1 GB Standard; 1,000 PUT/COPY/POST/LIST and 10,000 GET/other requests/month | 0.01 |
| SQS | 140,000 Standard requests/month, including polling and send/receive/delete | 0.06 |
| SNS | Conservative allowance of 1 million publish requests/month and 100 email notifications/month | 0.00 |
| **Total displayed by Calculator** | Per-service rounding applies | **0.67** |

The estimate is for a low-volume, month-long workshop, not a peak-load forecast. DynamoDB writes above are standard operations in the saved estimate; actual transactional writes consume additional units. Scan cost depends on data scanned rather than HTTP request count. Lambda is estimated on x86 conservatively; the guide uses ARM64. Verify the exact architecture, transaction mix, retries, SQS pollers and request sizes when revising the estimate.

### Budget and optimization

Use a USD 5 monitoring budget with alerts at 50%, 80% and 100%; this does not stop spending automatically. Allow a 50% contingency above the displayed Calculator total: approximately USD 1.01/month after rounding.

- Use serverless pay-per-request services and DynamoDB on-demand capacity for intermittent lab traffic.
- Confirm Free Tier or credit eligibility; do not assume a zero bill.
- Keep Worker concurrency bounded and use long polling; repeated empty receives and retries still count toward usage.
- Set log retention to seven days, avoid sensitive payloads and unnecessary debug volume.
- Cache immutable frontend assets; publish assets before the index and limit invalidations.
- Apply S3 Lifecycle expiration only to disposable temporary evidence; keep active website assets and rollback files until no longer required.
- Do not add NAT Gateway, provisioned concurrency, reserved DynamoDB capacity or paid CDN plans without a workload reason.
- Disable/delete owned workshop resources after preserving evidence and inspect Billing after its reporting delay.

## References

- Workshop source and configuration: https://github.com/hoanghaip2005/fcj-internship-report
- AWS Pricing Calculator: https://calculator.aws/
- Calculator assumptions: https://aws.amazon.com/calculator/calculator-assumptions/
