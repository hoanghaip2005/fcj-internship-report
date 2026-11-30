---
title: "5.2 AWS Console prerequisites"
weight: 2
draft: false
---

## Account and tools

Sign in with an authorized IAM identity rather than the root account. In the Console, check your 12-digit account ID and select us-east-1. This lab uses the Console and does not require access keys.

Check the Lambda concurrency quota before starting: the API and other applications share the account limit. Agree on resource names and a budget with the account owner before creating anything, and leave other teams' flashrush-manual resources unchanged.

Install Git, Node.js 22.12 or later, and npm on your computer. Lambda uses Python 3.12. You will create infrastructure through the Console, so you do not need CLI credentials. The commands below retrieve the source revision used by this workshop, which may differ from the latest main branch:

```powershell
git clone https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale.git
Set-Location FLASHRUSH-Serverless-Flash-Sale
git checkout --detach a870b73bc225454d43b4394f975c00b210c8b50f
if ($LASTEXITCODE -ne 0) { throw 'Baseline checkout failed' }
$workshopSha = git rev-parse HEAD
if ($LASTEXITCODE -ne 0 -or $workshopSha -ne 'a870b73bc225454d43b4394f975c00b210c8b50f') { throw 'Unexpected source revision' }
Set-Location FLASHRUSH-Serverless-Flash-Sale
Test-Path backend/app.py
Test-Path frontend/package-lock.json
```

Both Test-Path commands must return True. Keep the application directory inside the repository as shown. Save any local edits before switching revisions, and do not run reset --hard. Use the checked-out source; do not depend on a source-snapshot or SOURCE_MANIFEST.json that has not been provided.

## Record your resources

Create five tables with the flashrush-manual prefix: products, orders, campaigns, customers and business. The workshop also uses flashrush-manual-orders/dlq queues, flashrush-manual-api/worker functions and separate execution roles.

Record the Cognito User Pool, public client and groups, HTTP API and JWT authorizer, private bucket flashrush-manual-web-YOUR_AWS_ACCOUNT_ID-us-east-1, CloudFront OAC and rewrite function, and SNS alerts topic. Keep all resource identifiers, the pool/client/issuer values, authorizer ID and owner in a private inventory. Use identifiers from your own environment rather than copying them from the reference lab.

Both Lambda functions need app.py, business.py, customer.py, monitoring.py and vouchers.py at the root of the ZIP package or Console editor. Retrieve all five files from the same revision used by the frontend, identified by the full SHA above. Follow section 5.3.4 to configure all five tables, the queue, Cognito and API monitoring. Cognito, Customers and Business are required for this workshop.

The person creating resources needs permissions for all ten services, including Cognito, plus IAM role creation and PassRole. Lambda execution roles have narrower permissions for their assigned tasks. Review permission boundaries and service control policies (SCPs) with the account owner if access is blocked; do not grant unrestricted runtime permissions to bypass them. Keep the resource inventory for cleanup, and remember that cost alerts do not stop spending.


## Full-project configuration

Follow the preparation steps on this page along with [5.3.10 Cognito]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.10-Cognito/" >}}). Use the pool, client and tables belonging to the environment you are building; keep reference-lab resources separate.


Before copying modules or building, check that git rev-parse HEAD returns `a870b73bc225454d43b4394f975c00b210c8b50f`. If you cannot retrieve this commit, stop and check the repository. Do not switch to main or a guest snapshot. Lab releases may update only selected components, so not every deployed module necessarily matches this commit.

Add UserPoolId, UserPoolClientId, JWT authorizer ID, CustomersTable and BusinessTable to your inventory. Read these values from your own environment instead of hardcoding reference-lab IDs.

Create DynamoDB and SQS first, then the Cognito pool, client and groups using steps 1 through 6 of section 5.3.10. Continue with IAM, Lambda, API Gateway and JWT, followed by S3 and CloudFront. Configure SNS and CloudWatch before testing. Although Cognito appears in section 5.3.10, it must exist before the Lambda/API integration.

### Check the Cognito configuration

Before integration, record AccountId, Region, UserPoolId, UserPoolClientId, issuer, API URL and CloudFront origin so you can check that the services use matching values.
