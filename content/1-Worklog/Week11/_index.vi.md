---
title: "Worklog Tuần 11"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---


### Mục tiêu tuần 11:

* Hiểu sâu về **Kiến trúc hướng sự kiện (Event-Driven Architecture - EDA)** trên AWS: tách rời hoàn toàn giữa Producer và Consumer (loose coupling), xử lý bất đồng bộ bằng **Amazon SNS** và **Amazon SQS**.
* Nắm vững các mẫu giao tiếp thông điệp cốt lõi: **Pub/Sub & Fan-Out** (một sự kiện được sao chép và gửi song song tới nhiều đích khác nhau như Email, SQS queues), **Message Filtering** ở tầng hạ tầng (Numeric comparison, String Prefix matching, kết hợp logic đa thuộc tính **Boolean AND** mà không cần viết code lọc ở backend).
* Phân biệt rõ **SQS Standard Queue** vs **FIFO Queue**, hiểu lý do chọn Standard Queue cho các tác vụ song song tránh nghẽn đầu hàng (*Head-of-Line Blocking*), và cơ chế chịu lỗi với **Dead-Letter Queue (DLQ)** cô lập *Poison Pill message* sau `maxReceiveCount = 3`.
* Thực hành triển khai trọn vẹn hệ thống *"The Cozy Brew"* qua **CloudFormation** (S3 Static Website Hosting, Lambda Function URL `order-publisher`, SNS `CoffeeOrders`, SQS `BaristaQueue`, `VIPExpressQueue`, `BaristaDLQ`) và tự cấu hình thủ công SQS Access Policy cùng Subscription Filter Policy nâng cao (`ColdBrewExpressQueue`).
* Tiếp tục hoàn thiện chuỗi **Serverless Bookstore** (Lab 83): tích hợp quy trình đặt hàng và quản trị đơn hàng thực tế với **AWS SAM** (`sam validate`, `sam build`, `sam deploy`), kết hợp **Amazon API Gateway**, **AWS Lambda (Python 3.13)**, **Amazon SQS**, **Amazon SNS** và **Amazon DynamoDB**.
* Triển khai và kiểm thử end-to-end 4 API & Lambda function xử lý vòng đời đơn hàng: `checkout_order` (`POST /order`), `order_management` (`GET /order`), `handle_order` (`POST /order/handle`), và `delete_order` (`DELETE /order`) kết nối với giao diện React trên CloudFront/S3 + ACM + Route 53.
* Thực hiện quy trình dọn dẹp tài nguyên đầy đủ cho cả hai bài lab (xóa SQS/SNS thủ công, Empty S3 buckets trước khi xóa CloudFormation/SAM stacks, xóa Route 53 records & Hosted Zone) để tránh lỗi và phát sinh chi phí.


### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Tìm hiểu tổng quan **Event-Driven Architecture với SNS & SQS (Lab 77):** <br>&emsp; + Mô hình tách rời Producer/Consumer, Fan-Out Pattern, Infrastructure-Level Message Filtering và Fault Tolerance với Dead-Letter Queue (DLQ) <br>&emsp; + So sánh SQS **Standard Queue** vs **FIFO Queue**, cơ chế cách ly *Poison Pill* bằng Redrive Policy (`maxReceiveCount = 3`) <br>&emsp; + Vai trò các dịch vụ trong hệ thống *"The Cozy Brew"*: S3 Static Website, Lambda Function URL (`order-publisher`), SNS (`CoffeeOrders`), SQS (`BaristaQueue`, `VIPExpressQueue`, `BaristaDLQ`) <br> - **Triển khai hạ tầng & Web App (CloudFormation):** <br>&emsp; + Tải template `event-driven.yaml`, triển khai stack `aws-event-driven-architectures` tại `ap-southeast-1` <br>&emsp; + Upload `index.html` lên S3 bucket (Block Public Access = OFF), cấu hình `OrderApiUrl` (Lambda Function URL) trên giao diện web | 14/12/2026 | 14/12/2026 | <https://000077.awsfcaj.com/> <br> <https://000077.awsfcaj.com/1-introduce/> <br> <https://000077.awsfcaj.com/2-prerequiste/> |
| 3 | - **Thực hành Simple Pub/Sub & Fan-Out (Lab 77):** <br>&emsp; + Đăng ký Email subscription vào SNS topic `CoffeeOrders` và xác nhận; kiểm tra Redrive Policy của `BaristaQueue` trỏ về `BaristaDLQ` <br>&emsp; + Đặt đơn hàng thường (`quantity = 1`): xác nhận Email biên lai nhận tức thì và `BaristaQueue` nhận message (Body & Message Attributes) trong khi `VIPExpressQueue` vẫn bằng 0 <br> - **Thực hành Message Filtering & Advanced Filtering:** <br>&emsp; + Kiểm tra Filter Policy so sánh số (`quantity >= 5`) trên `VIPExpressQueue`; đặt đơn VIP (`quantity = 5`) xác nhận định tuyến song song, kiểm thử âm tính (`quantity = 4`) bị SNS chặn <br>&emsp; + Tạo thủ công `ColdBrewExpressQueue`, cấu hình SQS Access Policy cho SNS, đăng ký vào `CoffeeOrders` với Filter Policy kết hợp `prefix: "Citrus"` và `numeric: >= 2` (logic AND); kiểm thử 3 kịch bản A, B, C <br> - **Dọn dẹp Lab 77:** xóa `ColdBrewExpressQueue`, xóa Email subscription, Empty S3 bucket, xóa stack `aws-event-driven-architectures` | 15/12/2026 | 15/12/2026 | <https://000077.awsfcaj.com/3-simplesubpub/> <br> <https://000077.awsfcaj.com/4-messagefiltering/> <br> <https://000077.awsfcaj.com/5-advancemessage/> <br> <https://000077.awsfcaj.com/6-cleanup/> |
| 4 | - **Chuẩn bị hệ thống Serverless Bookstore (Lab 83):** <br>&emsp; + Tìm hiểu kiến trúc xử lý đơn hàng Serverless: API Gateway (`/books/order`, `/books/order/handle`), SQS, SNS, Lambda và DynamoDB <br>&emsp; + Giải nén `fcaj-book-shop.zip`, triển khai backend bằng **AWS SAM** (`sam validate`, `sam build`, `sam deploy --guided`) tại `us-east-1` <br>&emsp; + Cấu hình Route 53 NS records, mở khóa ACM Certificate, CloudFront Distribution và Route 53 A/AAAA/CNAME records trong `template.yaml` <br>&emsp; + Clone frontend `FCAJ_Workshop-Serverless`, bật `isAdmin: true`, cập nhật `APP_API_URL`, build (`npm run build`) và đồng bộ lên S3 (`aws s3 cp`) <br> - **Tạo Amazon SQS Queue & Amazon SNS Topic:** <br>&emsp; + Tạo Standard Queue `checkout-queue`, kiểm thử gửi/poll/xóa message <br>&emsp; + Tạo Standard SNS Topic `order-notice`, đăng ký Email subscription cho admin và xác nhận | 16/12/2026 | 16/12/2026 | <https://000083.awsfcaj.com/> <br> <https://000083.awsfcaj.com/1-preparation/> <br> <https://000083.awsfcaj.com/2-create-sqs-and-sns/> |
| 5 | - **Xây dựng DynamoDB Table & Hệ thống API/Lambda xử lý đơn hàng (Lab 83):** <br>&emsp; + Khai báo `FCAJOrdersTable` (`OrdersTable`, `PAY_PER_REQUEST`, Partition key `id`, Sort key `book_id`) trong SAM `template.yaml` và deploy <br>&emsp; + Tạo và deploy Lambda `checkout_order` (Python 3.13, `POST /books/order`): đẩy đơn hàng vào `checkout-queue` (`sqs.send_message`) và thông báo qua `order-notice` (`sns.publish`) <br>&emsp; + Tạo và deploy Lambda `order_management` (Python 3.13, `GET /books/order`): lấy đơn chưa xử lý từ SQS (`Unprocessed`, `WaitTimeSeconds=20`) và đơn đã xử lý từ DynamoDB `OrdersTable` (`Processed`) <br>&emsp; + Tạo và deploy Lambda `handle_order` (Python 3.13, `POST /books/order/handle`): ghi chi tiết sách vào `OrdersTable` và xóa message khỏi SQS (`sqs.delete_message`) <br>&emsp; + Tạo và deploy Lambda `delete_order` (Python 3.13, `DELETE /books/order`): xóa đơn hàng chưa xử lý khỏi SQS bằng `ReceiptHandle` | 17/12/2026 | 17/12/2026 | <https://000083.awsfcaj.com/3-create-api-lambda-function/> <br> <https://000083.awsfcaj.com/3-create-api-lambda-function/3-1-create-orders-table-dynamodb-table/> <br> <https://000083.awsfcaj.com/3-create-api-lambda-function/3-2-create-checkout-order-lambda-function/> <br> <https://000083.awsfcaj.com/3-create-api-lambda-function/3-3-create-order-management-lambda-function/> <br> <https://000083.awsfcaj.com/3-create-api-lambda-function/3-4-create-handle-order-lambda-function/> <br> <https://000083.awsfcaj.com/3-create-api-lambda-function/3-5-create-delete-order-lambda-function/> |
| 6 | - **Kiểm thử vận hành Web End-to-End (Lab 83):** <br>&emsp; + Tạo 2 đầu sách mới (`Java` và `Let's Go`) kèm ảnh minh họa trên website <br>&emsp; + Thêm sách vào giỏ hàng và nhấn **Checkout**: kiểm tra message xuất hiện trong `checkout-queue` và nhận email thông báo đơn mới từ SNS <br>&emsp; + Mở trang **Orders**: nhấn **Handle** để xử lý đơn -> trạng thái chuyển `Processed` và bản ghi xuất hiện trong DynamoDB `OrdersTable`; kiểm thử **Delete** đơn hàng còn lại khỏi hàng đợi <br> - **Dọn dẹp toàn bộ tài nguyên Lab 83:** xóa records & Hosted zone trên Route 53, Empty các S3 buckets, chạy `sam delete` (`fcaj-book-store`, `aws-sam-cli-managed-default`), xóa SQS `checkout-queue` và SNS topic `order-notice` <br> - Tổng hợp kiến thức tuần 11 và viết worklog | 18/12/2026 | 18/12/2026 | <https://000083.awsfcaj.com/4-test-operation/> <br> <https://000083.awsfcaj.com/5-cleanup/> |


