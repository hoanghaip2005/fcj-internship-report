---
title: "Bản đề xuất"
weight: 2
chapter: false
pre: "<b>2. </b> "
---

# Đề xuất xây dựng hệ thống Flash Sale Serverless FLASHRUSH trên AWS

## 1. Tổng quan bài toán và giải pháp

FLASHRUSH là ứng dụng bán hàng giới hạn số lượng, được xây dựng bằng React, Python và các dịch vụ AWS Serverless. Bài toán đặt ra là xử lý nhiều yêu cầu mua cùng lúc khi lượng hàng có hạn, đồng thời tránh tạo đơn trùng hoặc trừ tồn kho nhiều lần khi người dùng gửi lại yêu cầu.

React cung cấp giao diện; HTTP API tiếp nhận yêu cầu và chuyển cho Lambda xử lý. SQS giữ các yêu cầu đặt hàng trong hàng đợi để Worker xử lý bất đồng bộ. DynamoDB dùng giao dịch để cập nhật dữ liệu liên quan cùng nhau, bảo vệ tồn kho và trạng thái đơn hàng.

Ứng dụng còn có đăng nhập cho khách hàng và nhân viên qua Cognito, giỏ hàng, mã giảm giá, đặt hàng và lịch sử đơn. Phần quản trị kiểm tra quyền theo vai trò; chức năng giám sát giúp theo dõi hoạt động của hệ thống.

## 2. Bài toán và mục tiêu

Nhiều người cùng mua sản phẩm còn ít hàng có thể gây bán vượt tồn kho nếu việc đọc và cập nhật không được bảo vệ. Request gửi lại hoặc SQS giao lại message có thể tạo đơn trùng hay trừ kho nhiều lần. Với giỏ nhiều sản phẩm và voucher, server còn phải kiểm tra giá, thời gian chiến dịch, giới hạn mua và lượt sử dụng ưu đãi, đồng thời bảo vệ dữ liệu riêng của khách.

- Tách tiếp nhận yêu cầu khỏi xử lý đơn bằng HTTP API, Lambda và SQS.
- Kiểm tra nghiệp vụ tại backend; dùng transaction và idempotency để bảo vệ stock, đơn và redemption voucher.
- Xác thực qua Cognito, kiểm tra JWT và quyền từng endpoint tại server.
- Cung cấp profile, giỏ, lịch sử đơn, quản trị và monitoring qua API thật.
- Có logs, metrics, cảnh báo, tiêu chí kiểm thử và cleanup để thực hành lại được.

## 3. Phạm vi thực hiện

| Trong phạm vi | Hành vi cần cung cấp và kiểm chứng |
|---|---|
| Danh mục và chiến dịch | Đọc Products/Campaigns; backend kiểm tra thời gian sale và giới hạn mua |
| Đăng nhập chung | Cognito User Pool, xác minh email, màn `/auth`, đăng xuất và kiểm tra phiên |
| Dữ liệu khách hàng | Profile, địa chỉ, giỏ và lịch sử đơn gắn với Cognito `sub` |
| Checkout có đăng nhập | Chọn sản phẩm trong giỏ, quote giá/voucher tại server, gửi idempotency key |
| Xử lý đơn | SQS và Worker xử lý nhóm đơn; transaction bảo vệ tồn kho, trạng thái và redemption |
| Luồng guest | Mua một sản phẩm qua `/orders`; tra cứu bằng `X-Order-Token`, tách khỏi lịch sử tài khoản |
| Quản trị | Nhóm `owner`, `manager`, `warehouse`, `support`; backend kiểm tra quyền từng endpoint |
| Giám sát | Monitoring API đọc CloudWatch thật; logs, metrics, alarms và SNS email |
| Website và tài liệu | React trên S3 private/CloudFront; hướng dẫn 10 dịch vụ, năm bảng và cleanup |

