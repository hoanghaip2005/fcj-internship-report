---
title: "5.3 Hạ tầng AWS: 10 dịch vụ"
weight: 3
draft: false
---

## Thứ tự triển khai theo phụ thuộc

Tạo thủ công qua Console; kiểm tra account/region/namespace trước mỗi dịch vụ. Cognito mang số chương 10 nhưng phải hoàn thành bước 1–6 trước IAM/Lambda. Tạo log groups khi chuẩn bị IAM.

1. [DynamoDB]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.1-DynamoDB/" >}})
2. [SQS]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.2-SQS/" >}})
3. [Cognito]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.10-Cognito/" >}})
4. [IAM]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.3-IAM/" >}})
5. [Lambda]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.4-Lambda/" >}})
6. [API-Gateway]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.5-API-Gateway/" >}})
7. [S3]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.6-S3/" >}})
8. [CloudFront]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.7-CloudFront/" >}})
9. [SNS]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.8-SNS/" >}})
10. [CloudWatch]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.9-CloudWatch/" >}})

Sau đó làm 5.4 build/frontend, 5.5 test và 5.6 cleanup. Kiểm tra đủ năm bảng, module/biến Lambda, JWT routes và CORS trước build. Ảnh trước Save không chứng minh cấu hình đã lưu.
