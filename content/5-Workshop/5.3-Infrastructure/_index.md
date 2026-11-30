---
title: "5.3 Configure ten AWS services"
weight: 3
draft: false
---

## Deployment dependency order

Create resources through Console; verify account/region/namespace before each service. Cognito is chapter 10 but steps 1-6 must precede IAM/Lambda. Create log groups when preparing IAM.

1. [DynamoDB]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.1-DynamoDB/" >}})
2. [SQS]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.2-SQS/" >}})
3. [Cognito]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.10-Cognito/" >}})
4. [IAM]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.3-IAM/" >}})
5. [Lambda]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.4-Lambda/" >}})
6. [API-Gateway]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.5-API-Gateway/" >}})
7. [S3]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.6-S3/" >}})
8. [CloudFront]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.7-CloudFront/" >}})
9. [SNS]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.8-SNS/" >}})
10. [CloudWatch]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.9-CloudWatch/" >}})

Then follow 5.4 frontend/build, 5.5 testing and 5.6 cleanup. Verify all five tables, Lambda modules/settings, JWT routes and CORS before building. A screenshot before Save does not prove persisted configuration.
