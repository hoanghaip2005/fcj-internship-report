---
title: "5.2 Chuẩn bị AWS Console"
weight: 2
draft: false
---

## 5.2.1 Chuẩn bị trên AWS Console

Bạn sẽ tạo các tài nguyên theo vùng tại US East (N. Virginia), mã vùng us-east-1. Tên tài nguyên dùng tiền tố flashrush-manual- để dễ nhận biết trong bài thực hành. Khi dùng các mẫu policy, hãy thay YOUR_AWS_ACCOUNT_ID bằng mã tài khoản AWS gồm 12 chữ số của bạn.

### 5.2.1.1 Đăng nhập đúng tài khoản và vùng

1. Mở [Console us-east-1](https://us-east-1.console.aws.amazon.com/console/home?region=us-east-1#).

2. Đăng nhập IAM user đã được cấp. Nếu AWS yêu cầu đổi mật khẩu lần đầu, thực hiện trên trang AWS.

3. Bấm menu tài khoản góc trên bên phải, kiểm tra Account ID **YOUR_AWS_ACCOUNT_ID**.

4. Menu Region → chọn **US East N. Virginia us-east-1**.

5. Dùng ô tìm kiếm phía trên để mở từng dịch vụ. Có thể mở nhiều tab để tiện sao chép ARN và URL giữa các trang cấu hình.

6. Bài thực hành qua Console không cần tạo access key. Không lưu mật khẩu trong Lambda, S3 hoặc file .env.

IAM và CloudFront là dịch vụ toàn cục. Với các dịch vụ theo vùng, giữ nguyên us-east-1 trong suốt bài thực hành.

### 5.2.1.2 Tên tài nguyên và ghi chú cần lưu

| Nhóm | Tên trong bài |
|---|---|
| DynamoDB | flashrush-manual-products; flashrush-manual-orders; flashrush-manual-campaigns; flashrush-manual-customers; flashrush-manual-business |
| SQS | flashrush-manual-orders; flashrush-manual-dlq |
| IAM | flashrush-manual-api-role; flashrush-manual-worker-role |
| Lambda | flashrush-manual-api; flashrush-manual-worker |
| API Gateway | flashrush-manual-api |
| S3 | flashrush-manual-web-YOUR_AWS_ACCOUNT_ID-us-east-1 |
| CloudFront OAC và Function | flashrush-manual-oac; flashrush-manual-spa-rewrite |
| SNS | flashrush-manual-alerts |

Trước khi chọn Create, tìm tên tài nguyên trong danh sách để tránh tạo trùng. Với tài nguyên hỗ trợ tag, thêm Project=FLASHRUSH và Environment=manual. Queue SQS và bảng DynamoDB có thể trùng tên vì thuộc hai dịch vụ khác nhau.

Tạo một file ghi chú trên máy và cập nhật sau mỗi bước. Lưu ARN của năm bảng, URL và ARN của queue chính, ARN của DLQ và hai IAM roles. Bạn cũng cần API endpoint, CloudFront Distribution ID, tên miền CloudFront và SNS Topic ARN để cấu hình các bước sau. Không đưa token đơn hàng vào ghi chú chia sẻ.

### 5.2.1.3 Chuẩn bị mã nguồn

Thư mục ứng dụng là `<DUONG_DAN_TOI_THU_MUC_APP>`, bên trong có backend và frontend.

- Trong trình soạn thảo của Lambda, tạo năm file app.py, business.py, customer.py, monitoring.py và vouchers.py ở thư mục gốc. Lấy nội dung của cả năm file từ cùng một commit. API dùng handler app.api; Worker dùng app.worker.

- Sau khi có API URL, làm theo mục 5.4.1 để build giao diện vào frontend/dist rồi tải các tệp lên bằng S3 Console.

- Nếu dùng lại thư mục dist đã build trước đó, hãy kiểm tra API URL trong các tệp đã build trước khi tải lên.

Mở Service Quotas, chọn AWS Lambda rồi xem Concurrent executions để kiểm tra giới hạn thực thi đồng thời của tài khoản. Worker trong bài xử lý tối đa 5 batch cùng lúc. API và các ứng dụng khác cũng sử dụng hạn mức này, nên cần kiểm tra trước khi tăng tải.

## 5.2.2 Kiểm tra trước khi bắt đầu

- [ ] Tài khoản được cấp quyền dùng DynamoDB, SQS, IAM, Lambda, API Gateway, S3, CloudFront, CloudWatch, SNS, Cognito; nếu không có quyền tạo role hoặc sửa policy thì phải xin cấp quyền trước.
- [ ] Người học đã xác minh Account ID và chuyển Region về `us-east-1`.
- [ ] Kiểm tra tài nguyên `flashrush-manual-*` đã tồn tại hay chưa, không ghi đè tài nguyên của nhóm khác.
- [ ] Có kế hoạch theo dõi chi phí và hiểu rằng Budget/Alerts chỉ cảnh báo, không tự ngăn chi tiêu vượt mức.
- [ ] Có mã nguồn `backend/app.py` và thư mục `frontend/` tại thư mục gốc ứng dụng; có quyền chạy công cụ build trên máy để thử giao diện.
- [ ] Ghi lại danh sách tài nguyên sẽ tạo để dọn dẹp theo mục 5.6.

Chỉ chuyển sang [5.3 Tạo dịch vụ AWS]({{< relref "/5-Workshop/5.3-Infrastructure/" >}}) sau khi các điều kiện trên đã đạt.

## Lấy mã nguồn đúng phiên bản

Workshop dùng commit `a870b73bc225454d43b4394f975c00b210c8b50f` cho cả frontend và backend. Phiên bản này được cố định để khớp với hướng dẫn và có thể khác nhánh main mới nhất. Nếu có bản sao mã nguồn trên máy nhưng không có manifest xác định nguồn gốc, hãy lấy lại bằng Git. Các lệnh dưới đây tải mã nguồn về máy, không tạo tài nguyên AWS:

```powershell
git clone https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale.git
Set-Location FLASHRUSH-Serverless-Flash-Sale
git checkout --detach a870b73bc225454d43b4394f975c00b210c8b50f
if ($LASTEXITCODE -ne 0) { throw 'Khong lay duoc baseline' }
$workshopSha = git rev-parse HEAD
if ($LASTEXITCODE -ne 0 -or $workshopSha -ne 'a870b73bc225454d43b4394f975c00b210c8b50f') { throw 'Unexpected source revision' }
Set-Location FLASHRUSH-Serverless-Flash-Sale
Test-Path backend/app.py
Test-Path frontend/package-lock.json
```

Cả hai lệnh Test-Path phải trả về True. Thư mục FLASHRUSH-Serverless-Flash-Sale bên trong repository là thư mục gốc ứng dụng; giữ nguyên cấu trúc lồng nhau này. Nếu đã có bản clone, hãy lưu lại các thay đổi của bạn trước khi checkout và không chạy reset --hard.

Dùng Node.js 22.12 trở lên và npm ci để cài thư viện theo package-lock. Lambda chạy Python 3.12. Git và Node.js phục vụ việc lấy mã nguồn, build trên máy; bạn vẫn tạo hạ tầng qua AWS Console. Bản ứng dụng này cần đủ năm bảng Products, Orders, Campaigns, Customers và Business, cùng Cognito, toàn bộ routes công khai và routes yêu cầu xác thực, và năm module Lambda. Hãy cấu hình đầy đủ các thành phần này trước khi kiểm thử.

Dùng tiền tố flashrush-manual cho tên tài nguyên. Nếu nhiều người dùng chung tài khoản, hãy thống nhất cách đặt tên với người phụ trách trước khi tạo. Làm theo các bước Console trong bài; không thay bằng việc chạy scripts/deploy/deploy.py hoặc xóa stack.


## Cấu hình bản đầy đủ

Thực hiện các bước chuẩn bị trên trang này và phần [5.3.10 Cognito]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.10-Cognito/" >}}). Mỗi môi trường dựng thủ công cần dùng đúng User Pool, app client và các bảng của môi trường đó; không lấy thông tin từ lab tham chiếu để điền vào.


Trước khi sao chép module hoặc build, kiểm tra git rev-parse HEAD trả về `a870b73bc225454d43b4394f975c00b210c8b50f`. Nếu không lấy được commit này, dừng để kiểm tra repository, không tự chuyển sang main hoặc bản mã nguồn guest. Khi đối chiếu với lab, đọc release notes vì một lần triển khai có thể chỉ cập nhật một số thành phần; các module đang chạy trên AWS không nhất thiết đều trùng với main.

Bổ sung UserPoolId, UserPoolClientId, JWT authorizer ID, CustomersTable và BusinessTable vào danh sách tài nguyên. Lấy các giá trị từ môi trường bạn đang dựng, không điền cố định ID của lab tham chiếu.

Tạo DynamoDB và SQS trước, sau đó tạo Cognito pool, app client và groups theo bước 1 đến 6 của mục 5.3.10. Tiếp tục với IAM, Lambda, API Gateway và JWT, rồi S3 và CloudFront. Cuối cùng, cấu hình SNS, CloudWatch và kiểm thử. Dù nằm ở mục 5.3.10, Cognito cần có trước khi tích hợp Lambda và API.

### Đối chiếu cấu hình Cognito

Trước khi tích hợp, ghi đủ AccountId, Region, UserPoolId, UserPoolClientId, issuer, API URL và CloudFront origin để đối chiếu cấu hình giữa các dịch vụ.