Backend nhận quantity nguyên 1–100 rồi kiểm tra giới hạn chiến dịch. `maxQtyPerOrder=1` là cấu hình fixture demo cơ bản, không phải giới hạn chung của sản phẩm. Admin và Monitoring có API thật; countdown UI không thay thế kiểm tra thời gian sale tại backend.

Ngoài phạm vi: thanh toán tiền thật, tích hợp đơn vị vận chuyển và cam kết vận hành thương mại. Tùy chọn COD/giao hàng tiêu chuẩn phục vụ demo, không chứng minh thanh toán hoặc giao hàng thực tế.

## 4. Kiến trúc giải pháp

### 4.1. Dịch vụ và dữ liệu

| Dịch vụ | Vai trò và căn cứ lựa chọn |
|---|---|
| Amazon S3 | Lưu frontend tĩnh trong bucket private, không cần máy chủ web riêng |
| Amazon CloudFront | Phân phối HTTPS qua CDN; OAC giới hạn truy cập origin S3 |
| Amazon API Gateway | HTTP API, tích hợp Lambda, JWT authorizer và CORS theo origin |
| AWS Lambda | Tách API/Worker theo sự kiện để giảm quản lý máy chủ |
| Amazon DynamoDB | Năm bảng theo access pattern; conditional writes và transaction bảo vệ nhất quán |
| Amazon SQS | Đệm yêu cầu, retry/DLQ; cần xử lý message lặp an toàn |
| Amazon Cognito | Quản lý danh tính, email verification và token; groups hỗ trợ backend RBAC |
| AWS IAM | Execution roles riêng theo trách nhiệm và ARN tài nguyên |
| Amazon CloudWatch | Logs, metrics, alarms và dữ liệu vận hành cho Monitoring API |
| Amazon SNS | Gửi cảnh báo đến email đã xác nhận, tách thông báo khỏi xử lý nghiệp vụ |

| Bảng DynamoDB | Khóa | Dữ liệu chính |
|---|---|---|
| Products | `productId` | Sản phẩm, giá và tồn kho |
| Orders | `orderId` | Đơn hàng, trạng thái và idempotency |
| Campaigns | `campaignId` | Thời gian chiến dịch, danh sách sản phẩm, giới hạn mua |
| Customers | `userId` + `recordId` | Profile, giỏ, chỉ mục lịch sử đơn và checkout theo khách |
| Business | `id` | Voucher, redemption và nhật ký điều chỉnh kho |

Tên bảng manual dùng prefix `flashrush-manual-`. Không trộn ID, ARN hoặc domain của lab tham chiếu với inventory manual.

{{< architecture-figure lang="vi" >}}

### 4.2. Luồng truy cập, xác thực và đặt hàng

1. Browser tải React qua CloudFront; CloudFront đọc S3 private bằng OAC. Catalog/campaign có các route công khai.
2. Khách và nhân viên đăng nhập tại `/auth` với Cognito. Frontend dùng access token; `/auth/me` kiểm tra danh tính/group để chọn trang đích. API Gateway JWT và backend RBAC vẫn kiểm soát từng request được bảo vệ.
3. Khách lưu profile/địa chỉ/giỏ trong Customers. Backend quote lại giá/voucher từ dữ liệu server, không tin tổng tiền hoặc role do browser tự gửi.
4. Checkout gửi idempotency key và payload đã xác nhận. API ghi checkout cùng các đơn rồi gửi SQS. `202 Accepted` chỉ xác nhận tiếp nhận, chưa xác nhận mua thành công.
5. Worker kiểm tra lại điều kiện và thực hiện transaction cho stock, trạng thái đơn/checkout và redemption. Kết quả có thể là `CONFIRMED`, `OUT_OF_STOCK` hoặc `FAILED` theo nguyên nhân nghiệp vụ; lỗi kỹ thuật được retry.
6. Khách tra cứu checkout/lịch sử bằng JWT và quyền sở hữu. Luồng guest dùng order ID cùng `X-Order-Token`, không thay thế cơ chế sở hữu tài khoản.
7. CloudWatch thu thập log/metric và chuyển alarm đến SNS. Monitoring API đọc CloudWatch cho nhân viên có quyền phù hợp.

