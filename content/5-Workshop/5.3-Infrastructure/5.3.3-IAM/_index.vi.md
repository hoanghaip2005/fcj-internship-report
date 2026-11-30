---
title: "5.3.3 AWS IAM"
weight: 3
draft: false
---

## Tạo log groups và execution roles đầy đủ

Điều kiện: năm bảng, SQS/DLQ và Cognito pool/client/groups đã có; hoàn thành bước 1–6 của 5.3.10 trước IAM.

1. CloudWatch → Log groups → Create `/aws/lambda/flashrush-manual-api`, `/aws/lambda/flashrush-manual-worker`, `/aws/apigateway/flashrush-manual`; retention 7 ngày.
2. IAM → Roles → Create role → AWS service → Lambda. Tạo `flashrush-manual-api-role` và `flashrush-manual-worker-role`.
3. Mỗi role → Permissions → Create inline policy → JSON; dùng policy đầy đủ bên dưới, thay account/pool ID và kiểm tra ARNs trước khi lưu. Không dùng policy guest trong downloads/flashrush-console.
4. Trust relationships cho `lambda.amazonaws.com` thực hiện `sts:AssumeRole`. Quyền PassRole của người dựng tách biệt runtime.
5. Kiểm tra policy đã lưu. Chỉ bỏ AWSLambdaBasicExecutionRole nếu inline logging đã đủ; không cấp AdministratorAccess để che AccessDenied. Transaction dùng quyền item-level, không có IAM action dynamodb:TransactWriteItems.

## Policies đầy đủ

Dùng [API role policy đầy đủ](/downloads/flashrush-extended/api-role-policy.json) và [Worker role policy đầy đủ](/downloads/flashrush-extended/worker-role-policy.json). Thay YOUR_AWS_ACCOUNT_ID và YOUR_USER_POOL_ID trước khi lưu. Policies này dành cho namespace manual, không dán lên role lab đang do stack quản lý.

API cần Customers Query/Get/Put/Update và Business Get/Put/Scan; admin inventory transaction cần Products Update và Business Put. Staff identity/management cần các Cognito AdminGetUser, AdminListGroupsForUser và quyền quản lý user/group theo pool; không cấp Cognito * trên mọi pool. Worker cần Customers Update, Business Get/Put/Update để checkout/voucher, Campaigns ConditionCheckItem. Monitoring cần CloudWatch GetMetricData (action không hỗ trợ resource ARN riêng) và DescribeAlarms theo prefix. Quyền gán role của người tạo IAM riêng với role runtime. JWT scope không thay thế RBAC.

### Cognito mapping

Thay YOUR_USER_POOL_ID bằng cùng pool với USER_POOL_ID ở Lambda. Giới hạn Cognito Admin*/ListUsers vào ARN pool đó. Người dùng browser không được cấp IAM runtime credentials.

## Ảnh Console tham chiếu

Ảnh lịch sử chỉ minh họa vị trí thao tác. Cấu hình ít bảng/biến/routes trong ảnh không phải cấu hình đích; dùng hướng dẫn đầy đủ phía trên. Ảnh không chứng minh nghiệm thu manual.

![Mở chức năng tạo log group](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-01.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo ba log groups và đặt retention 7 ngày](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-02.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo ba log groups và đặt retention 7 ngày](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-03.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo ba log groups và đặt retention 7 ngày](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-04.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo role với trusted entity AWS service Lambda](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-05.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo role với trusted entity AWS service Lambda](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-06.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Đặt tên execution role API](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-07.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Mở chức năng tạo inline policy](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-08.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Nhập inline policy API và đặt tên policy](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-09.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Nhập inline policy API và đặt tên policy](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-10.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo Worker role và inline policy tương ứng](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-11.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo Worker role và inline policy tương ứng](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-12.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo Worker role và inline policy tương ứng](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/image-13.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Mở IAM Roles và kiểm tra hai execution role của API và Worker](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/update-006.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Mở API role, kiểm tra inline policy đã lưu](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/update-007.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Kiểm tra trust policy API cho phép Lambda assume role](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/update-008.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Mở Worker role, kiểm tra inline policy đã lưu](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/update-009.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Kiểm tra trust policy Worker cho phép Lambda assume role](/images/5-Workshop/FLASHRUSH/evidence/5.3.3-IAM/update-010.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*
