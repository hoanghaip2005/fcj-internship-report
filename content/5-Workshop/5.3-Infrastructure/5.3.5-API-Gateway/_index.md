---
title: "5.3.5 Amazon API Gateway"
weight: 5
draft: false
---

## Create the full HTTP API, JWT and routes

Prerequisites: deployed API Lambda, same-environment Cognito pool/client and access-log group.

1. API Gateway → Create API → HTTP API → Build; name `flashrush-manual-api`, Lambda integration `flashrush-manual-api`, payload 2.0.
2. Create every route below with the same integration. Six guest routes are only a subset, not the final configuration.
3. Authorization → Create JWT authorizer using the issuer/audience below; attach it and the required scope to each JWT route. Keep NONE on the listed public routes.
4. Stages → `$default` → Auto-deploy enabled; record Invoke URL without /prod. Verify Lambda's resource policy permits this API/function with the correct SourceArn.
5. CORS → use the complete settings below; add local origins only when needed; update CloudFront origin after 5.3.7. Add each origin, then Save. Allow credentials = NO for this bearer flow.
6. Enable access logs to `/aws/apigateway/flashrush-manual`, excluding tokens/sensitive bodies. GET /products and /campaigns must return JSON; anonymous protected requests must return 401. Test RBAC in 5.5.

## JWT, CORS and route matrix

Create the JWT authorizer from 5.3.10: pool issuer, public-client audience, identity source `$request.header.Authorization`. Protected routes require scope `aws.cognito.signin.user.admin`; this is an access-token scope, **not an admin role grant**. Backend verifies live group membership and per-endpoint roles.

Attach the authorizer to each JWT route, Save/Deploy, and use payload 2.0 integration with the API Lambda. CORS: exact CloudFront origin; content-type, authorization, idempotency-key, x-order-token headers; GET/POST/PUT/PATCH/DELETE/OPTIONS methods. Sending a token to a NONE route does not make it protected.

Read-only reference lab route inventory, 28 Nov 2026; reproduce equivalent paths in your approved manual target and verify them independently:

| Method | Path | Authorization |
|---|---|---|
| DELETE | `/admin/campaigns/{campaignId}` | JWT |
| GET | `/admin/customers` | JWT |
| GET | `/admin/inventory` | JWT |
| GET | `/admin/inventory/movements` | JWT |
| GET | `/admin/monitoring` | JWT |
| GET | `/admin/orders` | JWT |
| GET | `/admin/overview` | JWT |
| GET | `/admin/users` | JWT |
| GET | `/admin/vouchers` | JWT |
| GET | `/auth/me` | JWT |
| GET | `/campaigns` | NONE |
| GET | `/campaigns/{campaignId}` | NONE |
| GET | `/me/cart` | JWT |
| GET | `/me/checkout-quote` | JWT |
| GET | `/me/checkouts/{checkoutId}` | JWT |
| GET | `/me/orders` | JWT |
| GET | `/me/orders/{orderId}` | JWT |
| GET | `/me/profile` | JWT |
| GET | `/me/vouchers` | JWT |
| GET | `/orders/{orderId}` | NONE |
| GET | `/products` | NONE |
| GET | `/products/{productId}` | NONE |
| PATCH | `/admin/campaigns/{campaignId}` | JWT |
| PATCH | `/admin/customers` | JWT |
| PATCH | `/admin/products/{productId}` | JWT |
| PATCH | `/admin/users` | JWT |
| PATCH | `/admin/vouchers` | JWT |
| POST | `/admin/campaigns` | JWT |
| POST | `/admin/inventory/adjustments` | JWT |
| POST | `/admin/products` | JWT |
| POST | `/admin/users` | JWT |
| POST | `/admin/vouchers` | JWT |
| POST | `/auth/confirm` | NONE |
| POST | `/auth/forgot-password` | NONE |
| POST | `/auth/login` | NONE |
| POST | `/auth/logout` | JWT |
| POST | `/auth/new-password` | NONE |
| POST | `/auth/register` | NONE |
| POST | `/auth/reset-password` | NONE |
| POST | `/me/checkout-quote` | JWT |
| POST | `/me/checkouts` | JWT |
| POST | `/me/vouchers` | JWT |
| POST | `/me/vouchers/quote` | JWT |
| POST | `/me/vouchers/save` | JWT |
| POST | `/orders` | NONE |
| PUT | `/me/cart` | JWT |
| PUT | `/me/profile` | JWT |

Protected anonymous requests must return 401; customer attempts at admin writes must return 403. Hidden UI controls are not authorization. Do not require AWS_IAM from a bearer-only browser unless a deliberate SigV4 path exists.

### Cognito mapping

Apply JWT to GET /auth/me and POST /auth/logout as well as the explicit /me and /admin route matrix. Keep registration/confirmation/login/new-password public. Audience is the public client ID, not pool ID.

## Reference Console screenshots

Historical images illustrate Console locations only. Fewer-table/variable/route settings in images are not the target; follow the full instructions above. Images do not establish manual acceptance.

![Historical Console evidence 1](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-01.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 2](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-02.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 3](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-03.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 4](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-04.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 5](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-05.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 6](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-06.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 7](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-07.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 8](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-08.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 9](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-09.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 10](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-10.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 11](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-11.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 12](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-12.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 13](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-13.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 14](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-14.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 15](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-15.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 16](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-16.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 17](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-17.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 18](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-18.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 19](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-19.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 20](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-20.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 21](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-21.png)

*Reference image; compare with the complete settings above.*
