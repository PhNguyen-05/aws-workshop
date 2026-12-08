---
title: "Worklog Tuần 10"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---


### Mục tiêu tuần 10:

* Hiểu tổng quan về **Amazon DynamoDB** – dịch vụ cơ sở dữ liệu NoSQL được quản lý hoàn toàn (fully managed) với hiệu năng ổn định ở mức mili-giây một chữ số và khả năng mở rộng linh hoạt.
* Nắm vững các khái niệm cốt lõi của DynamoDB: **Table / Item / Attribute**, **Primary Key** (Partition Key đơn và Composite Primary Key gồm Partition Key + Sort Key), **Secondary Indexes** (Global Secondary Index - GSI tối đa 20 và Local Secondary Index - LSI tối đa 5), kiểu dữ liệu (Scalar, Document, Set), **Read Consistency** (Eventually vs Strongly Consistent Reads) và chế độ dung lượng (**On-Demand** vs **Provisioned**).
* Thành thạo thao tác với DynamoDB qua cả 3 phương thức: **AWS Management Console**, **AWS CloudShell (AWS CLI)** và **AWS SDK for Python (Boto3)** (tạo bảng, CRUD, `Query` vs `Scan`, nạp dữ liệu hàng loạt từ JSON và tạo/truy vấn GSI).
* Hiểu mô hình tính toán **Serverless** với **AWS Lambda** và ứng dụng vào bài toán thực tế: tự động hóa tối ưu chi phí EC2 bằng cách lập lịch **Start/Stop EC2** định kỳ qua **Amazon EventBridge Scheduler** dựa trên Tag (`environment_auto=true`) và gửi thông báo trạng thái về **Slack** thông qua **Incoming Webhooks**.
* Xây dựng luồng xử lý ứng dụng Serverless hoàn chỉnh (**Serverless Bookstore**): kết hợp **Amazon S3** kích hoạt sự kiện tự động gọi hàm **AWS Lambda (Node.js 24.x)** để resize và tối ưu hình ảnh, áp dụng **IAM Inline Policy** theo đặc quyền tối thiểu (`GetObject`, `DeleteObject`, `PutObject` theo ARN cụ thể).
* Thực hành tạo hàm **AWS Lambda (Python 3.14)** tương tác ghi dữ liệu vào bảng **Amazon DynamoDB** (On-demand mode) và kiểm thử payload tương thích với cả API Gateway lẫn Test Event.
* Thực hiện dọn dẹp tài nguyên đầy đủ cho cả 3 bài lab (DynamoDB tables, S3 buckets, Lambda functions, EventBridge Schedules, IAM Roles, EC2, VPC, Slack App) để đảm bảo không phát sinh chi phí.


### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Tìm hiểu tổng quan **Amazon DynamoDB (Lab 60):** <br>&emsp; + Thành phần cốt lõi (Table, Item, Attribute), quy tắc đặt tên và các kiểu dữ liệu (Scalar, Document, Set) <br>&emsp; + Khóa chính (Partition Key vs Composite Primary Key), Secondary Index (GSI vs LSI) <br>&emsp; + Read Consistency (Eventually vs Strongly Consistent) và Capacity Mode (On-Demand vs Provisioned) <br> - **Thực hành DynamoDB qua AWS Management Console:** <br>&emsp; + Tạo IAM Access Key để phục vụ cấu hình CLI/SDK <br>&emsp; + Tạo bảng `Music` (Partition key `Artist`, Sort key `SongTitle`) <br>&emsp; + Thêm dữ liệu, đọc, cập nhật và thực hiện `Query` theo khóa chính <br>&emsp; + Tạo Global Secondary Index `AlbumTitle-index` và truy vấn dữ liệu qua GSI | 07/12/2026 | 07/12/2026 | <https://000060.awsfcaj.com/> <br> <https://000060.awsfcaj.com/1-introduce/> <br> <https://000060.awsfcaj.com/2-prerequiste/> <br> <https://000060.awsfcaj.com/2-prerequiste/2.1-useawsmanagementconsole/> |
| 3 | - **Thực hành DynamoDB qua AWS CloudShell (AWS CLI):** <br>&emsp; + Tạo bảng `Music` (`aws dynamodb create-table`), kiểm tra trạng thái `ACTIVE` <br>&emsp; + Ghi dữ liệu (`put-item`), đọc với `--consistent-read` (`get-item`), cập nhật (`update-item`), truy vấn (`query`) <br>&emsp; + Tạo và truy vấn GSI `AlbumTitle-index` bằng lệnh `update-table` và `query --index-name` <br> - **Thực hành Python & Boto3 với DynamoDB:** <br>&emsp; + Cấu hình AWS CLI và cài đặt thư viện `boto3` (phân biệt `Client` vs `Resource`) <br>&emsp; + Viết script quản lý bảng `Movies` (`year` - N, `title` - S): tạo bảng, thêm/đọc/cập nhật/xóa item (`Decimal`, `ConditionalCheckFailedException`) <br>&emsp; + Nạp hàng loạt dữ liệu mẫu từ `moviedata.json`, thực hiện `Query` phim năm 1985 và `Scan` phim thập niên 1950 với `ProjectionExpression` & `FilterExpression` <br>&emsp; + Xóa bảng `Movies` và `Music` để dọn dẹp tài nguyên Lab 60 | 08/12/2026 | 08/12/2026 | <https://000060.awsfcaj.com/2-prerequiste/2.2-useawscloudshell/> <br> <https://000060.awsfcaj.com/3-gettingstartedwithawssdk/> <br> <https://000060.awsfcaj.com/4-cleanupresource/> |
| 4 | - **Tối ưu chi phí EC2 với AWS Lambda (Lab 22):** <br>&emsp; + Phân biệt tối ưu chi phí giữa máy chủ chạy theo khung giờ (Lambda auto start/stop) và máy chủ 24/7 (Savings Plan) <br>&emsp; + **Chuẩn bị:** tạo VPC `lambda-lab`, Security Group `lambda-lab`, EC2 `lambda-lab-instance` (Amazon Linux 2023) gắn tag `environment_auto=true` <br>&emsp; + Tạo Slack Workspace `aws-lambda-labs`, kênh `#notification` và App `Lambda-Notifier` lấy **Incoming Webhook URL** <br>&emsp; + Tạo IAM Role `dc-common-lambda-role` (`AmazonEC2FullAccess`, `CloudWatchFullAccessV2`) <br>&emsp; + Tạo 2 hàm Lambda Python 3.14 (`dc-common-lambda-auto-stop`, `dc-common-lambda-auto-start`) với biến môi trường `environment_auto=true`, lọc EC2 theo tag và gửi thông báo về Slack <br>&emsp; + Lập lịch chạy tự động bằng **Amazon EventBridge Scheduler** (rate 9 giờ / 8 giờ để kiểm thử; phân biệt với Cron schedule trong production) <br>&emsp; + Kiểm thử sự kiện start/stop và dọn dẹp toàn bộ tài nguyên Lab 22 | 09/12/2026 | 09/12/2026 | <https://000022.awsfcaj.com/> <br> <https://000022.awsfcaj.com/2-prerequiste/> <br> <https://000022.awsfcaj.com/3-createtagforinstance/> <br> <https://000022.awsfcaj.com/4-createroleforlambda/> <br> <https://000022.awsfcaj.com/5-createlambdafunction/> <br> <https://000022.awsfcaj.com/6-testingresults/> <br> <https://000022.awsfcaj.com/7-cleanup/> |
| 5 | - **Serverless Bookstore - Tương tác Lambda với S3 (Lab 78 phần 1):** <br>&emsp; + Tìm hiểu tổng quan kiến trúc Serverless trên AWS (Lambda, DynamoDB, API Gateway, S3/Amplify) <br>&emsp; + Tạo hàm Lambda `resize-image` (runtime **Node.js 24.x**), tải lên mã nguồn `function.zip`, cấu hình biến môi trường `WIDTH`, `HEIGHT`, `DES_BUCKET` <br>&emsp; + Tạo 2 S3 bucket: `book-image-stores-by-myself` (bucket nguồn) và `book-image-resize-stores-by-myself` (bucket đích) <br>&emsp; + Gắn S3 Trigger (`All object create events`) từ bucket nguồn kích hoạt hàm `resize-image` <br>&emsp; + Tạo Inline IAM Policy `LambdaResizeImageS3Policy` theo nguyên tắc đặc quyền tối thiểu (`GetObject`, `DeleteObject` trên bucket nguồn và `PutObject` trên bucket đích) <br>&emsp; + Upload ảnh thử nghiệm lên bucket nguồn, kiểm tra ảnh gốc tự động xóa và ảnh đã resize xuất hiện ở bucket đích; cấu hình Bucket Policy cho phép đọc công khai ảnh đích | 10/12/2026 | 10/12/2026 | <https://000078.awsfcaj.com/> <br> <https://000078.awsfcaj.com/1-introduce/> <br> <https://000078.awsfcaj.com/2-resize-image-function/> |
| 6 | - **Serverless Bookstore - Ghi dữ liệu DynamoDB bằng Lambda (Lab 78 phần 2):** <br>&emsp; + Tạo bảng DynamoDB `Books` (Partition key `id`, DynamoDB Standard, chế độ **On-demand**) <br>&emsp; + Tạo hàm Lambda `book_create` (runtime **Python 3.14**) xử lý payload JSON từ API Gateway hoặc Test event và ghi item vào DynamoDB (`table.put_item`) <br>&emsp; + Gắn quyền `AmazonDynamoDBFullAccess` cho IAM Role của `book_create` <br>&emsp; + Tạo test event `Test_1` với thông tin sách mẫu (`Java Programming`), chạy kiểm thử và xác minh bản ghi trong `Books` <br> - **Dọn dẹp tài nguyên Lab 78:** xóa bảng DynamoDB `Books`, Empty & Delete 2 S3 buckets, xóa 2 hàm Lambda `resize-image` và `book_create` <br> - Tổng hợp kiến thức tuần 10 và viết worklog | 11/12/2026 | 11/12/2026 | <https://000078.awsfcaj.com/3-write-data-to-dynaomodb/> <br> <https://000078.awsfcaj.com/4-cleanup/> |


