---
title: "Worklog Tuần 12"
date: 2026-12-21
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---


### Mục tiêu tuần 12:

* Củng cố và thực hành chuyên sâu tự động hóa vận hành, tối ưu hóa chi phí EC2 bằng **AWS Lambda (Python 3.14)** kết hợp **Amazon EventBridge Scheduler** (so sánh Rate-based schedule khi kiểm thử với Cron-based schedule theo giờ hành chính trong production) và cảnh báo thời gian thực qua **Slack Incoming Webhooks** (Lab 22).
* Hoàn thiện tư duy thiết kế ứng dụng **Serverless hướng sự kiện (Event-driven)** kết hợp **AWS Lambda**, **Amazon S3** và **Amazon DynamoDB** (Lab 78): xử lý ảnh tự động (`resize-image` trên Node.js 24.x), ghi dữ liệu NoSQL (`book_create` trên Python 3.14) và viết **IAM Inline Policy** theo nguyên tắc đặc quyền tối thiểu (Least Privilege) giới hạn đúng ARN tài nguyên.
* Nghiên cứu tài liệu chính thức của **Amazon Simple Email Service (Amazon SES)**: nắm vững kiến trúc gửi/nhận email quy mô lớn trên đám mây cho các bài toán transactional email (xác nhận đơn hàng, OTP, cảnh báo hệ thống), notification và marketing.
* Hiểu rõ quy trình xác thực danh tính gửi thư (**Identities**): phân biệt **Email Address Identity** và **Domain Identity**, cấu hình xác thực email (**Easy DKIM**, **SPF**, **DMARC**) nhằm bảo vệ uy tín tên miền (sender reputation) và tránh rơi vào thư mục Spam.
* Nắm vững cơ chế **Amazon SES Sandbox** (giới hạn 200 email/24 giờ, tối đa 1 email/giây, chỉ gửi được tới địa chỉ đã xác thực hoặc Mailbox Simulator) và quy trình xin cấp quyền **Production Access** theo từng AWS Region.
* Tìm hiểu các giao diện gửi thư (**SES Console**, **SMTP Interface**, **SES API v1/v2** qua AWS SDK/CLI), kiểm thử với **Mailbox Simulator**, quản lý **Configuration Sets** & **Event Destinations** (theo dõi Bounce, Complaint qua CloudWatch/SNS/EventBridge) và tối ưu tỷ lệ vào hộp thư đến với **Virtual Deliverability Manager (VDM)**.
* Rà soát toàn bộ tài nguyên đã triển khai xuyên suốt 12 tuần thực tập, dọn dẹp triệt để và tổng kết báo cáo thực tập.


### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - **Ôn tập & Thực hành Tự động hóa tối ưu chi phí EC2 với Lambda (Lab 22):** <br>&emsp; + Dựng lại hạ tầng cô lập: VPC `lambda-lab` (bật auto-assign public IPv4), Security Group `lambda-lab`, EC2 `lambda-lab-instance` gắn tag `environment_auto=true` <br>&emsp; + Cấu hình Slack Workspace `aws-lambda-labs`, kênh `#notification` và App `Lambda-Notifier` lấy **Incoming Webhook URL** <br>&emsp; + Tạo IAM Role `dc-common-lambda-role` (`AmazonEC2FullAccess`, `CloudWatchFullAccessV2`) <br>&emsp; + Triển khai 2 hàm Lambda Python 3.14 (`dc-common-lambda-auto-stop`, `dc-common-lambda-auto-start`) lọc EC2 theo biến môi trường & tag `environment_auto=true`, gọi `instances.stop()`/`start()` và gửi báo cáo ID instance về Slack <br>&emsp; + Cấu hình **EventBridge Scheduler** (Rate 9h/8h để kiểm thử xen kẽ; đối chiếu cấu hình Cron cho production 08:00–18:00 T2–T6) và kiểm thử bằng Test Event | 21/12/2026 | 21/12/2026 | <https://000022.awsfcaj.com/> <br> <https://000022.awsfcaj.com/2-prerequiste/> <br> <https://000022.awsfcaj.com/3-createtagforinstance/> <br> <https://000022.awsfcaj.com/4-createroleforlambda/> <br> <https://000022.awsfcaj.com/5-createlambdafunction/> <br> <https://000022.awsfcaj.com/6-testingresults/> |
| 3 | - **Ôn tập & Thực hành Serverless tương tác S3 & DynamoDB (Lab 78):** <br>&emsp; + Tạo 2 S3 bucket: `book-image-stores-by-myself` (nguồn) và `book-image-resize-stores-by-myself` (đích) <br>&emsp; + Tạo hàm Lambda `resize-image` (**Node.js 24.x**, `function.zip`, biến môi trường `WIDTH=200px`, `HEIGHT=280px`, `DES_BUCKET`), gắn S3 Trigger `All object create events` <br>&emsp; + Viết **IAM Inline Policy** `LambdaResizeImageS3Policy` giới hạn đúng ARN (`s3:GetObject`, `s3:DeleteObject` trên bucket nguồn; `s3:PutObject` trên bucket đích) <br>&emsp; + Kiểm thử upload ảnh, xác nhận ảnh gốc tự xóa và cấu hình Bucket Policy (`s3:GetObject`) để truy cập ảnh đã resize <br>&emsp; + Tạo bảng DynamoDB `Books` (`id`, chế độ On-demand) và hàm Lambda `book_create` (**Python 3.14**) xử lý payload từ API Gateway/Test Event; kiểm thử `Test_1` ghi dữ liệu sách vào `Books` | 22/12/2026 | 22/12/2026 | <https://000078.awsfcaj.com/> <br> <https://000078.awsfcaj.com/1-introduce/> <br> <https://000078.awsfcaj.com/2-resize-image-function/> <br> <https://000078.awsfcaj.com/3-write-data-to-dynaomodb/> |
| 4 | - **Tìm hiểu tổng quan Amazon SES & Quản lý Identities (AWS Docs):** <br>&emsp; + Đọc tài liệu **Amazon SES Developer Guide**: lợi ích của dịch vụ gửi/nhận email không cần tự vận hành mail server hay tự nuôi IP reputation <br>&emsp; + Phân biệt các trường hợp sử dụng: Transactional email (xác nhận đơn hàng, reset mật khẩu), Notification và Marketing email <br>&emsp; + Tìm hiểu **Identities**: tạo & xác thực **Email Address Identity** (qua link xác nhận) so với **Domain Identity** (best practice cho production) <br>&emsp; + Tìm hiểu cơ chế xác thực tên miền: **Easy DKIM** (bản ghi CNAME DNS), **SPF**, **DMARC** và **Custom MAIL FROM domain** để chống giả mạo và nâng cao độ tin cậy | 23/12/2026 | 23/12/2026 | <https://docs.aws.amazon.com/ses/> <br> <https://docs.aws.amazon.com/ses/latest/dg/Welcome.html> <br> <https://docs.aws.amazon.com/ses/latest/dg/creating-identities.html> |
| 5 | - **Tìm hiểu SES Sandbox, Gửi Email, Configuration Sets & VDM (AWS Docs):** <br>&emsp; + Tìm hiểu chế độ **Amazon SES Sandbox** (theo từng Region: tối đa 200 thư/24h, 1 thư/giây, chỉ gửi tới identity đã xác thực hoặc simulator) và quy trình **Request Production Access** <br>&emsp; + Phân biệt 3 cách gửi email: **SES Console** (kiểm thử), **SMTP Interface** (tích hợp mail server/ứng dụng có sẵn), và **SES API / API v2** (AWS CLI & SDK Boto3 `send_email` cho hiệu năng cao) <br>&emsp; + Lưu ý gửi đa người nhận (`To`/`CC`/`BCC`): khuyến nghị gửi từng người nhận để tránh lỗi một địa chỉ làm từ chối toàn bộ email <br>&emsp; + Tìm hiểu **Mailbox Simulator** (`success@`, `bounce@`, `complaint@simulator.amazonses.com`), **Configuration Sets** & **Event Destinations** (đẩy sự kiện Bounce/Complaint về SNS, EventBridge, CloudWatch), Account Suppression List và **Virtual Deliverability Manager (VDM)** | 24/12/2026 | 24/12/2026 | <https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html> <br> <https://docs.aws.amazon.com/ses/latest/dg/send-email.html> |
| 6 | - **Rà soát, dọn dẹp tài nguyên & Tổng kết kỳ thực tập:** <br>&emsp; + Dọn dẹp toàn bộ tài nguyên Lab 22 (Lambda functions, EventBridge Schedules, IAM Role, EC2, VPC, Slack App) và Lab 78 (bảng DynamoDB `Books`, Empty & Delete 2 S3 buckets, 2 Lambda functions) <br>&emsp; + Kiểm tra **AWS Billing Dashboard** và toàn bộ các dịch vụ đã học trong 12 tuần để đảm bảo không còn tài nguyên dư thừa phát sinh phí <br>&emsp; + Hệ thống hóa toàn bộ kiến thức từ Tuần 1 đến Tuần 12 (IAM, VPC, EC2, S3, CloudFront, RDS, Lightsail, ALB/ASG, CloudWatch, Route 53, DynamoDB, Lambda, SNS/SQS, SAM/CloudFormation, Amazon SES) <br>&emsp; + Hoàn thiện Worklog Tuần 12 và cập nhật trang mục lục Worklog | 25/12/2026 | 25/12/2026 | <https://000022.awsfcaj.com/7-cleanup/> <br> <https://000078.awsfcaj.com/4-cleanup/> <br> <https://docs.aws.amazon.com/ses/> |


