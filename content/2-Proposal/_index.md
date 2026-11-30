---
title: "Proposal"
weight: 2
chapter: false
pre: "<b>2. </b> "
---

# Proposal for the FLASHRUSH Serverless Flash Sale System on AWS

## 1. Problem and solution overview

FLASHRUSH is a limited-stock sales application built with React, Python and AWS Serverless services. It addresses concurrent purchase requests when inventory is limited, while preventing duplicate orders or repeated stock deductions when a customer retries a request.

React provides the interface. An HTTP API accepts requests and passes them to Lambda. SQS holds order requests for the Worker to process asynchronously. DynamoDB transactions update related records together to protect inventory and order state.

The application also includes customer and staff sign-in through Cognito, shopping carts, vouchers, checkout and order history. Administration checks permissions by role, and monitoring helps users track system activity.

## 2. Problem statement and objectives

Concurrent purchases of limited stock can cause overselling without protected reads and updates. Retried requests or redelivered SQS messages can duplicate orders or stock decrements. For multi-product carts and vouchers, the server must also check prices, campaign windows, purchase limits and promotion usage while protecting each customer's private data.

- Separate request intake from order processing using HTTP API, Lambda and SQS.
- Validate business rules in the backend; use transactions and idempotency to protect stock, orders and voucher redemptions.
- Authenticate through Cognito and enforce JWT validation and per-endpoint permissions on the server.
- Provide profiles, carts, order history, administration and monitoring through real APIs.
- Supply logs, metrics, alerts, test criteria and cleanup procedures for reproducible practice.

## 3. Scope

| In scope | Behavior to provide and verify |
|---|---|
| Catalog and campaigns | Read Products/Campaigns; enforce sale windows and purchase limits in the backend |
| Shared login | Cognito User Pool, email verification, the `/auth` page, logout and session checks |
| Customer data | Profiles, addresses, carts and order history associated with the Cognito `sub` |
| Authenticated checkout | Select cart lines, obtain server price/voucher quotes and submit an idempotency key |
| Order processing | SQS and Worker process grouped orders; transactions protect stock, status and redemption |
| Guest flow | Buy a single product through `/orders`; read it with `X-Order-Token`, separately from account history |
| Administration | `owner`, `manager`, `warehouse` and `support` groups; backend checks per endpoint |
| Monitoring | Monitoring API reads actual CloudWatch data; logs, metrics, alarms and SNS email |
| Website and documentation | React on private S3/CloudFront; instructions for ten services, five tables and cleanup |

The backend accepts integer quantities from 1 to 100 and then checks campaign limits. `maxQtyPerOrder=1` is the basic demo fixture setting, not a universal product limit. Administration and Monitoring have real APIs; the UI countdown does not replace backend sale-window validation.

Out of scope: real payment processing, carrier integration and commercial operating commitments. COD/standard delivery options support the demo and do not establish actual payment or delivery transactions.

## 4. Solution architecture

### 4.1. Services and data

| Service | Role and selection rationale |
|---|---|
| Amazon S3 | Stores static frontend files privately without a dedicated web server |
| Amazon CloudFront | Delivers HTTPS through a CDN; OAC restricts access to the S3 origin |
| Amazon API Gateway | Provides HTTP API, Lambda integration, JWT authorizer and origin-specific CORS |
| AWS Lambda | Separates event-driven API/Worker processing to reduce server administration |
| Amazon DynamoDB | Five tables organized by access patterns; conditional writes and transactions protect consistency |
| Amazon SQS | Buffers requests with retry/DLQ support; requires duplicate-safe message processing |
| Amazon Cognito | Manages identities, email verification and tokens; groups support backend RBAC |
| AWS IAM | Provides separate execution roles scoped to responsibilities and resource ARNs |
| Amazon CloudWatch | Supplies logs, metrics, alarms and operational data for the Monitoring API |
| Amazon SNS | Delivers alerts to confirmed email recipients, separate from business processing |

| DynamoDB table | Key | Main data |
|---|---|---|
| Products | `productId` | Products, prices and stock |
| Orders | `orderId` | Orders, status and idempotency |
| Campaigns | `campaignId` | Campaign windows, product lists and purchase limits |
| Customers | `userId` + `recordId` | Customer profiles, carts, order-history indexes and checkouts |
| Business | `id` | Vouchers, redemptions and stock-adjustment journals |