### Chi tiết nội dung thực hành và tìm hiểu:

#### Lab 60: Làm việc với Amazon DynamoDB (Work with Amazon DynamoDB)

**1. Tổng quan về Amazon DynamoDB**

* **Amazon DynamoDB** là dịch vụ cơ sở dữ liệu NoSQL được quản lý hoàn toàn (fully managed), cung cấp hiệu năng nhanh và ổn định cùng khả năng mở rộng liền mạch mà không cần quản trị phần cứng, sao chép dữ liệu, vá lỗi hay mở rộng cụm.
* Hỗ trợ mã hóa dữ liệu khi lưu trữ (encryption at rest), sao lưu theo yêu cầu (on-demand backup), khôi phục theo thời điểm (Point-in-Time Recovery - PITR lên tới 35 ngày gần nhất) và **Time to Live (TTL)** để tự động xóa các bản ghi hết hạn nhằm tiết kiệm chi phí lưu trữ.
* **Các thành phần cốt lõi:**
  * **Table:** Tập hợp các item (tương tự bảng trong RDBMS).
  * **Item:** Tập hợp các thuộc tính đại diện cho một bản ghi (tương tự hàng/row); không giới hạn số lượng item trong một bảng.
  * **Attribute:** Thành phần dữ liệu cơ bản của một item (tương tự cột/column), mỗi item có thể có các thuộc tính linh hoạt khác nhau.
* **Khóa chính (Primary Key):**
  * **Partition Key (Simple Primary Key):** Gồm một thuộc tính duy nhất; DynamoDB băm (hash) giá trị này để xác định phân vùng lưu trữ vật lý. Không thể có hai item trùng Partition Key.
  * **Composite Primary Key (Partition Key + Sort Key):** Giá trị Partition Key quyết định phân vùng lưu trữ, còn các item cùng Partition Key được sắp xếp theo thứ tự của Sort Key. Cho phép nhiều item có cùng Partition Key miễn là khác Sort Key, giúp truy vấn dữ liệu linh hoạt hơn.