### Chi tiết nội dung thực hành và tìm hiểu:

#### Lab 77: Xây dựng Kiến trúc Hướng Sự Kiện với Amazon SNS và Amazon SQS

**1. Tổng quan Kiến trúc Hướng Sự Kiện (EDA) & Lựa chọn Hàng đợi SQS**

* Trong hệ thống đặt hàng đồng bộ truyền thống, nếu dịch vụ gửi email chậm hoặc màn hình pha chế gặp sự cố, thao tác thanh toán của khách hàng sẽ bị treo hoặc thất bại theo. **Event-Driven Architecture (EDA)** giải quyết bằng cách tách rời (*decoupling*) hoàn toàn Producer và Consumer: dịch vụ nhận đơn chỉ cần phát sự kiện `OrderPlaced`, các hệ thống hạ lưu tự lắng nghe và xử lý bất đồng bộ.
* **Luồng sự kiện hệ thống *"The Cozy Brew"*:**
  1. **Client Layer (Amazon S3 Static Website Hosting):** Giao diện đặt đồ uống tĩnh (`index.html`), cho phép chọn món, kích cỡ (S/M/L), số lượng và ghi chú pha chế.
  2. **Compute Layer (AWS Lambda Function URL - `order-publisher`):** Endpoint HTTP(S) tích hợp sẵn CORS, tiếp nhận POST request, kiểm tra dữ liệu, sinh mã `COZY-XXXXXX`, gắn **Message Attributes** (`drink`, `size`, `quantity`, `is_vip`) và gọi `sns:Publish`.
  3. **Messaging Layer (Amazon SNS Topic - `CoffeeOrders`):** Đóng vai trò Event Bus trung tâm thực hiện **Fan-Out** song song tới nhiều đích.
  4. **Consumer Layer:** Gồm Email xác nhận gửi tức thì tới khách hàng, `BaristaQueue` (nhận toàn bộ đơn), `VIPExpressQueue` (lọc đơn `quantity >= 5`), `ColdBrewExpressQueue` (lọc theo tên món và số lượng), và `BaristaDLQ` (cô lập lỗi).
