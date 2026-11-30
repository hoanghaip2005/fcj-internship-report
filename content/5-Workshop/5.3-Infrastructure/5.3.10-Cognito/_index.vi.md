---
title: "5.3.10 Amazon Cognito và tích hợp xác thực"
weight: 10
draft: false
---

Tạo năm bảng DynamoDB và SQS/DLQ trước, rồi hoàn thành bước 1 đến 6 trên trang này. Tiếp tục với log groups, IAM và Lambda. Phần JWT ở bước 9 chỉ thực hiện sau khi đã tạo HTTP API tại mục 5.3.5.

Ảnh minh họa dùng pool flashrush-customers, client flashrush-web và tài nguyên flashrush-lab có sẵn. Khi dựng bộ manual, dùng tên và ID trong inventory của mình; không sao chép ID lab hoặc tạo trùng tài nguyên dùng chung. Ảnh trước Save minh họa thao tác cấu hình; kết quả cần được kiểm tra sau khi lưu. Các ảnh này không xác nhận toàn bộ bản manual đã nghiệm thu.

## 1. Tạo và kiểm tra User Pool

Mở Amazon Cognito → User pools → Create user pool. Trong Set up resources for your application, chọn Single-page application (SPA) cho giao diện React.

![Mở danh sách User pools và chọn Create user pool](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-01.png)

![Chọn loại ứng dụng Single-page application](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-02.png)

Trong Name your application, tài liệu dùng tên flashrush-customers. Với bộ manual, dùng tên đã thống nhất trong inventory và ghi lại tên pool/app client thực tế sau khi tạo. Chọn Email làm sign-in identifier, bật Enable self-registration và không chọn thêm required attributes ngoài cấu hình đăng nhập email.

![Tên ứng dụng, đăng nhập email và self-registration](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-03.png)

Add a return URL phục vụ managed login. Luồng đăng nhập qua API riêng của FLASHRUSH không yêu cầu return URL ở bước này. Kiểm tra các lựa chọn rồi nhấn Create user directory.

![Return URL tùy chọn và nút Create user directory](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-04.png)

Mở Overview, kiểm tra tên pool, User Pool ID và Region. Ghi Pool ID vào inventory để cấu hình Lambda và JWT sau này. Ảnh Overview là pool lab có sẵn, không xác nhận pool mới vừa tạo bằng wizard có cùng ID.

![Overview của User Pool lab tham chiếu](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-05.png)


## 2. Cấu hình mật khẩu và khôi phục tài khoản

Trong pool, mở Authentication → Authentication methods → Password policy → Edit. Chọn Custom và cấu hình:

| Thuộc tính | Giá trị |
|---|---|
| Password minimum length | 12 ký tự |
| Contains at least 1 number | Bật |
| Contains at least 1 special character | Bật |
| Contains at least 1 uppercase letter | Bật |
| Contains at least 1 lowercase letter | Bật |
| Temporary passwords set by administrators expire in | 7 ngày |

![Mở chỉnh sửa chính sách mật khẩu](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-06.png)

![Nhập chính sách Custom rồi Save changes](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-07.png)

Nhấn Save changes, kiểm tra lại độ dài tối thiểu 12 và đủ bốn yêu cầu ký tự. Ảnh trang tổng quan trước khi chỉnh có thể còn giá trị cũ; dùng cấu hình đã lưu để đối chiếu.

Mở Authentication → Sign-in → User account recovery → Edit. Bật Enable self-service account recovery, chọn Email only và Save changes. Kiểm tra trạng thái Enabled và phương thức Email only sau khi lưu. Chỉ dùng địa chỉ email được phép để thử khôi phục.

![Mở User account recovery](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-08.png)

![Bật khôi phục tài khoản bằng email](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-09.png)


## 3. Cấu hình app client

Mở Applications → App clients, chọn public client của môi trường đang dựng. Client trong ảnh lab có tên flashrush-web; hãy kiểm tra Client ID, không chỉ dựa vào tên.

- Không dùng Client secret.
- Bật Username and password (`ALLOW_USER_PASSWORD_AUTH`) và Get user tokens from existing authenticated sessions (`ALLOW_REFRESH_TOKEN_AUTH`). Chỉ bật SRP là chưa đủ cho source hiện tại.
- Access token và ID token: 10 phút; refresh token: 1 ngày.
- Bật Token revocation và Prevent user existence errors.

