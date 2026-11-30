---
title: "5.3.4 AWS Lambda"
weight: 4
draft: false
---

## Tạo API và Worker từ cùng source

Điều kiện: năm bảng, SQS/DLQ, Cognito và hai execution roles đầy đủ đã có. Dùng SHA tại 5.2 cho cả frontend/backend.

1. Lambda → Create function → Author from scratch → `flashrush-manual-api`; Python 3.12, ARM64, API role. Tạo năm module ở gốc Code như dưới đây, nhấn Deploy.
2. Runtime settings → Handler `app.api` → Save; General configuration → 256 MB, timeout 15 giây, không gắn VPC.
3. Environment variables → Edit → điền toàn bộ cấu hình bên dưới, gồm Cognito và monitoring; Save và kiểm tra. Không theo ảnh cũ chỉ có ba/bốn biến.
4. Tạo `flashrush-manual-worker` cùng module/biến dùng chung, handler `app.worker`, Worker role, Python 3.12/ARM64, 256 MB/15 giây.
5. Worker → Add trigger → SQS main queue ARN; batch size 1, window 0, maximum concurrency 5 nếu quota cho phép; bật ReportBatchItemFailures. Chờ Enabled, không tạo mapping trùng.
6. API → Test → event HTTP API 2.0 bên dưới; kiểm tra statusCode=200 và items JSON, không chỉ trạng thái Lambda succeeded. Test này chưa kiểm tra Gateway/CORS.

```json
{"version":"2.0","rawPath":"/products","requestContext":{"http":{"method":"GET"}},"headers":{},"body":"","isBase64Encoded":false}
```


API và Worker đều cần `app.py`, `business.py`, `customer.py`, `monitoring.py`, `vouchers.py` ở ZIP/editor root, cùng version. Hai handler vẫn `app.api` và `app.worker`. Đặt đủ các biến theo inventory manual:

```dotenv
PRODUCTS_TABLE=flashrush-manual-products
ORDERS_TABLE=flashrush-manual-orders
CAMPAIGNS_TABLE=flashrush-manual-campaigns
CUSTOMERS_TABLE=flashrush-manual-customers
BUSINESS_TABLE=flashrush-manual-business
QUEUE_URL=YOUR_MANUAL_MAIN_QUEUE_URL
USER_POOL_ID=YOUR_MANUAL_POOL_ID
USER_POOL_CLIENT_ID=YOUR_MANUAL_PUBLIC_CLIENT_ID
CUSTOMER_CLIENT_ID=YOUR_MANUAL_PUBLIC_CLIENT_ID
CUSTOMER_ISSUER=https://cognito-idp.us-east-1.amazonaws.com/YOUR_MANUAL_POOL_ID
```

Đối với API thêm MONITORING_API_FUNCTION, MONITORING_WORKER_FUNCTION, MONITORING_QUEUE_NAME, MONITORING_DLQ_NAME và MONITORING_ALARM_NAMES theo tên manual. Biến có tên MONITORING_* không thay thế IAM CloudWatch. Không bật legacy API-key bypass để bỏ JWT; không thêm secret vào VITE. Giữ SQS partial batch failure và visibility timeout theo bài SQS.

### Cognito mapping

USER_POOL_CLIENT_ID và CUSTOMER_CLIENT_ID phải bằng client frontend/audience authorizer. CUSTOMER_ISSUER phải đúng issuer pool. Business identity đọc group Cognito thật; customer identity yêu cầu email đã xác minh.

API: đặt các biến monitoring theo đúng tên alarm tại 5.3.9:

```dotenv
MONITORING_API_FUNCTION=flashrush-manual-api
MONITORING_WORKER_FUNCTION=flashrush-manual-worker
MONITORING_QUEUE_NAME=flashrush-manual-orders
MONITORING_DLQ_NAME=flashrush-manual-dlq
MONITORING_ALARM_NAMES=flashrush-manual-dlqalarm,flashrush-manual-queueagealarm,flashrush-manual-workererroralarm
```

## Ảnh Console tham chiếu

Ảnh lịch sử chỉ minh họa vị trí thao tác. Cấu hình ít bảng/biến/routes trong ảnh không phải cấu hình đích; dùng hướng dẫn đầy đủ phía trên. Ảnh không chứng minh nghiệm thu manual.

![Mã nguồn dùng PRODUCTS_TABLE, ORDERS_TABLE và SQS client](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-01.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Nút tạo Lambda Event Function](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-02.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tên function, runtime và dropdown IAM role](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-03.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Hai công tắc cấu hình, dropdown role và nút Save](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-04.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Hoàn tất tạo function sau khi lưu role](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-05.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![File app.py, handler trong mã nguồn và nút Deploy](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-06.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Runtime settings, handler mặc định và nút Edit](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-07.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Ô handler app.api và nút Save settings](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-08.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Menu cấu hình, giá trị hiện tại và nút Edit](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-09.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Các ô giá trị Memory, Timeout, role và nút Save](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-10.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Menu Environment variables, số biến hiện tại và nút Edit](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-11.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Ô Key, ô Value, nút thêm dòng và nút Save](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-12.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Ba biến môi trường trước khi lưu; QUEUE_URL dùng URL của main queue](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-13.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Xác nhận ba biến môi trường của Lambda API](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-14.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo test event GetProducts với kiểu gọi Synchronous](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-15.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Toàn bộ editor Event JSON cho GET /products](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-16.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Trạng thái thực thi thành công và nút Test](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-17.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![HTTP 200 và toàn bộ body chứa sản phẩm thử](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-18.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Ảnh xác nhận tên Worker và ba biến; handler, memory và timeout cần kiểm tra trong Console](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-19.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Màn hình cấu hình trigger và dropdown chọn nguồn](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-20.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Dòng trên: DLQ; dòng dưới: main queue đang được chọn](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-21.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![ARN và URL đều được khoanh đủ hai dòng; DLQ đang Enabled](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-22.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Ảnh đang hiển thị Batch size = 10 trước khi sửa; chưa xác nhận giá trị 1](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-23.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Ảnh chỉ thấy ô concurrency 5, checkbox đã bật và Add; Batch size/Batch window nằm ngoài ảnh](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-24.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Main queue flashrush-manual-orders trong trạng thái Creating](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-25.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tên main queue đầy đủ, trạng thái Creating và nút Details](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-26.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tên main queue đầy đủ và State: Enabled](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-27.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Chế độ unreserved, giá trị 10 và không có provisioned configuration](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-28.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Event JSON cho POST /orders trong ManualPostOrderTest](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-29.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Kết quả bước 20–21: thực thi thành công, HTTP 202 và Order PENDING](/images/5-Workshop/FLASHRUSH/evidence/5.3.4-Lambda/image-30.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*