* **So sánh Amazon SQS Standard Queue vs FIFO Queue:**
  * **Standard Queue (dùng trong lab):** Thông lượng gần như không giới hạn, thứ tự *best-effort*, đảm bảo gửi ít nhất một lần (*at-least-once*). Phù hợp cho quầy pha chế vì các món có thời gian làm khác nhau (Cold Brew 15 giây, Espresso/Pour-over 3–4 phút); nếu ép FIFO sẽ gây **Head-of-Line Blocking** làm chậm các món nhanh.
  * **FIFO Queue (đuôi `.fifo`):** Đảm bảo thứ tự First-In-First-Out tuyệt đối và xử lý chính xác một lần (*exactly-once*), tối đa 300–3,000 msg/giây, yêu cầu `MessageGroupId` và `MessageDeduplicationId`; phù hợp cho giao dịch tài chính, chứng khoán, đặt vé.
* **Cơ chế chịu lỗi với Dead-Letter Queue (DLQ):**
  * Một thông điệp lỗi định dạng (*Poison Pill*) khiến worker bị crash sẽ khiến message quay lại hàng đợi sau khi hết Visibility Timeout và lặp lại vô hạn.
  * Cấu hình **Redrive Policy** trên `BaristaQueue` trỏ tới `BaristaDLQ` với `maxReceiveCount = 3`: sau 3 lần xử lý thất bại, SQS tự động cách ly thông điệp lỗi sang `BaristaDLQ`, giữ cho các đơn hàng hợp lệ phía sau tiếp tục trôi chảy.

**2. Triển khai hạ tầng & Thực hành Simple Pub/Sub Fan-Out**

* **Triển khai CloudFormation (`aws-event-driven-architectures`):**
  * Tải và chạy template `event-driven.yaml` tại `ap-southeast-1` (tạo xong trong 30–60 giây).
  * Thu thập các giá trị Outputs: `WebsiteURL`, `S3BucketName`, `OrderApiUrl`, `CoffeeOrdersTopicArn`, `BaristaQueueUrl`, `BaristaDLQUrl`, `VIPExpressQueueUrl`.
  * Upload `index.html` lên S3 bucket và lưu `OrderApiUrl` vào thanh cấu hình của website (lưu trong localStorage của trình duyệt).