`/admin/users` chỉ dành cho owner. Inventory dành cho owner/manager/warehouse; quản lý khách hàng cho owner/manager/support; monitoring cho owner/manager. Backend đọc group hiện tại; ẩn menu hoặc role tự khai ở client không phải cơ chế phân quyền.

### 4.3. Tính nhất quán, bảo mật và giới hạn

Worker kiểm tra trạng thái và dùng transaction để tránh trừ kho/redemption lần hai khi SQS giao lại message. Cùng key/payload phải về cùng ý định mua; đổi payload với key đã dùng phải bị từ chối. Checkout nhiều sản phẩm cần kiểm thử tính nguyên tử khi giá, chiến dịch hoặc voucher thay đổi.

Ghi DynamoDB và gửi SQS không thuộc cùng một transaction. Luồng guest có `enqueueState=UNKNOWN`, lease 30 giây và số lần gửi có giới hạn. Workshop không provision scheduler đối soát tự động; không cam kết mọi đơn tự phục hồi. DLQ không tự chuyển đơn sang `FAILED`; cần đối chiếu log và dữ liệu trước khi phục hồi.

Thiết kế áp dụng Well-Architected qua least privilege, S3 private/OAC, JWT/RBAC, xử lý lặp an toàn và quan sát vận hành. SQS tách tải nhưng làm kết quả đơn có độ trễ; transaction bảo vệ nhất quán nhưng cần tính request/cost và kiểm thử cạnh tranh. Retention log, giới hạn fixture và cleanup hỗ trợ kiểm soát chi phí. Chưa có số liệu để cam kết tải production, SLA hoặc phục hồi thảm họa.

## 5. Đánh giá tính khả thi

**Khả thi ở quy mô lab:** Đã có source Python/React, schema năm bảng, policy và route matrix. Các dịch vụ managed/serverless giảm việc quản lý máy chủ; có thể triển khai theo thứ tự phụ thuộc.

Điều kiện gồm tài khoản AWS được phép sử dụng, quyền IAM phù hợp, Git, Node.js 22.12+ và npm; Lambda dùng Python 3.12. Region là `us-east-1`, namespace `flashrush-manual-*`. Frontend đăng nhập chung được đối chiếu tại commit `a870b73bc225454d43b4394f975c00b210c8b50f`; xem [baseline và inventory]({{< relref "/5-Workshop/5.2-Prerequisite/" >}}). Không tự thay bằng `main` hoặc mặc định mọi module deploy trên lab cùng phiên bản source.

**Chưa nghiệm thu manual đầy đủ:** Cần kiểm chứng integration, quyền thực tế, token, checkout/retry, tải và cảnh báo trên đúng target. Source có tính năng không chứng minh manual đã được cấu hình hoặc kiểm thử thành công.

## 6. Kế hoạch triển khai

| Giai đoạn dự kiến | Công việc | Sản phẩm bàn giao |
|---|---|---|
| Buổi 1 | Chốt source, phạm vi, workload, inventory và test criteria | Baseline, dự toán dự kiến và danh sách tài nguyên |
| Buổi 2–3 | Tạo năm bảng, SQS/DLQ, Cognito pool/client/groups; tiếp theo log groups, IAM execution roles và Lambda | Schema, mapping danh tính và cấu hình API/Worker |
| Buổi 4 | Tạo API/routes/JWT/CORS; S3 private, CloudFront/OAC và rewrite | Endpoint/domain cùng môi trường |
| Buổi 5 | Build frontend đúng API/Cognito; kiểm tra login/logout, profile/cart và quyền | Kết quả luồng trình duyệt và phân quyền |
| Buổi 6 | Test checkout/voucher/replay/stock; cấu hình và kiểm tra CloudWatch/SNS | Expected/actual, logs, metrics và email evidence |
| Buổi 7 | Rà soát song ngữ, kiến trúc, chi phí; cleanup sau khi lưu bằng chứng | Báo cáo nghiệm thu và inventory còn lại |

