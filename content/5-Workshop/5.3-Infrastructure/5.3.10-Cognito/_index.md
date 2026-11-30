---
title: "5.3.10 Amazon Cognito and authentication integration"
weight: 10
draft: false
---

Create the five DynamoDB tables and SQS/DLQ first, then complete steps 1 through 6 on this page. Continue with log groups, IAM and Lambda. Perform JWT setup in step 9 only after creating the HTTP API in section 5.3.5.

The screenshots use the existing flashrush-customers pool, flashrush-web client and flashrush-lab resources. For the manual deployment, use names and IDs from your own inventory; avoid copying lab IDs or duplicating shared resources. Screenshots taken before Save illustrate configuration steps. Verify the results after saving; these images do not establish full manual acceptance.

## 1. Create and check the User Pool

Open Amazon Cognito → User pools → Create user pool. Under Set up resources for your application, choose Single-page application (SPA) for the React frontend.

![Open User pools and select Create user pool](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-01.png)

![Choose Single-page application](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-02.png)

The document uses flashrush-customers in Name your application. For your manual environment, use the agreed inventory name and record the actual pool/app client names after creation. Select Email as the sign-in identifier, enable self-registration and leave additional required sign-up attributes unselected.

![Application name, email sign-in and self-registration](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-03.png)

Add a return URL supports managed login. FLASHRUSH's custom API login flow does not require a return URL here. Review the selections and choose Create user directory.

![Optional return URL and Create user directory](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-04.png)

Open Overview and check the pool name, User Pool ID and Region. Record the Pool ID for Lambda and JWT configuration later. The Overview screenshot shows the existing reference lab pool; it does not establish that the newly created pool has the same ID.

![Overview of the reference lab User Pool](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-05.png)


## 2. Configure passwords and account recovery

In the pool, open Authentication → Authentication methods → Password policy → Edit. Select Custom and configure:

| Setting | Value |
|---|---|
| Password minimum length | 12 characters |
| Contains at least 1 number | Enabled |
| Contains at least 1 special character | Enabled |
| Contains at least 1 uppercase letter | Enabled |
| Contains at least 1 lowercase letter | Enabled |
| Temporary passwords set by administrators expire in | 7 days |

![Open the password policy editor](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-06.png)

![Enter the Custom policy and save changes](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-07.png)

Choose Save changes and verify minimum length 12 and all four character requirements. The overview screenshot taken before editing may show an earlier value; check the saved configuration.

Open Authentication → Sign-in → User account recovery → Edit. Enable self-service account recovery, choose Email only and save changes. Verify Enabled and Email only after saving. Use only authorized email recipients when testing recovery.

![Open User account recovery](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-08.png)

![Enable recovery through email](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-09.png)


## 3. Configure the app client

Open Applications → App clients and select the public client for your environment. The reference client is named flashrush-web; verify its Client ID as well as its name.

- Use no client secret.
- Enable Username and password (`ALLOW_USER_PASSWORD_AUTH`) and Get user tokens from existing authenticated sessions (`ALLOW_REFRESH_TOKEN_AUTH`). SRP alone is insufficient for this source.
- Set access and ID tokens to 10 minutes and the refresh token to 1 day.
- Enable Token revocation and Prevent user existence errors.

Save changes and record the Client ID. Read attributes include email, email_verified, name and sub; Write attributes include email and name. Do not allow the client to write email_verified. Direct password authentication does not require a hosted domain or callback URL.

![Saved public app client, authentication flows and token lifetimes](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-10.png)


## 4. Create permission groups

Open User management → Groups. Check for owner, manager, warehouse and support; use Create group for any missing group. The backend reads current membership and checks permissions on each API. Creating a group does not assign users to it.

![The four Cognito permission groups](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-11.png)


## 5. Prepare accounts and verify membership

Open User management → Users. For an approved test account, check Email verified: Yes, Confirmation status: Confirmed and Status: Enabled. Complete email verification; do not mark an unverified address as verified just for a screenshot.

![Verification and account status with identities redacted](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-12.png)

Open Groups → owner → Group members and check the intended administrator's membership. The screenshot uses admin@flashrush.example as a lab identity; do not use it as a manual-environment email recipient. Assign staff groups according to approved responsibilities. Ordinary customers have no staff group. Leave shared-account memberships unchanged unless authorized.

![Check membership of the owner group](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-13.png)


## 6. Record the inventory before IAM and Lambda

Record Account ID, Region, Pool ID, public Client ID and issuer `https://cognito-idp.us-east-1.amazonaws.com/YOUR_MANUAL_POOL_ID`. Check the client, token settings and groups against that inventory. Keep passwords and tokens out of the documentation.

After step 6, open [5.3.3 IAM]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.3-IAM/" >}}) to create log groups and execution roles, then complete 5.3.4 Lambda. Create the JWT authorizer after the HTTP API exists in 5.3.5.

## 7. Check the existing DynamoDB tables

Check the tables created in 5.3.1: Customers has String partition key userId and String sort key recordId; Business has String partition key id with no sort key. Both must be ACTIVE, use on-demand capacity and encryption. Preserve Products, Orders and Campaigns.

