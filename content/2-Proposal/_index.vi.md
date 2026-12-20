---
title: "Proposal"
date: 2026-10-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# ĐỀ XUẤT WORKSHOP

## TÍCH HỢP AWS CHO QUY TRÌNH ĐẶT HÀNG, GIỮ HÀNG VÀ GỬI THÔNG BÁO – AURA LIPS STORE

> Bản cập nhật theo workshop đã triển khai | AWS Region: `ap-southeast-1` (Singapore) | Tài khoản workshop: `179236281187`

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

#### Ngoài phạm vi bản workshop hiện tại

* Triển khai backend bằng ECS/ECR hoặc container registry; backend không chạy trên ECS trong thiết kế hiện tại.
* CI/CD pipeline. Người thực hiện đã xác định sẽ làm pipeline sau.
* Báo cáo workshop cuối cùng; nội dung này cũng được để lại làm sau.
* Cam kết xử lý email exactly-once: SES và DynamoDB không nằm trong cùng transaction, nên vẫn có khả năng email trùng nếu gửi thành công nhưng ghi trạng thái `SENT` thất bại.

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

Tên bảng, ARN, queue URL, email sender và role ARN có thể khác khi dựng ở tài khoản khác; dùng output/giá trị thực tế của tài khoản, không sao chép credentials vào tài liệu hoặc Git.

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
| **Email đơn hàng thành công** | Ảnh Gmail nhận email "Aura Lips - Đã tiếp nhận đơn hàng"; log Lambda sạch cho invocation tương ứng và item DynamoDB SENT đã được quan sát trong workshop. | Đã chứng minh ít nhất một lượt thành công. |
| **EventBridge Scheduler** | Schedule one-time đã xuất hiện trong console với trạng thái Enabled, target và action Delete; người thực hiện xác nhận đã kiểm tra đúng. | Đã xác nhận cấu hình schedule; lưu thêm ảnh log Lambda và thay đổi reservation/inventory để chứng minh end-to-end. |
| **DLQ và alarm** | DLQ có message lỗi cũ; metric hiển thị message visible và alarm đã In alarm. | Có bằng chứng đường lỗi/giám sát; cần chú thích lỗi cũ, không gộp với lượt thành công mới. |
| **SNS notification** | Subscription của `AuraLips-DLQ-Alerts` hiển thị Confirmed. | Đã xác nhận endpoint có thể nhận thông báo topic. |
| **Chi phí** | Pricing Calculator export CSV/JSON: tổng ước tính `0.321020009 USD` theo giả định hiện nhập. | Đã có estimate; chưa phải actual billing và export hiện chưa có dòng EventBridge Scheduler. |
| **Kiểm thử đồng thời, MoMo/COD và hủy đơn** | Proposal có các ca này; bằng chứng trong hồ sơ trao đổi chưa đủ để đánh dấu tất cả đã chạy. | Cần test và lưu kết quả trước khi tuyên bố đạt đầy đủ tiêu chí proposal. |

Ca kiểm thử cần hoàn thiện bằng chứng: nhiều yêu cầu đồng thời tranh sản phẩm cuối; MoMo thành công và hết hạn; COD được xác nhận và hết hạn; hủy trước/sau xuất kho; event trùng; SES lỗi/retry; reservation expiry được giải phóng đúng một lần; cập nhật đơn MongoDB sau reconciliation. Không tạo lỗi bằng cách đổi IAM/resource trên hệ thống đang phục vụ người dùng; dùng dữ liệu test an toàn.

---

### 7. Ước tính chi phí

AWS Pricing Calculator estimate **"Aura-Lips-Workshop"** được export ngày 20/12/2026, giá trước discount. Tổng estimated cost là **0.321020009 USD** cho cấu hình/usage amount đã nhập. Các dòng chính gồm SES 2,000 recipients (0 USD), CloudWatch 1 alarm (0.10 USD), Lambda 3,000 requests và 281.25 Lambda-GB-Second, DynamoDB 3,000 read units/6,000 write units/1 GB-Mo, SQS 10,000 requests, SNS 10 requests/10 email notifications và log ingest/storage.

Đây là con số mô phỏng theo các giả định nhập vào calculator, không phải mức phí bảo đảm hay hóa đơn thực tế. Bản export hiện có không chứa dòng EventBridge Scheduler nên chưa phản ánh phần usage scheduler; cần thêm service/usage nếu muốn estimate bao phủ toàn bộ kiến trúc. AWS Budget/chi phí cảnh báo chưa có bằng chứng trong hồ sơ hiện tại và vẫn là việc cần làm nếu yêu cầu quản lý ngân sách bao gồm cảnh báo.

---

### 8. Hướng dẫn tái lập workshop

Tài liệu chi tiết nằm trong `backend/AWS_WORKSHOP_DEPLOYMENT.md`. Trình tự triển khai: tạo DynamoDB; tạo SQS chính và DLQ/redrive; tạo Scheduler execution role và quyền backend; chuẩn bị SES identity; tạo IAM policy; deploy Lambda và event source mapping; cấu hình biến môi trường backend; sau đó kiểm thử thành công, expiry và DLQ. Mọi ARN/URL/identity phải lấy từ tài khoản workshop thực tế.

Pipeline CI/CD và báo cáo cuối được để ngoài phạm vi bản này theo kế hoạch hiện tại. Việc không dùng ECR/ECS là có chủ đích vì Express backend tiếp tục chạy ngoài các dịch vụ đó; Lambda vẫn được triển khai trực tiếp bằng package phù hợp.

---

### 9. Kết luận

Workshop đã triển khai được kiến trúc AWS cốt lõi và có bằng chứng cho luồng gửi email, cấu hình Scheduler, DLQ/CloudWatch Alarm và SNS subscription đã xác nhận. Proposal được điều chỉnh để phản ánh đúng thiết kế đang chạy, không mô tả ECR/ECS hoặc pipeline như phần đã hoàn thành. Phần còn lại trước khi kết luận mọi tiêu chí đều đạt là bổ sung bằng chứng cho các ca kiểm thử nghiệp vụ chưa có hồ sơ đầy đủ, hoàn thiện estimate cho Scheduler nếu cần, và tạo AWS Budget nếu phạm vi yêu cầu cảnh báo chi phí.