Manual table names use the `flashrush-manual-` prefix. Do not mix reference-lab IDs, ARNs or domains with the manual inventory.

{{< architecture-figure lang="en" >}}

### 4.2. Access, authentication and order flow

1. The browser loads React through CloudFront, which reads private S3 through OAC. Catalog/campaign endpoints include public routes.
2. Customers and staff sign in at `/auth` using Cognito. The frontend uses an access token; `/auth/me` checks identity/groups to select the destination. API Gateway JWT validation and backend RBAC still control each protected request.
3. Customers store profiles/addresses/carts in Customers. The backend quotes prices/vouchers from server data rather than trusting browser-supplied totals or roles.
4. Checkout submits an idempotency key and the confirmed payload. The API writes the checkout and orders, then sends to SQS. `202 Accepted` means intake, not a completed purchase.
5. The Worker rechecks conditions and executes a transaction for stock, order/checkout status and redemption. Outcomes can be `CONFIRMED`, `OUT_OF_STOCK` or `FAILED` depending on business validation; technical errors are retried.
6. Customers retrieve checkouts/history using JWT and ownership checks. Guest lookup uses an order ID and `X-Order-Token`, not account ownership enforcement.
7. CloudWatch collects logs/metrics and forwards alarms to SNS. The Monitoring API reads CloudWatch for staff with appropriate permissions.

`/admin/users` is owner-only. Inventory is available to owner/manager/warehouse; customer management to owner/manager/support; monitoring to owner/manager. The backend reads current groups; hiding menus or accepting client-declared roles is not authorization.

### 4.3. Consistency, security and limitations

The Worker checks state and uses transactions to prevent a second stock decrement/redemption on SQS redelivery. The same key/payload must resolve to the same purchase intent; changed payloads with used keys must be rejected. Multi-product checkout needs atomicity tests when prices, campaigns or vouchers change.

DynamoDB writes and SQS sends are not one transaction. The guest flow has `enqueueState=UNKNOWN`, a 30-second lease and bounded send attempts. The workshop does not provision an automatic reconciliation scheduler or promise automatic recovery of every order. The DLQ does not automatically mark an order `FAILED`; recovery requires log and data inspection.

The design applies Well-Architected principles through least privilege, private S3/OAC, JWT/RBAC, duplicate-safe processing and operational visibility. SQS decouples load but adds order-result latency; transactions protect consistency but require request/cost accounting and contention tests. Log retention, bounded fixtures and cleanup support cost control. No measurements currently justify commitments to production throughput, an SLA or disaster recovery.

## 5. Feasibility

**Feasible at lab scale:** Python/React source, five-table schemas, policies and a route matrix are available. Managed/serverless services reduce server administration and can be deployed in dependency order.

Prerequisites include an authorized AWS account, appropriate IAM permissions, Git, Node.js 22.12+ and npm; Lambda uses Python 3.12. The Region is `us-east-1`, with the `flashrush-manual-*` namespace. The shared-login frontend was checked at commit `a870b73bc225454d43b4394f975c00b210c8b50f`; see [baseline and inventory instructions]({{< relref "/5-Workshop/5.2-Prerequisite/" >}}). Do not silently substitute `main` or assume every deployed lab module matches the same source revision.

**Full manual acceptance is pending:** Verify integration, effective permissions, tokens, checkout/retry, load behavior and alerts on the actual target. A feature's presence in source does not prove successful manual configuration or testing.

## 6. Implementation plan

| Planned phase | Work | Deliverable |
|---|---|---|
| Session 1 | Agree source, scope, workload, inventory and test criteria | Baseline, planned estimate and resource list |
| Sessions 2-3 | Create five tables, SQS/DLQ and Cognito pool/client/groups; then log groups, IAM execution roles and Lambda | Schemas, identity mapping and API/Worker configuration |
| Session 4 | Create API/routes/JWT/CORS; private S3, CloudFront/OAC and rewrites | Endpoint/domain in the same environment |
| Session 5 | Build with target API/Cognito settings; check login/logout, profile/cart and permissions | Browser-flow and authorization results |
| Session 6 | Test checkout/vouchers/replay/stock; configure and verify CloudWatch/SNS | Expected/actual results, logs, metrics and email evidence |
| Session 7 | Review languages, architecture and costs; clean up after preserving evidence | Acceptance report and remaining inventory |

