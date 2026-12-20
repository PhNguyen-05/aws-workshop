---
title: "Proposal"
date: 2026-10-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# WORKSHOP PROPOSAL

## AWS INTEGRATION FOR ORDERING, STOCK RESERVATION, AND NOTIFICATION WORKFLOWS – AURA LIPS STORE

> Updated to reflect the deployed workshop | AWS Region: `ap-southeast-1` (Singapore) | Workshop Account: `179236281187`

### Summary

This workshop integrates AWS services into Aura Lips Store to manage inventory and reservations, process order events asynchronously, send status emails, and release stock when reservations expire. The existing website continues to use React/Vite, Node.js/Express, and MongoDB Atlas; inventory and reservation handling are powered by Amazon DynamoDB. The Express backend runs independently of AWS and is not deployed via ECS/ECR within the current workshop scope.

The core AWS components have been provisioned with operational evidence, including DynamoDB, SQS with a DLQ, Lambda, SES, EventBridge Scheduler, a CloudWatch Alarm, and an SNS email subscription. The workshop has evidence of a received order email, an expiry schedule created and verified, the DLQ alarm transitioning to `In alarm` when a message entered the DLQ, and a `Confirmed` SNS subscription. Concurrency test cases and all business scenarios from the original proposal must be recorded separately before declaring full criteria completion.

---

### 1. Objectives and Scope

The objective is to demonstrate how to add event-driven serverless processing to an existing website without rewriting the entire application. The workshop focuses on three flows: safe inventory and reservation management; processing order events outside the main API request; and sending notifications with error observability.

#### In Scope

* React/Vite and Express continue serving the frontend and APIs; MongoDB Atlas continues storing user, product, and order records.
* DynamoDB stores inventory quantities and reservations; conditional writes/transactions protect inventory updates.
* SQS receives order events and reservation expiry events; Lambda processes them, updates DynamoDB, and sends emails via SES.
* EventBridge Scheduler creates one-time schedules for reservation expiry; backend reconciliation serves as the fallback mechanism.
* SQS DLQ, CloudWatch Logs/Alarms, and SNS email subscriptions provide error observability and alerting.
* Cost estimation via the AWS Pricing Calculator. Values are based on assumed workloads, not actual billing charges.

#### Out of Scope for the Current Workshop Version

* Deploying the backend via ECS/ECR or a container registry; the backend does not run on ECS in the current design.
* CI/CD pipeline. The implementer has scheduled the pipeline for later.
* Final workshop report; this deliverable is also deferred for later.
* Exactly-once email delivery guarantee: SES and DynamoDB do not participate in the same transaction, so duplicate emails remain possible if sending succeeds but recording the `SENT` state fails.

---

### 2. Workshop Architecture

| Component | Role in Workshop |
| :--- | :--- |
| **React + Vite** | Customer and admin UI; sends requests to the backend. |
| **Node.js + Express** | Authentication and API business logic; writes orders to MongoDB, calls DynamoDB, publishes SQS events, and creates/deletes expiry schedules. |
| **MongoDB Atlas** | Stores existing accounts, products, and order records. |
| **Amazon DynamoDB** | Source of truth for inventory/reservations; stores email processing state keyed by event ID. |
| **Amazon SQS + DLQ** | Main event queue; messages failing beyond the retry threshold route to the DLQ. |
| **AWS Lambda** | Reads from SQS; handles order and `reservation.expire` events; updates DynamoDB and invokes SES. |
| **EventBridge Scheduler** | Creates one-time schedules that send `reservation.expire` events to the main SQS queue upon expiry. |
| **Amazon SES** | Sends order status emails to customers. |
| **CloudWatch + SNS** | Stores Lambda logs; triggers alarm on visible DLQ message count; SNS delivers alerts to confirmed email endpoints. |

* **Order creation/update flow:** `Browser → Express → MongoDB/DynamoDB → SQS → Lambda → DynamoDB and SES`.
* **Expiry flow:** `Express creates EventBridge one-time schedule → Main SQS → Lambda → DynamoDB releases reservation and stock`. When schedules do not run, backend reconciliation acts as the fallback.

---

### 3. Business Logic and Technical Constraints

#### 3.1. Reservations and Inventory

The backend checks available quantities and uses DynamoDB conditional operations/transactions to create a reservation, decrement `availableStock`, and increment `reservedStock`. On confirmation, cancellation, dispatch, or expiry, the reservation state drives inventory updates. The expiry Lambda only releases reservations that remain `HELD` and have passed `expiresAt`; a transaction updates both the reservation and inventory items to prevent duplicate releases.

#### 3.2. Reservation Windows

Under the current logic, MoMo orders have a 15-minute payment window; COD orders have a 24-hour confirmation window. Upon order creation, the backend attempts to create a schedule named after the order ID. When the event arrives in SQS, Lambda re-verifies the status and expiry timestamp in DynamoDB before releasing stock. Scheduler is the primary trigger; reconciliation remains as a backup.

#### 3.3. Events, Emails, and Retries

Lambda processes `order.created`/`order.updated` and `reservation.expire`. For emails, Lambda records `PROCESSING`/`SENT` state in DynamoDB and invokes SES. Event source mapping and the DLQ handle retries. Event keys prevent reprocessing events already marked `SENT`; however, exactly-once semantics between SES and DynamoDB are not guaranteed.

---

### 4. Reference Resources and Configuration

