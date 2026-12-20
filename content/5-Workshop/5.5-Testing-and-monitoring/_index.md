---
title: "Testing and Monitoring"
date: 2026-12-20
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### Test 1 — Successful Order and Email

1. Sign in with a test account, create a new order, and record the `orderId`, event ID, and timestamp.
2. Confirm that the event appears in the main SQS queue and is processed by Lambda.
3. In CloudWatch Logs, find the invocation at the matching timestamp and check that it has no `Order event failed` entry.
4. In DynamoDB, verify `pk=EVENT#<eventId>`, `sk=EMAIL`, status `SENT`.
5. Verify the matching email in the test recipient inbox.

**Recorded result:** An order email was received and a `SENT` item was observed. Correlate order/event IDs and timestamps across the images before confirming they belong to the same test run.


**Figure 5.2 — New order.**

![Figure 5.2 — New order](/images/5-Workshop/test-order-created.png)
**Figure 5.3 — Successful Lambda invocation.**

![Figure 5.3 — Successful Lambda invocation](/images/5-Workshop/test-lambda-success.png)
**Figure 5.4 — DynamoDB SENT.**

![Figure 5.4 — DynamoDB SENT](/images/5-Workshop/test-dynamodb-email-sent.png)
**Figure 5.5 — Received email.**

![Figure 5.5 — Received email](/images/5-Workshop/test-ses-email.png)

---

### Test 2 — Reservation Expiry

Record the order ID and expiry; inspect the EventBridge schedule. After expiry, correlate the Lambda `reservation.expire` log, DynamoDB reservation transition `HELD` → `RELEASED`, and stock values (`reservedStock` decreases and `availableStock` increases by the same quantity). Verify that reconciliation marks the MongoDB order cancelled when applicable. A schedule screenshot alone does not prove end-to-end completion.

---

### Test 3 — DLQ, Alarm, and SNS

Check the DLQ message count and CloudWatch metric. The workshop currently has older failed messages; label them as old backlog and do not use them to judge a new successful order. Open the alarm and SNS subscription to show the alarm condition and `Confirmed` subscription. Include an alert email only if the corresponding email was actually received.

---

### Test Matrix

| Test Case | Status from Current Evidence |
| :--- | :--- |
| New order → SQS → Lambda → DynamoDB `SENT` → SES email | At least one successful run observed; add matching timestamp/order ID evidence. |
| Scheduler one-time schedule configured properly | Schedule created/checked; add post-expiry Lambda and DynamoDB evidence for end-to-end proof. |
| DLQ metric and alarm when message visible | Old DLQ backlog and `In alarm` state observed. |
| SNS subscription | `Confirmed` status observed in console. |
| Concurrent final-stock contention | No evidence supplied here; run and capture results before claiming pass. |
| MoMo success/failure, COD expiry, duplicate event, cancellation before/after shipment | Evidence is incomplete; add each test if required by the rubric. |

---

### Live Product Evidence
* **Demo video:** [Watch the workshop demo on YouTube](https://youtu.be/mc7IFNZcDag)
---
