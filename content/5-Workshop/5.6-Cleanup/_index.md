---
title: "5.6 Resource cleanup"
weight: 6
draft: false
---

After deploying and testing FLASHRUSH, remove AWS resources you no longer need to avoid further charges. This section covers the `flashrush-manual-*` resources created through the AWS Management Console. Clean up each service separately; the manual deployment does not belong to a CloudFormation stack.

Save the data you need and verify the account, Region, resource names and IDs before deleting anything. Keep `flashrush-lab`, shared resources and your IAM sign-in user. The screenshots below illustrate Console operations; a confirmation dialog does not prove that deletion completed.

## 5.6.1 Prepare for cleanup

1. Sign in to the AWS account used for the workshop. For regional services, select US East (N. Virginia), `us-east-1`.
2. Stop tests, new orders and application deployments.
3. Check PENDING orders and messages in the main queue/DLQ. Finish processing them or preserve the data you need before disconnecting the Worker.
4. Save CloudWatch logs, alarm history, test results and report screenshots.
5. List the names, IDs and ARNs of the resources to delete. Confirm that they belong to your manual environment.

| Service | Resources to verify |
|---|---|
| API Gateway | HTTP API `flashrush-manual-api`, routes, integrations and JWT authorizer |
| CloudFront | Website distribution, OAC `flashrush-manual-oac`, Function `flashrush-manual-spa-rewrite` |
| S3 | Frontend bucket `flashrush-manual-web-<ACCOUNT_ID>-us-east-1` |
| Lambda | `flashrush-manual-api`, `flashrush-manual-worker`, SQS event source mapping |
| SQS | `flashrush-manual-orders`, `flashrush-manual-dlq` |
| DynamoDB | The manual Products, Orders, Campaigns, Customers and Business tables |
| Cognito | The manual User Pool, app clients, users/groups and dedicated domain |
| CloudWatch | The three alarms and three log groups listed in section 5.6.9 |
| SNS | Topic `flashrush-manual-alerts` and dedicated subscriptions |
| IAM | Two execution roles and dedicated policies no longer in use |

If a name or ID does not match your inventory, check it before continuing. CloudFront and IAM are global services; still verify the account and resources.

## 5.6.2 Delete API Gateway and disconnect the SQS trigger

Delete the HTTP API to stop the application from accepting new requests during cleanup.

1. Open API Gateway → APIs and select the HTTP API `flashrush-manual-api`.
2. Compare its API ID with the manual configuration.
3. Select Delete, read the dialog and enter the confirmation requested by the Console.
4. Verify that the API is gone. Its routes, integrations and JWT authorizer are deleted with it.

![Deletion dialog for the manual HTTP API](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-01.png)

Next, remove the connection between the queue and Worker:

1. Open Lambda → Functions → `flashrush-manual-worker` → Configuration → Triggers.
2. Select the trigger for `flashrush-manual-orders`.
3. Select Delete, check the trigger name in the dialog and confirm.
4. Wait for the event source mapping to be deleted. Removing the trigger does not delete the queue or its messages.

