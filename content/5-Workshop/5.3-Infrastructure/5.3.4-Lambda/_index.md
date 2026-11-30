---
title: "5.3.4 AWS Lambda"
weight: 4
draft: false
---

## Create API and Worker from the same source

Prerequisites: five tables, SQS/DLQ, Cognito and complete execution roles. Use the SHA in 5.2 for frontend and backend.

1. Lambda → Create function → Author from scratch → `flashrush-manual-api`; Python 3.12, ARM64, API role. Create all five modules at Code root as below; Deploy.
2. Runtime settings → Handler `app.api` → Save; General configuration → 256 MB, timeout 15 seconds, no VPC.
3. Environment variables → Edit → enter all settings below, including Cognito and monitoring; Save and verify. Ignore older three/four-variable screenshots.
4. Create `flashrush-manual-worker` with the same modules/shared settings, handler `app.worker`, Worker role, Python 3.12/ARM64, 256 MB/15 seconds.
5. Worker → Add trigger → main SQS queue ARN; batch size 1, window 0, maximum concurrency 5 if quota permits; enable ReportBatchItemFailures. Wait for Enabled; do not create duplicate mappings.
6. API → Test → use the HTTP API 2.0 event below; require statusCode=200 and items JSON, not merely Lambda succeeded. This does not test Gateway/CORS.

```json
{"version":"2.0","rawPath":"/products","requestContext":{"http":{"method":"GET"}},"headers":{},"body":"","isBase64Encoded":false}
```


Both API and Worker packages must include app.py, business.py, customer.py, monitoring.py and vouchers.py at package root from one reviewed revision. Handlers remain app.api/app.worker. Configure both functions from the manual inventory:

```dotenv
PRODUCTS_TABLE=flashrush-manual-products
ORDERS_TABLE=flashrush-manual-orders
CAMPAIGNS_TABLE=flashrush-manual-campaigns
CUSTOMERS_TABLE=flashrush-manual-customers
BUSINESS_TABLE=flashrush-manual-business
QUEUE_URL=YOUR_MANUAL_MAIN_QUEUE_URL
USER_POOL_ID=YOUR_MANUAL_POOL_ID
USER_POOL_CLIENT_ID=YOUR_MANUAL_PUBLIC_CLIENT_ID
CUSTOMER_CLIENT_ID=YOUR_MANUAL_PUBLIC_CLIENT_ID
CUSTOMER_ISSUER=https://cognito-idp.us-east-1.amazonaws.com/YOUR_MANUAL_POOL_ID
```

API also needs MONITORING_API_FUNCTION, MONITORING_WORKER_FUNCTION, MONITORING_QUEUE_NAME, MONITORING_DLQ_NAME and MONITORING_ALARM_NAMES for the manual namespace. Environment names do not grant IAM permissions. Do not enable legacy API-key bypass to avoid JWT, or place secrets in VITE variables. Retain SQS partial batch failures and visibility settings.

### Cognito mapping

USER_POOL_CLIENT_ID and CUSTOMER_CLIENT_ID must equal frontend client ID and authorizer audience. CUSTOMER_ISSUER must be the exact pool issuer. Business identity reads live Cognito groups; customer identity requires verified email.

API: set monitoring variables to match alarm names in 5.3.9:

```dotenv
MONITORING_API_FUNCTION=flashrush-manual-api
MONITORING_WORKER_FUNCTION=flashrush-manual-worker
MONITORING_QUEUE_NAME=flashrush-manual-orders
MONITORING_DLQ_NAME=flashrush-manual-dlq
MONITORING_ALARM_NAMES=flashrush-manual-dlqalarm,flashrush-manual-queueagealarm,flashrush-manual-workererroralarm
```

## Reference Console screenshots

Historical images illustrate Console locations only. Fewer-table/variable/route settings in images are not the target; follow the full instructions above. Images do not establish manual acceptance.

![Historical Console evidence 1](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-01.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 2](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-02.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 3](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-03.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 4](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-04.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 5](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-05.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 6](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-06.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 7](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-07.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 8](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-08.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 9](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-09.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 10](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-10.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 11](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-11.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 12](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-12.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 13](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-13.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 14](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-14.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 15](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-15.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 16](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-16.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 17](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-17.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 18](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-18.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 19](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-19.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 20](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-20.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 21](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-21.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 22](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-22.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 23](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-23.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 24](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-24.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 25](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-25.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 26](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-26.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 27](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-27.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 28](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-28.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 29](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-29.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 30](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-30.png)

*Reference image; compare with the complete settings above.*
