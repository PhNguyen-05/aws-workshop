---
title: "Kiến trúc và Luồng dữ liệu"
date: 2026-12-20
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### Sơ đồ kiến trúc

**Hình 5.1 — Sơ đồ kiến trúc Aura Lips Store.**

![Sơ đồ kiến trúc Aura Lips Store](/images/5-Workshop/aura-lips-architecture.png)

### Luồng đặt hàng và email

1. Browser gọi REST API của Express để đặt hàng.
2. Backend ghi order/event trong MongoDB transaction, sau đó đặt reservation trong DynamoDB bằng transaction có điều kiện.
3. Publisher gửi event vào SQS chính. Event source mapping gọi Lambda.
4. Lambda ghi `PROCESSING`, gửi email qua SES rồi ghi `SENT`. Event đã `SENT` được bỏ qua khi giao lại.
5. Khi message lỗi vượt receive count, SQS chuyển message sang DLQ. CloudWatch Alarm theo dõi `ApproximateNumberOfMessagesVisible`; SNS thông báo đến email subscription.

### Luồng reservation hết hạn

Backend tạo one-time EventBridge schedule tên `aura-order-expire-<orderId>`. Target là SQS chính và payload có `type: reservation.expire`. Lambda chỉ release reservation nếu item còn `HELD` và `expiresAt <= now`; transaction cập nhật reservation và stock. Schedule dùng timezone UTC, flexible window Off, action after completion `Delete`. Backend reconciliation định kỳ là fallback nếu Scheduler không được cấu hình hoặc không thực thi thành công.

* **Thời hạn hiện tại:** MoMo: 15 phút; COD: 24 giờ.

### Minh chứng code

Các đoạn dưới đây trích từ mã nguồn workshop hiện tại (`backend/src/services/` và `backend/lambda/order-events/`).

#### Transaction giữ hàng (`backend/src/services/inventoryService.js`)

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

Điều kiện `availableStock >= :q` ngăn transaction giữ vượt quá số hàng khả dụng; reservation và stock được ghi trong cùng DynamoDB transaction.

#### Tạo lịch hết hạn (`backend/src/services/orderExpiryScheduler.js`)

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

Scheduler chỉ gửi expiry event vào SQS; Lambda vẫn kiểm tra điều kiện hiện tại trong DynamoDB trước khi thay đổi tồn kho.

#### Lambda xác thực và giải phóng reservation (`backend/lambda/order-events/index.js`)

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

Điều kiện trạng thái/thời hạn và transaction ngăn giải phóng reservation đã xác nhận, chưa hết hạn hoặc đã giải phóng.

#### Xử lý email và partial batch retry (`backend/lambda/order-events/index.js`)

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

Handler trả `batchItemFailures` cho message lỗi để SQS retry message đó:

```js
batchItemFailures.push({ itemIdentifier: record.messageId });
// ...
return { batchItemFailures };
```

Việc gửi SES và ghi DynamoDB không phải một transaction phân tán; nếu SES thành công nhưng write trạng thái thất bại thì có rủi ro email gửi lại khi retry.
