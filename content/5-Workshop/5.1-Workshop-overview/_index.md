---
title: "5.1 FLASHRUSH overview"
weight: 1
draft: false
---

FLASHRUSH is a flash-sale application that handles concurrent order requests against limited inventory. This workshop walks through deploying the application with sign-in, a shopping cart, vouchers, and staff permissions.

The full version uses ten AWS services and five DynamoDB tables in `us-east-1`, with the resource name prefix `flashrush-manual-`. Cognito and JWT handle authentication; the backend enforces role-based access control (RBAC). The guest version is kept as separate reference material.

## Goals

- Distinguish `202 Accepted` from a `CONFIRMED` checkout/order.
- Protect stock with transactions and prevent replay from decrementing it again.
- Verify login/logout, ownership, customer/warehouse/owner permissions and email alarms.

## Architecture and dependency order

{{< architecture-figure lang="en" >}}

*FLASHRUSH architecture with Cognito, JWT, five DynamoDB tables, authenticated checkout and role-based access control. See [5.5 Testing and monitoring]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}}) for test instructions and the [demo video](https://drive.google.com/file/d/1z2h2QY49NK0k1uhfzepWNxZrbwsTr-Vi/view?usp=sharing) for practical results.*

| Phase | Services and resources | Dependencies |
|---|---|---|
| 1 | DynamoDB: Products, Orders, Campaigns, Customers, Business; SQS: main queue/DLQ; Cognito: User Pool/client/groups | Record names, ARNs, Pool ID and Client ID from the same environment |
| 2 | CloudWatch log groups, then two IAM execution roles for API and Worker | Create log groups first, then scope permissions to the resources created |
| 3 | Lambda: API, Worker and SQS mapping | Package all modules; configure tables, queue and Cognito |
| 4 | API Gateway: public/protected routes, JWT authorizer, CORS | Use the manual environment's Lambda and Cognito |
| 5 | Private S3; CloudFront/OAC/SPA rewrite | Build with API URL and Cognito; align CORS with the website origin |
| 6 | SNS topic/email; CloudWatch metrics/alarms | Confirm subscription; verify alarm delivery to the actual inbox |

The table lists resources in the order they need to be created. Complete steps 1–6 in [5.3.10 Cognito]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.10-Cognito/" >}}) before creating IAM roles and Lambda functions. Configure the JWT authorizer in step 9 only after creating the HTTP API in section 5.3.5. Use IDs/ARNs from the manual environment you are deploying.

## Data flow and permissions

1. The browser loads React through CloudFront; OAC reads private S3. The browser calls the HTTP API directly over HTTPS.
2. Customers/staff sign in through Cognito at `/auth`. The JWT authorizer validates tokens on protected routes; the backend checks ownership and current groups.
3. Customers stores profiles, carts, history and checkouts; Business stores vouchers/redemptions and stock-adjustment journals. Products/Orders/Campaigns store catalog, inventory, orders and campaign rules.
4. The API quotes from server data, persists checkout/orders, then sends SQS. The Worker revalidates and uses transactions to protect stock, checkout/order state and redemption.
5. Guests retain six public product/campaign/order routes; guest order lookup requires `X-Order-Token`. Authenticated checkout uses `/me/*`; `/admin/*` requires JWT and RBAC.
6. CloudWatch collects logs/metrics; alarms publish to SNS for confirmed email recipients. The Monitoring API reads CloudWatch for owner/manager only. Inventory permits owner/manager/warehouse; staff management permits owner only.

When many order requests arrive at once, SQS holds them in a queue for the Worker to process. Lambda runs the application code without requiring the person deploying it to manage servers. DynamoDB checks conditions before writing data and uses transactions to update related records together, protecting inventory and order state.

Cognito manages accounts and sign-in. JWT lets the API verify who sent a request, while role-based access control (RBAC) determines what that person can do. S3 stores the frontend files, and CloudFront serves them over HTTPS. Origin Access Control (OAC) lets CloudFront read files from the private S3 bucket without making the bucket publicly accessible.

This design requires no EC2 servers, Cognito Identity Pool, browser flow for obtaining AWS credentials through STS, or NAT Gateway.

## FLASHRUSH website and demo video

[Visit the FLASHRUSH website](https://d1jcrzj4650vey.cloudfront.net/).

[Watch the demo video on Google Drive](https://drive.google.com/file/d/1z2h2QY49NK0k1uhfzepWNxZrbwsTr-Vi/view?usp=sharing).

## Source and mapping

Full baseline: `a870b73bc225454d43b4394f975c00b210c8b50f`. Do not substitute main or mix it with guest baseline `d6b3b2568bb2d9bea05d03391c9c7cb624f75f19`.

- [Full source](https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale/tree/a870b73bc225454d43b4394f975c00b210c8b50f/FLASHRUSH-Serverless-Flash-Sale).