* **Secondary Indexes (Chỉ mục phụ):**
  * Hỗ trợ truy vấn (`Query`) hiệu quả và tiết kiệm chi phí hơn nhiều so với quét toàn bộ bảng (`Scan`).
  * **Global Secondary Index (GSI):** Có Partition Key và Sort Key hoàn toàn khác với khóa chính của bảng gốc (mặc định tối đa 20 GSI/bảng).
  * **Local Secondary Index (LSI):** Dùng chung Partition Key với bảng gốc nhưng có Sort Key khác (tối đa 5 LSI/bảng).
* **Quy tắc đặt tên & Kiểu dữ liệu:**
  * Tên bảng/index dài 3–255 ký tự (UTF-8, phân biệt hoa thường, chỉ gồm `a-z`, `A-Z`, `0-9`, `_`, `-`, `.`).
  * Ba nhóm kiểu dữ liệu: **Scalar** (Number, String, Binary, Boolean, Null), **Document** (List, Map) và **Set** (String Set, Number Set, Binary Set).
* **Read Consistency & Read/Write Capacity Mode:**
  * **Eventually Consistent Reads (mặc định):** Độ trễ thấp, tiết kiệm dung lượng đọc nhưng có thể chưa phản ánh thao tác ghi vừa hoàn tất tức thì.
  * **Strongly Consistent Reads:** Trả về dữ liệu mới nhất sau mọi thao tác ghi thành công, nhưng tiêu tốn gấp đôi đơn vị dung lượng đọc (RCU), độ trễ cao hơn và **không hỗ trợ trên GSI**.
  * **On-Demand Mode:** Trả phí theo từng lượt đọc/ghi thực tế, tự động đáp ứng lưu lượng biến động không cần dự báo trước.
  * **Provisioned Mode:** Khai báo trước số RCU/WCU mỗi giây (có thể bật Auto Scaling hoặc mua Reserved Capacity để giảm chi phí cho tải ổn định).

**2. Quản lý DynamoDB qua AWS Management Console và AWS CloudShell**

* **Tạo IAM Access Key:** Tạo Access Key cho IAM User và tải tệp `.csv` để phục vụ cấu hình AWS CLI và SDK.
* **Thao tác qua Console:**
  * Tạo bảng `Music` với Partition Key `Artist` và Sort Key `SongTitle` (cài đặt mặc định).
  * Tạo các item mẫu (`No One You Know - Call Me Today`, `Acme Band - Happy Day`, `Acme Band - PartiQL Rocks`) cùng các thuộc tính bổ sung (`AlbumTitle`, `Awards`).
  * Thực hiện `Query` theo `Artist` và `SongTitle`, cập nhật giá trị `AlbumTitle` bằng Explore Items, tạo GSI `AlbumTitle-index` (Partition key `AlbumTitle`) và truy vấn bài hát theo `AlbumTitle = Somewhat Famous`.
* **Thao tác qua AWS CloudShell (CLI):**
  * Tạo bảng `Music` bằng `aws dynamodb create-table` với `ReadCapacityUnits=10, WriteCapacityUnits=5` và kiểm tra trạng thái `ACTIVE` qua `describe-table`.
  * Dùng `put-item` chèn 4 bản ghi, dùng `get-item --consistent-read` để kiểm thử đọc nhất quán mạnh.
  * Dùng `update-item` với `--update-expression "SET AlbumTitle = :newval"` và `--return-values ALL_NEW`.
  * Dùng `query` với `--key-condition-expression "Artist = :name"`.
  * Dùng `update-table --global-secondary-index-updates` để tạo GSI `AlbumTitle-index` và truy vấn bằng `aws dynamodb query --table-name Music --index-name AlbumTitle-index`.

**3. Lập trình với AWS SDK for Python (Boto3)**

