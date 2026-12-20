---
title: "Architecture and Data Flow"
date: 2026-12-20
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### Architecture Diagram

**Figure 5.1 — Aura Lips Store architecture.**

![Aura Lips Store architecture](/images/5-Workshop/aura-lips-architecture.png)

### Order and Email Flow

1. The browser calls the Express REST API to place an order.
2. The backend records the order/event in a MongoDB transaction, then creates a conditional DynamoDB reservation transaction.
3. The publisher sends the event to the main SQS queue. The event source mapping invokes Lambda.
4. Lambda writes `PROCESSING`, sends the email through SES, then writes `SENT`. A redelivered event already marked `SENT` is skipped.
5. After a message exceeds its receive count, SQS moves it to the DLQ. A CloudWatch Alarm monitors `ApproximateNumberOfMessagesVisible`; SNS notifies the email subscription.

### Reservation Expiry Flow

The backend creates a one-time EventBridge schedule named `aura-order-expire-<orderId>`. Its target is the main SQS queue and its payload contains `type: reservation.expire`. Lambda releases only a reservation still `HELD` with `expiresAt <= now`; a transaction updates both reservation and stock. The schedule uses UTC, a disabled flexible window, and `Delete` after completion. Periodic backend reconciliation is the fallback if Scheduler is not configured or does not execute successfully.

* **Current expiry windows:** MoMo: 15 minutes; COD: 24 hours.

### Code Evidence

The snippets below are taken from the current workshop source (`backend/src/services/` and `backend/lambda/order-events/`).

#### Inventory Reservation Transaction (`backend/src/services/inventoryService.js`)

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

The `availableStock >= :q` condition prevents reserving more than available stock; the reservation and stock changes are committed in one DynamoDB transaction.

#### Create the Expiry Schedule (`backend/src/services/orderExpiryScheduler.js`)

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

Scheduler only sends the expiry event to SQS; Lambda rechecks the current DynamoDB state before changing inventory.

#### Lambda Validates and Releases a Reservation (`backend/lambda/order-events/index.js`)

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

Conditional status/expiry checks and a transaction protect against releasing a confirmed, unexpired, or already released reservation.

#### Email Processing and Partial Batch Retry (`backend/lambda/order-events/index.js`)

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

The handler returns `batchItemFailures` for failed messages so SQS can retry them:

```js
batchItemFailures.push({ itemIdentifier: record.messageId });
// ...
return { batchItemFailures };
```

SES send and DynamoDB state update are not one distributed transaction; if SES succeeds but the status write fails, a retry may send a duplicate email.