### Chi tiết nội dung thực hành và tìm hiểu:

#### Phần 1: Thực hành Tự động hóa Tối ưu Chi phí EC2 với AWS Lambda (Lab 22)

**1. Bài toán tối ưu chi phí vận hành máy chủ**

* Trong doanh nghiệp, các môi trường phát triển, kiểm thử (Dev/Staging) hoặc máy chủ công cụ nội bộ thường chỉ sử dụng khoảng 8–10 giờ mỗi ngày làm việc. Nếu duy trì chạy 24/7 sẽ lãng phí hơn 60–70% chi phí compute (trong khi các workload chạy 24/7 ổn định nên tối ưu bằng **Savings Plans** hoặc Reserved Instances).
* **Kiến trúc giải pháp:** Kết hợp **Amazon EventBridge Scheduler**, **AWS Lambda (Python 3.14)**, **Amazon EC2 Tags** và **Slack Incoming Webhooks** để tự động bật/tắt máy chủ theo lịch và thông báo trạng thái tức thời cho đội ngũ vận hành.

**2. Chuẩn bị hạ tầng, IAM Role và Slack Webhook**

* **Mạng & Máy chủ mục tiêu:**
  * Tạo VPC `lambda-lab` (*VPC and more*), bật **Auto-assign public IPv4 address** cho public subnet và tạo Security Group `lambda-lab`.
  * Khởi chạy EC2 `lambda-lab-instance` (Amazon Linux 2023, key pair `lambda-lab-key`) và gắn tag định danh `environment_auto = true`.
* **Slack Incoming Webhooks:** Tạo Slack Workspace `aws-lambda-labs`, kênh `#notification`, tạo App `Lambda-Notifier` bật **Incoming Webhooks** và sao chép Webhook URL (`https://hooks.slack.com/services/...`).
* **IAM Execution Role (`dc-common-lambda-role`):** Trusted entity là `Lambda`, gắn `AmazonEC2FullAccess` và `CloudWatchFullAccessV2` để hàm Lambda có quyền lọc/bật/tắt EC2 và ghi log ra CloudWatch Logs.

**3. Triển khai Lambda Functions, EventBridge Scheduler & Kiểm thử**

* **Hai hàm Lambda (`Python 3.14`, `x86_64`):** Cả hai cùng đọc biến môi trường `environment_auto = true` và lọc danh sách máy chủ qua `ec2_resource.instances.filter(Filters=[{'Name': 'tag:environment_auto', 'Values': [environment_auto]}])`:
  * `dc-common-lambda-auto-stop`: gọi `instances.stop()`, lấy danh sách `InstanceId` từ `StoppingInstances` và gửi POST JSON tới Slack Webhook qua `urllib3.PoolManager()`.
  * `dc-common-lambda-auto-start`: gọi `instances.start()`, lấy danh sách `InstanceId` từ `StartingInstances` và gửi thông báo tới kênh `#notification`.
* **Lập lịch với Amazon EventBridge Scheduler:**
  * Trong bài lab sử dụng **Rate-based schedule** xen kẽ (9 giờ cho Stop, 8 giờ cho Start, `Flexible time window: Off`) để kiểm chứng nhanh cơ chế.
  * Trong môi trường **Production**, sử dụng **Cron-based schedule** theo múi giờ thực tế (ví dụ Start lúc 08:00 AM và Stop lúc 06:00 PM từ thứ Hai đến thứ Sáu).
