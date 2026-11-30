---
title: "5.6 Dọn dẹp tài nguyên"
weight: 6
draft: false
---

Sau khi hoàn thành triển khai và kiểm thử FLASHRUSH, xóa các tài nguyên AWS không còn sử dụng để tránh phát sinh chi phí. Phần này hướng dẫn dọn bộ `flashrush-manual-*` được tạo bằng AWS Management Console. Thực hiện lần lượt trên từng dịch vụ; bộ manual không thuộc một CloudFormation stack.

Chỉ xóa sau khi đã lưu dữ liệu cần giữ và đối chiếu đúng tài khoản, Region, tên và ID tài nguyên. Giữ nguyên bộ `flashrush-lab`, tài nguyên dùng chung và IAM user đăng nhập. Các ảnh dưới đây minh họa thao tác trên Console; hộp thoại xác nhận không chứng minh tài nguyên đã được xóa.

## 5.6.1 Chuẩn bị trước khi dọn dẹp

1. Đăng nhập tài khoản AWS đã triển khai workshop. Với dịch vụ theo vùng, chọn US East (N. Virginia), `us-east-1`.
2. Dừng kiểm thử, đặt hàng và các lượt triển khai ứng dụng mới.
3. Kiểm tra đơn `PENDING` và message trong queue chính/DLQ. Xử lý xong hoặc lưu dữ liệu cần giữ trước khi ngắt Worker.
4. Lưu CloudWatch logs, alarm history, kết quả kiểm thử và ảnh dùng cho báo cáo.
5. Lập danh sách tên, ID và ARN của tài nguyên cần xóa. Xác nhận tài nguyên thuộc bộ manual của mình.

| Dịch vụ | Tài nguyên cần đối chiếu |
|---|---|
| API Gateway | HTTP API `flashrush-manual-api`, routes, integrations và JWT authorizer |
| CloudFront | Distribution website, OAC `flashrush-manual-oac`, Function `flashrush-manual-spa-rewrite` |
| S3 | Bucket frontend `flashrush-manual-web-<ACCOUNT_ID>-us-east-1` |
| Lambda | `flashrush-manual-api`, `flashrush-manual-worker`, SQS event source mapping |
| SQS | `flashrush-manual-orders`, `flashrush-manual-dlq` |
| DynamoDB | Năm bảng Products, Orders, Campaigns, Customers và Business của bộ manual |
| Cognito | User Pool, app clients, users/groups và domain riêng của bộ manual |
| CloudWatch | Ba alarms và ba log groups liệt kê ở mục 5.6.9 |
| SNS | Topic `flashrush-manual-alerts` và subscriptions riêng |
| IAM | Hai execution roles và policies riêng không còn sử dụng |

Nếu tên hoặc ID không khớp danh sách, kiểm tra lại trước khi tiếp tục. CloudFront và IAM là dịch vụ toàn cầu; vẫn cần đối chiếu đúng tài khoản và tài nguyên.

## 5.6.2 Xóa API Gateway và ngắt trigger SQS

Xóa HTTP API để ứng dụng ngừng tiếp nhận yêu cầu mới trong lúc dọn dẹp.

1. Mở API Gateway → APIs, chọn HTTP API `flashrush-manual-api`.
2. Đối chiếu API ID với cấu hình của bộ manual.
3. Chọn Delete, đọc hộp thoại và nhập nội dung xác nhận theo Console.
4. Xác nhận API đã biến mất. Routes, integrations và JWT authorizer thuộc API được xóa cùng API.

![Hộp thoại xóa HTTP API manual](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-01.png)

Tiếp theo, xóa kết nối giữa queue và Worker:

1. Mở Lambda → Functions → `flashrush-manual-worker` → Configuration → Triggers.
2. Chọn trigger của queue `flashrush-manual-orders`.
3. Chọn Delete, kiểm tra tên trigger trong hộp thoại rồi xác nhận.
4. Chờ event source mapping được xóa. Xóa trigger không xóa queue hoặc message trong queue.

![Hộp thoại xóa trigger SQS của Worker](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-02.png)

## 5.6.3 Xóa CloudFront

1. Mở CloudFront → Distributions. Xác định distribution của FLASHRUSH bằng ID, domain và S3 origin trong danh sách đã lưu.
2. Chọn Disable và chờ thay đổi triển khai hoàn tất.
3. Khi distribution đã tắt và không còn triển khai thay đổi, chọn Delete rồi xác nhận.
4. Trong Origin access, chọn `flashrush-manual-oac`. Xóa OAC sau khi xác nhận không còn distribution nào sử dụng.
5. Trong Functions, chọn `flashrush-manual-spa-rewrite`. Xóa Function khi không còn association.