![Deletion dialog for the Worker's SQS trigger](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-02.png)

## 5.6.3 Delete CloudFront

1. Open CloudFront → Distributions. Identify the FLASHRUSH distribution by its ID, domain and S3 origin in your inventory.
2. Select Disable and wait for the change to finish deploying.
3. Once the distribution is disabled and no change is deploying, select Delete and confirm.
4. Under Origin access, select `flashrush-manual-oac`. Delete it after confirming that no distribution still uses it.
5. Under Functions, select `flashrush-manual-spa-rewrite`. Delete the Function once it has no remaining associations.

If the Console reports that a resource is still in use, check its remaining associations and deployment status. Do not select another distribution just because it is already disabled.

## 5.6.4 Empty and delete the S3 bucket

Complete this step after deleting the CloudFront distribution.

1. Open S3 → General purpose buckets and select your frontend bucket, `flashrush-manual-web-<ACCOUNT_ID>-us-east-1`.
2. Check the bucket name and contents, select Empty and enter the confirmation requested by the Console.
3. Wait for completion and inspect any objects that failed to delete.
4. If versioning is enabled, remove object versions and delete markers. Check for and abort incomplete multipart uploads.

![Frontend bucket emptying result from the document](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-04.png)

5. Return to the bucket list, select the correct bucket and choose Delete.
6. Enter its name to confirm, then verify that it no longer appears in the list.

![Confirming the bucket name before deletion](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-05.png)

## 5.6.5 Delete the Lambda functions

After deleting the HTTP API and disconnecting the SQS trigger:

1. Open Lambda → Functions and select `flashrush-manual-api`.
2. Select Actions → Delete and confirm.
3. Repeat for `flashrush-manual-worker`.
4. Check that no event source mapping remains for the Worker.

![Deletion dialog for the manual API Lambda](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-06.png)

Execution roles and CloudWatch log groups are handled later; deleting a function does not remove these resources automatically.

## 5.6.6 Delete the SQS queues

1. Preserve any messages needed for troubleshooting or test evidence.
2. Open SQS → Queues, select `flashrush-manual-orders`, choose Delete and confirm.
3. Repeat for `flashrush-manual-dlq`.
4. Verify that both queues are absent from the list.

Deleting a queue removes the messages remaining in it.

![Deletion dialog for the manual DLQ](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-07.png)

## 5.6.7 Delete the DynamoDB tables

| Table | Data |
|---|---|
| `flashrush-manual-products` | Products and inventory |
| `flashrush-manual-orders` | Orders |
| `flashrush-manual-campaigns` | Flash-sale campaigns |
| `flashrush-manual-customers` | Customer profiles, carts and checkouts |
| `flashrush-manual-business` | Vouchers, redemptions and stock-adjustment journals |

1. Open DynamoDB → Tables and select the intended table.
2. If Deletion protection is enabled, disable it for the table you have confirmed should be deleted.
3. Select Delete table. Review the backup and related-alarm deletion options; apply them only to resources within the cleanup scope.
4. Enter the requested confirmation and wait for deletion to complete. Repeat for all five tables.
5. Check for backups or AWS Backup recovery points if any were created. Record retained copies, their purpose and ongoing storage costs.

![Deletion dialog for the five manual DynamoDB tables](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-08.png)

## 5.6.8 Delete the Cognito User Pool

Confirm that the manual frontend/API/Lambda are no longer running and that no other application shares the pool.

1. Open Cognito → User pools and select `flashrush-manual-customers`.
2. Compare the Pool ID with USER_POOL_ID in the manual configuration and your saved inventory.
3. Select Delete. If prompted, allow deletion of the dedicated Cognito domain and deactivate deletion protection for this pool.
4. Enter the pool name requested by the Console and confirm.
5. Verify that the pool and its dedicated domain are gone. App clients, users and groups belonging to the pool are also deleted.

![Deletion dialog for the manual Cognito User Pool](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-09.png)

Deleting a pool removes its user accounts and cannot be reversed through a normal undo operation. Keep reference-lab and shared pools. Deleting Cognito does not clean up DynamoDB or S3 data.

## 5.6.9 Delete CloudWatch alarms and log groups

Open CloudWatch → Alarms → All alarms and select exactly these three alarms:

| Alarm | Purpose |
|---|---|
| `flashrush-manual-dlqalarm` | Messages appearing in the DLQ |
| `flashrush-manual-workererroralarm` | Lambda Worker execution errors |
| `flashrush-manual-queueagealarm` | Age of the oldest message in the main queue |

Select Actions → Delete. Check that the dialog lists only these three alarms before confirming. Keep `flashrush-lab-*` alarms, budget alerts and alarms belonging to other projects.

After saving the logs and deleting API/Lambda, open Logs → Log management and delete:

- `/aws/lambda/flashrush-manual-api`
- `/aws/lambda/flashrush-manual-worker`
- `/aws/apigateway/flashrush-manual`

![Deletion dialog for the three manual log groups](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-11.png)

## 5.6.10 Delete the SNS topic

1. Open SNS → Topics and select `flashrush-manual-alerts`.
2. Review its subscriptions. Delete any remaining dedicated subscriptions where the Console allows it.
3. Delete the topic and confirm. Verify that the topic and associated subscriptions no longer exist.

![Deletion dialog for the manual SNS topic](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-12.png)

## 5.6.11 Delete IAM roles

1. After deleting both Lambda functions, open IAM → Roles.
2. Find `flashrush-manual-api-role`, check that no other resource still uses it, then select Delete and confirm.
3. Repeat for `flashrush-manual-worker-role`.
4. Review customer-managed policies created specifically for the workshop. Delete a policy only when it is no longer attached to any user, group or role and is no longer needed.

![Deletion dialog for the API execution role](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-13.png)

Inline policies are deleted with the role; managed policies need a separate check. Do not delete AWS-managed policies, IAM users or shared roles.

## 5.6.12 Verify cleanup

Compare each name/ID/ARN with the original inventory. Check an item only after verifying it:

- [ ] HTTP API, routes, integrations and JWT authorizer deleted.
- [ ] Dedicated CloudFront distribution, OAC and Function deleted.
- [ ] Frontend S3 bucket deleted.
- [ ] Both Lambda functions and the SQS event source mapping deleted.
- [ ] Main queue and DLQ deleted.
- [ ] All five DynamoDB tables deleted.
- [ ] Cognito User Pool and dedicated domain deleted.
- [ ] Three CloudWatch alarms and three log groups deleted.
- [ ] SNS topic and dedicated subscriptions removed.
- [ ] Both IAM execution roles deleted.
- [ ] Retained policies, backups and other resources documented.
- [ ] Resources belonging to other environments preserved.

If you receive AccessDenied, check permissions or ask the account administrator for help. AccessDenied does not confirm deletion. Record any remaining resources, why they remain and who is responsible for them.

After cost data updates, open Billing and Cost Management → Cost Explorer to check charges by service. Costs incurred before cleanup remain on the bill; deleting resources does not immediately reduce the total to zero.

[Return to testing and monitoring]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}}).