* **Kiểm thử & Dọn dẹp:** Chạy Test Event `instance-stop` / `instance-start` kiểm chứng trạng thái EC2 và thông báo trên Slack; sau đó xóa 2 Lambda functions → 2 EventBridge Schedules → IAM Role `dc-common-lambda-role` → Terminate EC2 → Delete VPC `lambda-lab` → Delete Slack App `Lambda-Notifier`.


#### Phần 2: Kiến trúc Serverless – Tương tác giữa AWS Lambda với S3 và DynamoDB (Lab 78)

**1. Tự động xử lý & tối ưu hình ảnh (AWS Lambda + Amazon S3)**

* **Hàm Lambda `resize-image` (Node.js 24.x):** Tải lên gói mã nguồn `function.zip`, cấu hình biến môi trường `WIDTH` (`200px`), `HEIGHT` (`280px`) và `DES_BUCKET` (`book-image-resize-stores-by-myself`).
* **S3 Buckets & Event Trigger:** Tạo bucket nguồn `book-image-stores-by-myself` (nhận ảnh gốc) và bucket đích `book-image-resize-stores-by-myself` (lưu ảnh đã resize); gắn S3 Trigger sự kiện `All object create events` trên bucket nguồn để tự động kích hoạt `resize-image`.
* **IAM Inline Policy theo nguyên tắc Least Privilege (`LambdaResizeImageS3Policy`):**
  * Chỉ cấp quyền `s3:GetObject` và `s3:DeleteObject` trên ARN bucket nguồn (`arn:aws:s3:::book-image-stores-by-myself/*`).
  * Chỉ cấp quyền `s3:PutObject` trên ARN bucket đích (`arn:aws:s3:::book-image-resize-stores-by-myself/*`).
* **Kiểm thử:** Khi upload ảnh lên bucket nguồn, Lambda tự động thu nhỏ ảnh, lưu vào bucket đích và xóa ảnh gốc. Thêm **Bucket Policy** cho phép `s3:GetObject` công khai (`Principal: *`) trên bucket đích để trình duyệt xem được ảnh qua Object URL.

**2. Lưu trữ dữ liệu sách vào Amazon DynamoDB qua Lambda**

* **Bảng DynamoDB `Books`:** Thiết kế Partition key `id`, Table class `DynamoDB Standard`, Capacity mode `On-demand` phù hợp với lưu lượng biến động không đều.
* **Hàm Lambda `book_create` (Python 3.14):** Dùng `boto3.resource("dynamodb")` kết nối tới bảng, hỗ trợ đọc `event.get("body")` ở cả hai định dạng chuỗi JSON (từ API Gateway) và `dict` (từ Test Event), thực thi `table.put_item(Item=book_item)` và trả về status `200`/`400`.
* **Cấp quyền, kiểm thử & dọn dẹp:** Gắn `AmazonDynamoDBFullAccess` cho role của `book_create`, chạy Test Event `Test_1` với dữ liệu sách mẫu (`Java Programming`) và kiểm tra bản ghi tại *Explore table items*. Cuối cùng xóa bảng `Books`, Empty & Delete 2 S3 buckets, xóa 2 hàm `resize-image` và `book_create`.


#### Phần 3: Tìm hiểu Amazon Simple Email Service (Amazon SES) qua AWS Documentation

**1. Tổng quan về Amazon SES và Kiến trúc Gửi/Nhận Email**

* **Amazon Simple Email Service (Amazon SES)** là nền tảng gửi và nhận email trên đám mây có độ tin cậy cao, khả năng mở rộng lớn và chi phí tối ưu, được xây dựng trên chính hạ tầng email phục vụ quy mô toàn cầu của Amazon.com.
* **Lợi ích cốt lõi:** Doanh nghiệp không phải tự vận hành máy chủ mail (Postfix/Exchange), không phải tự cấu hình mạng phức tạp hay lo quản lý uy tín địa chỉ IP (IP reputation) và cũng không bị ràng buộc bởi hợp đồng dài hạn đắt đỏ.
* **Các kịch bản sử dụng phổ biến:**
  * **Transactional Emails:** Email xác nhận đơn hàng, hóa đơn, mã OTP, thông báo đặt lại mật khẩu, cảnh báo hệ thống (tích hợp trực tiếp với Lambda / EventBridge / SNS).
  * **Notification & Marketing Emails:** Bản tin định kỳ (newsletters), thông báo khuyến mãi, cập nhật sản phẩm.
  * **Inbound Email Receiving:** Tiếp nhận email gửi đến để xây dựng hệ thống trả lời tự động (autoresponder), hủy đăng ký (unsubscribe) hoặc tự động tạo ticket hỗ trợ khách hàng; kết hợp **Amazon SES Mail Manager** để định tuyến và tuân thủ bảo mật luồng email doanh nghiệp.