* Cài đặt Python, `boto3` và cấu hình xác thực bằng `aws configure`.
* Hiểu sự khác biệt trong Boto3: **Client** ánh xạ 1:1 với API cấp thấp của `botocore` (hỗ trợ đầy đủ mọi thao tác), còn **Resource** cung cấp giao diện hướng đối tượng ở mức trừu tượng cao hơn.
* **Thực hành bộ script thao tác trên bảng `Movies` (`year` - N, `title` - S):**
  * `MoviesCreateTable.py`: tạo bảng `Movies` với RCU/WCU = 10.
  * `MoviesItemOps01.py` – `04.py`: thực hiện `put_item`, `get_item` (bắt lỗi `ClientError`), `update_item` (cập nhật lồng nhau `info.rating`, `info.plot`, `info.actors` dùng `Decimal` và `UPDATED_NEW`), và `delete_item` (xử lý `ConditionalCheckFailedException`).
  * `MoviesLoadData.py`: đọc tệp `moviedata.json` (dùng `parse_float=Decimal`) và nạp dữ liệu hàng loạt vào bảng `Movies`.
  * `MoviesQuery01.py`: truy vấn tất cả bộ phim phát hành năm `1985` bằng `Key('year').eq(1985)`.
  * `MoviesScan.py`: quét toàn bộ ~5,000 item với vòng lặp phân trang `LastEvaluatedKey` / `ExclusiveStartKey`, lọc phim thập niên `1950–1959` bằng `FilterExpression` và chỉ lấy các trường cần thiết bằng `ProjectionExpression` (`#yr, title, info.rating`).
  * `MoviesDeleteTable.py`: xóa bảng `Movies` và xóa bảng `Music` trên Console/CloudShell để hoàn tất dọn dẹp.


#### Lab 22: Tối ưu chi phí EC2 bằng AWS Lambda (Optimize EC2 Cost with Lambda)

**1. Kiến trúc giải pháp tối ưu chi phí**

* Đối với các máy chủ phục vụ phát triển/kiểm thử (Dev/Test) hoặc hệ thống nội bộ chỉ hoạt động theo giờ hành chính, việc để EC2 chạy 24/7 gây lãng phí lớn (so với hệ thống chạy liên tục 24/7 nên dùng Savings Plan).
* Giải pháp sử dụng **Amazon EventBridge Scheduler** kích hoạt định kỳ hai hàm **AWS Lambda (Python 3.14)** để tự động quét các EC2 instances có gắn Tag định danh (`environment_auto: true`), thực hiện `stop()` hoặc `start()`, đồng thời bắn thông báo trạng thái tức thời qua **Slack Incoming Webhook**.

**2. Chuẩn bị hạ tầng và Slack Incoming Webhook**

* **Hạ tầng mạng & EC2:**
  * Tạo VPC `lambda-lab` (qua *VPC and more*), bật **Enable auto-assign public IPv4 address** cho public subnet.
  * Tạo Security Group `lambda-lab` và khởi chạy máy chủ `lambda-lab-instance` (Amazon Linux 2023, key pair `lambda-lab-key`).
  * Gắn Tag cho EC2 instance: Key = `environment_auto`, Value = `true`.
* **Cấu hình Slack Notifier:**
  * Tạo Workspace `aws-lambda-labs` và kênh công khai `#notification`.
  * Truy cập Slack API tạo App `Lambda-Notifier`, kích hoạt **Incoming Webhooks**, gắn vào kênh `#notification` và sao chép **Webhook URL** (`https://hooks.slack.com/services/...`).

**3. Cấu hình IAM Role, Lambda Functions và EventBridge Scheduler**

* **IAM Role (`dc-common-lambda-role`):**
  * Trusted entity: AWS service (`Lambda`); gắn chính sách `AmazonEC2FullAccess` và `CloudWatchFullAccessV2`.
* **Hai hàm Lambda (Python 3.14, `x86_64`, role `dc-common-lambda-role`):**
  * Cấu hình biến môi trường `environment_auto = true`.
  * **`dc-common-lambda-auto-stop`:** Dùng `boto3.resource('ec2')` lọc các instance có `tag:environment_auto = true`, gọi `instances.stop()`, trích xuất danh sách `InstanceId` trong `StoppingInstances` và gửi POST JSON tới Slack Webhook qua `urllib3.PoolManager()`.
  * **`dc-common-lambda-auto-start`:** Logic tương tự nhưng gọi `instances.start()` và gửi thông báo danh sách `StartingInstances` tới Slack.