| Resource | Observed Workshop Name / Value |
| :--- | :--- |
| **Region** | `ap-southeast-1` (Singapore) |
| **DynamoDB inventory** | `aura-lips-inventory-InventoryTable-HVDK0LTNX4AL` |
| **Main SQS / DLQ** | `aura-lips-order-events` / `aura-lips-order-events-dlq` |
| **Lambda** | `aura-lips-order-events-handler` |
| **CloudWatch log group** | `/aws/lambda/aura-lips-order-events-handler` |
| **CloudWatch alarm** | `AuraLips-DLQ-Has-Messages`; `ApproximateNumberOfMessagesVisible >= 1` |
| **SNS topic/subscription** | `AuraLips-DLQ-Alerts`; email subscription Confirmed |
| **EventBridge Scheduler** | Schedule group `default`; one-time schedule `aura-order-expire-<orderId>`; action after completion `Delete` |

Table names, ARNs, queue URLs, sender emails, and role ARNs may differ when deployed in another account; use actual outputs/values from the target account and never copy credentials into documentation or Git.

---

### 5. IAM and Security

* The backend identity only requires DynamoDB/SQS permissions for the specific resources; Scheduler `CreateSchedule`/`DeleteSchedule` and `iam:PassRole` permissions are scoped to the Scheduler execution role.
* The Scheduler execution role is only allowed to send messages to the main SQS queue and only allows `scheduler.amazonaws.com` to assume it for the appropriate account and schedule group.
* The Lambda execution role requires permissions to poll/delete SQS messages, write CloudWatch Logs, perform required DynamoDB operations, and call `ses:SendEmail` on the verified sender identity.
* Follow least-privilege IAM policies; use a dedicated AWS profile when running the backend locally; never commit access keys, secrets, or `.env` files to Git.
* While SES remains in Sandbox mode, emails can only be sent to verified recipients; the SNS subscription must be `Confirmed` to receive alarm emails.

---

### 6. Testing and Evidence

| Item | Existing Evidence | Assessment |
| :--- | :--- | :--- |
| **Successful order email** | Gmail screenshot showing "Aura Lips - Đã tiếp nhận đơn hàng"; clean Lambda log for the corresponding invocation and DynamoDB `SENT` item observed during the workshop. | Proven at least one successful end-to-end run. |
| **EventBridge Scheduler** | One-time schedule appeared in the console with `Enabled` state, target, and `Delete` completion action; implementer confirmed accuracy. | Schedule configuration verified; capture additional Lambda logs and reservation/inventory state changes to prove end-to-end execution. |
| **DLQ and alarm** | DLQ contains an older error message; metric shows visible messages and alarm reached `In alarm`. | Error/monitoring path evidenced; annotate older error separately rather than conflating with new successful runs. |
| **SNS notification** | Subscription for `AuraLips-DLQ-Alerts` shows `Confirmed`. | Confirmed that the endpoint can receive topic notifications. |
| **Cost** | Pricing Calculator CSV/JSON export: total estimate `0.321020009 USD` based on entered assumptions. | Estimate available; not actual billing, and export currently omits EventBridge Scheduler. |
| **Concurrency, MoMo/COD, and cancellation tests** | Defined in the proposal; evidence in exchange records is insufficient to mark all cases as executed. | Must be tested and results archived before declaring full proposal compliance. |

Test cases requiring completed evidence: concurrent requests competing for the last item; MoMo payment success and expiry; COD confirmation and expiry; cancellation before/after dispatch; duplicate events; SES errors/retries; single-execution release on reservation expiry; and MongoDB order updates after reconciliation. Do not induce errors by altering IAM/resources on a live user-facing system; use safe test data.

---

### 7. Cost Estimate

The AWS Pricing Calculator estimate **"Aura-Lips-Workshop"** was exported on 20/12/2026 (pre-discount pricing). Total estimated cost is **0.321020009 USD** for the entered configuration and usage amounts. Main line items include SES 2,000 recipients (0 USD), CloudWatch 1 alarm (0.10 USD), Lambda 3,000 requests and 281.25 Lambda-GB-Seconds, DynamoDB 3,000 read units / 6,000 write units / 1 GB-Mo, SQS 10,000 requests, SNS 10 requests / 10 email notifications, and log ingestion/storage.

These figures are simulations based on calculator assumptions, not guaranteed pricing or actual invoices. The current export does not include an EventBridge Scheduler line item and therefore does not reflect scheduler usage; add the service/usage if full-architecture cost coverage is required. There is currently no evidence of an AWS Budget or billing alert in the records, which remains a required action if budget governance includes alerting.

---

### 8. Workshop Reproduction Guide

Detailed instructions are located in `backend/AWS_WORKSHOP_DEPLOYMENT.md`. Deployment sequence: create DynamoDB; create the main SQS queue and DLQ/redrive policy; create the Scheduler execution role and backend permissions; prepare the SES identity; create IAM policies; deploy Lambda and the event source mapping; configure backend environment variables; then test success, expiry, and DLQ flows. All ARNs, URLs, and identities must be taken from the actual workshop account.

The CI/CD pipeline and final report are intentionally left out of scope for this version per the current plan. Omitting ECR/ECS is deliberate because the Express backend continues running outside those services, while Lambda is deployed directly using an appropriate package.

---

### 9. Conclusion

The workshop has deployed the core AWS architecture with evidence for email delivery, Scheduler configuration, DLQ/CloudWatch Alarm behavior, and a confirmed SNS subscription. This proposal has been updated to accurately reflect the running design without describing ECR/ECS or pipelines as completed work. Remaining tasks before declaring all criteria met are archiving evidence for the remaining business test cases, completing the Scheduler cost estimate if needed, and creating an AWS Budget if cost alerting is in scope.
