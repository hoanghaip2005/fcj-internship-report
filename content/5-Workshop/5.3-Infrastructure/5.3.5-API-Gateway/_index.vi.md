---
title: "5.3.5 Amazon API Gateway"
weight: 5
draft: false
---

## Tạo HTTP API, JWT và routes đầy đủ

Điều kiện: Lambda API đã Deploy, Cognito pool/client cùng môi trường và access-log group đã có.

1. API Gateway → Create API → HTTP API → Build; tên `flashrush-manual-api`, integration Lambda `flashrush-manual-api`, payload 2.0.
2. Tạo toàn bộ routes trong bảng bên dưới, cùng integration. Sáu public routes chỉ là một phần, không phải cấu hình cuối.
3. Authorization → Create JWT authorizer theo issuer/audience bên dưới; gắn đúng từng JWT route và required scope. Giữ NONE trên các public routes đã liệt kê.
4. Stages → `$default` → Auto-deploy enabled; ghi Invoke URL không thêm /prod. Kiểm tra Lambda resource policy cho API invoke đúng function/SourceArn.
5. CORS → dùng cấu hình đầy đủ bên dưới; thêm local origin chỉ khi cần; cập nhật CloudFront origin sau 5.3.7. Add từng origin rồi Save. Allow credentials = NO cho luồng bearer này.
6. Bật access logs tới `/aws/apigateway/flashrush-manual`, không log token/body nhạy cảm. GET /products và /campaigns phải trả JSON; anonymous protected request phải 401. Test RBAC ở 5.5.

## JWT, CORS và route matrix

Tạo JWT authorizer theo 5.3.10: issuer pool, audience public client, identity source `$request.header.Authorization`. Các route JWT bắt buộc scope `aws.cognito.signin.user.admin`. Đây là scope chuẩn để dùng access token của Cognito; **không có nghĩa mọi khách là admin**. Backend đọc live group membership và kiểm tra role từng endpoint.

Sau khi chọn Authorizer → gắn vào từng route JWT → Save/Deploy. Payload integration 2.0, đúng Lambda API. CORS: đúng origin CloudFront và headers `content-type`, `authorization`, `idempotency-key`, `x-order-token`; methods GET, POST, PUT, PATCH, DELETE, OPTIONS. Không dùng token để gán vào route NONE rồi coi là protected.

Bảng sau là route inventory đọc từ lab ngày 28/11, dùng làm mẫu tạo tên/path tương ứng trên manual; không phải bằng chứng manual đã tạo:

| Method | Path | Authorization |
|---|---|---|
| DELETE | `/admin/campaigns/{campaignId}` | JWT |
| GET | `/admin/customers` | JWT |
| GET | `/admin/inventory` | JWT |
| GET | `/admin/inventory/movements` | JWT |
| GET | `/admin/monitoring` | JWT |
| GET | `/admin/orders` | JWT |
| GET | `/admin/overview` | JWT |
| GET | `/admin/users` | JWT |
| GET | `/admin/vouchers` | JWT |
| GET | `/auth/me` | JWT |
| GET | `/campaigns` | NONE |
| GET | `/campaigns/{campaignId}` | NONE |
| GET | `/me/cart` | JWT |
| GET | `/me/checkout-quote` | JWT |
| GET | `/me/checkouts/{checkoutId}` | JWT |
| GET | `/me/orders` | JWT |
| GET | `/me/orders/{orderId}` | JWT |
| GET | `/me/profile` | JWT |
| GET | `/me/vouchers` | JWT |
| GET | `/orders/{orderId}` | NONE |
| GET | `/products` | NONE |
| GET | `/products/{productId}` | NONE |
| PATCH | `/admin/campaigns/{campaignId}` | JWT |
| PATCH | `/admin/customers` | JWT |
| PATCH | `/admin/products/{productId}` | JWT |
| PATCH | `/admin/users` | JWT |
| PATCH | `/admin/vouchers` | JWT |
| POST | `/admin/campaigns` | JWT |
| POST | `/admin/inventory/adjustments` | JWT |
| POST | `/admin/products` | JWT |
| POST | `/admin/users` | JWT |
| POST | `/admin/vouchers` | JWT |
| POST | `/auth/confirm` | NONE |
| POST | `/auth/forgot-password` | NONE |
| POST | `/auth/login` | NONE |
| POST | `/auth/logout` | JWT |
| POST | `/auth/new-password` | NONE |
| POST | `/auth/register` | NONE |
| POST | `/auth/reset-password` | NONE |
| POST | `/me/checkout-quote` | JWT |
| POST | `/me/checkouts` | JWT |
| POST | `/me/vouchers` | JWT |
| POST | `/me/vouchers/quote` | JWT |
| POST | `/me/vouchers/save` | JWT |
| POST | `/orders` | NONE |
| PUT | `/me/cart` | JWT |
| PUT | `/me/profile` | JWT |

Anonymous route protected phải 401; customer thiếu role admin phải 403. Nút ẩn trong frontend không phải kiểm soát truy cập. Không dùng AWS_IAM cho browser bearer nếu không có SigV4 signing path.

### Cognito mapping

Gắn JWT cho GET /auth/me, POST /auth/logout và từng route /me, /admin trong ma trận. Đăng ký/xác nhận/login/new-password vẫn public. Audience là public client ID, không phải pool ID.

## Ảnh Console tham chiếu

Ảnh lịch sử chỉ minh họa vị trí thao tác. Cấu hình ít bảng/biến/routes trong ảnh không phải cấu hình đích; dùng hướng dẫn đầy đủ phía trên. Ảnh không chứng minh nghiệm thu manual.

![Nút Create an API trên trang API Gateway](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-01.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![HTTP API và nút Build tương ứng](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-02.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Ô API name còn trống, lựa chọn IPv4 và nút Add integration](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-03.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Loại integration, region, ô Lambda ARN, payload version và Next](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-04.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Bốn cặp method/path cùng trỏ tới Lambda API](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-05.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![$default stage và công tắc Auto-deploy đã bật](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-06.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Giá trị tổng hợp trước khi tạo HTTP API](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-07.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![API đã tạo và các ánh xạ route/Lambda đang hiển thị](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-08.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Policy cho phép API Gateway invoke Lambda; cần test runtime riêng](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-09.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Throttling của $default trước khi cấu hình](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-10.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Burst 10, Rate 5 và nút Save](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-11.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Menu CORS và nút Configure trước khi nhập cấu hình](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-12.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Origin localhost đã thành thẻ; origin 127.0.0.1 còn cần nhấn Add](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-13.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Hộp Deploy API, dropdown Stage và nút Cancel](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-14.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Stage $default, Invoke URL và trạng thái Automatic Deployment](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-15.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Access logging đã bật, ARN log group và phần log format nhìn thấy](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-16.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Invoke URL của $default được chọn để sao chép](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-17.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![GET /products trả JSON items qua API Gateway](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-18.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![GET một sản phẩm theo productId](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-19.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![POST từ origin localhost trả HTTP 202 và body PENDING](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-20.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![UI có đơn mã demo-* “Đã xác nhận”; Network hiện document orders status 200](/images/5-Workshop/FLASHRUSH/evidence/5.3.5-API-Gateway/image-21.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*
