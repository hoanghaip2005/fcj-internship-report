---
title: "5.3.3 AWS IAM"
weight: 3
draft: false
---

## Create logs and complete execution roles

Prerequisites: five tables, SQS/DLQ and Cognito pool/client/groups; finish steps 1-6 of 5.3.10 before IAM.

1. CloudWatch → Log groups → Create `/aws/lambda/flashrush-manual-api`, `/aws/lambda/flashrush-manual-worker`, `/aws/apigateway/flashrush-manual`; retention 7 days.
2. IAM → Roles → Create role → AWS service → Lambda. Create `flashrush-manual-api-role` and `flashrush-manual-worker-role`.
3. Each role → Permissions → Create inline policy → JSON; use the complete policies below, substitute account/pool IDs and verify ARNs before saving. Do not use guest policies from downloads/flashrush-console.
4. Trust relationships must allow `lambda.amazonaws.com` to perform `sts:AssumeRole`. Operator PassRole is separate from runtime access.
5. Verify saved policies. Remove AWSLambdaBasicExecutionRole only when inline logging is sufficient; never grant AdministratorAccess to hide AccessDenied. Transactions use item-level permissions; there is no dynamodb:TransactWriteItems IAM action.

## Complete policies

Use the [complete API policy](/downloads/flashrush-extended/api-role-policy.json) and [complete Worker policy](/downloads/flashrush-extended/worker-role-policy.json), replacing YOUR_AWS_ACCOUNT_ID and YOUR_USER_POOL_ID before saving. These policies target manual resources, not stack-managed lab roles.

API needs Customers Query/Get/Put/Update and Business Get/Put/Scan; inventory transactions require Products Update and Business Put. Staff identity/management requires scoped Cognito user/group actions for the chosen pool. Worker needs Customers Update, Business Get/Put/Update and Campaigns ConditionCheckItem. Monitoring requires CloudWatch GetMetricData (no individual resource ARN restriction for this action) plus prefix-scoped DescribeAlarms. Human IAM provisioning permissions differ from runtime permissions. A JWT scope does not replace backend RBAC.

### Cognito mapping

Replace YOUR_USER_POOL_ID with the same pool used by Lambda USER_POOL_ID. Scope Cognito Admin*/ListUsers actions to that pool ARN. Browser users receive no IAM runtime credentials.

## Reference Console screenshots

Historical images illustrate Console locations only. Fewer-table/variable/route settings in images are not the target; follow the full instructions above. Images do not establish manual acceptance.

![Historical Console evidence 1](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-01.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 2](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-02.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 3](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-03.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 4](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-04.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 5](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-05.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 6](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-06.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 7](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-07.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 8](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-08.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 9](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-09.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 10](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-10.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 11](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-11.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 12](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-12.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 13](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-13.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 14](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/update-006.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 15](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/update-007.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 16](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/update-008.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 17](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/update-009.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 18](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/update-010.png)

*Reference image; compare with the complete settings above.*
