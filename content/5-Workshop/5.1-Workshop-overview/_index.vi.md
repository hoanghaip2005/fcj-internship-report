---
title: "5.1 Tổng quan FLASHRUSH"
weight: 1
draft: false
---

FLASHRUSH là ứng dụng bán hàng trong các đợt flash sale, xử lý nhiều yêu cầu đặt hàng cùng lúc với số lượng tồn kho giới hạn. Workshop hướng dẫn triển khai ứng dụng có đăng nhập, giỏ hàng, mã giảm giá và phân quyền cho nhân viên.

Bản đầy đủ sử dụng 10 dịch vụ AWS và năm bảng DynamoDB tại `us-east-1`, với tiền tố tên tài nguyên `flashrush-manual-`. Cognito và JWT phục vụ xác thực; backend kiểm tra quyền theo vai trò (RBAC). Bản guest được giữ làm tài liệu tham chiếu riêng.

## Mục tiêu

- Phân biệt `202 Accepted` với checkout/đơn hàng `CONFIRMED`.
- Bảo vệ tồn kho bằng transaction và xử lý replay không trừ kho lần nữa.
- Kiểm tra đăng nhập/đăng xuất, ownership, quyền customer/warehouse/owner và cảnh báo email.

## Kiến trúc và thứ tự phụ thuộc

{{< architecture-figure lang="vi" >}}

*Kiến trúc FLASHRUSH với Cognito, JWT, năm bảng DynamoDB, luồng đặt hàng sau khi đăng nhập và phân quyền theo vai trò. Xem hướng dẫn kiểm thử tại [5.5 Kiểm thử và giám sát]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}}) và kết quả thực hành trong [video demo](https://drive.google.com/file/d/1z2h2QY49NK0k1uhfzepWNxZrbwsTr-Vi/view?usp=sharing).*

| Giai đoạn | Dịch vụ và tài nguyên | Phụ thuộc |
|---|---|---|
| 1 | DynamoDB: Products, Orders, Campaigns, Customers, Business; SQS: queue chính/DLQ; Cognito: User Pool/client/groups | Ghi lại tên, ARN, Pool ID và Client ID của cùng môi trường |
| 2 | CloudWatch log groups → hai IAM execution roles cho API và Worker | Tạo log groups trước, rồi giới hạn quyền theo tài nguyên đã tạo |
| 3 | Lambda: API, Worker và SQS mapping | Đóng gói đủ module, cấu hình bảng/queue/Cognito |
| 4 | API Gateway: public/protected routes, JWT authorizer, CORS | Dùng Lambda và Cognito của môi trường manual |
| 5 | S3 private; CloudFront/OAC/SPA rewrite | Build frontend với API URL và Cognito; đồng bộ CORS với website origin |
| 6 | SNS topic/email; CloudWatch metrics/alarms | Xác nhận subscription; kiểm tra alarm đến hộp thư thực tế |

Bảng trên sắp xếp các tài nguyên theo thứ tự cần tạo. Hoàn thành bước 1–6 tại [5.3.10 Cognito]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.10-Cognito/" >}}) trước khi tạo IAM roles và Lambda. Bước 9 cấu hình JWT authorizer chỉ thực hiện sau khi đã tạo HTTP API tại mục 5.3.5. Dùng ID/ARN của môi trường manual đang triển khai.

## Luồng dữ liệu và quyền

1. Browser tải React qua CloudFront; OAC đọc S3 private. Browser gọi HTTP API trực tiếp qua HTTPS.
2. Khách/nhân viên đăng nhập Cognito tại `/auth`. JWT authorizer kiểm tra token trên protected routes; backend kiểm tra ownership và nhóm hiện tại.
3. Customers lưu profile, giỏ hàng, history và checkout; Business lưu voucher/redemption và lịch sử điều chỉnh kho. Products/Orders/Campaigns lưu catalog, tồn kho, đơn và quy tắc chiến dịch.
4. API báo giá từ dữ liệu server, lưu checkout/đơn rồi gửi SQS. Worker kiểm tra lại và dùng transaction bảo vệ tồn kho, trạng thái checkout/đơn và redemption.
5. Guest vẫn có sáu public routes cho products/campaigns/orders; tra cứu đơn guest cần `X-Order-Token`. Checkout đăng nhập dùng `/me/*`; `/admin/*` chịu JWT và RBAC.
6. CloudWatch thu logs/metrics; alarm gửi SNS đến email xác nhận. Monitoring API đọc CloudWatch, chỉ cho owner/manager. Inventory cho owner/manager/warehouse; quản lý staff chỉ owner.

Khi nhiều yêu cầu đặt hàng đến cùng lúc, SQS giữ các yêu cầu trong hàng đợi để Worker xử lý. Lambda chạy mã ứng dụng mà người triển khai không phải tự quản lý máy chủ. DynamoDB kiểm tra điều kiện trước khi ghi dữ liệu và dùng giao dịch để cập nhật các dữ liệu liên quan cùng nhau, giúp bảo vệ tồn kho và trạng thái đơn hàng.

Cognito quản lý tài khoản và đăng nhập. JWT giúp API xác minh người gửi yêu cầu, còn phân quyền theo vai trò (RBAC) quyết định người đó được phép làm gì. Giao diện được lưu trong S3 và phân phối qua CloudFront bằng HTTPS. Origin Access Control (OAC) cho phép CloudFront đọc các tệp trong bucket S3 riêng tư mà không cần mở bucket cho truy cập công khai.

Thiết kế này không cần máy chủ EC2, Cognito Identity Pool, luồng cấp thông tin xác thực AWS qua STS cho trình duyệt hoặc NAT Gateway.

## Website và video demo FLASHRUSH

[Truy cập website FLASHRUSH](https://d1jcrzj4650vey.cloudfront.net/).

[Xem video demo trên Google Drive](https://drive.google.com/file/d/1z2h2QY49NK0k1uhfzepWNxZrbwsTr-Vi/view?usp=sharing).

## Source và đối chiếu

Baseline đầy đủ: `a870b73bc225454d43b4394f975c00b210c8b50f`. Không thay bằng main hoặc trộn với baseline guest `d6b3b2568bb2d9bea05d03391c9c7cb624f75f19`.

- [Source đầy đủ](https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale/tree/a870b73bc225454d43b4394f975c00b210c8b50f/FLASHRUSH-Serverless-Flash-Sale).
