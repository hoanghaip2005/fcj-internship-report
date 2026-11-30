---
title: "FLASHRUSH Workshop"
weight: 5
chapter: false
pre: '<b>5. </b> '
draft: false
---

FLASHRUSH is a flash-sale application for products with limited stock. It supports sign-in, shopping carts, vouchers, and orders from registered customers and guests. This workshop walks through deployment in `us-east-1` using the AWS Management Console, ten AWS services, and five DynamoDB tables. Amazon Cognito and JWT authenticate users; the backend checks permissions based on their roles.

You need Git to download the source code from the FLASHRUSH repository and Node.js to build the frontend locally. The [prerequisites]({{< relref "/5-Workshop/5.2-Prerequisite/" >}}) explain how to select the source version used in this workshop for both the frontend and backend.

Start with DynamoDB and SQS, then create Cognito, log groups, IAM roles, Lambda, and API Gateway. Cognito must be in place before you integrate Lambda and JWT. Next, set up S3 and CloudFront to serve the frontend, followed by SNS and CloudWatch for monitoring. Once the configuration is complete, build the application, run the tests, and clean up the resources. Follow the steps in the [infrastructure guide]({{< relref "/5-Workshop/5.3-Infrastructure/" >}}).

See [5.3.10 Cognito]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.10-Cognito/" >}}) for screenshots of Cognito, JWT, and table schemas, [5.5 Testing and monitoring]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}}) for test instructions, and the [demo video](https://drive.google.com/file/d/1z2h2QY49NK0k1uhfzepWNxZrbwsTr-Vi/view?usp=sharing) for the application demonstration. Some workshop screenshots come from earlier lab sessions; use the values in the current instructions when following along. A complete Console rebuild and end-to-end testing still have no confirmed results. The test cases describe the steps to perform and have not been recorded as passed.

## Contents

1. [Overview]({{< relref "/5-Workshop/5.1-Workshop-overview/" >}})
2. [Prerequisites]({{< relref "/5-Workshop/5.2-Prerequisite/" >}})
3. [Ten AWS services (including Cognito)]({{< relref "/5-Workshop/5.3-Infrastructure/" >}})
4. [Application build and publication]({{< relref "/5-Workshop/5.4-Application-deployment/" >}})
5. [Testing and monitoring]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}})
6. [Cleanup]({{< relref "/5-Workshop/5.6-Cleanup/" >}})
