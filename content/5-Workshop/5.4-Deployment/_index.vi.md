---
title: "Triển khai từng bước"
date: 2026-12-20
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

> **Lưu ý:** Các giá trị ARN/URL cụ thể phụ thuộc vào tài khoản AWS. Dùng output từ AWS Console của tài khoản triển khai, không sao chép secret hay credentials vào báo cáo.

### Bước 1 — Tạo DynamoDB

Chọn region Singapore (`ap-southeast-1`), mở AWS CloudFormation và deploy `backend/infra/inventory.yaml`. Chờ trạng thái `CREATE_COMPLETE`, ghi lại `TableName`/`TableArn`, rồi cấu hình `DYNAMODB_INVENTORY_TABLE` và `INVENTORY_TABLE`. Template dùng `PAY_PER_REQUEST`, encryption và Point-in-Time Recovery (PITR); `DeletionPolicy: Retain` giữ bảng lại khi xóa stack.

![DynamoDB stack và bảng](/images/5-Workshop/01-dynamodb-stack-table.png)

---

### Bước 2 — Tạo SQS chính và DLQ

Tạo Standard queue `aura-lips-order-events-dlq`, sau đó Standard queue `aura-lips-order-events`. Cấu hình redrive policy trên queue chính trỏ tới DLQ và receive count theo cấu hình workshop. Gắn Lambda vào queue chính, không gắn Lambda trực tiếp vào DLQ. Lưu queue URL và ARN.

![SQS redrive policy](/images/5-Workshop/02-sqs-redrive.png)

---

### Bước 3 — Cấu hình IAM

* Tạo **Lambda execution role** tin cậy `lambda.amazonaws.com`; cấp quyền tối thiểu để poll/delete message queue chính, ghi CloudWatch Logs, thao tác các item DynamoDB cần thiết và `ses:SendEmail` trên sender identity đã xác minh.
* Tạo **Scheduler execution role** tin cậy `scheduler.amazonaws.com`, chỉ có `sqs:SendMessage` trên queue chính.
* **Backend identity** cần quyền DynamoDB/SQS, `scheduler:CreateSchedule`, `scheduler:DeleteSchedule` trên schedule pattern và `iam:PassRole` giới hạn đúng Scheduler role.

![IAM roles và policies](/images/5-Workshop/03-iam-roles-policies.png)

---

### Bước 4 — Deploy Lambda và Event Source Mapping

Trong `backend/lambda/order-events`, cài dependencies, đóng gói mã và upload lên function `aura-lips-order-events-handler`. Handler là `index.handler`; đặt `INVENTORY_TABLE` và `SES_FROM_EMAIL`. Tạo/bật SQS event source mapping cho queue chính; bật **Report batch item failures**.

Ví dụ lệnh đóng gói trên Windows PowerShell:

```powershell
Set-Location backend/lambda/order-events
npm ci --omit=dev
Compress-Archive -Path index.js,node_modules,package.json -DestinationPath order-events.zip -Force
```

Upload `order-events.zip` trong Lambda Console hoặc dùng AWS CLI profile riêng.

![Lambda config và event source mapping](/images/5-Workshop/04-lambda-config-mapping.png)

---

### Bước 5 — Cấu hình Backend

Tạo `backend/.env` từ `.env.example`, điền AWS region, table name, queue URL và Scheduler queue ARN/role ARN. Chỉ bật `ORDER_EMAIL_TRANSPORT=ses` nếu backend email path tương ứng được cấu hình; email order event của workshop được xử lý bởi Lambda/SES. Chạy backend local hoặc trong môi trường hiện có; Express không được triển khai lên ECS.

Tên biến cần có:

```dotenv
AWS_REGION=ap-southeast-1
DYNAMODB_INVENTORY_TABLE=<deployed-table-name>
SQS_ORDER_EVENTS_URL=<main-queue-url>
ORDER_EXPIRY_QUEUE_ARN=<main-queue-arn>
ORDER_EXPIRY_SCHEDULER_ROLE_ARN=<scheduler-execution-role-arn>
ORDER_EXPIRY_SCHEDULE_GROUP=default
```

Không đưa giá trị thật của `.env` vào ảnh hoặc commit.

---

### Bước 6 — Cấu hình EventBridge Scheduler

Xác nhận role có trust service `scheduler.amazonaws.com` và quyền gửi message vào queue chính. Tạo đơn kiểm thử theo expiry hiện tại hoặc dùng test order được chuẩn bị riêng. Kiểm tra schedule `aura-order-expire-<orderId>`: expression `at(...)`, timezone UTC, flexible window `Off`, target queue chính, action after completion `Delete`.

![EventBridge Scheduler](/images/5-Workshop/05-scheduler-detail.png)

---

### Bước 7 — Tạo CloudWatch Alarm và SNS Subscription

Tạo alarm `AuraLips-DLQ-Has-Messages` với namespace `AWS/SQS`, metric `ApproximateNumberOfMessagesVisible`, dimension queue `aura-lips-order-events-dlq`, statistic `Maximum`, period 1 phút, điều kiện `>= 1`. Chọn topic `AuraLips-DLQ-Alerts`; xác nhận endpoint email trong SNS có trạng thái **Confirmed**.

![CloudWatch Alarm và SNS Confirmed](/images/5-Workshop/06-alarm-sns-confirmed.png)