* **Đăng ký & Kiểm chứng Fan-Out:**
  * Tạo Email Subscription vào topic `CoffeeOrders` và xác nhận link *Confirm subscription* qua email.
  * Kiểm tra tab Dead-letter queue của `BaristaQueue` đã gắn sẵn `BaristaDLQ` (`Maximum receives: 3`).
  * Đặt đơn hàng thường (`Vietnamese Iced Latte`, size M, `quantity = 1`):
    * Giao diện mô phỏng phát sáng các nút Browser → Lambda → SNS → Email & `BaristaQueue`.
    * Hộp thư nhận ngay email `[The Cozy Brew] Order Confirmation - COZY-XXXXXX` sau 2–3 giây.
    * Kiểm tra SQS Console: `BaristaQueue` có 1 message (Poll xem được đầy đủ Body và Message Attributes `drink`, `size`, `quantity`, `is_vip`), còn `VIPExpressQueue` vẫn giữ `0` message. Sau đó Purge hàng đợi chuẩn bị cho bước sau.

**3. Thực hành Message Filtering & Advanced Multi-Attribute Filtering**

* **Numeric Filter Policy (`VIPExpressQueue`):**
  * Kiểm tra chính sách lọc gắn trên subscription của `VIPExpressQueue`:
    ```json
    { "quantity": [ { "numeric": [ ">=", 5 ] } ] }
    ```
  * Đặt đơn hàng VIP (`Espresso Doppio`, size L, `quantity = 5`): cả `BaristaQueue` và `VIPExpressQueue` đều nhận được message (`is_vip: true`).
  * Kiểm thử âm tính với `quantity = 4`: `BaristaQueue` nhận đơn, còn `VIPExpressQueue` hoàn toàn không nhận (SNS tự loại bỏ ngay ở tầng messaging, tiết kiệm chi phí compute cho worker).
* **Advanced Filter Policy (`ColdBrewExpressQueue`):**
  * Tạo thủ công Standard Queue `ColdBrewExpressQueue` trong SQS và gắn **Access Policy** cho phép `sns.amazonaws.com` thực hiện `sqs:SendMessage` với điều kiện `aws:SourceArn` là topic `CoffeeOrders`.
  * Subscribe hàng đợi vào `CoffeeOrders` và cấu hình **Message attributes** filter policy kết hợp nhiều thuộc tính (logic **Boolean AND**):
    ```json
    {
      "drink": [ { "prefix": "Citrus" } ],
      "quantity": [ { "numeric": [ ">=", 2 ] } ]
    }
    ```
  * Kiểm thử 3 kịch bản trên web app:
    * *Kịch bản A* (`Citrus Peach Cold Brew`, `qty = 1`): khớp tên món nhưng thiếu số lượng → `ColdBrewExpressQueue` = 0.
    * *Kịch bản B* (`Caramel Macchiato`, `qty = 3`): đủ số lượng nhưng sai tiền tố tên món → `ColdBrewExpressQueue` = 0.
    * *Kịch bản C* (`Citrus Peach Cold Brew`, `qty = 2`): thỏa mãn đồng thời cả hai điều kiện AND → `ColdBrewExpressQueue` nhận được message!
* **Dọn dẹp Lab 77:** Xóa `ColdBrewExpressQueue`, xóa Email subscription trên SNS, Empty S3 bucket (`aws s3 rm ... --recursive` hoặc qua Console) rồi xóa CloudFormation stack `aws-event-driven-architectures`.


#### Lab 83: Serverless – Xử lý Đơn hàng với Amazon SQS và Amazon SNS

**1. Tổng quan Kiến trúc & Chuẩn bị hạ tầng bằng AWS SAM**

* Mở rộng ứng dụng **Serverless Bookstore** bổ sung quy trình đặt hàng (Checkout) và trang quản trị xử lý đơn hàng (Admin Order Management) sử dụng **AWS SAM (Serverless Application Model)**.
* **Luồng kiến trúc 4 API chính dưới tài nguyên `/books/order`:**
  * `POST /books/order` (`checkout_order`): nhận giỏ hàng từ khách, đẩy vào SQS `checkout-queue` và gửi thông báo tới SNS `order-notice` báo cho admin.
  * `GET /books/order` (`order_management`): đọc danh sách đơn đang chờ từ SQS (`Unprocessed`) kết hợp với các đơn đã xử lý từ DynamoDB `OrdersTable` (`Processed`).
  * `POST /books/order/handle` (`handle_order`): ghi thông tin các đầu sách của đơn hàng vào DynamoDB `OrdersTable` và xóa message khỏi `checkout-queue` bằng `ReceiptHandle`.
  * `DELETE /books/order` (`delete_order`): hủy và xóa trực tiếp đơn hàng chưa xử lý khỏi `checkout-queue`.