* **Lập lịch với Amazon EventBridge Scheduler:**
  * Tạo 2 Recurring Schedule (Rate-based): `dc-common-lambda-auto-stop` (mỗi 9 giờ) và `dc-common-lambda-auto-start` (mỗi 8 giờ) với Flexible time window = Off, trỏ target tới hai hàm Lambda tương ứng.
  * *Lưu ý thực tế:* Trong lab dùng Rate-based (8h/9h) để tạo chu kỳ xen kẽ dễ kiểm thử; trong môi trường Production doanh nghiệp luôn dùng **Cron-based schedule** để bật/tắt đúng khung giờ cố định (ví dụ bật lúc 08:00 và tắt lúc 18:00 từ thứ Hai đến thứ Sáu).
* **Kiểm thử & Dọn dẹp:**
  * Chạy Test event (`instance-stop`, `instance-start`) trực tiếp trong Lambda Console, xác nhận trạng thái EC2 chuyển đổi giữa `Stopped`/`Running` và kênh `#notification` trên Slack nhận đủ tin nhắn.
  * Xóa theo thứ tự: 2 Lambda functions → 2 EventBridge Schedules → IAM Role `dc-common-lambda-role` → Terminate EC2 instance → Delete VPC `lambda-lab` → Delete Slack App `Lambda-Notifier`.


#### Lab 78: Serverless Bookstore – Tương tác giữa AWS Lambda với S3 và DynamoDB

**1. Tổng quan Serverless Computing trên AWS**

* Mô hình **Serverless** giúp lập trình viên tập trung hoàn toàn vào mã nguồn nghiệp vụ mà không phải quản lý hệ điều hành, vá lỗi bảo mật hay dự báo dung lượng máy chủ; thanh toán theo đúng thời gian thực thi thực tế (pay-per-use).
* Một ứng dụng web Serverless điển hình trên AWS gồm: **AWS Lambda** (xử lý logic, memory 128 MB–10 GB, timeout tối đa 15 phút), **Amazon DynamoDB** (lưu trữ NoSQL), **Amazon API Gateway** (tiếp nhận HTTP request) và **Amazon S3 / AWS Amplify** (lưu trữ và phân phối giao diện tĩnh).

**2. Quy trình tự động xử lý và tối ưu hình ảnh (Lambda + S3)**

* **Tạo Lambda Function (`resize-image`):**
  * Runtime: **Node.js 24.x**; tải lên gói mã nguồn `function.zip`.
  * Cấu hình biến môi trường: `WIDTH` (ví dụ `200px`), `HEIGHT` (ví dụ `280px`) và `DES_BUCKET` (`book-image-resize-stores-by-myself`).
* **Tạo S3 Buckets & S3 Trigger:**
  * Tạo bucket nguồn `book-image-stores-by-myself` (lưu ảnh gốc trước xử lý) và bucket đích `book-image-resize-stores-by-myself` (lưu ảnh sau khi resize); tắt Block all public access trên bucket để phục vụ kiểm thử truy cập ảnh.
  * Trên hàm `resize-image`, thêm **S3 Trigger** lắng nghe sự kiện `All object create events` từ bucket nguồn.
* **Cấu hình quyền truy cập đặc quyền tối thiểu (`LambdaResizeImageS3Policy`):**
  * Mở IAM Role tự sinh của `resize-image` và tạo **Inline Policy** chỉ định rõ ARN từng bucket:
    * Cho phép `s3:GetObject` và `s3:DeleteObject` trên bucket nguồn (`arn:aws:s3:::book-image-stores-by-myself/*`).
    * Cho phép `s3:PutObject` trên bucket đích (`arn:aws:s3:::book-image-resize-stores-by-myself/*`).
