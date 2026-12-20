---
title: "Aura Lips Store: AWS Serverless Order Processing and Reservation Expiry Workshop"
date: 2026-12-20
weight: 5
chapter: false
---

# 5. Workshop

> **Bản báo cáo song ngữ / Bilingual workshop report.** Báo cáo này mô tả đúng kiến trúc và trạng thái workshop Aura Lips hiện tại. Các vị trí `TODO` là minh chứng cần chèn trước khi nộp. Không dùng ảnh/log cũ để khẳng định một lượt kiểm thử mới đã thành công.
>
> This bilingual report describes the current Aura Lips workshop architecture and implementation. Replace each `TODO` evidence slot before submission. Do not use old screenshots or logs as proof that a new test run succeeded.

## Mục lục / Contents

1. [Tổng quan / Overview](#51-tổng-quan--overview)
2. [Điều kiện tiên quyết / Prerequisites](#52-điều-kiện-tiên-quyết--prerequisites)
3. [Kiến trúc và luồng dữ liệu / Architecture and data flow](#53-kiến-trúc-và-luồng-dữ-liệu--architecture-and-data-flow)
4. [Triển khai từng bước / Step-by-step deployment](#54-triển-khai-từng-bước--step-by-step-deployment)
5. [Kiểm thử và giám sát / Testing and monitoring](#55-kiểm-thử-và-giám-sát--testing-and-monitoring)
6. [Chi phí và tối ưu / Cost estimate and optimization](#56-chi-phí-và-tối-ưu--cost-estimate-and-optimization)
7. [Dọn dẹp tài nguyên / Cleanup](#57-dọn-dẹp-tài-nguyên--cleanup)
8. [Minh chứng sản phẩm chạy thực tế / Live product evidence](#58-minh-chứng-sản-phẩm-chạy-thực-tế--live-product-evidence)
9. [Giới hạn và việc cần bổ sung / Limitations and remaining evidence](#59-giới-hạn-và-việc-cần-bổ-sung--limitations-and-remaining-evidence)
10. [Tài liệu tham khảo / References](#tài-liệu-tham-khảo--references)

## 5.1 Tổng quan / Overview

### Tiếng Việt

Aura Lips Store là website thương mại điện tử hiện có, dùng React/Vite ở frontend, Node.js/Express ở backend và MongoDB Atlas cho dữ liệu ứng dụng. Workshop bổ sung AWS cho quản lý tồn kho/reservation, xử lý sự kiện đơn hàng, gửi email và xử lý reservation hết hạn. Backend Express vẫn chạy độc lập; workshop **không triển khai Express trên ECS/ECR** và chưa có CI/CD pipeline.

Mục tiêu của workshop là kiểm tra tồn kho theo dữ liệu dùng chung trước khi nhận đơn, tách việc gửi email khỏi request đặt hàng, thử lại sự kiện lỗi qua SQS/DLQ và giải phóng reservation hết hạn bằng EventBridge Scheduler với reconciliation làm phương án dự phòng.

### English

Aura Lips Store is an existing e-commerce application built with React/Vite, Node.js/Express, and MongoDB Atlas. This workshop adds AWS services for inventory reservations, asynchronous order events, email notifications, and reservation expiry. The Express backend runs independently; this workshop **does not deploy Express on ECS/ECR** and does not yet include a CI/CD pipeline.

The workshop aims to check shared inventory before accepting an order, move email work out of the checkout request, retry failed events through SQS/DLQ, and release expired reservations through EventBridge Scheduler with backend reconciliation as a fallback.

### Dịch vụ / Services

| Dịch vụ / Service | Vai trò / Purpose |
|---|---|
| Amazon DynamoDB | Lưu stock và reservation; ghi trạng thái xử lý email. / Stores stock and reservations; records email-processing state. |
| Amazon SQS + DLQ | Nhận event đơn hàng và event hết hạn; giữ message lỗi sau retry. / Receives order and expiry events; retains messages after failed retries. |
| AWS Lambda | Xử lý SQS, cập nhật DynamoDB và gửi email qua SES. / Processes SQS messages, updates DynamoDB, and sends email through SES. |
| Amazon EventBridge Scheduler | Tạo lịch chạy một lần cho reservation hết hạn, target là SQS chính. / Creates a one-time expiry schedule targeting the main SQS queue. |
| Amazon SES | Gửi email trạng thái đơn hàng. / Sends order-status emails. |
| Amazon CloudWatch | Lưu Lambda logs và đánh giá metric số message trong DLQ. / Stores Lambda logs and evaluates the DLQ message metric. |
| Amazon SNS | Phát cảnh báo CloudWatch Alarm tới email subscription đã xác nhận. / Delivers CloudWatch Alarm notifications to a confirmed email subscription. |

### Ánh xạ AWS Well-Architected / AWS Well-Architected mapping

| Pillar | Áp dụng trong workshop / Workshop implementation |
|---|---|
| Security | IAM role/policy tách theo backend, Scheduler và Lambda; giới hạn quyền theo tài nguyên; credentials nằm ngoài source. / Separate backend, Scheduler, and Lambda roles/policies; scope permissions to resources; keep credentials out of source. |
| Reliability | DynamoDB conditional transactions, SQS retries/DLQ, Lambda partial batch failure handling, Scheduler expiry, backend reconciliation fallback. / Conditional DynamoDB transactions, SQS retries/DLQ, Lambda partial-batch failures, Scheduler expiry, and backend reconciliation fallback. |
| Performance Efficiency | SQS tách xử lý email khỏi request checkout; DynamoDB PAY_PER_REQUEST và Lambda theo lượt gọi. / SQS decouples email processing from checkout; DynamoDB PAY_PER_REQUEST and Lambda scale by requests. |
| Cost Optimization | Ước tính bằng Pricing Calculator, usage-based services, bước cleanup; Scheduler chưa được thêm vào export hiện tại. / Pricing Calculator estimate, usage-based services, cleanup steps; Scheduler is not yet included in the current export. |
| Operational Excellence | Hướng dẫn tái lập, CloudWatch Logs/Alarm, SNS endpoint Confirmed và test cases có đối chiếu ID. / Reproducible guide, CloudWatch Logs/Alarm, Confirmed SNS endpoint, and tests correlated by IDs. |

Thiết kế hiện không dựng VPC/subnet riêng cho workshop; backend/API và MongoDB Atlas là thành phần ngoài phần AWS serverless minh họa. Không mô tả kiến trúc là private-subnet deployment. / This workshop does not create a dedicated VPC/subnet design; the backend/API and MongoDB Atlas remain outside the demonstrated AWS serverless portion. Do not describe it as a private-subnet deployment.

## 5.2 Điều kiện tiên quyết / Prerequisites

### Tiếng Việt

- Tài khoản AWS có quyền tạo DynamoDB, SQS, Lambda, EventBridge Scheduler, SES, CloudWatch, SNS và IAM role/policy trong region `ap-southeast-1`.
- Node.js/npm cho backend và Lambda package; Git để lấy mã nguồn. Docker, SAM/CDK/Terraform và ECR không được dùng trong quy trình triển khai hiện tại.
- MongoDB Atlas replica set/transaction đã cấu hình cho backend.
- AWS CLI profile riêng nếu chạy backend local. Không lưu access key, secret, MongoDB URI hay SMTP password trong Git hoặc ảnh/video.
- SES sender identity đã xác minh; nếu tài khoản SES còn Sandbox thì email nhận thử cũng phải được xác minh.
- Đọc [backend/AWS_WORKSHOP_DEPLOYMENT.md](backend/AWS_WORKSHOP_DEPLOYMENT.md) và [backend/DYNAMODB_SETUP.md](backend/DYNAMODB_SETUP.md) trước khi dựng lại.

### English

- An AWS account authorized to create DynamoDB, SQS, Lambda, EventBridge Scheduler, SES, CloudWatch, SNS, and IAM roles/policies in `ap-southeast-1`.
- Node.js/npm for the backend and Lambda package, and Git for source control. Docker, SAM/CDK/Terraform, and ECR are not part of the current deployment procedure.
- MongoDB Atlas configured for backend transactions.
- A dedicated AWS CLI profile when running the backend locally. Do not commit or expose access keys, secrets, MongoDB URIs, or SMTP passwords in screenshots/videos.
- A verified SES sender identity. If SES is still in the Sandbox, verify the test recipient as well.
- Review [backend/AWS_WORKSHOP_DEPLOYMENT.md](backend/AWS_WORKSHOP_DEPLOYMENT.md) and [backend/DYNAMODB_SETUP.md](backend/DYNAMODB_SETUP.md) before rebuilding.

**Ảnh cần thêm / Image to add:** `images/prerequisites-tools.png` — phiên bản Node/npm, AWS region và các công cụ đã cài; che mọi credentials. / Show Node/npm versions, AWS region, and installed tools; redact all credentials.

## 5.3 Kiến trúc và luồng dữ liệu / Architecture and data flow

### Sơ đồ kiến trúc / Architecture diagram

<!-- TODO: Add the manually reviewed AWS architecture diagram. Use official AWS icons, label every service and arrow, and distinguish the workshop environment from AWS. Do not submit an unreviewed AI-generated diagram. -->

**Hình 5.1. TODO — Sơ đồ kiến trúc Aura Lips Store / Figure 5.1. TODO — Aura Lips Store architecture.** Chèn sơ đồ kiến trúc bạn đã vẽ tại `images/aura-lips-architecture.png`; kiểm tra tên service, hướng mũi tên, IAM dashed arrows và ghi chú Express chạy ngoài AWS/ECS.

### Luồng đặt hàng và email / Order and email flow

1. Browser gọi REST API của Express để đặt hàng. / The browser calls the Express REST API to place an order.
2. Backend ghi order/event trong MongoDB transaction, sau đó đặt reservation trong DynamoDB bằng transaction có điều kiện. / The backend records the order/event in a MongoDB transaction, then creates a conditional DynamoDB reservation transaction.
3. Publisher gửi event vào SQS chính. Event source mapping gọi Lambda. / The publisher sends the event to the main SQS queue. The event source mapping invokes Lambda.
4. Lambda ghi `PROCESSING`, gửi email qua SES rồi ghi `SENT`. Event đã `SENT` được bỏ qua khi giao lại. / Lambda writes `PROCESSING`, sends email through SES, then writes `SENT`. A redelivered event already marked `SENT` is skipped.
5. Khi message lỗi vượt receive count, SQS chuyển message sang DLQ. CloudWatch Alarm theo dõi `ApproximateNumberOfMessagesVisible`; SNS thông báo email subscription. / After a message exceeds its receive count, SQS moves it to the DLQ. A CloudWatch Alarm monitors `ApproximateNumberOfMessagesVisible`; SNS notifies the email subscription.

### Luồng reservation hết hạn / Reservation expiry flow

Backend tạo one-time EventBridge schedule tên `aura-order-expire-<orderId>`. Target là SQS chính và payload có `type: reservation.expire`. Lambda chỉ release reservation nếu item còn `HELD` và `expiresAt <= now`; transaction cập nhật reservation và stock. Schedule dùng timezone UTC, flexible window Off, action after completion Delete. Backend reconciliation định kỳ là fallback nếu Scheduler không được cấu hình hoặc không thực thi thành công.

The backend creates a one-time EventBridge schedule named `aura-order-expire-<orderId>`. Its target is the main SQS queue and its payload contains `type: reservation.expire`. Lambda releases only a reservation still `HELD` with `expiresAt <= now`; a transaction updates both reservation and stock. The schedule uses UTC, a disabled flexible window, and Delete after completion. Periodic backend reconciliation is the fallback if Scheduler is not configured or does not execute successfully.

**Thời hạn hiện tại / Current expiry windows:** MoMo: 15 phút; COD: 24 giờ. / MoMo: 15 minutes; COD: 24 hours.

### Minh chứng code / Code evidence

Các đoạn dưới đây trích từ mã nguồn workshop hiện tại. Đường dẫn file liên kết ở cuối mỗi mục để người đọc kiểm tra toàn bộ implementation. / The snippets below are taken from the current workshop source. Each item links to its source file for full implementation context.

#### Transaction giữ hàng / Inventory reservation transaction

File nguồn / Source: [`backend/src/services/inventoryService.js`](backend/src/services/inventoryService.js)

```js
const writes = lines.map((line) => ({ Update: {
  TableName: table(),
  Key: stockKey(line.product, line.variant),
  UpdateExpression:
    'SET availableStock = availableStock - :q, reservedStock = reservedStock + :q, updatedAt = :now',
  ConditionExpression: 'attribute_exists(pk) AND availableStock >= :q',
  ExpressionAttributeValues: { ':q': line.quantity, ':now': reservation.createdAt },
} }));

writes.push({ Put: {
  TableName: table(),
  Item: reservation,
  ConditionExpression: 'attribute_not_exists(pk)',
} });

await db().send(new TransactWriteCommand({ TransactItems: writes }));
```

Điều kiện `availableStock >= :q` ngăn transaction giữ vượt quá số hàng khả dụng; reservation và stock được ghi trong cùng DynamoDB transaction. / The `availableStock >= :q` condition prevents reserving more than available stock; the reservation and stock changes are committed in one DynamoDB transaction.

#### Tạo lịch hết hạn / Create the expiry schedule

File nguồn / Source: [`backend/src/services/orderExpiryScheduler.js`](backend/src/services/orderExpiryScheduler.js)

```js
await scheduler().send(new CreateScheduleCommand({
  Name: scheduleName(orderId),
  GroupName: groupName(),
  ScheduleExpression: `at(${timestamp})`,
  ScheduleExpressionTimezone: 'UTC',
  FlexibleTimeWindow: { Mode: 'OFF' },
  ActionAfterCompletion: 'DELETE',
  Target: {
    Arn: queueArn,
    RoleArn: roleArn,
    Input: JSON.stringify({
      version: 1,
      eventId: `expiry:${orderId}`,
      type: 'reservation.expire',
      orderId: String(orderId),
      expiresAt: expiration.toISOString(),
    }),
  },
}));
```

Scheduler chỉ gửi expiry event vào SQS; Lambda vẫn kiểm tra điều kiện hiện tại trong DynamoDB trước khi thay đổi tồn kho. / Scheduler only sends the expiry event to SQS; Lambda rechecks the current DynamoDB state before changing inventory.

#### Lambda xác thực và giải phóng reservation / Lambda validates and releases a reservation

File nguồn / Source: [`backend/lambda/order-events/index.js`](backend/lambda/order-events/index.js)

```js
const reservation = current.Item;
if (!reservation || reservation.status !== 'HELD' || reservation.expiresAt > now) return;

const writes = [{ Update: {
  TableName: table,
  Key: key,
  UpdateExpression: 'SET #s = :released, updatedAt = :now',
  ConditionExpression: '#s = :held AND expiresAt <= :now',
  ExpressionAttributeNames: { '#s': 'status' },
  ExpressionAttributeValues: { ':held': 'HELD', ':released': 'RELEASED', ':now': now },
} }];

for (const line of reservation.lines || []) {
  writes.push({ Update: {
    TableName: table,
    Key: { pk: `STOCK#${line.product}`, sk: `VAR#${line.variant || 'DEFAULT'}` },
    UpdateExpression:
      'SET availableStock = availableStock + :q, reservedStock = reservedStock - :q, updatedAt = :now',
    ConditionExpression: 'reservedStock >= :q',
    ExpressionAttributeValues: { ':q': line.quantity, ':now': now },
  } });
}

await db.send(new TransactWriteCommand({ TransactItems: writes }));
```

Conditional status/expiry checks and a transaction protect against releasing a confirmed, unexpired, or already released reservation. / Điều kiện trạng thái/thời hạn và transaction ngăn giải phóng reservation đã xác nhận, chưa hết hạn hoặc đã giải phóng.

#### Xử lý email và partial batch retry / Email processing and partial batch retry

File nguồn / Source: [`backend/lambda/order-events/index.js`](backend/lambda/order-events/index.js)

```js
await sendWithContext(ses, new SendEmailCommand({
  FromEmailAddress: from,
  Destination: { ToAddresses: [event.recipient] },
  Content: { Simple: {
    Subject: { Data: subject, Charset: 'UTF-8' },
    Body: { Text: {
      Data: `Mã đơn ${code}\nTrạng thái: ${labels[event.status]}\nCảm ơn bạn đã mua sắm tại Aura Lips.`,
      Charset: 'UTF-8',
    } },
  } },
}), 'SES.SendEmail');

await sendWithContext(db, new UpdateCommand({
  TableName: table,
  Key,
  UpdateExpression: 'SET #s = :sent REMOVE #t, leaseUntil',
  ConditionExpression: '#t = :token',
  ExpressionAttributeNames: { '#s': 'status', '#t': 'token' },
  ExpressionAttributeValues: { ':sent': 'SENT', ':token': token },
}), 'DynamoDB.UpdateItem');
```

Handler trả `batchItemFailures` cho message lỗi để SQS retry message đó: / The handler returns `batchItemFailures` for failed messages so SQS can retry them:

```js
batchItemFailures.push({ itemIdentifier: record.messageId });
// ...
return { batchItemFailures };
```

Việc gửi SES và ghi DynamoDB không phải một transaction phân tán; nếu SES thành công nhưng write trạng thái thất bại thì có rủi ro email gửi lại khi retry. / SES send and DynamoDB state update are not one distributed transaction; if SES succeeds but the status write fails, a retry may send a duplicate email.

## 5.4 Triển khai từng bước / Step-by-step deployment

> Các giá trị ARN/URL cụ thể phụ thuộc account. Dùng output AWS Console của tài khoản triển khai, không chép secret vào báo cáo. / ARNs and URLs are account-specific. Use the deployed account's console outputs; do not paste secrets into this report.

### Bước 1 — Tạo DynamoDB / Step 1 — Create DynamoDB

**VI:** Chọn Singapore, mở CloudFormation và deploy `backend/infra/inventory.yaml`. Chờ `CREATE_COMPLETE`, ghi lại `TableName`/`TableArn`, rồi cấu hình `DYNAMODB_INVENTORY_TABLE` và `INVENTORY_TABLE`. Template dùng `PAY_PER_REQUEST`, encryption và PITR; `DeletionPolicy: Retain` giữ bảng lại khi xóa stack.

**EN:** Select Singapore, open CloudFormation, and deploy `backend/infra/inventory.yaml`. Wait for `CREATE_COMPLETE`, record `TableName`/`TableArn`, then configure `DYNAMODB_INVENTORY_TABLE` and `INVENTORY_TABLE`. The template uses `PAY_PER_REQUEST`, encryption, and PITR; `DeletionPolicy: Retain` keeps the table when the stack is deleted.

**Ảnh / Image:** `images/01-dynamodb-stack-table.png` — stack `CREATE_COMPLETE`, table name, billing mode và encryption. / Show stack completion, table name, billing mode, and encryption.

### Bước 2 — Tạo SQS chính và DLQ / Step 2 — Create the main SQS queue and DLQ

**VI:** Tạo Standard queue `aura-lips-order-events-dlq`, sau đó Standard queue `aura-lips-order-events`. Cấu hình redrive policy trên queue chính trỏ tới DLQ và receive count theo cấu hình workshop. Gắn Lambda vào queue chính, không gắn Lambda trực tiếp vào DLQ. Lưu queue URL và ARN.

**EN:** Create the Standard queue `aura-lips-order-events-dlq`, then the Standard queue `aura-lips-order-events`. Configure the main queue's redrive policy to use the DLQ with the workshop receive count. Attach Lambda to the main queue, not directly to the DLQ. Record the queue URL and ARN.

**Ảnh / Image:** `images/02-sqs-redrive.png` — main queue redrive policy, DLQ ARN, receive count và event source mapping Enabled. / Show the redrive policy, DLQ ARN, receive count, and enabled event source mapping.

### Bước 3 — Cấu hình IAM / Step 3 — Configure IAM

**VI:** Tạo Lambda execution role tin cậy `lambda.amazonaws.com`; cấp quyền tối thiểu để poll/delete message queue chính, ghi CloudWatch Logs, thao tác các item DynamoDB cần thiết và `ses:SendEmail` trên sender identity. Tạo Scheduler execution role tin cậy `scheduler.amazonaws.com`, chỉ có `sqs:SendMessage` trên queue chính. Backend identity cần quyền DynamoDB/SQS, `scheduler:CreateSchedule`, `scheduler:DeleteSchedule` trên schedule pattern và `iam:PassRole` giới hạn đúng Scheduler role.

**EN:** Create a Lambda execution role trusting `lambda.amazonaws.com`; grant least-privilege permissions to poll/delete messages from the main queue, write CloudWatch Logs, access required DynamoDB items, and call `ses:SendEmail` on the sender identity. Create a Scheduler execution role trusting `scheduler.amazonaws.com` with only `sqs:SendMessage` on the main queue. The backend identity needs DynamoDB/SQS permissions, `scheduler:CreateSchedule`, `scheduler:DeleteSchedule` for the schedule pattern, and `iam:PassRole` limited to the Scheduler role.

**Ảnh / Image:** `images/03-iam-roles-policies.png` — trust relationship và policy đã che account details nhạy cảm nếu cần. / Show trust relationships and policies; redact sensitive account details if needed.

### Bước 4 — Deploy Lambda và event source mapping / Step 4 — Deploy Lambda and event source mapping

**VI:** Trong `backend/lambda/order-events`, cài dependencies, đóng gói mã và upload lên function `aura-lips-order-events-handler`. Handler là `index.handler`; đặt `INVENTORY_TABLE` và `SES_FROM_EMAIL`. Tạo/bật SQS event source mapping cho queue chính; bật Report batch item failures.

**EN:** In `backend/lambda/order-events`, install dependencies, package the code, and upload it to `aura-lips-order-events-handler`. The handler is `index.handler`; set `INVENTORY_TABLE` and `SES_FROM_EMAIL`. Create/enable the SQS event source mapping for the main queue and enable Report batch item failures.

Ví dụ đóng gói Windows PowerShell / Example Windows PowerShell packaging commands:

```powershell
Set-Location backend/lambda/order-events
npm ci --omit=dev
Compress-Archive -Path index.js,node_modules,package.json -DestinationPath order-events.zip -Force
```

Upload `order-events.zip` trong Lambda Console hoặc dùng AWS CLI profile riêng. / Upload `order-events.zip` in the Lambda Console or use a dedicated AWS CLI profile.

**Ảnh / Image:** `images/04-lambda-config-mapping.png` — function runtime/handler, environment variable names (không lộ values) và mapping Enabled. / Show runtime/handler, environment variable names (hide values), and enabled mapping.

### Bước 5 — Cấu hình backend / Step 5 — Configure the backend

**VI:** Tạo `backend/.env` từ `.env.example`, điền AWS region, table name, queue URL và Scheduler queue ARN/role ARN. Chỉ bật `ORDER_EMAIL_TRANSPORT=ses` nếu backend email path tương ứng được cấu hình; email order event của workshop được xử lý bởi Lambda/SES. Chạy backend local hoặc trong môi trường hiện có; Express không được triển khai lên ECS.

**EN:** Create `backend/.env` from `.env.example` and set the AWS region, table name, queue URL, and Scheduler queue/role ARNs. Set `ORDER_EMAIL_TRANSPORT=ses` only when that backend email path is configured; workshop order-event emails are handled by Lambda/SES. Run the backend locally or in its existing environment; Express is not deployed to ECS.

Tên biến cần có / Required variable names:

```dotenv
AWS_REGION=ap-southeast-1
DYNAMODB_INVENTORY_TABLE=<deployed-table-name>
SQS_ORDER_EVENTS_URL=<main-queue-url>
ORDER_EXPIRY_QUEUE_ARN=<main-queue-arn>
ORDER_EXPIRY_SCHEDULER_ROLE_ARN=<scheduler-execution-role-arn>
ORDER_EXPIRY_SCHEDULE_GROUP=default
```

Không đưa giá trị thật của `.env` vào ảnh hoặc commit. / Do not expose real `.env` values in screenshots or commits.

### Bước 6 — Tạo Scheduler / Step 6 — Configure EventBridge Scheduler

**VI:** Xác nhận role có trust service `scheduler.amazonaws.com` và quyền gửi message vào queue chính. Tạo đơn kiểm thử theo expiry hiện tại hoặc dùng test order được chuẩn bị riêng. Kiểm tra schedule `aura-order-expire-<orderId>`: expression `at(...)`, timezone UTC, flexible window Off, target queue chính, action after completion Delete.

**EN:** Verify that the role trusts `scheduler.amazonaws.com` and can send messages to the main queue. Create a test order using the configured expiry or use a dedicated prepared test order. Verify `aura-order-expire-<orderId>`: `at(...)` expression, UTC timezone, flexible window Off, main queue target, and Delete after completion.

**Ảnh / Image:** `images/05-scheduler-detail.png` — schedule enabled, one-time expression, target ARN, payload fields, and action after completion. / Show the enabled one-time schedule, target ARN, payload fields, and completion action.

### Bước 7 — Tạo CloudWatch Alarm và SNS subscription / Step 7 — Create the CloudWatch Alarm and SNS subscription

**VI:** Tạo alarm `AuraLips-DLQ-Has-Messages` với namespace `AWS/SQS`, metric `ApproximateNumberOfMessagesVisible`, dimension queue `aura-lips-order-events-dlq`, statistic Maximum, period 1 phút, điều kiện `>= 1`. Chọn topic `AuraLips-DLQ-Alerts`; xác nhận endpoint email trong SNS có trạng thái **Confirmed**.

**EN:** Create `AuraLips-DLQ-Has-Messages` using namespace `AWS/SQS`, metric `ApproximateNumberOfMessagesVisible`, queue dimension `aura-lips-order-events-dlq`, Maximum statistic, 1-minute period, and `>= 1` threshold. Select topic `AuraLips-DLQ-Alerts`; verify that the email endpoint's SNS subscription status is **Confirmed**.

**Ảnh / Image:** `images/06-alarm-sns-confirmed.png` — metric condition, alarm state/action and SNS subscription status Confirmed. / Show the metric condition, alarm state/action, and Confirmed SNS subscription.

## 5.5 Kiểm thử và giám sát / Testing and monitoring

### Ca 1 — Đặt đơn và gửi email thành công / Test 1 — Successful order and email

1. Đăng nhập website bằng tài khoản test, tạo một đơn mới và ghi `orderId`, event ID, thời gian. / Sign in with a test account, create a new order, and record the `orderId`, event ID, and time.
2. Xác nhận event xuất hiện trong SQS chính rồi được Lambda xử lý. / Confirm that the event appears in the main SQS queue and is processed by Lambda.
3. Trong CloudWatch Logs, tìm invocation đúng timestamp; kiểm tra không có `Order event failed`. / In CloudWatch Logs, find the invocation at the matching timestamp and check that it has no `Order event failed` entry.
4. Trong DynamoDB, kiểm tra `pk=EVENT#<eventId>`, `sk=EMAIL`, trạng thái `SENT`. / In DynamoDB, verify `pk=EVENT#<eventId>`, `sk=EMAIL`, status `SENT`.
5. Kiểm tra email tương ứng trong Gmail/recipient test. / Verify the matching email in the test recipient inbox.

**Kết quả đã ghi nhận / Recorded result:** workshop đã có lượt nhận email đơn hàng và item `SENT` được quan sát. Chèn ảnh cùng một lượt test tại đây. / An order email was received and a `SENT` item was observed. Add evidence from the same test run here.

<!-- TODO: Replace slots with evidence from one matching test run. -->

**Ảnh 5.2 / Figure 5.2 — Đơn hàng mới / New order:** `images/test-order-created.png` — mã đơn và thời điểm, che thông tin khách hàng. / Show order ID and time; redact customer information.

**Ảnh 5.3 / Figure 5.3 — Lambda thành công / Successful Lambda invocation:** `images/test-lambda-success.png` — START/END/REPORT theo timestamp khớp. / Show matching START/END/REPORT lines.

**Ảnh 5.4 / Figure 5.4 — DynamoDB SENT:** `images/test-dynamodb-email-sent.png` — `EVENT#... / EMAIL` status SENT. / Show the `EVENT#... / EMAIL` item with SENT status.

**Ảnh 5.5 / Figure 5.5 — Email nhận được / Received email:** `images/test-ses-email.png` — email order tương ứng và mã đơn khớp. / Show the matching order email and order code.

### Ca 2 — Reservation hết hạn / Test 2 — Reservation expiry

**VI:** Ghi lại order ID và thời hạn; kiểm tra schedule trong EventBridge. Sau thời hạn, đối chiếu Lambda log cho `reservation.expire`, DynamoDB reservation `HELD` → `RELEASED`, stock `reservedStock` giảm và `availableStock` tăng đúng số lượng; kiểm tra MongoDB order được reconciliation cập nhật cancelled nếu luồng đó áp dụng. Không khẳng định end-to-end chỉ từ ảnh schedule.

**EN:** Record the order ID and expiry; inspect the EventBridge schedule. After expiry, correlate the Lambda `reservation.expire` log, DynamoDB reservation transition `HELD` → `RELEASED`, and stock values (`reservedStock` decreases and `availableStock` increases by the same quantity). Verify that reconciliation marks the MongoDB order cancelled when applicable. A schedule screenshot alone does not prove end-to-end completion.

**Ảnh / Image:** `images/test-reservation-expired.png` — schedule/event, Lambda log và before/after DynamoDB values có thể đối chiếu bằng order ID. / Show the schedule/event, Lambda log, and comparable before/after DynamoDB values using the same order ID.

### Ca 3 — DLQ, alarm và SNS / Test 3 — DLQ, alarm, and SNS

**VI:** Kiểm tra DLQ message count và CloudWatch metric. Workshop hiện có message lỗi cũ; ghi rõ chúng là backlog cũ và không dùng để đánh giá lượt order success mới. Mở alarm và SNS subscription để chứng minh alarm condition và subscription Confirmed. Chỉ chèn email cảnh báo nếu đã nhận email tương ứng.

**EN:** Check the DLQ message count and CloudWatch metric. The workshop currently has older failed messages; label them as old backlog and do not use them to judge a new successful order. Open the alarm and SNS subscription to show the alarm condition and Confirmed subscription. Include an alert email only if the corresponding email was actually received.

**Ảnh / Image:** `images/test-dlq-cloudwatch-sns.png` — DLQ metric/alarm and Confirmed endpoint; label old backlog. / Show DLQ metric/alarm and Confirmed endpoint; label the old backlog.

### Ma trận kiểm thử / Test matrix

| Ca / Test case | Trạng thái theo bằng chứng hiện có / Status from current evidence |
|---|---|
| Tạo đơn mới → SQS → Lambda → DynamoDB `SENT` → SES email | Đã quan sát ít nhất một lượt thành công; chèn ảnh cùng timestamp/order ID. / At least one successful run observed; add matching timestamp/order ID evidence. |
| Scheduler one-time schedule cấu hình đúng | Schedule đã tạo/kiểm tra; cần ảnh Lambda + DynamoDB sau expiry để chứng minh trọn luồng. / Schedule created/checked; add post-expiry Lambda and DynamoDB evidence for end-to-end proof. |
| DLQ metric và alarm khi message visible | Đã thấy DLQ backlog cũ và alarm In alarm. / Old DLQ backlog and In alarm state observed. |
| SNS subscription | Trạng thái Confirmed đã thấy trong console. / Confirmed status observed in console. |
| Hai khách tranh sản phẩm cuối / Concurrent final-stock contention | Chưa có bằng chứng được cung cấp trong hồ sơ này; chạy và chụp kết quả nếu cần tuyên bố đạt. / No evidence supplied here; run and capture results before claiming pass. |
| MoMo success/failure, COD expiry, duplicate event, cancellation before/after shipment | Chưa đủ bằng chứng trong hồ sơ; bổ sung từng ca nếu rubric yêu cầu. / Evidence is incomplete; add each test if required by the rubric. |

## 5.6 Chi phí và tối ưu / Cost estimate and optimization

### Tiếng Việt

AWS Pricing Calculator estimate `Aura-Lips-Workshop` được export thành CSV/JSON ngày 20/12/2026; tổng ước tính hiển thị là **0.321020009 USD** theo giả định usage đã nhập. Con số này là dự toán trước discount, không phải hóa đơn thực tế hay cam kết chi phí tháng.

| Service / Dịch vụ | Giả định usage trong export | Estimated cost (USD) |
|---|---:|---:|
| Amazon CloudWatch | 0.01 GB log ingest; 0.0015 GB-Mo storage; 1 alarm | 0.107045 |
| AWS Lambda | 3,000 requests; 281.25 Lambda-GB-Second | 0.005288 |
| Amazon DynamoDB | 3,000 read units; 6,000 write units; 1 GB-Mo | 0.004688 |
| Amazon SES | 2,000 recipients sent | 0.200000 |
| Amazon SNS | 10 requests; 10 SMTP delivery attempts | 0.000000 |
| Amazon SQS | 10,000 requests | 0.004000 |
| **Tổng / Total** |  | **0.321020** |

**Giới hạn estimate:** file export hiện không có dòng EventBridge Scheduler; tổng trên chưa mô hình hóa usage của Scheduler. Lượng SES 2,000 recipients và các request count là giả định calculator, không phải lưu lượng quan sát thực tế. AWS Budgets/chi phí alert chưa có bằng chứng đã cấu hình.

**Tối ưu:** dùng DynamoDB on-demand cho workshop tải thấp; giữ Lambda/SQS xử lý theo nhu cầu; đặt CloudWatch log retention phù hợp; xóa/tắt tài nguyên thử nghiệm sau lab; tạo AWS Budget nếu cần cảnh báo ngân sách; cập nhật calculator với usage của Scheduler trước khi nộp bản cost cuối.

### English

The `Aura-Lips-Workshop` AWS Pricing Calculator estimate was exported to CSV/JSON on 20 Dec 2026. Its estimated total is **USD 0.321020009** for the entered usage assumptions. This is a pre-discount estimate, not an actual bill or guaranteed monthly charge.

**Estimate limitations:** The current export has no EventBridge Scheduler line, so Scheduler usage is not modeled in this total. The 2,000 SES recipients and request counts are calculator assumptions, not observed production traffic. No evidence of an AWS Budget/cost alert has been provided.

**Optimization:** use DynamoDB on-demand for the workshop's low traffic; let Lambda/SQS scale with demand; set suitable CloudWatch log retention; remove/disable test resources after the lab; configure an AWS Budget if budget alerts are required; add Scheduler usage to the calculator before finalizing the cost section.

**Ảnh / Image:** `images/cost-calculator-summary.png` — calculator total, assumptions, timestamp; attach CSV/JSON as separate artifacts if submission allows. / Show the calculator total, assumptions, and timestamp; attach CSV/JSON as separate artifacts if permitted.

## 5.7 Dọn dẹp tài nguyên / Cleanup

> **Cảnh báo dữ liệu / Data warning:** Dọn dẹp có thể xóa dữ liệu đơn hàng/tồn kho và làm ngừng backend. Sao lưu dữ liệu cần giữ và chỉ thực hiện sau khi demo/chấm điểm kết thúc. / Cleanup may delete order/inventory data and stop the backend. Back up required data and perform cleanup only after the demo/review is complete.

### Tiếng Việt

1. Dừng frontend/backend local và tiến trình publisher/reconciliation.
2. Disable rồi xóa các EventBridge schedules còn lại; xóa schedule group riêng nếu workshop đã tạo. Không xóa `default` nếu còn schedule khác cần dùng.
3. Disable SQS event source mapping; sau đó xóa Lambda nếu không còn dùng.
4. Xác nhận DLQ/main queue không còn message cần giữ. Chỉ purge khi chắc chắn không cần dữ liệu; sau đó xóa queue chính và DLQ.
5. Xóa CloudWatch Alarm và SNS topic/subscription nếu không còn cần nhận cảnh báo. Xóa log group `/aws/lambda/aura-lips-order-events-handler` hoặc đặt retention phù hợp.
6. Xóa Scheduler/Lambda/backend IAM roles và policies chỉ sau khi đã xác nhận không có ứng dụng khác sử dụng.
7. DynamoDB stack đặt `DeletionPolicy: Retain`; xóa stack không xóa bảng. Nếu muốn xóa bảng, backup trước và xóa table riêng sau khi xác nhận không còn phụ thuộc.
8. Xóa/revoke access key và IAM user dành riêng cho workshop nếu không còn cần. Không để credentials lâu dài hoạt động sau workshop.
9. Kiểm tra Billing/Cost Explorer sau cleanup để xác nhận không còn tài nguyên phát sinh phí.

### English

1. Stop the local frontend/backend and publisher/reconciliation processes.
2. Disable and delete remaining EventBridge schedules; delete a dedicated schedule group if one was created. Do not delete `default` if other schedules still depend on it.
3. Disable the SQS event source mapping, then delete the Lambda function if it is no longer needed.
4. Confirm that no main queue/DLQ message must be retained. Purge only when the messages are no longer needed, then delete the main queue and DLQ.
5. Delete the CloudWatch Alarm and SNS topic/subscription if alerts are no longer needed. Delete `/aws/lambda/aura-lips-order-events-handler` or configure appropriate log retention.
6. Delete Scheduler/Lambda/backend IAM roles and policies only after confirming no other application uses them.
7. The DynamoDB stack uses `DeletionPolicy: Retain`; deleting the stack does not delete the table. Back up and delete the table separately only after confirming there are no dependencies.
8. Revoke/delete workshop-only access keys and IAM users when no longer needed. Do not leave long-lived credentials active.
9. Review Billing/Cost Explorer after cleanup to check for remaining billable resources.

**Ảnh cần thêm / Image to add:** `images/cleanup-resources.png` — danh sách tài nguyên đã xóa/tắt, không chụp credentials. / Show deleted/disabled resources; do not show credentials.

## 5.8 Minh chứng sản phẩm chạy thực tế / Live product evidence

### Tiếng Việt

Theo tiêu chí workshop, thêm ít nhất một minh chứng rõ ràng: live demo, video quay sản phẩm hoạt động thực tế hoặc link production đang hoạt động. Hiện phần này cần được hoàn thiện bằng chính video/URL của người thực hiện:

- **Video demo:** `[TODO: dán link video đã tải lên]`
- **Production URL (nếu có):** `[TODO: dán URL truy cập công khai]`
- **Tài khoản test (nếu cần):** `[TODO: cung cấp cách truy cập an toàn; không ghi mật khẩu tại đây]`
- **Ngày quay / kiểm thử:** `[TODO: ngày và múi giờ]`

Video nên quay một đơn test mới từ website và nối được bằng mã đơn/event ID tới SQS, Lambda logs, DynamoDB `SENT`, email nhận được; sau đó trình bày Scheduler/expiry evidence, DLQ/Alarm và SNS Confirmed. Nếu không có production URL thì video chạy thực tế là minh chứng.

### English

The workshop criteria require at least one clear form of evidence: a live demo, a video showing the real product working, or an active production URL. Complete this section with the implementer's actual video/URL:

- **Demo video:** `[TODO: add the uploaded video link]`
- **Production URL (if available):** `[TODO: add a publicly accessible URL]`
- **Test account (if required):** `[TODO: provide safe access instructions; do not put the password here]`
- **Recording/test date:** `[TODO: date and timezone]`

The video should show a new test order and correlate its order/event ID with SQS, Lambda logs, DynamoDB `SENT`, and the received email; then show Scheduler/expiry evidence, DLQ/Alarm, and SNS Confirmed. If there is no production URL, a recording of the real running product is the evidence.

## 5.9 Giới hạn và việc cần bổ sung / Limitations and remaining evidence

### Tiếng Việt

- Workshop không dùng ECR/ECS; backend Express chạy ngoài AWS/ECS trong kiến trúc hiện tại.
- Chưa có CI/CD pipeline; phần này được để làm sau.
- Báo cáo Workshop này chưa thay cho toàn bộ báo cáo thực tập FCAJ (Worklog, Proposal, Blogs, Events, Self-evaluation, Feedback và thông tin sinh viên là các mục riêng trong template).
- Chưa có đủ bằng chứng cho tất cả test proposal, nhất là kiểm thử concurrency và một số nhánh thanh toán/hủy đơn. Cần chạy và lưu kết quả trước khi đánh dấu đạt.
- Estimate hiện thiếu usage EventBridge Scheduler; AWS Budget chưa được chứng minh.
- Message cũ trong DLQ và log lỗi DynamoDB/SES phải được ghi nhãn là lỗi/backlog cũ, không dùng làm kết quả của test mới.

### English

- ECR/ECS is not used; the Express backend runs outside AWS/ECS in the current architecture.
- A CI/CD pipeline has not been built and is deferred.
- This Workshop report is not the entire FCAJ internship report. Worklog, Proposal, Blogs, Events, Self-evaluation, Feedback, and student details are separate sections in the template.
- Evidence for all proposal test cases is incomplete, especially concurrency tests and some payment/cancellation paths. Run and record these before marking them as passed.
- The current estimate omits EventBridge Scheduler usage; no AWS Budget evidence has been provided.
- Old DLQ messages and DynamoDB/SES errors must be labeled as historical failures/backlog, not as results of a new test.

## Tài liệu tham khảo / References

1. [FCAJ — Quy định về Workshop](https://hcm-rules.awsfcaj.com/project/) — required bilingual report sections, workshop content, architecture, reproducibility, testing, cost, cleanup, and real-product demo evidence. / Quy định về nội dung song ngữ, kiến trúc, hướng dẫn tái lập, kiểm thử, chi phí, dọn dẹp và minh chứng demo.
2. [FCAJ — FCJ Workshop Template](https://github.com/thienluhoan/fcj-workshop-template) — report structure; this report adapts the Workshop section to Aura Lips and does not copy the sample project. / Cấu trúc báo cáo; nội dung Workshop được điều chỉnh cho Aura Lips, không sao chép use-case mẫu.
3. [AWS workshop deployment guide](backend/AWS_WORKSHOP_DEPLOYMENT.md) — account-specific deployment and evidence steps. / Hướng dẫn triển khai và bằng chứng theo workshop.
4. [DynamoDB setup notes](backend/DYNAMODB_SETUP.md) — inventory/reservation model and configuration. / Mô hình tồn kho/reservation và cấu hình.
5. Source code: [inventoryService.js](backend/src/services/inventoryService.js), [orderExpiryScheduler.js](backend/src/services/orderExpiryScheduler.js), [orderEventService.js](backend/src/services/orderEventService.js), [orderStatusService.js](backend/src/services/orderStatusService.js), [order-events Lambda](backend/lambda/order-events/index.js), and [inventory CloudFormation template](backend/infra/inventory.yaml). / Mã nguồn triển khai nghiệp vụ và hạ tầng.