Save changes rồi ghi Client ID vào inventory. Read attributes gồm email, email_verified, name, sub; Write attributes gồm email, name. Không cho client ghi email_verified. Luồng password auth trực tiếp không yêu cầu hosted domain/callback URL.

![Public app client, auth flows và thời hạn token đã lưu](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-10.png)


## 4. Tạo các nhóm quyền

Mở User management → Groups. Kiểm tra bốn nhóm owner, manager, warehouse và support; dùng Create group để bổ sung nhóm còn thiếu. Backend đọc membership hiện tại và kiểm tra quyền trên từng API. Tạo group chưa tự cấp quyền cho một tài khoản.

![Bốn nhóm quyền trong Cognito](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-11.png)


## 5. Chuẩn bị tài khoản và kiểm tra membership

Mở User management → Users. Với tài khoản thử được owner duyệt, kiểm tra Email verified: Yes, Confirmation status: Confirmed và Status: Enabled. Hoàn thành quy trình xác minh email; không tự đánh dấu địa chỉ chưa xác minh chỉ để chụp ảnh.

![Trạng thái xác minh và kích hoạt tài khoản; danh tính đã che](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-12.png)

Mở Groups → owner → Group members để kiểm tra tài khoản quản trị đã được gán đúng group. Ảnh dùng admin@flashrush.example làm tài khoản lab; không dùng địa chỉ này làm người nhận thư của bộ manual. Gán nhân viên vào group theo nhiệm vụ và phạm vi đã duyệt; khách thông thường không có staff group. Không tự thay membership của tài khoản dùng chung.

![Kiểm tra thành viên của nhóm owner](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-13.png)


## 6. Chốt inventory trước khi tạo IAM và Lambda

Ghi Account ID, Region, Pool ID, public Client ID và issuer `https://cognito-idp.us-east-1.amazonaws.com/YOUR_MANUAL_POOL_ID`. Đối chiếu client, token settings và groups vừa cấu hình. Không đưa mật khẩu/token vào tài liệu.

Sau bước 6, sang [5.3.3 IAM]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.3-IAM/" >}}) để tạo log groups và execution roles, rồi làm 5.3.4 Lambda. JWT authorizer chỉ được tạo sau khi có HTTP API ở 5.3.5.

## 7. Đối chiếu bảng DynamoDB đã tạo

Kiểm tra hai bảng đã tạo trong 5.3.1: Customers có partition key userId (String) và sort key recordId (String); Business có partition key id (String), không có sort key. Cả hai phải ACTIVE, dùng on-demand và mã hóa. Giữ nguyên ba bảng Products, Orders, Campaigns.

Ảnh dùng tên flashrush-lab-customers và flashrush-lab-business. Bộ manual dùng flashrush-manual-customers và flashrush-manual-business; tên bảng phải khớp CUSTOMERS_TABLE và BUSINESS_TABLE của Lambda.

![Schema và capacity của Customers trong lab](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-19.png)

![Schema và capacity của Business trong lab](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-20.png)


## 8. Kiểm tra IAM và cấu hình Lambda

Trong mục 5.3.3, dùng [API policy đầy đủ](/downloads/flashrush-extended/api-role-policy.json) và [Worker policy đầy đủ](/downloads/flashrush-extended/worker-role-policy.json), thay account/pool ID theo inventory. Tạo hai roles riêng với quyền đúng nhiệm vụ. Ảnh flashrush-runtime minh họa policy lab, không thay thế hai policy manual.

![Đối chiếu execution role và policy của lab](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-18.png)

Ở mục 5.3.4, deploy đủ năm module cùng baseline. Mở Lambda → flashrush-manual-api → Configuration → Environment variables. Kiểm tra USER_POOL_ID, USER_POOL_CLIENT_ID, CUSTOMER_CLIENT_ID, CUSTOMER_ISSUER, CUSTOMERS_TABLE và BUSINESS_TABLE cùng các biến Products/Orders/Campaigns/Queue và monitoring. Nhấn Save nếu thay đổi.

![Các biến Lambda của lab; giá trị legacy key đã che](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-17.png)

USER_POOL_CLIENT_ID và CUSTOMER_CLIENT_ID phải cùng public client với frontend và audience JWT. CUSTOMER_ISSUER phải trỏ đúng pool. Không sao chép ADMIN_API_KEY trong ảnh hoặc bật legacy bypass để bỏ JWT.

## 9. Cấu hình JWT sau khi tạo HTTP API