Nếu Console báo tài nguyên vẫn được sử dụng, kiểm tra association và trạng thái triển khai còn lại. Không chọn distribution khác chỉ vì đã ở trạng thái Disabled.

## 5.6.4 Làm rỗng và xóa S3 bucket

Thực hiện sau khi đã xóa distribution CloudFront.

1. Mở S3 → General purpose buckets, chọn bucket frontend `flashrush-manual-web-<ACCOUNT_ID>-us-east-1` của mình.
2. Kiểm tra tên bucket và dữ liệu, chọn Empty rồi nhập nội dung xác nhận theo Console.
3. Chờ hoàn tất và kiểm tra danh sách object xóa thất bại, nếu có.
4. Nếu có versioning, xóa cả object versions và delete markers. Kiểm tra và hủy multipart uploads chưa hoàn tất.

![Kết quả làm rỗng bucket frontend trong tài liệu](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-04.png)

5. Quay lại danh sách buckets, chọn đúng bucket → Delete.
6. Nhập tên bucket để xác nhận và kiểm tra bucket không còn trong danh sách.

![Xác nhận tên bucket trước khi xóa](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-05.png)

## 5.6.5 Xóa Lambda Functions

Sau khi HTTP API đã xóa và trigger SQS đã ngắt:

1. Mở Lambda → Functions, chọn `flashrush-manual-api`.
2. Chọn Actions → Delete và xác nhận.
3. Thực hiện tương tự với `flashrush-manual-worker`.
4. Kiểm tra không còn event source mapping của Worker.

![Hộp thoại xóa Lambda API manual](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-06.png)

Execution roles và CloudWatch log groups được dọn ở các bước sau; việc xóa function không tự xóa các tài nguyên này.

## 5.6.6 Xóa SQS Queues

1. Lưu message còn cần dùng để phân tích lỗi hoặc làm bằng chứng kiểm thử.
2. Mở SQS → Queues, chọn `flashrush-manual-orders` → Delete và xác nhận.
3. Thực hiện tương tự với `flashrush-manual-dlq`.
4. Kiểm tra cả hai queue không còn trong danh sách.

Xóa queue sẽ loại bỏ các message còn lại trong queue.

![Hộp thoại xóa DLQ manual](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-07.png)

## 5.6.7 Xóa các bảng DynamoDB

| Tên bảng | Dữ liệu |
|---|---|
| `flashrush-manual-products` | Sản phẩm và tồn kho |
| `flashrush-manual-orders` | Đơn hàng |
| `flashrush-manual-campaigns` | Chương trình flash sale |
| `flashrush-manual-customers` | Hồ sơ khách hàng, giỏ hàng và checkout |
| `flashrush-manual-business` | Voucher, lượt sử dụng và nhật ký điều chỉnh kho |

1. Mở DynamoDB → Tables và chọn đúng bảng cần xóa.
2. Nếu bật Deletion protection, tắt tính năng này cho bảng đã xác nhận cần xóa.
3. Chọn Delete table. Đọc các tùy chọn backup và xóa alarm liên quan; chỉ áp dụng cho tài nguyên thuộc phạm vi cleanup.
4. Nhập nội dung xác nhận và chờ xóa hoàn tất. Lặp lại cho đủ năm bảng.
5. Kiểm tra backups hoặc AWS Backup recovery points nếu đã tạo. Ghi lại các bản sao cần giữ, mục đích và chi phí lưu trữ còn phát sinh.

![Hộp thoại xóa năm bảng DynamoDB manual](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-08.png)

## 5.6.8 Xóa Cognito User Pool

Xác nhận frontend/API/Lambda của bộ manual đã ngừng hoạt động và pool không được ứng dụng khác dùng chung.

1. Mở Cognito → User pools, chọn `flashrush-manual-customers`.
2. Đối chiếu Pool ID với `USER_POOL_ID` trong cấu hình manual và danh sách tài nguyên đã lưu.
3. Chọn Delete. Nếu hộp thoại yêu cầu, cho phép xóa Cognito domain riêng và tắt deletion protection của pool này.
4. Nhập tên pool theo yêu cầu của Console rồi xác nhận.
5. Kiểm tra pool và domain riêng không còn tồn tại. Các app clients, users và groups thuộc pool cũng bị xóa.