This is a proposed schedule, not confirmation of completion. Adjust it to access permissions and actual results; see [deployment details]({{< relref "/5-Workshop/5.3-Infrastructure/" >}}).

## 7. Budget and cost control

The [AWS Pricing Calculator estimate](https://calculator.aws/#/estimate?id=615e36250dd5ff89f6f540c24fea257d7a22af35), saved on 29 November 2026, displays USD 1.41/month, USD 0.00 upfront and USD 16.92 for 12 months. It covers one FLASHRUSH lab in `us-east-1`, including Cognito and all five DynamoDB tables. These are planning figures, excluding tax, rather than measured spending or a load-test result.

| Service | Calculator USD/month |
|---|---:|
| Amazon Cognito | 0.00 |
| API Gateway HTTP API | 0.01 |
| Lambda API + Worker | 0.01 |
| DynamoDB | 0.25 |
| S3 | 0.01 |
| CloudFront | 0.13 |
| SQS | 0.28 |
| CloudWatch | 0.72 |
| SNS | 0.00 |
| IAM | 0.00 |
| Displayed total | 1.41 |

IAM has no separate charge for the roles and policies used here, so it has no Calculator line. Amounts are displayed to two decimals; the exported yearly service amounts may differ from monthly figures multiplied by 12 because of rounding.

### Workload assumptions

- One month, with a 730-hour allowance for resources left running. Cognito Essentials serves 100 monthly active customers and staff through a User Pool, with default Cognito email delivery, no SMS, federation, M2M or multi-region replication. Essentials is an estimate assumption; confirm the deployed pool tier.
- 10,000 HTTP API calls, including checkout, status polling, administration and 1,000 monitoring snapshots. A request averages 10 KB. Of these calls, 1,000 submit authenticated checkouts with two product lines each, producing up to 2,000 child orders. This scenario replaces the ambiguous older assumption of 1,000 orders.
- Lambda uses ARM64, 256 MB and an assumed 200 ms per invocation: 10,000 API invocations plus 1,100 Worker invocations, including a 10% retry allowance. No provisioned concurrency or SnapStart is planned. Duration must be measured after deployment.
- Products, Orders, Campaigns, Customers and Business together hold 0.5 GB. The model uses 4 KB items, 20,000 transactional item writes and 5,000 standard item writes: 180,000 WRUs after size and transaction multipliers. It budgets 100,000 strongly consistent 4 KB read equivalents, including queries/scans and condition checks. This is an aggregate allowance across five tables, not 25,000 API calls or a per-table charge.
- SQS Standard and DLQ use 700,000 requests, including empty receives and retry tests, with payloads no larger than 64 KB. The allowance includes five pollers at one receive per 20 seconds for 730 hours (657,000 receives), plus sends, deletes and retries. This models cost; it does not configure or guarantee Lambda's poller behavior.
- S3 stores 0.1 GB, with 1,000 PUT/COPY/POST/LIST and 10,000 GET requests. CloudFront uses pay-as-you-go with 1 GB and 10,000 HTTPS requests served from Asia Pacific edge locations. Its regional label in the export does not identify the delivery geography.
- CloudWatch ingests 0.5 GB of standard logs, monitors three standard-resolution alarm metrics and handles 16,000 metrics requested through GetMetricData (1,000 snapshots x 16 queries), plus an allowance of 1,000 other API calls. No paid custom metrics, AWS dashboards or Logs Insights queries are included. The lab retains logs for seven days; Calculator's storage option assumes one month and 15% compressed volume, so its archive allowance is conservative.
- SNS handles 100 publishes and 100 email deliveries to one confirmed subscriber. Cognito verification emails are separate from these alarm emails.

For two-line checkout, the API transaction writes six items: two orders, two history indexes, the checkout and the cart. The Worker updates stock, orders and checkout and may add campaign checks and voucher writes. The 20,000 transactional writes allow room above this base flow; re-estimate larger carts, frequent retries, large records or repeated scans. See the [workload JSON](/downloads/flashrush-console/cost-workload.json) for the downloadable inputs and export notes.

### Allowances and limits

USD 1.41 is not a total calculated uniformly before or after Free Tier. Calculator automatically applies the Cognito 10,000-MAU allowance and SNS allowances. Lambda was explicitly calculated without Free Tier; the API, DynamoDB, S3, SQS, CloudWatch and CloudFront inputs retain gross usage. Account-wide usage and credits can change the bill. If the Cognito allowance is exhausted, 100 Essentials MAUs at USD 0.015 add USD 1.50/month at that rate.

The CloudFront form did not provide a Functions input. Budget a separate USD 0.001/month for 10,000 rewrite invocations at USD 0.10/million, before applicable allowances; it is not included in the displayed USD 1.41. Assume 20 invalidation paths/month within the shared 1,000-path allowance. Recalculate if other account usage consumes that allowance. See [CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/). No KeyValueStore, network calls from Functions, paid domain, SES, NAT Gateway, backup/PITR or real payment service is included.

The imported Console draft displays USD 1.29: its DynamoDB storage line prices 0.5 GB at zero, while the public estimate includes USD 0.125 for storage. The draft also retains an unconfigured Cognito line after a Console pricing error. Use the public link and downloaded export as the submission reference; the Console draft is not a complete substitute.

A proposed USD 5/month monitoring budget provides room for lab variations. It is a budget threshold, not a Calculator result or spending cap; no AWS Budget or alert was created during this estimate. Actual account charges were not verified because the Console cost widget denied access. Check Billing/Cost Explorer with authorized access after running the lab, and clean up owned resources after preserving evidence.

## 8. Risks and mitigation

| Risk | Mitigation |
|---|---|
| Overselling or repeated stock decrement/redemption | Transactions, idempotency, competing fixtures and before/after checks |
| PENDING/DLQ | Inspect enqueue state, queue/mapping/IAM/logs; use controlled recovery |
| Wrong pool/client/issuer or mixed environments | One JWT/Lambda/frontend inventory; distinguish 401/403/5xx failures |
| Excess privileges or customer data exposure | JWT, live-group RBAC and ownership tests; never log tokens/passwords |
| Incorrect CORS/deep links | Check origins, methods/headers and full rewrites; do not rewrite missing assets to HTML |
| Unexpected costs | Estimate the full workload, monitor billing and verify cleanup inventory |
| Confusing lab and manual evidence | Record source/artifact, time, environment and expected/actual results per case |

## 9. Acceptance criteria and evidence

- HTTPS website and private S3; refresh works for `/auth`, `/account/*`, `/cart/*` and `/admin/*`.
- Public catalog/campaign routes work; protected requests without a token return 401.
- Customers access only their own data; owner/warehouse/support/manager receive documented endpoint permissions. Verify logout using the old token.
- Profiles/addresses/carts, quotes/vouchers and checkout use server data; compare subtotal/discount/total with stored orders.
- Replaying the same key/payload creates no additional order, stock decrement or voucher use; changed payloads are rejected.
- With controlled test data, the total confirmed purchase quantity must not exceed stock, and concurrent voucher uses must stay within the usage limit.
- The Worker transaction must update stock, order/checkout status and voucher usage atomically. If it fails, no partial stock deduction or voucher redemption may remain. Intake records created earlier by the API still exist; the Worker transaction does not roll back intake.
- Correlate API/Worker logs, DynamoDB and SQS/DLQ; separately test metric → alarm → SNS → email. Direct SNS Publish proves only SNS → email.
- Preserve evidence before cleanup; inventory covers five tables, Cognito, authorizer and all manual resources. Do not delete shared pools/resources.

Each case needs commit/artifact, date, account/region/namespace, fixtures, expected/actual results and redacted screenshots/logs. Separate unit/Moto, reference AWS lab and rebuilt manual evidence. Configuration screenshots or SPA HTTP 200 responses cannot establish a business-test PASS. See [evidence status]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}}); accept results only for the environment and version actually tested.

## 10. Expected outcomes

Complete a full FLASHRUSH lab with authentication, authorization, asynchronous checkout and stock/voucher protection, supported by reproducible documentation. The report identifies verified behavior, remaining limitations and estimated costs without inferring production readiness from a demo.

## References

- [FLASHRUSH repository at the full baseline](https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale/tree/a870b73bc225454d43b4394f975c00b210c8b50f).
- [AWS Console workshop]({{< relref "/5-Workshop/" >}}).
- [Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html).
- [HTTP API JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html).
- [DynamoDB transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html).
- [Lambda with SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html).
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html).