Đây là lịch dự kiến, không phải xác nhận hoàn thành. Điều chỉnh theo quyền truy cập và kết quả thực tế; xem [triển khai chi tiết]({{< relref "/5-Workshop/5.3-Infrastructure/" >}}).

## 7. Dự toán và kiểm soát chi phí

[Dự toán AWS Pricing Calculator](https://calculator.aws/#/estimate?id=615e36250dd5ff89f6f540c24fea257d7a22af35) lưu ngày 29/11/2026 hiển thị 1,41 USD/tháng, 0 USD trả trước và 16,92 USD cho 12 tháng. Phạm vi là một lab FLASHRUSH tại `us-east-1`, gồm Cognito và cả năm bảng DynamoDB. Đây là số liệu dự kiến, chưa gồm thuế; chưa phải số tiền thực chi hoặc kết quả kiểm thử tải.

| Dịch vụ | Calculator, USD/tháng |
|---|---:|
| Amazon Cognito | 0.00 |
| API Gateway HTTP API | 0.01 |
| Lambda API + Worker | 0.01 |
| DynamoDB | 0.25 |
| S3 | 0.01 |
| CloudFront | 0.13 |
| SQS | 0.28 |
| CloudWatch | 0.72 |
| SNS | 0.00 |
| IAM | 0.00 |
| Tổng hiển thị | 1.41 |

IAM không thu phí riêng cho các role và policy dùng trong lab nên không có dòng riêng trên Calculator. Số tiền được hiển thị đến hai chữ số thập phân; do làm tròn, số tiền năm của từng dịch vụ trong file xuất có thể khác số tiền tháng nhân 12.

### Giả định workload

- Một tháng, tính 730 giờ cho tài nguyên được giữ hoạt động. Cognito Essentials phục vụ 100 khách hàng và nhân viên hoạt động trong tháng qua User Pool, dùng email mặc định của Cognito, không dùng SMS, federation, M2M hoặc sao chép nhiều Region. Essentials là giả định dự toán; cần kiểm tra tier của pool khi triển khai.
- 10.000 lượt gọi HTTP API, gồm checkout, polling trạng thái, quản trị và 1.000 lần xem monitoring. Mỗi request trung bình 10 KB. Trong đó, 1.000 request tạo checkout đã đăng nhập, mỗi checkout có hai dòng sản phẩm, sinh tối đa 2.000 đơn con. Kịch bản này thay cho giả định cũ chưa rõ nghĩa về 1.000 đơn hàng.
- Lambda dùng ARM64, 256 MB và giả định 200 ms/lượt: 10.000 lượt API và 1.100 lượt Worker, đã chừa 10% cho retry của Worker. Không dùng provisioned concurrency hoặc SnapStart. Cần đo lại thời lượng sau khi triển khai.
- Products, Orders, Campaigns, Customers và Business có tổng dung lượng 0,5 GB. Mô hình dùng item 4 KB, 20.000 lượt ghi item trong transaction và 5.000 lượt ghi thường, tương đương 180.000 WRU sau khi tính kích thước và hệ số transaction. Phần đọc dành 100.000 lượt tương đương đọc nhất quán mạnh item 4 KB, gồm query/scan và condition check. Đây là tổng định mức cho năm bảng, không phải 25.000 API call hoặc phí cố định mỗi bảng.
- SQS Standard và DLQ có 700.000 request, gồm cả nhận rỗng và thử retry; payload không quá 64 KB. Định mức gồm năm poller, mỗi poller nhận một lần mỗi 20 giây trong 730 giờ (657.000 lượt), cộng gửi, xóa và retry. Đây là giả định tính chi phí, không phải cấu hình hoặc cam kết hành vi poller của Lambda.
- S3 lưu 0,1 GB, có 1.000 lượt PUT/COPY/POST/LIST và 10.000 lượt GET. CloudFront dùng pay-as-you-go, truyền 1 GB và phục vụ 10.000 request HTTPS tại các edge location châu Á. Nhãn Region trong file xuất không thể hiện khu vực phân phối nội dung.
- CloudWatch nhận 0,5 GB standard logs, có ba alarm metric độ phân giải tiêu chuẩn, 16.000 metric được yêu cầu qua GetMetricData (1.000 lần xem x 16 truy vấn) và định mức 1.000 API call khác. Chưa tính custom metric trả phí, AWS dashboard hoặc truy vấn Logs Insights. Lab giữ log bảy ngày; tùy chọn lưu trữ của Calculator tính một tháng và dung lượng nén 15%, nên phần lưu log được dự trù cao hơn.
- SNS có 100 lượt publish và 100 email gửi đến một người nhận đã xác nhận. Email xác minh của Cognito được tách khỏi email cảnh báo này.

Với checkout hai dòng sản phẩm, transaction của API ghi sáu item: hai đơn hàng, hai chỉ mục lịch sử, checkout và giỏ hàng. Worker cập nhật tồn kho, đơn, checkout và có thể thêm kiểm tra campaign cùng lượt ghi voucher. Định mức 20.000 lượt ghi transaction có phần dự phòng so với luồng cơ bản này; cần tính lại khi giỏ lớn hơn, retry nhiều, bản ghi lớn hoặc scan lặp lại. Xem [workload JSON](/downloads/flashrush-console/cost-workload.json).

### Ưu đãi và giới hạn

Mức 1,41 USD không được tính đồng nhất hoàn toàn trước hoặc sau Free Tier. Calculator tự áp dụng hạn mức Cognito 10.000 MAU và ưu đãi SNS. Lambda được chọn không tính Free Tier; API, DynamoDB, S3, SQS, CloudWatch và CloudFront giữ nguyên lượng sử dụng trước giảm trừ. Mức dùng chung của tài khoản và credit có thể làm hóa đơn thay đổi. Nếu hết hạn mức Cognito, 100 MAU Essentials ở đơn giá 0,015 USD sẽ thêm 1,50 USD/tháng.

Biểu mẫu CloudFront chưa có trường Functions. Dự trù riêng 0,001 USD/tháng cho 10.000 lượt chạy hàm rewrite với giá 0,10 USD/triệu lượt, trước ưu đãi; khoản này chưa nằm trong tổng 1,41 USD hiển thị. Giả định 20 invalidation path/tháng nằm trong hạn mức chung 1.000 path; cần tính lại nếu tài nguyên khác dùng hết hạn mức. Xem [giá CloudFront](https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/). Không tính KeyValueStore, network call từ Functions, tên miền trả phí, SES, NAT Gateway, backup/PITR hoặc dịch vụ thanh toán thật.

Bản nhập trong Console hiển thị 1,29 USD: dòng lưu trữ DynamoDB tính 0,5 GB là 0 USD, trong khi bản công khai tính 0,125 USD. Bản nháp còn một dòng Cognito chưa cấu hình do lỗi tải giá trong Console. Dùng link công khai và file xuất để tham chiếu khi nộp; bản nháp trong Console chưa thay thế được bản đầy đủ.

Ngân sách theo dõi đề xuất là 5 USD/tháng để có khoảng dự phòng khi thực hành. Đây là ngưỡng ngân sách, không phải kết quả Calculator hay giới hạn tự dừng chi tiêu; chưa tạo AWS Budget hoặc cảnh báo ngân sách trong lần lập dự toán này. Chưa xác minh hóa đơn thực tế vì widget chi phí trên Console báo thiếu quyền. Sau khi chạy lab, đối chiếu Billing/Cost Explorer bằng quyền được cấp và dọn tài nguyên thuộc phạm vi của mình sau khi lưu bằng chứng.

## 8. Rủi ro và phương án xử lý

| Rủi ro | Hướng xử lý |
|---|---|
| Bán vượt kho hoặc trừ kho/redemption lặp | Transaction, idempotency, fixture cạnh tranh và đối chiếu trước/sau |
| PENDING/DLQ | Kiểm tra enqueue state, queue/mapping/IAM/log; phục hồi có kiểm soát |
| Sai pool/client/issuer hoặc lẫn môi trường | Inventory thống nhất cho JWT/Lambda/frontend; phân biệt 401/403/5xx |
| Vượt quyền hoặc lộ dữ liệu khách | JWT, live-group RBAC, kiểm thử sở hữu; không log token/password |
| CORS/deep link sai | Kiểm tra origin, methods/headers và rewrite full; không rewrite missing asset thành HTML |
| Chi phí vượt dự kiến | Estimate đủ workload, theo dõi billing và inventory sau cleanup |
| Nhầm evidence lab với manual | Ghi source/artifact, thời gian, môi trường và expected/actual từng ca |

## 9. Tiêu chí nghiệm thu và minh chứng

- Website HTTPS, S3 private; refresh `/auth`, `/account/*`, `/cart/*`, `/admin/*` hoạt động đúng.
- Catalog/campaign public hoạt động; request không token đến route được bảo vệ trả 401.
- Customer chỉ truy cập dữ liệu của mình; owner/warehouse/support/manager có đúng quyền endpoint. Kiểm tra logout bằng token cũ.
- Profile/địa chỉ/giỏ, quote/voucher và checkout dùng dữ liệu server; đối chiếu subtotal/discount/total với đơn đã lưu.
- Replay cùng key/payload không tạo thêm đơn, trừ kho hoặc dùng voucher lần hai; đổi payload bị từ chối.
- Với dữ liệu thử được kiểm soát, tổng số lượng mua được xác nhận không vượt tồn kho; các yêu cầu dùng voucher đồng thời không vượt giới hạn lượt sử dụng.
- Transaction của Worker phải cập nhật đồng bộ tồn kho, trạng thái đơn/checkout và lượt dùng voucher. Khi transaction thất bại, không được trừ kho hoặc dùng voucher một phần. Các bản ghi tiếp nhận do API tạo trước đó vẫn tồn tại; transaction của Worker không hoàn tác bước tiếp nhận.
- Đối chiếu API/Worker logs, DynamoDB, SQS/DLQ; kiểm tra riêng metric → alarm → SNS → email. SNS Publish trực tiếp chỉ chứng minh SNS → email.
- Lưu bằng chứng trước cleanup; inventory gồm năm bảng, Cognito, authorizer và mọi tài nguyên manual. Không xóa pool/tài nguyên dùng chung.

Mỗi ca cần commit/artifact, ngày, account/region/namespace, fixture, expected/actual và ảnh/log đã che dữ liệu nhạy cảm. Tách unit/Moto, AWS lab tham chiếu và manual dựng lại. Ảnh cấu hình hoặc SPA HTTP 200 không đủ để ghi PASS nghiệp vụ. Xem [trạng thái evidence]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}}); chỉ công nhận kết quả cho đúng môi trường và phiên bản đã chạy.

## 10. Kết quả kỳ vọng

Hoàn thành lab FLASHRUSH đầy đủ có xác thực, phân quyền, checkout bất đồng bộ và bảo vệ tồn kho/voucher, kèm tài liệu có thể thực hành lại. Báo cáo nêu rõ phần đã kiểm chứng, giới hạn còn lại và chi phí dự kiến; không suy ra mức sẵn sàng production từ demo.

## Tài liệu đối chiếu

- [Repository FLASHRUSH tại baseline đầy đủ](https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale/tree/a870b73bc225454d43b4394f975c00b210c8b50f).
- [Workshop AWS Console]({{< relref "/5-Workshop/" >}}).
- [Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html).
- [HTTP API JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html).
- [DynamoDB transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html).
- [Lambda với SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html).
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html).
