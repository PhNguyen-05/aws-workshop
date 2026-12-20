---
title: "Proposal"
date: 2026-10-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---
## TÍCH HỢP AWS CHO QUY TRÌNH ĐẶT HÀNG, GIỮ HÀNG VÀ GỬI THÔNG BÁO – AURA LIPS STORE

### Tóm tắt

Workshop tích hợp các dịch vụ AWS vào Aura Lips Store để quản lý tồn kho và reservation, xử lý sự kiện đơn hàng bất đồng bộ, gửi email trạng thái và giải phóng hàng khi reservation hết hạn. Website hiện tại tiếp tục dùng React/Vite, Node.js/Express và MongoDB Atlas; phần tồn kho/reservation được xử lý bằng DynamoDB. Backend Express chạy độc lập với AWS, không triển khai bằng ECS/ECR trong phạm vi workshop hiện tại.

Các thành phần AWS cốt lõi đã được dựng và có bằng chứng vận hành gồm DynamoDB, SQS với DLQ, Lambda, SES, EventBridge Scheduler, CloudWatch Alarm và SNS email subscription. Workshop có email đơn hàng đã nhận, schedule hết hạn đã được tạo/kiểm tra, alarm DLQ đã chuyển In alarm khi DLQ có message, và SNS subscription đã Confirmed. Các ca kiểm thử đồng thời và toàn bộ tình huống nghiệp vụ trong proposal gốc cần được ghi nhận riêng trước khi tuyên bố đạt đầy đủ mọi tiêu chí.

---

### 1. Mục tiêu và phạm vi

Mục tiêu là chứng minh cách bổ sung xử lý serverless hướng sự kiện cho website đang có mà không thay toàn bộ ứng dụng. Workshop tập trung vào ba luồng: quản lý tồn kho/reservation an toàn; xử lý sự kiện đơn hàng ngoài request API chính; gửi thông báo và quan sát lỗi.

#### Trong phạm vi

* React/Vite và Express tiếp tục phục vụ giao diện và API; MongoDB Atlas tiếp tục lưu thông tin người dùng, sản phẩm và đơn hàng.
* DynamoDB lưu số lượng tồn kho và reservation; conditional writes/transactions bảo vệ các cập nhật tồn kho.
* SQS nhận sự kiện đơn hàng và sự kiện reservation hết hạn; Lambda xử lý, cập nhật DynamoDB và gửi email qua SES.
* EventBridge Scheduler tạo lịch một lần cho reservation expiry; backend reconciliation là phương án dự phòng.
* SQS DLQ, CloudWatch Logs/Alarm và SNS email subscription dùng để quan sát và cảnh báo lỗi.
* Ước tính chi phí bằng AWS Pricing Calculator. Giá trị là giả định tải, không phải chi phí hóa đơn thực tế.

---

### 2. Kiến trúc workshop

| Thành phần | Vai trò trong workshop |
| :--- | :--- |
| **React + Vite** | Giao diện khách hàng và quản trị; gửi yêu cầu đến backend. |
| **Node.js + Express** | Xác thực và xử lý nghiệp vụ API; ghi đơn ở MongoDB, gọi DynamoDB và phát sự kiện SQS; tạo/xóa schedule hết hạn. |
| **MongoDB Atlas** | Lưu tài khoản, sản phẩm và bản ghi đơn hàng hiện có. |
| **Amazon DynamoDB** | Nguồn dữ liệu cho tồn kho/reservation; lưu trạng thái xử lý email theo event ID. |
| **Amazon SQS + DLQ** | Hàng đợi sự kiện chính; thông điệp lỗi vượt ngưỡng retry đi vào DLQ. |
| **AWS Lambda** | Đọc SQS; xử lý event order và `reservation.expire`; cập nhật DynamoDB và gọi SES. |
| **EventBridge Scheduler** | Tạo one-time schedule, gửi event `reservation.expire` vào SQS chính khi đến hạn. |
| **Amazon SES** | Gửi email đơn hàng đến khách hàng. |
| **CloudWatch + SNS** | Lưu Lambda logs; alarm theo số message visible trong DLQ; SNS gửi cảnh báo đến email đã xác nhận. |