* **Triển khai nền tảng ban đầu:**
  * Cấu hình `route53HostedZoneName` trong `template.yaml` của `fcaj-book-shop.zip`, chạy `sam validate`, `sam build`, `sam deploy --guided` (`fcaj-book-shop` tại `us-east-1`).
  * Trỏ NS records của tên miền về Route 53 Hosted Zone; bỏ comment khối tài nguyên `FCAJCertificate` (ACM), `FCAJCloudFrontDistribution` (kèm `cachePolicyId` Managed-CachingOptimized và `cloudFrontHostedZoneId` `Z2FDTNDATAQYW2`) và `FCAJRoute53RecordSet`, sau đó deploy lại stack.
  * Clone frontend `FCAJ_Workshop-Serverless`, đặt `isAdmin: true` trong `src/App.js`, cập nhật `APP_API_URL` (Invoke URL stage `staging` của `fcaj-serverless-api`) trong `src/config.js`, chạy `npm install --force && npm run build` và upload thư mục `build` lên S3 bucket.

**2. Tạo SQS Queue, SNS Topic và DynamoDB OrdersTable**

* **Amazon SQS (`checkout-queue`):** Tạo Standard Queue, thử nghiệm gửi tin nhắn, *Poll for messages* và xóa tin nhắn kiểm chứng hoạt động.
* **Amazon SNS (`order-notice`):** Tạo Standard Topic, thêm Email Subscription của admin và xác nhận link trong hộp thư đến trạng thái `Confirmed`.
* **Amazon DynamoDB (`OrdersTable`):** Khai báo tài nguyên `FCAJOrdersTable` trong SAM `template.yaml` với `BillingMode: PAY_PER_REQUEST`, Partition key `id` (String) và Sort key `book_id` (String), sau đó build & deploy cập nhật stack.

**3. Triển khai 4 AWS Lambda Functions & API Gateway qua SAM**

* Mỗi khi cập nhật API mới trong SAM, thực hiện tạm comment `BookApiDeployment` để cập nhật stage sạch, bổ sung định nghĩa hàm Lambda, Policy đặc quyền theo tài nguyên, API Gateway Method (`OPTIONS` mock CORS và `AWS_PROXY`), Permission `lambda:InvokeFunction`, rồi mở lại `BookApiDeployment` với danh sách `DependsOn` đầy đủ và chạy `sam validate && sam build && sam deploy`:
  1. **`checkout_order` (`checkout_order.py`, Python 3.13):** Cấp quyền `sqs:*` trên `checkout-queue` và `sns:Publish` trên `order-notice`. Gọi `sqs.send_message` và `sns.publish`, trả về `sqs_message_id` và `sns_message_id`.
  2. **`order_management` (`order_management.py`, Python 3.13):** Cấp quyền `dynamodb:Scan`, `dynamodb:Query` trên `OrdersTable` và `sqs:*` trên `checkout-queue`. Dùng long polling (`WaitTimeSeconds=20`, `MaxNumberOfMessages=10`) lấy các đơn `Unprocessed` kèm `receiptHandle`, đồng thời gom nhóm (`aggregated_orders`) các đơn `Processed` từ DynamoDB theo `id`.
  3. **`handle_order` (`handle_order.py`, Python 3.13):** Cấp quyền `dynamodb:PutItem`, `dynamodb:BatchWriteItem` trên `OrdersTable` và `sqs:*` trên `checkout-queue`. Lặp qua từng đầu sách trong `products['books']` để ghi vào DynamoDB, sau đó gọi `sqs.delete_message` với `ReceiptHandle`.
  4. **`delete_order` (`delete_order.py`, Python 3.13):** Cấp quyền `sqs:*` trên `checkout-queue`. Kiểm tra `receiptHandle` trong payload và gọi `sqs.delete_message` xóa đơn khỏi hàng đợi.

