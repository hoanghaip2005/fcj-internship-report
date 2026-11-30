---
title: "FLASHRUSH Workshop"
weight: 5
chapter: false
pre: '<b>5. </b> '
draft: false
---

FLASHRUSH là ứng dụng bán hàng giới hạn số lượng, có đăng nhập, giỏ hàng, mã giảm giá và đặt hàng cho cả khách có tài khoản lẫn khách chưa đăng nhập. Workshop hướng dẫn triển khai ứng dụng qua AWS Management Console tại vùng `us-east-1`, sử dụng 10 dịch vụ AWS và năm bảng DynamoDB. Amazon Cognito và JWT xác thực người dùng; backend kiểm tra quyền truy cập theo vai trò.

Bạn cần Git để tải mã nguồn từ repository FLASHRUSH và Node.js để build giao diện trên máy. [Phần chuẩn bị]({{< relref "/5-Workshop/5.2-Prerequisite/" >}}) hướng dẫn chọn phiên bản mã nguồn phù hợp với workshop cho cả frontend và backend.

Bắt đầu với DynamoDB và SQS, sau đó tạo Cognito, log groups, IAM roles, Lambda và API Gateway. Cognito cần có trước khi tích hợp Lambda và JWT. Tiếp theo là S3 và CloudFront để phục vụ giao diện, SNS và CloudWatch để giám sát. Khi cấu hình xong, bạn sẽ build ứng dụng, chạy các ca kiểm thử rồi dọn dẹp tài nguyên. Các bước cụ thể nằm trong [phần triển khai hạ tầng]({{< relref "/5-Workshop/5.3-Infrastructure/" >}}).

Xem ảnh cấu hình Cognito, JWT và cấu trúc bảng tại [5.3.10 Cognito]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.10-Cognito/" >}}), hướng dẫn kiểm thử tại [5.5 Kiểm thử và giám sát]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}}) và phần trình diễn ứng dụng trong [video demo](https://drive.google.com/file/d/1z2h2QY49NK0k1uhfzepWNxZrbwsTr-Vi/view?usp=sharing). Một số ảnh trong workshop được chụp từ các lần thực hành trước; khi làm theo, hãy dùng giá trị trong hướng dẫn hiện tại. Việc dựng lại toàn bộ hệ thống bằng Console và kiểm thử từ đầu đến cuối vẫn chưa có kết quả xác nhận. Các ca kiểm thử mô tả thao tác cần thực hiện, chưa được ghi nhận là đã đạt.

## Nội dung

1. [5.1 Tổng quan và kiến trúc]({{< relref "/5-Workshop/5.1-Workshop-overview/" >}})
2. [5.2 Chuẩn bị Console và môi trường]({{< relref "/5-Workshop/5.2-Prerequisite/" >}})
3. [5.3 Tự tạo và cấu hình 10 dịch vụ AWS]({{< relref "/5-Workshop/5.3-Infrastructure/" >}})
4. [5.4 Build React, upload S3 và tích hợp CloudFront]({{< relref "/5-Workshop/5.4-Application-deployment/" >}})
5. [5.5 Kiểm thử Lambda, đơn hàng, SQS/DLQ và CloudWatch]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}})
6. [5.6 Cleanup, theo dõi chi phí và bàn giao]({{< relref "/5-Workshop/5.6-Cleanup/" >}})
