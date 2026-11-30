---
title: "5.3.1 Amazon DynamoDB"
weight: 1
draft: false
---

## Tạo năm bảng và seed dữ liệu thử

1. DynamoDB → Tables → Create table; dùng on-demand, mã hóa mặc định, khóa kiểu String.
2. Tạo Products (`flashrush-manual-products`, partition key `productId`), Orders (`flashrush-manual-orders`, `orderId`), Campaigns (`flashrush-manual-campaigns`, `campaignId`); ba bảng này không có sort key.
3. Tạo Customers và Business theo bảng cấu hình bên dưới, rồi chờ cả năm bảng ACTIVE. Customers bắt buộc có sort key recordId. Không cần GSI/TTL cho bài này.
4. Products → Explore table items → Create item → JSON view. Tạo fixture productId=manual-sku-001; name, description, category; price=199000, originalPrice=299000, stock=10, initialStock=10 (Number), images=["/images/headphones.jpg"], colors=[], isFlashSale=true. Kiểm tra ảnh có trong frontend/public/images. saleStartsAt/saleEndsAt là ISO-8601 UTC bao phủ buổi thực hành.
5. Campaigns → Create item: campaignId=manual-demo, name=Console demo, startTime/endTime theo thời gian thực tế, productIds=["manual-sku-001"], maxQtyPerOrder=1 (Number). Thêm mọi fixture vào campaign đang hoạt động.
6. Không seed Orders; API tạo ID, idempotency và enqueue state. Ghi stock trước/sau test, không suy ra chống overselling chỉ từ một đơn CONFIRMED.

## Schema và dữ liệu khách hàng

DynamoDB → Create table, On-demand, encryption bật; chờ ACTIVE. Tạo thêm hai bảng ngoài Products/Orders/Campaigns:

| Tên manual | Partition key | Sort key |
|---|---|---|
| flashrush-manual-customers | userId (String) | recordId (String) |
| flashrush-manual-business | id (String) | không |

Không seed record customer giả để vượt Cognito, không lưu password/token. API tự tạo profile/cart/history và voucher wallet record theo người xác thực. Business chứa voucher, redemption và movement; không sửa usedCount/stock bằng tay khi còn đơn đang xử lý. Chỉ seed voucher qua admin hoặc quy trình owner duyệt. Ghi screenshot key schema/ACTIVE, không chụp dữ liệu cá nhân của Users.

### Cognito mapping

Customers.userId là sub Cognito đã xác minh, không phải email. Xóa user Cognito không tự xóa dữ liệu Customers/Business.

## Ảnh Console tham chiếu

Ảnh lịch sử chỉ minh họa vị trí thao tác. Cấu hình ít bảng/biến/routes trong ảnh không phải cấu hình đích; dùng hướng dẫn đầy đủ phía trên. Ảnh không chứng minh nghiệm thu manual.

![Mở chức năng tạo bảng DynamoDB](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-01.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tên bảng Products và partition key productId kiểu String](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-02.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Chọn cấu hình bảng và capacity On-demand](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-03.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo bảng Products và kiểm tra trạng thái ACTIVE](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-04.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo bảng Products và kiểm tra trạng thái ACTIVE](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-05.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo bảng Orders với orderId kiểu String và kiểm tra hai bảng ACTIVE](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-06.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo bảng Orders với orderId kiểu String và kiểm tra hai bảng ACTIVE](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-07.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo bảng Orders với orderId kiểu String và kiểm tra hai bảng ACTIVE](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-08.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo bảng Orders với orderId kiểu String và kiểm tra hai bảng ACTIVE](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-09.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Tạo bảng Orders với orderId kiểu String và kiểm tra hai bảng ACTIVE](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-10.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Hai bảng flashrush-manual-products và flashrush-manual-orders ở trạng thái Active](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/update-003.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Mở Explore table items và Create item](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-11.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Mở Explore table items và Create item](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-12.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Nhập sản phẩm ở chế độ DynamoDB JSON](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-13.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Sản phẩm manual-sku-001 xuất hiện trong bảng Products](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-14.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Dữ liệu Products và thuộc tính stock kiểu Number](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/update-004.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*

![Bản ghi đơn hàng hiển thị trạng thái CONFIRMED](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/update-005.png)

*Ảnh tham chiếu; đối chiếu cấu hình đầy đủ phía trên.*
