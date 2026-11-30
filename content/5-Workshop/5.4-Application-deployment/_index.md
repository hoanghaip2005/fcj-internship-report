---
title: "5.4 Build and publish the application"
weight: 4
draft: false
---

## Build locally, provision through Console

Complete full infrastructure first: five tables, Cognito, complete runtime roles, Lambda modules/settings, public/protected HTTP API routes with JWT, private S3 and CloudFront/OAC. At frontend/package.json create .env.local:

```dotenv
VITE_ORDER_MODE=http
VITE_API_BASE_URL=https://YOUR_API_ID.execute-api.us-east-1.amazonaws.com
VITE_COGNITO_REGION=us-east-1
VITE_COGNITO_CLIENT_ID=YOUR_PUBLIC_CLIENT_ID
VITE_DEMO_SERVICE_ERROR=false
```

Replace API ID; do not append /products. Use the Cognito public client/region from the same environment as the API. No secret belongs in a VITE variable. In PowerShell at the pinned frontend directory:

```powershell
Remove-Item Env:VITE_ORDER_MODE -ErrorAction SilentlyContinue
Remove-Item Env:VITE_API_BASE_URL -ErrorAction SilentlyContinue
Remove-Item Env:VITE_DEMO_SERVICE_ERROR -ErrorAction SilentlyContinue
Remove-Item Env:VITE_COGNITO_CLIENT_ID -ErrorAction SilentlyContinue
Remove-Item Env:VITE_COGNITO_REGION -ErrorAction SilentlyContinue
npm.cmd ci
if ($LASTEXITCODE -ne 0) { throw 'Install failed' }
npm.cmd test
if ($LASTEXITCODE -ne 0) { throw 'Tests failed' }
npm.cmd run lint
if ($LASTEXITCODE -ne 0) { throw 'Lint failed' }
npm.cmd run build
if ($LASTEXITCODE -ne 0) { throw 'Build failed' }
```

These Remove-Item commands only clear process environment variables, not files. Keep matching Cognito entries in .env.local; clearing shell variables prevents stale shell values overriding that file. S3 cannot compile React or unpack the application automatically.

## Publish and validate

S3 Console → bucket → Upload contents of dist at bucket root: assets/images first, index last; check MIME types and encryption. Keep a backup of previous overwritten objects and old hashed assets. CloudFront → Invalidations → /* → wait Completed. Add exact domain to API CORS, Save.

Visit CloudFront home, product, Buy now while signed out, /checkout and /orders. Network must show the chosen HTTP API, not mock/local endpoints. Refresh deep links; test a missing .js returns error; direct S3 stays private. Check stock/order in Console after an authorized test. Verify /auth, /account/orders, /cart/checkout and restricted /admin flows in 5.5; HTTP 200 alone does not prove authorization. Changing API URL requires a rebuild. Roll back using backed-up build objects, index last, followed by invalidation.


## Full-project configuration

Use the complete configuration on this page together with [5.3.10 Cognito]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.10-Cognito/" >}}). Do not mix the reference lab pool/client/tables with another manual deployment.


A full-feature frontend requires the Cognito public client from the **same target** as its API:

```dotenv
VITE_ORDER_MODE=http
VITE_API_BASE_URL=https://YOUR_API_ID.execute-api.us-east-1.amazonaws.com
VITE_COGNITO_REGION=us-east-1
VITE_COGNITO_CLIENT_ID=YOUR_PUBLIC_CLIENT_ID
VITE_DEMO_SERVICE_ERROR=false
```

Never put client secrets, passwords or access tokens in frontend environment variables. Rebuild after API/client changes. Run npm ci, lint, tests and build; do not upload .env files. Customers/staff share /auth; server /auth/me roles route owner/manager/support to /admin, warehouse to inventory and customers to /account. APIs still enforce endpoint permissions.

Current main-push automation publishes **lab frontend only** after checks. It does not provision infrastructure or deploy backend. A separate manual group's bucket is not updated by that workflow. Release compatible backend before dependent frontend, and record commits/artifacts; successful UI deployment does not prove migrations or schema setup.

### Cognito mapping

Use the same-environment VITE_API_BASE_URL, VITE_COGNITO_CLIENT_ID and VITE_COGNITO_REGION. The shared /auth view calls /auth/me for roles. Frontend-only CI does not update Cognito, API routes or Lambda configuration.
