---
title: "5.5 Testing and monitoring"
weight: 5
draft: false
---

Run these tests on the flashrush-manual resources in us-east-1, using the same account as section 5.3. Complete the infrastructure in section 5.3 and frontend deployment in section 5.4 first.

Lambda Test invocations and SQS messages can create orders and change DynamoDB data. Use approved test accounts and isolated fixtures in the confirmed manual environment. Repeated Console clicks do not establish concurrent load, and results from the reference flashrush-lab environment do not establish results for this deployment.

## 5.5.1 Test the backend from Lambda

The events below exercise Lambda, SQS, the Worker and DynamoDB directly. They bypass API Gateway and CORS; section 5.5.2 checks the browser path. These tests change actual lab data.

### 5.5.1.1 Create an order

Use manual-sku-001 with initial stock 10 and an active campaign containing that product, with maxQtyPerOrder=1.

1. Open Lambda → flashrush-manual-api → Test → Create new event.
2. Name it CreateOrderManual and select Private if a sharing option is available.
3. Paste the event below into the JSON editor, save it and run Test once.
4. Open the execution result, inspect body and statusCode, and record the returned orderId.

```json
{
  "version": "2.0",
  "rawPath": "/orders",
  "headers": {"content-type": "application/json", "idempotency-key": "f2b648ce-807e-47e6-bc5a-968d98fab301"},
  "requestContext": {"requestId": "manual-order-001", "http": {"method": "POST", "path": "/orders"}},
  "body": "{\"productId\":\"manual-sku-001\",\"quantity\":1}",
  "isBase64Encoded": false
}
```

The sample UUID is only for lab fixtures. Keep real order tokens private. The API requires a lowercase UUIDv4; running the same event again retries the same purchase intent.

Expect statusCode 202 and an orderId on initial acceptance. A replay may return 200 once the order has reached a terminal state. A successful Lambda invocation whose response contains statusCode 503 still needs investigation.

### 5.5.1.2 Check DynamoDB and Worker logs

1. Open DynamoDB → Tables → the manual Orders table → Explore table items.
2. Query the orderId partition key using the returned ID, choose Run and open the item.
3. Refresh after a few seconds if its status is still PENDING.
4. Open Products → Explore table items and find manual-sku-001.
5. With initial stock 10 and no other orders, expect CONFIRMED and stock=9.
6. Open Lambda Worker → Monitor → View CloudWatch logs and find the matching invocation.
7. If processing has not started, check Worker → Configuration → Triggers for Enabled, then inspect SQS Monitoring.

Keep the recorded status and stock unchanged while investigating. A long wait alone does not mean the order is FAILED.

### 5.5.1.3 Look up an order with its token

Create a GetOrderManual event. Replace YOUR_ORDER_ID in both locations with the actual ID:

```json
{
  "version": "2.0",
  "rawPath": "/orders/YOUR_ORDER_ID",
  "headers": {"x-order-token": "f2b648ce-807e-47e6-bc5a-968d98fab301"},
  "requestContext": {"requestId": "manual-read-order", "http": {"method": "GET", "path": "/orders/YOUR_ORDER_ID"}}
}
```

Save and run Test. Expect 200 with the order status. Remove x-order-token and test again: expect 404. An incorrect token should also return 404.

### 5.5.1.4 Test retries and invalid input

1. Run CreateOrderManual again with the original key and body. Expect the same orderId and no further stock decrement.
2. Copy the event, keep its key and change productId to manual-sku-other. With the original order already stored, expect 409 for the conflicting payload.
3. Use a new key with quantity=2 while maxQtyPerOrder=1. Expect 409 CAMPAIGN_QUANTITY_LIMIT. Test quantity=0 or a fractional quantity separately with a new key; expect validation status 400.
4. Restore the original event. Use a different UUIDv4 whenever you intend to create a new purchase.

Confirm product reads, queue delivery, stock processing and retries before continuing with browser tests.

## 5.5.2 Test through the browser

### 5.5.2.1 Trace the website request to DynamoDB