The screenshots show flashrush-lab-customers and flashrush-lab-business. Use flashrush-manual-customers and flashrush-manual-business for the manual deployment, matching Lambda's CUSTOMERS_TABLE and BUSINESS_TABLE values.

![Reference Customers schema and capacity](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-19.png)

![Reference Business schema and capacity](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-20.png)


## 8. Check IAM and Lambda configuration

In section 5.3.3, use the [full API policy](/downloads/flashrush-extended/api-role-policy.json) and [Worker policy](/downloads/flashrush-extended/worker-role-policy.json), replacing account/pool IDs from your inventory. Create separate roles for their respective tasks. The flashrush-runtime screenshot illustrates the lab policy; use the two manual policies for this deployment.

![Inspect the reference execution role and policy](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-18.png)

In section 5.3.4, deploy all five modules from the same baseline. Open Lambda → flashrush-manual-api → Configuration → Environment variables. Check USER_POOL_ID, USER_POOL_CLIENT_ID, CUSTOMER_CLIENT_ID, CUSTOMER_ISSUER, CUSTOMERS_TABLE and BUSINESS_TABLE, plus Products/Orders/Campaigns/Queue and monitoring variables. Save any changes.

![Reference Lambda variables with the legacy key value redacted](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-17.png)

USER_POOL_CLIENT_ID and CUSTOMER_CLIENT_ID must match the frontend public client and JWT audience. CUSTOMER_ISSUER must identify that pool. Do not copy ADMIN_API_KEY from the screenshot or enable the legacy JWT bypass.

## 9. Configure JWT after creating the HTTP API

In [5.3.5 API Gateway]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.5-API-Gateway/" >}}), create the HTTP API and Lambda integration first. Then open flashrush-manual-api → Authorization and create or check the JWT authorizer. The screenshots use flashrush-lab-api and customer-cognito.

Set identity source to `$request.header.Authorization`, issuer to the manual User Pool and audience to the public Client ID from the same environment.

![JWT identity source, issuer and audience](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-14.png)

Attach the authorizer to GET /auth/me, POST /auth/logout and each /me/* and /admin/* route in the matrix. Set required scope `aws.cognito.signin.user.admin`. This scope does not grant an admin role; the backend checks groups and endpoint permissions. Keep NONE on the listed public routes, including registration, login and password recovery. Save and deploy to the stage if Auto-deploy is disabled.

![Authorizer and scope for GET /auth/me](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-15.png)

![Authorizer and scope for POST /auth/logout](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-16.png)


## 10. Configure CORS and the frontend

Open API Gateway → flashrush-manual-api → CORS → Configure. Allow headers authorization, content-type, idempotency-key and x-order-token. Allow methods GET, POST, PUT, PATCH, DELETE and OPTIONS. Set max age to 300 seconds and disable Allow credentials.

Once CloudFront exists in 5.3.7, add the website's exact HTTPS origin. Add localhost only for local testing. Save, deploy if required and check preflight.

![Reference CORS settings; replace origins with the manual environment](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-21.png)

Build the frontend in HTTP mode with the matching API URL, VITE_COGNITO_CLIENT_ID and VITE_COGNITO_REGION as described in 5.4. Upload assets before index and invalidate CloudFront. SPA rewrite must support /auth, /staff/login, /account/*, /cart/* and /admin/*; /staff/login redirects to the shared /auth form.

## Check the integration

- Anonymous GET /products returns 200; /me/profile without a token returns 401.
- A customer with verified email can access their own profile/cart/history and cannot write admin endpoints.
- An owner signs in at /auth and reaches /admin; warehouse reaches inventory and cannot edit products/campaigns. Support cannot manage staff; monitoring is limited to owner/manager.
- Sign out and retry with the old token: expect 401. Check customer and staff sessions separately.
- Checkout requires approved test accounts and fixtures. The backend quotes prices again; the Worker uses a transaction for stock, order/checkout state and redemption. Follow [5.5 Testing]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}}) and record expected/actual results with commit, time and environment.

The following screenshots illustrate the shared login and owner destination in the reference lab.

![Shared login form](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/11-shared-auth.png)

![Owner reaches Admin after signing in](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/12-owner-admin.png)

Capture saved configuration and test results, redacting passwords, tokens and user identities before sharing. Distinguish token/email/client failures returning 401, permission failures returning 403 and IAM/configuration failures returning 5xx. HTTP 200 for a SPA page does not establish correct API authorization.

## Inventory and cleanup

Record the pool/client/groups, Customers/Business, JWT authorizer and related resources. Follow [5.6 Cleanup]({{< relref "/5-Workshop/5.6-Cleanup/" >}}) after preserving evidence. Deleting a pool removes its users/groups; keep reference and shared pools intact. Cost estimates need Cognito MAU/tier and table, request and log usage.

## References

- [Reference lab configuration from 28 November 2026](/downloads/flashrush-extended/verified-lab-config-20261128.json).
- [Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html).
- [App client configuration](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html).
- [User groups](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-groups.html).
- [JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html).