**4. Kiểm thử End-to-End & Dọn dẹp tài nguyên**

* **Kiểm thử thao tác trên Web App:**
  * Truy cập domain HTTPS qua CloudFront, tạo 2 đầu sách mẫu (`Java` kèm `Java.png`, `Let's Go` kèm `LetGoBook.png`).
  * Thêm cả 2 sách vào giỏ hàng và nhấn **Checkout**: kiểm tra message xuất hiện trong `checkout-queue` trên SQS Console và xác nhận email thông báo đơn mới nhận được từ SNS `order-notice`.
  * Vào mục **Orders** trên web: nhấn **Handle** một đơn hàng -> trạng thái chuyển thành `Processed`, kiểm tra mục *Explore table items* của `OrdersTable` trong DynamoDB Console thấy đầy đủ bản ghi từng đầu sách; nhấn **Delete** trên đơn hàng chờ khác để xác nhận xóa khỏi SQS.
* **Dọn dẹp tài nguyên Lab 83:**
  * Vào Route 53 Hosted Zone xóa các records (trừ NS và SOA) rồi xóa Hosted Zone.
  * Empty toàn bộ các S3 buckets liên quan trước khi xóa CloudFormation/SAM stacks.
  * Chạy `sam delete --stack-name fcaj-book-store` và `sam delete --stack-name aws-sam-cli-managed-default` (hoặc xóa qua CloudFormation Console).
  * Xóa SQS queue `checkout-queue` và SNS topic `order-notice`.


### Kết quả đạt được tuần 11:

* **Về Kiến trúc Hướng Sự Kiện (EDA) với SNS & SQS:**
  * Hiểu sâu mô hình tách rời hệ thống bằng bất đồng bộ: Producer chỉ đẩy sự kiện một lần lên SNS Topic, các Consumer xử lý độc lập và mở rộng quy mô riêng biệt.
  * Thành thạo **Fan-Out Pattern**, **SNS Subscription Filter Policies** (so sánh số, tiền tố chuỗi, và logic đa thuộc tính Boolean AND), giúp định tuyến thông minh ngay ở tầng hạ tầng mà không tốn tài nguyên lọc ở ứng dụng.
  * Hiểu rõ khi nào dùng **Standard Queue** vs **FIFO Queue** (tránh *Head-of-Line Blocking* cho tác vụ song song) và biết cách bảo vệ hệ thống trước *Poison Pill* bằng **Dead-Letter Queue (DLQ)**.

* **Về Xây dựng Hệ thống Xử lý Đơn hàng Serverless với AWS SAM:**
  * Thành thạo quy trình phát triển và triển khai hạ tầng bằng **AWS SAM** (`sam validate`, `sam build`, `sam deploy`, `sam delete`), tích hợp API Gateway (CORS, Proxy integration), ACM, CloudFront, Route 53, Lambda, SQS, SNS và DynamoDB.
  * Nắm vững cách điều phối vòng đời dữ liệu kết hợp giữa hàng đợi tạm thời (SQS cho đơn `Unprocessed` kèm `ReceiptHandle`) và cơ sở dữ liệu lưu trữ bền vững (DynamoDB cho đơn `Processed`).
  * Nắm chắc trình tự dọn dẹp tài nguyên phức tạp (Route 53 records/zone → Empty S3 buckets → SAM/CloudFormation stacks → SQS/SNS thủ công) để giữ tài khoản sạch và tối ưu chi phí.