1. Copy the domain from the manual CloudFront distribution and open it over HTTPS.
2. Open a product and place a permitted test order. Wait for the final UI status and record orderId.
3. Find that ID in DynamoDB Orders. Check Products to confirm stock decreased once from its previous value.
4. Refresh the product page and /orders directly; neither should return AccessDenied.
5. Open /assets/does-not-exist.js. Expect an error, not index HTML with status 200.
6. Open the S3 object URL in a private browser window. Access should be denied.
7. In DevTools → Network → Fetch/XHR, check that products/orders requests reach the manual API. Redact tokens before capturing evidence.

### 5.5.2.2 Check stock with three purchase intents

1. In DynamoDB Products, create a fixture using section 5.3.1. Set productId to manual-stock-two-001, stock and initialStock to 2, and saleEndsAt to a future time.
2. Add the fixture to productIds in an active campaign with maxQtyPerOrder=1.
3. In Lambda API → Test, create three POST events using section 5.5.1.1, the new productId and the separate keys below.
4. Run them one at a time, record each returned orderId and wait for the Worker.
5. Expect two CONFIRMED orders and stock=0. The third intent may return 409 at intake or be accepted and later become OUT_OF_STOCK. All three requests do not have to return 202.
6. Replay event A with its original key. Expect the same orderId without another stock decrement.

| Event | Sample key for lab fixtures only |
|---|---|
| StockTwoA | 37c295a6-ae82-483c-b6c3-62cc0c788101 |
| StockTwoB | 37c295a6-ae82-483c-b6c3-62cc0c788102 |
| StockTwoC | 37c295a6-ae82-483c-b6c3-62cc0c788103 |

This checks sequential behavior. It does not establish a benchmark of 100 concurrent requests; manual clicks cannot guarantee concurrent load.

### 5.5.2.3 Deliver a duplicate message to the Worker

1. Use a separate fixture with stock=2. Create one order and wait for CONFIRMED and stock=1.
2. Open its Orders item and record orderId, productId, quantity and correlationId.
3. Open SQS → the manual main queue → Send and receive messages.
4. Replace the placeholders below with the confirmed order's values, then send the message.

```json
{
  "schemaVersion": "1.0",
  "orderId": "YOUR_CONFIRMED_ORDER_ID",
  "productId": "YOUR_FIXTURE_PRODUCT_ID",
  "quantity": 1,
  "correlationId": "YOUR_ORDER_CORRELATION_ID"
}
```

5. Find worker_terminal_noop with the matching orderId in CloudWatch Worker logs.
6. After confirming that the Worker handled the duplicate, check that stock remains 1 and the order remains CONFIRMED.

Reading stock immediately after sending the message is insufficient: the Worker may not have processed it yet.

### 5.5.2.4 Check retries and the DLQ

Use an isolated manual environment when nobody else is demonstrating it, and allow enough time to observe the result.

1. Record the DLQ message count before testing.
2. Send exactly one message to the main queue: `{"schemaVersion":"invalid","labTest":"dlq-retry-manual-001"}`.
3. Look for worker_retry in Worker logs. The event source mapping must have ReportBatchItemFailures enabled.
4. Allow retries with visibility timeout 90 seconds and maxReceiveCount=5. This takes minutes; completion time is not fixed.
5. Open the DLQ → Poll for messages and find the test body. Polling temporarily hides messages and can affect the visible-message metric.
6. Save evidence, then delete only the tagged invalid message. Redriving this deliberately invalid schema will fail again.
7. Check that queues and alarms have settled. Do not purge the queue.

This test message has no corresponding order. It checks retry/DLQ behavior, not recovery of a PENDING order. DLQ arrival does not automatically change an Orders record to FAILED.

### 5.5.2.5 Record the evidence

Record the time, account/region, fixture productId, stock before/after, orderId and status, duplicate-processing log and alarm history. Capture actual results with tokens redacted. A React mock dashboard cannot establish AWS behavior.

## 5.5.3 Check CloudWatch Alarm, SNS and email delivery