**2. Identities (Danh tính gửi thư) & Cơ chế Xác thực Email**

* Trước khi gửi email qua Amazon SES, người gửi bắt buộc phải tạo và xác minh quyền sở hữu đối với **Identity**:
  * **Email Address Identity:** Xác minh từng địa chỉ email cụ thể bằng cách nhấn vào liên kết xác nhận mà SES gửi tới hộp thư đó. Cách này nhanh để thử nghiệm nhưng chỉ gửi được từ đúng địa chỉ email đã xác thực.
  * **Domain Identity (Best Practice cho Production):** Xác minh toàn bộ tên miền (ví dụ `example.com`) thông qua các bản ghi DNS. Khi domain đã được xác minh, hệ thống có thể gửi email từ bất kỳ địa chỉ hoặc subdomain nào thuộc tên miền đó mà không cần xác minh từng email lẻ.
* **Chuẩn xác thực & Bảo vệ uy tín người gửi (Email Authentication):**
  * **DKIM (DomainKeys Identified Mail) / Easy DKIM:** Ký số email bằng khóa mật mã (khuyến nghị khóa 2048-bit) và công bố các bản ghi **CNAME** trên DNS, giúp máy chủ nhận xác thực email thực sự xuất phát từ domain hợp lệ và không bị chỉnh sửa trên đường truyền.
  * **SPF (Sender Policy Framework) & Custom MAIL FROM domain:** Khai báo các máy chủ được phép gửi thư thay mặt tên miền.
  * **DMARC:** Chính sách hướng dẫn máy chủ nhận xử lý email không đạt kiểm tra SPF/DKIM và gửi báo cáo tổng hợp về cho chủ sở hữu domain.

**3. Chế độ Amazon SES Sandbox và Quy trình Xin Production Access**

* Để ngăn chặn spam, lạm dụng và bảo vệ uy tín IP chung của AWS, mọi tài khoản AWS mới tạo ở từng Region đều mặc định nằm trong **Amazon SES Sandbox** (trạng thái Sandbox áp dụng độc lập cho từng AWS Region).
* **Các giới hạn trong Sandbox:**
  * Chỉ gửi được email tới **các địa chỉ email/domain đã được xác thực** trong tài khoản hoặc tới **Amazon SES Mailbox Simulator**.
  * Hạn mức gửi tối đa **200 email trong 24 giờ**.
  * Tốc độ gửi tối đa **1 email mỗi giây**.
  * Vô hiệu hóa một số thao tác quản lý Account-level Suppression List và giới hạn gửi ủy quyền (sending authorization) tới địa chỉ chưa xác thực.
* **Chuyển sang Production (Moving out of the Sandbox):**
  * Gửi yêu cầu **Request production access** trên SES Console (mô tả rõ use case, cách thu thập danh sách người nhận và quy trình xử lý Bounce/Complaint).
  * Sau khi được duyệt, tài khoản có thể gửi email tới **mọi địa chỉ người nhận bất kỳ** trên Internet với hạn mức (sending quota) và tốc độ (max send rate) cao hơn nhiều; tuy nhiên địa chỉ người gửi (*From* / *Sender*) vẫn luôn phải là Identity đã xác thực.

**4. Giao diện gửi Email, Kiểm thử và Quản lý Deliverability**

* **Ba phương thức gửi email:**
  * **Amazon SES Console:** Dùng để gửi email kiểm thử nhanh và quản lý hoạt động gửi thư trực quan.
  * **SMTP Interface:** Tạo SMTP credentials từ IAM để tích hợp nhanh vào các phần mềm, CMS hoặc ứng dụng có sẵn hỗ trợ giao thức SMTP.
  * **Amazon SES API / API v2 (AWS CLI & AWS SDK):** Gọi qua HTTP(S) (ví dụ `boto3.client('ses')` hoặc `sesv2` với `send_email` / `send_bulk_email`) để đạt hiệu năng cao và tích hợp sâu vào kiến trúc Serverless (AWS Lambda).
  * *Lưu ý quan trọng khi gửi nhiều người nhận:* Nếu gửi một email chung cho nhiều địa chỉ trong `To`, `CC`, `BCC` mà có một địa chỉ bị từ chối hoặc lỗi gọi API, toàn bộ email sẽ bị từ chối cho tất cả người nhận; do đó AWS khuyến nghị **gửi riêng từng người nhận một**.