![Hộp thoại xóa Cognito User Pool manual](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-09.png)

Xóa pool làm mất tài khoản người dùng và không thể khôi phục bằng thao tác hoàn tác thông thường. Giữ nguyên pool lab hoặc pool dùng chung; xóa Cognito không tự dọn dữ liệu trong DynamoDB và S3.

## 5.6.9 Xóa CloudWatch Alarms và Log Groups

Mở CloudWatch → Alarms → All alarms và chọn đúng ba alarm:

| Alarm | Chức năng |
|---|---|
| `flashrush-manual-dlqalarm` | Message xuất hiện trong DLQ |
| `flashrush-manual-workererroralarm` | Lỗi thực thi Lambda Worker |
| `flashrush-manual-queueagealarm` | Tuổi message lâu nhất trong queue chính |

Chọn Actions → Delete. Kiểm tra hộp thoại chỉ liệt kê ba alarm này rồi xác nhận. Giữ nguyên alarm `flashrush-lab-*`, cảnh báo ngân sách và alarm của dự án khác.

Sau khi đã lưu logs và xóa API/Lambda, mở Logs → Log management để xóa:

- `/aws/lambda/flashrush-manual-api`
- `/aws/lambda/flashrush-manual-worker`
- `/aws/apigateway/flashrush-manual`

![Hộp thoại xóa ba log groups manual](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-11.png)

## 5.6.10 Xóa SNS Topic

1. Mở SNS → Topics, chọn `flashrush-manual-alerts`.
2. Kiểm tra subscriptions thuộc topic, xóa các subscription riêng còn tồn tại nếu Console cho phép.
3. Xóa topic và xác nhận. Kiểm tra topic và subscriptions liên quan không còn tồn tại.

![Hộp thoại xóa SNS topic manual](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-12.png)

## 5.6.11 Xóa IAM Roles

1. Sau khi xóa hai Lambda functions, mở IAM → Roles.
2. Tìm `flashrush-manual-api-role`, kiểm tra không còn tài nguyên khác sử dụng rồi chọn Delete và xác nhận.
3. Thực hiện tương tự với `flashrush-manual-worker-role`.
4. Kiểm tra customer-managed policies tạo riêng cho workshop. Chỉ xóa policy khi không còn gắn vào user, group hoặc role nào và không còn cần sử dụng.

![Hộp thoại xóa IAM execution role của API](/images/5-Workshop/FLASHRUSH/evidence/5.6-Cleanup/docx-update/step-13.png)

Inline policies bị xóa cùng role; managed policies cần kiểm tra riêng. Không xóa AWS-managed policies, IAM users hoặc roles dùng chung.

## 5.6.12 Kiểm tra sau khi dọn dẹp

Đối chiếu từng tên/ID/ARN với danh sách ban đầu. Chỉ đánh dấu sau khi kiểm tra thực tế:

- [ ] HTTP API cùng routes, integrations và JWT authorizer đã xóa.
- [ ] CloudFront distribution, OAC và Function riêng đã xóa.
- [ ] S3 bucket frontend đã xóa.
- [ ] Hai Lambda functions và SQS event source mapping đã xóa.
- [ ] Queue chính và DLQ đã xóa.
- [ ] Năm bảng DynamoDB đã xóa.
- [ ] Cognito User Pool và domain riêng đã xóa.
- [ ] Ba CloudWatch alarms và ba log groups đã xóa.
- [ ] SNS topic và subscriptions riêng đã dọn.
- [ ] Hai IAM execution roles đã xóa.
- [ ] Policies, backups và tài nguyên còn giữ lại đã được ghi rõ.
- [ ] Tài nguyên của môi trường khác vẫn được giữ nguyên.

Nếu gặp AccessDenied, kiểm tra quyền hoặc nhờ người quản lý tài khoản hỗ trợ. AccessDenied không xác nhận tài nguyên đã bị xóa. Ghi lại tài nguyên còn sót, lý do giữ lại và người phụ trách.

Sau khi dữ liệu chi phí cập nhật, mở Billing and Cost Management → Cost Explorer để kiểm tra theo dịch vụ. Chi phí phát sinh trước cleanup vẫn xuất hiện trên hóa đơn; xóa tài nguyên không đưa tổng chi phí về 0 ngay.

[Quay lại mục kiểm thử và giám sát]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}}).