Wait until normal orders have finished in the isolated manual environment. This test sends a message directly to the DLQ to check metric-to-alarm-to-SNS delivery. It does not establish redrive from the main queue.

1. Open SQS → flashrush-manual-dlq → Send and receive messages.
2. Enter body `{"labTest":"notification-only","runId":"manual-alert-001"}`.
3. Send it once to the DLQ, not the main queue.
4. Open CloudWatch → Alarms → flashrush-manual-dlqalarm.
5. Wait for the metric and alarm evaluation. This can take several minutes or longer if the queue has just resumed activity. Avoid repeatedly sending more messages.
6. Refresh and check for ALARM. In History, find the successful SNS action.
7. Check the recipient's inbox and spam folder for the actual email.
8. Return to the DLQ → Send and receive messages → Poll for messages.
9. Open the message and verify runId=manual-alert-001. Select only that message, choose Delete and confirm.
10. Leave other messages untouched; Purge queue would remove them too.
11. Wait for the alarm to return to OK as the metric falls. Investigate any remaining real messages instead of forcing the alarm state.
12. Record the SNS action result and email receipt separately.

SNS Publish message in section 5.3.8 checks only the SNS-to-email path. It does not replace this metric alarm test.

## 5.5.4 Troubleshoot in the Console

| Symptom | Where to look | What to check |
|---|---|---|
| ImportModuleError | Lambda Code and Runtime settings | app.py at the root, app.api/app.worker handlers, code deployed |
| Invocation succeeds but response is 503 | Lambda result, CloudWatch | Permissions, environment variables, table/queue names |
| No logs | IAM and log group | Group exists, ARN matches, an invocation occurred |
| Worker AccessDenied | Worker role | GetItem/UpdateItem/ConditionCheckItem on the intended tables |
| Order remains PENDING | Worker Triggers, SQS Monitoring | Enabled mapping, correct queue, permissions and concurrency |
| Failed message disappears without reaching DLQ | Event source mapping | ReportBatchItemFailures enabled |
| HTTP 404 | API Routes and Stages | Correct method/path; $default does not add /prod |
| HTTP 500/503 | Integration, Lambda permissions/logs | Payload 2.0, invoke permission and runtime |
| Browser CORS error | API CORS | Exact HTTPS origin and required headers |
| HTTP 429 | Stage throttling | Wait before retrying; retain the key for the same intent |
| CloudFront 403 | Origin, OAC, S3 policy | REST origin, exact SourceArn, index at bucket root |
| Route refresh returns 403 | Function and Behaviors | Function published LIVE and associated with Viewer request |
| JavaScript request returns HTML | S3 MIME, rewrite | Assets excluded from rewrite; errors not converted to HTML 200 |
| Website uses an old API or mock | Build configuration, invalidation | Rebuild with the manual URL, upload and invalidate |
| Email does not arrive | SNS, Alarm History | Confirmed subscription, topic policy, alarm action, spam folder |
| Resource name already exists | Service resource list | Owner and prefix before reuse |

Investigate one layer at a time: Lambda Test, HTTP GET, then the website. Find the failing layer before changing several configurations.

## 5.5.5 Demo acceptance checklist

- [ ] All five DynamoDB tables are ACTIVE, keys match the schema and stock is a Number.
- [ ] SQS uses a Standard main queue and DLQ, visibility 90 seconds and maxReceiveCount=5.
- [ ] Two separate IAM roles trust Lambda and contain the permissions needed for their tasks.
- [ ] Both Lambda functions have all five modules deployed, correct handlers, an Enabled mapping and partial batch failures.
- [ ] API Gateway has all public/protected routes, JWT authorizer/scope, payload 2.0 and correct CORS.
- [ ] S3 contains dist contents at the bucket root, remains private and serves correct MIME types.
- [ ] CloudFront uses OAC, the correct policy, HTTPS and a LIVE rewrite function; direct route refresh works.
- [ ] The SNS subscription is confirmed and email receipt has been checked.
- [ ] CloudWatch log retention is seven days and all three alarms use the correct dimensions.
- [ ] Cognito client/issuer values match; Customers has sort key recordId; Lambda has all table/Cognito/monitoring variables.
- [ ] Login/logout, ownership and customer/warehouse/owner RBAC have been tested independently.
- [ ] The website calls the manual API; guest and authenticated checkout reach terminal states with the expected stock.
- [ ] Retries and duplicate messages do not decrement stock again.
- [ ] Sequential tests are identified separately from concurrent-load tests.
- [ ] Evidence and a resource inventory are ready for manual cleanup.