* **Kiểm thử an toàn với Mailbox Simulator:**
  * Sử dụng các địa chỉ mô phỏng của AWS (`success@simulator.amazonses.com`, `bounce@simulator.amazonses.com`, `complaint@simulator.amazonses.com`) để kiểm thử logic xử lý khi gửi thành công, thư bị trả lại (bounce) hoặc bị đánh dấu spam (complaint) mà không làm ảnh hưởng tới chỉ số uy tín thực của tài khoản.
* **Configuration Sets, Event Destinations & Virtual Deliverability Manager (VDM):**
  * **Configuration Sets:** Nhóm quy tắc gắn vào thao tác gửi email để thu thập và xuất bản các sự kiện gửi thư (*Sends, Deliveries, Opens, Clicks, Bounces, Complaints*) tới **Event Destinations** như **Amazon SNS**, **Amazon EventBridge**, **Amazon Data Firehose** hoặc **Amazon CloudWatch** (thiết lập Alarm cảnh báo khi tỷ lệ Bounce/Complaint tăng cao).
  * **Suppression List:** Tự động chặn gửi lại tới các địa chỉ từng bị hard bounce để bảo vệ sender reputation.
  * **Virtual Deliverability Manager (VDM):** Cung cấp dashboard phân tích sâu theo từng ISP, từng Identity và Configuration Set, kèm công cụ **Advisor** tự động kiểm tra lỗi cấu hình DNS/DKIM (như độ dài khóa, bản ghi thiếu) và đưa ra khuyến nghị tối ưu tỷ lệ email vào đúng Inbox.


### Kết quả đạt được tuần 12:

* **Về Tự động hóa & Serverless trên AWS (Lab 22 & Lab 78):**
  * Làm chủ quy trình tự động hóa tối ưu chi phí vận hành hạ tầng (Lambda Python + EventBridge Scheduler + EC2 Tags + Slack Incoming Webhooks) và nắm vững tiêu chuẩn lập lịch Cron cho môi trường production.
  * Thành thạo thiết kế hệ thống Serverless hướng sự kiện kết hợp Lambda (Node.js & Python), S3 Event Trigger và DynamoDB On-demand, cùng kỹ năng viết **IAM Inline Policy** theo đúng ARN đặc quyền tối thiểu.

* **Về Amazon Simple Email Service (Amazon SES):**
  * Hiểu toàn diện kiến trúc, lợi ích và cách triển khai dịch vụ gửi/nhận email quy mô lớn trên AWS.
  * Phân biệt rõ **Email Address Identity** vs **Domain Identity**, hiểu tầm quan trọng của **Easy DKIM**, **SPF**, **DMARC** trong việc bảo vệ uy tín tên miền.
  * Nắm vững các giới hạn của **Amazon SES Sandbox**, quy trình xin **Production Access**, cách lựa chọn giữa Console, SMTP và SES API v2, cũng như khuyến nghị gửi từng người nhận đơn lẻ.
  * Biết cách kiểm thử an toàn bằng **Mailbox Simulator**, theo dõi **Bounces / Complaints** qua **Configuration Sets** & **Event Destinations** (SNS/EventBridge/CloudWatch) và tối ưu tỷ lệ gửi thư thành công với **Virtual Deliverability Manager (VDM)**.

* **Tổng kết chặng đường 12 tuần thực tập:**
  * Hoàn thành rà soát và dọn dẹp sạch sẽ tài nguyên trên tài khoản AWS, hoàn thiện đầy đủ nhật ký công việc (Worklog) cho toàn bộ 12 tuần thực tập từ nền tảng cốt lõi (IAM, VPC, EC2, S3, RDS, Lightsail) đến vận hành, mở rộng, giám sát (ALB/ASG, CloudWatch, Hybrid DNS Route 53) và kiến trúc Serverless hướng sự kiện (DynamoDB, Lambda, SNS, SQS, SAM, Amazon SES).