* **Luồng tạo/cập nhật đơn:** `Browser → Express → MongoDB/DynamoDB → SQS → Lambda → DynamoDB và SES`.
* **Luồng hết hạn:** `Express tạo EventBridge one-time schedule → SQS chính → Lambda → DynamoDB giải phóng reservation và số lượng hàng`. Khi schedule không chạy, backend reconciliation là fallback.

---

### 3. Nghiệp vụ và giới hạn kỹ thuật

#### 3.1. Giữ hàng và tồn kho

Backend kiểm tra số lượng khả dụng và dùng thao tác DynamoDB có điều kiện/transaction để tạo reservation, giảm `availableStock` và tăng `reservedStock`. Khi xác nhận, hủy, xuất kho hoặc hết hạn, trạng thái reservation điều khiển thay đổi tồn kho. Lambda expiry chỉ giải phóng reservation còn `HELD` và đã qua `expiresAt`; transaction cập nhật reservation và các item tồn kho để tránh giải phóng lặp.

#### 3.2. Thời hạn reservation

Theo logic hiện tại, đơn MoMo có thời hạn chờ thanh toán 15 phút; đơn COD có thời hạn chờ xác nhận 24 giờ. Khi tạo đơn, backend cố gắng tạo schedule đặt tên theo order ID. Sự kiện đến SQS được Lambda kiểm tra lại trạng thái và thời hạn trong DynamoDB trước khi giải phóng hàng. Schedule là trigger chính; reconciliation vẫn tồn tại làm dự phòng.

#### 3.3. Event, email và retry

Lambda xử lý `order.created`/`order.updated` và `reservation.expire`. Với email, Lambda ghi trạng thái `PROCESSING`/`SENT` trong DynamoDB và gọi SES. Event source mapping và DLQ xử lý retry. Khóa event giúp bỏ qua event đã `SENT`; tuy nhiên không bảo đảm exactly-once giữa SES và DynamoDB.

---

### 4. Tài nguyên và cấu hình tham chiếu

| Tài nguyên | Tên/giá trị workshop đã thấy |
| :--- | :--- |
| **Region** | `ap-southeast-1` (Singapore) |
| **DynamoDB inventory** | `aura-lips-inventory-InventoryTable-HVDK0LTNX4AL` |
| **SQS chính / DLQ** | `aura-lips-order-events` / `aura-lips-order-events-dlq` |
| **Lambda** | `aura-lips-order-events-handler` |
| **CloudWatch log group** | `/aws/lambda/aura-lips-order-events-handler` |
| **CloudWatch alarm** | `AuraLips-DLQ-Has-Messages`; `ApproximateNumberOfMessagesVisible >= 1` |
| **SNS topic/subscription** | `AuraLips-DLQ-Alerts`; email subscription Confirmed |
| **EventBridge Scheduler** | Schedule group `default`; one-time schedule `aura-order-expire-<orderId>`; action after completion `Delete` |
---

### 5. IAM và bảo mật

* Backend identity chỉ cần quyền DynamoDB/SQS cho đúng tài nguyên; quyền Scheduler `CreateSchedule`/`DeleteSchedule` và `iam:PassRole` giới hạn vào execution role của Scheduler.
* Scheduler execution role chỉ được gửi message vào SQS chính và chỉ cho phép `scheduler.amazonaws.com` assume role theo account/schedule group phù hợp.
* Lambda execution role cần quyền poll/delete SQS, ghi CloudWatch Logs, thao tác DynamoDB cần thiết và `ses:SendEmail` trên sender identity được xác minh.
* Dùng IAM policy theo nguyên tắc quyền tối thiểu; dùng profile riêng khi backend chạy local; không đưa access key, secret hoặc `.env` vào Git.
* Nếu SES còn Sandbox, chỉ gửi tới recipient đã xác minh; trạng thái SNS subscription phải Confirmed để nhận alarm email.