## 5.5.6 Screenshots and supporting evidence

The [service guides in section 5.3]({{< relref "/5-Workshop/5.3-Infrastructure/" >}}) contain Lambda Test, Orders CONFIRMED, Products, SNS confirmation and CloudWatch configuration screenshots. For acceptance, correlate stock before/after, order ID, Worker logs, Alarm History and email from the same test run.

Record product ID, stock before/after, orderId, final status and UTC time. Keep real Idempotency-Key/X-Order-Token values private.

The guest checkpoint requires at least one CONFIRMED order, a recorded replay test and an alert test. Full acceptance also requires the login, authenticated checkout and permission tests below, with actual results.

## Investigate long-running PENDING orders

1. Record time, orderId, createdAt/updatedAt and enqueueState/attempt count. Redact tokens and hashes from shared screenshots.
2. If PENDING lasts around 300 seconds, inspect IAM, the trigger, queues, DLQ and logs. This is an investigation threshold, not an SLA.
3. For SENT, check the Worker first. For UNKNOWN/SENDING, inspect the lease and whether SQS may already have received the message. Do not send arbitrary messages or manually mark the order CONFIRMED.
4. Retry POST only with the original key and payload through the API's retry mechanism. If the send-attempt limit is reached, ask the responsible operator to investigate. This manual workshop does not deploy an automatic reconciliation job.
5. Mark PASS only after collecting results. Historical lab evidence reports 100 orders, with 10 CONFIRMED and 90 OUT_OF_STOCK, using at most 10 client workers. Those results do not establish 100 simultaneous requests or verify the new manual environment.

For each case, record UTC, namespace/account/region, source commit or artifact, stock before/after, orderId, HTTP/status, expected/actual, matching logs and PASS/FAIL/not run. Keep tokens out of the public report. Separate unit/Moto results, reference-lab results and results from the rebuilt manual environment.

Every new fixture must belong to productIds in an active campaign with maxQtyPerOrder=1. Creating only the Products record will cause the purchase to be rejected.

## Full-project configuration

Use the complete configuration on this page together with [5.3.10 Cognito]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.10-Cognito/" >}}). Use the pool, client and tables from your manual environment.

## Required full-feature acceptance

Start with read-only checks: anonymous products/campaigns requests return 200, protected /me/profile without a token returns 401, and JWT routes/scopes/CORS match the configuration. Login/logout changes sessions and purchases change data, so use approved accounts and isolated fixtures.

- A customer with verified email signs in at /auth and reaches /account. Profile, cart and history remain private to that account.
- An owner uses the same login form and reaches /admin. Warehouse cannot edit products/campaigns, support cannot manage users and customers cannot write admin endpoints.
- Add cart items, quote a voucher and retry checkout with the same key/payload. Compare server subtotal/discount/net with the saved order.
- For the final voucher use, competing intents create at most one redemption. A failed order does not consume stock or usedCount; replay does not decrement them again.
- Logout clears customer and staff sessions. The browser window used to sign out must not retain access through the previous session.
- Monitoring identifies CloudWatch as its source and uses the correct region. Missing datapoints remain distinguishable from zero.

Keep registration/invitation emails and purchases within the approved scope. Save redacted screenshots with commit, time, namespace and expected/actual results.

### Check Cognito-related failures

Separate token/email/client failures returning 401, role failures returning 403 and IAM/configuration failures returning 5xx. Test owner, customer and restricted staff identities independently. HTTP 200 for a SPA deep link does not establish authorization.