Tại [5.3.5 API Gateway]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.5-API-Gateway/" >}}), tạo HTTP API và integration Lambda trước. Sau đó mở flashrush-manual-api → Authorization, tạo hoặc kiểm tra JWT authorizer. Ảnh dùng API flashrush-lab-api và authorizer customer-cognito.

Identity source là `$request.header.Authorization`; issuer trỏ đến User Pool manual, audience là public Client ID của cùng môi trường.

![JWT authorizer với identity source, issuer và audience](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-14.png)

Gắn authorizer cho GET /auth/me, POST /auth/logout và từng route /me/*, /admin/* trong route matrix. Đặt required scope `aws.cognito.signin.user.admin`. Scope này không cấp vai trò admin; backend vẫn kiểm tra group và quyền endpoint. Giữ NONE trên các route public được liệt kê, gồm đăng ký, đăng nhập và khôi phục mật khẩu. Save và deploy vào stage nếu Auto-deploy chưa bật.

![Authorizer và scope cho GET /auth/me](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-15.png)

![Authorizer và scope cho POST /auth/logout](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-16.png)


## 10. Cấu hình CORS và frontend

Mở API Gateway → flashrush-manual-api → CORS → Configure. Allowed headers: authorization, content-type, idempotency-key, x-order-token. Allowed methods: GET, POST, PUT, PATCH, DELETE, OPTIONS. Max age: 300 giây; Allow credentials: tắt.

Sau khi có CloudFront ở 5.3.7, thêm chính xác HTTPS origin của website. Chỉ thêm localhost khi cần kiểm thử tại máy. Save, deploy nếu cần và kiểm tra preflight.

![Cấu hình CORS tham chiếu; thay origins theo môi trường manual](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/docx-update/step-21.png)

Build frontend ở chế độ HTTP với API URL, VITE_COGNITO_CLIENT_ID và VITE_COGNITO_REGION cùng môi trường theo 5.4. Upload assets trước, index sau rồi invalidate CloudFront. SPA rewrite cần hỗ trợ /auth, /staff/login, /account/*, /cart/* và /admin/*; /staff/login chuyển về màn /auth dùng chung.

## Kiểm tra tích hợp

- Anonymous GET /products trả 200; /me/profile không token trả 401.
- Customer có email đã xác minh truy cập profile/cart/history của mình; không được ghi vào admin.
- Owner đăng nhập tại /auth và vào /admin; warehouse vào inventory, không sửa product/campaign. Support không quản lý staff; monitoring chỉ dành cho owner/manager.
- Đăng xuất rồi thử token cũ: kỳ vọng 401. Kiểm tra riêng phiên khách và nhân viên.
- Checkout cần dữ liệu thử và tài khoản đã được phép sử dụng. Backend quote lại giá; Worker dùng transaction cho tồn kho, trạng thái đơn/checkout và redemption. Chạy các ca ở [5.5 Kiểm thử]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}}), ghi expected/actual cùng commit, thời gian và môi trường.

Các ảnh dưới đây minh họa màn đăng nhập chung và đích đến của owner trên lab tham chiếu.

![Màn đăng nhập chung](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/11-shared-auth.png)

![Owner vào trang Admin sau đăng nhập](/images/5-Workshop/FLASHRUSH/evidence/5.3.10-Cognito/12-owner-admin.png)

Lưu ảnh cấu hình sau Save/Deploy và bằng chứng kiểm thử, che mật khẩu/token và danh tính người dùng khi chia sẻ. Phân biệt lỗi 401 do token/email/client, 403 do quyền và 5xx do IAM/cấu hình. HTTP 200 của trang SPA chưa chứng minh API cho phép đúng quyền.

## Inventory và dọn dẹp

Inventory cần có pool/client/groups, Customers/Business, JWT authorizer và các tài nguyên liên quan. Làm theo [5.6 Dọn dẹp]({{< relref "/5-Workshop/5.6-Cleanup/" >}}) sau khi lưu bằng chứng. Xóa pool sẽ xóa users/groups; không xóa pool lab hoặc pool dùng chung. Dự toán cần tính Cognito MAU/tier và lượng sử dụng của các bảng, requests, logs.

## Tài liệu đối chiếu

- [Cấu hình lab tham chiếu ngày 28/11/2026](/downloads/flashrush-extended/verified-lab-config-20261128.json).
- [Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html).
- [App client](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html).
- [User groups](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-groups.html).
- [JWT authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html).