---

### 6. Kiểm thử và bằng chứng

| Hạng mục | Bằng chứng hiện có | Đánh giá |
| :--- | :--- | :--- |
| **Email đơn hàng thành công** |Log Lambda sạch cho invocation tương ứng và item DynamoDB SENT đã được quan sát trong workshop. | Đã chứng minh ít nhất một lượt thành công. |
| **EventBridge Scheduler** | Schedule one-time đã xuất hiện trong console với trạng thái Enabled, target và action Delete; người thực hiện xác nhận đã kiểm tra đúng. | Đã xác nhận cấu hình schedule; lưu thêm ảnh log Lambda và thay đổi reservation/inventory để chứng minh end-to-end. |
| **DLQ và alarm** | DLQ có message lỗi cũ; metric hiển thị message visible và alarm đã In alarm. | Có bằng chứng đường lỗi/giám sát; cần chú thích lỗi cũ, không gộp với lượt thành công mới. |
| **SNS notification** | Subscription của `AuraLips-DLQ-Alerts` hiển thị Confirmed. | Đã xác nhận endpoint có thể nhận thông báo topic. |
| **Chi phí** | Pricing Calculator export CSV/JSON: tổng ước tính `0.321020009 USD` theo giả định hiện nhập. | Đã có estimate; chưa phải actual billing và export hiện chưa có dòng EventBridge Scheduler. |
| **Kiểm thử đồng thời, MoMo/COD và hủy đơn** | Proposal có các ca này; bằng chứng trong hồ sơ trao đổi chưa đủ để đánh dấu tất cả đã chạy. | Cần test và lưu kết quả trước khi tuyên bố đạt đầy đủ tiêu chí proposal. |
---

### 7. Ước tính chi phí

AWS Pricing Calculator estimate **"Aura-Lips-Workshop"** được export ngày 20/12/2026, giá trước discount. Tổng estimated cost là **0.321020009 USD** cho cấu hình/usage amount đã nhập. Các dòng chính gồm SES 2,000 recipients (0 USD), CloudWatch 1 alarm (0.10 USD), Lambda 3,000 requests và 281.25 Lambda-GB-Second, DynamoDB 3,000 read units/6,000 write units/1 GB-Mo, SQS 10,000 requests, SNS 10 requests/10 email notifications và log ingest/storage.

---

### 8. Kết luận

Workshop đã xây dựng và kiểm tra các thành phần AWS cốt lõi cho Aura Lips Store: DynamoDB quản lý tồn kho/reservation, SQS và Lambda xử lý event đơn hàng, SES gửi email, EventBridge Scheduler phát sự kiện hết hạn, cùng CloudWatch và SNS giám sát/cảnh báo DLQ. Kết quả hiện có xác nhận ít nhất một luồng gửi email thành công, cấu hình schedule, alarm và SNS subscription. Giải pháp giúp tách xử lý email khỏi request đặt hàng và hỗ trợ giải phóng hàng khi reservation hết hạn; tuy nhiên, bằng chứng end-to-end cho luồng hết hạn và các ca concurrency, MoMo/COD, gửi trùng, hủy đơn vẫn cần được bổ sung trước khi đánh giá toàn bộ tiêu chí. Ước tính chi phí hiện tại cũng cần cập nhật usage của EventBridge Scheduler nếu muốn phản ánh đầy đủ. Backend Express tiếp tục chạy ngoài AWS; ECR/ECS, CI/CD và AWS Budget chưa thuộc phạm vi đã triển khai. Nhìn chung, proposal cung cấp một lộ trình khả thi để mở rộng xử lý đơn hàng theo hướng bất đồng bộ, có kiểm soát tồn kho và quan sát lỗi, đồng thời nêu rõ các hạng mục cần hoàn thiện tiếp theo.