* **Kiểm thử luồng xử lý ảnh:**
  * Upload ảnh vào bucket nguồn -> Lambda tự động kích hoạt resize ảnh, ghi phiên bản tối ưu sang bucket đích và xóa ảnh gốc ở bucket nguồn (bucket nguồn trống rỗng sau xử lý).
  * Khi mở Object URL ở bucket đích gặp lỗi `Access Denied`, cấu hình thêm **Bucket Policy** cho phép `s3:GetObject` với `Principal: *` để trình duyệt hiển thị được ảnh đã resize.

**3. Ghi dữ liệu vào Amazon DynamoDB qua AWS Lambda**

* **Tạo bảng DynamoDB (`Books`):**
  * Partition key: `id`, Table class: **DynamoDB Standard**, Capacity mode: **On-demand** (phù hợp với lưu lượng không đều của ứng dụng mới).
* **Tạo Lambda Function (`book_create`):**
  * Runtime: **Python 3.14** (`x86_64`), dùng `boto3.resource("dynamodb")` trỏ tới bảng DynamoDB đã tạo.
  * Hàm `lambda_handler` xử lý linh hoạt trường hợp `event.get("body")` là chuỗi JSON (từ API Gateway) hoặc `dict` (từ Test Event), gọi `table.put_item(Item=book_item)` và trả về HTTP `200` (hoặc `400` kèm thông báo lỗi nếu thất bại).
  * Gắn chính sách `AmazonDynamoDBFullAccess` cho IAM Role của hàm `book_create`.
* **Kiểm thử & Dọn dẹp:**
  * Tạo Test Event `Test_1` chứa thông tin sách (`id: "1"`, `name: "Java Programming"`, `author`, `category`, `price`, `description`, `image`), nhấn Test và kiểm tra bản ghi xuất hiện chính xác trong mục **Explore table items** của bảng `Books`.
  * Dọn dẹp tài nguyên: xóa bảng DynamoDB `Books`, Empty & Delete hai S3 buckets (`book-image-resize-stores-by-myself` và `book-image-stores-by-myself`), xóa 2 hàm Lambda `resize-image` và `book_create`.


### Kết quả đạt được tuần 10:

* **Về Amazon DynamoDB:**
  * Hiểu sâu mô hình dữ liệu NoSQL khóa-giá trị và tài liệu của DynamoDB (Table, Item, Attribute), cách thiết kế khóa chính đơn (Partition Key) và khóa chính kết hợp (Partition Key + Sort Key).
  * Phân biệt rõ ràng giữa **Query** và **Scan**, giữa **GSI** và **LSI**, giữa **Eventually Consistent** và **Strongly Consistent Reads**, cũng như biết chọn **On-Demand** hay **Provisioned Mode** theo đặc thù tải.
  * Thành thạo thao tác CRUD, tạo/truy vấn Secondary Index qua cả AWS Console, AWS CloudShell (CLI) và lập trình tự động hóa bằng **Python Boto3**.

* **Về Tự động hóa tối ưu chi phí với AWS Lambda & EventBridge:**
  * Biết cách ứng dụng mô hình Serverless (Lambda + EventBridge Scheduler) để tự động bật/tắt các EC2 instances theo Tag nhằm cắt giảm chi phí vận hành ngoài giờ làm việc.
  * Biết tích hợp hệ thống giám sát và thông báo sự kiện hạ tầng theo thời gian thực qua **Slack Incoming Webhooks**.

* **Về Kiến trúc ứng dụng Serverless (Lambda + S3 + DynamoDB):**
  * Nắm vững cơ chế kích hoạt hướng sự kiện (Event-driven) khi S3 phát sinh `ObjectCreated` để gọi AWS Lambda xử lý tệp tin tự động.
  * Áp dụng thành thạo nguyên tắc bảo mật **Least Privilege** khi viết IAM Inline Policy giới hạn quyền `GetObject`, `DeleteObject`, `PutObject` trên đúng ARN tài nguyên S3 cần thiết.
  * Xây dựng thành công hàm Lambda kết nối ghi dữ liệu vào DynamoDB và nắm chắc quy trình dọn dẹp tài nguyên Serverless sạch sẽ sau khi thực hành.
