---
title: "Proposal"
date: 2026-10-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---
## AWS INTEGRATION FOR ORDERING, STOCK RESERVATION, AND NOTIFICATION WORKFLOWS – AURA LIPS STORE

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
| **Successful order email** | Clean Lambda log for the corresponding invocation and DynamoDB `SENT` item observed during the workshop. | Proven at least one successful end-to-end run. |
| **EventBridge Scheduler** | One-time schedule appeared in the console with `Enabled` state, target, and `Delete` completion action; implementer confirmed accuracy. | Schedule configuration verified; capture additional Lambda logs and reservation/inventory state changes to prove end-to-end execution. |
| **DLQ and alarm** | DLQ contains an older error message; metric shows visible messages and alarm reached `In alarm`. | Error/monitoring path evidenced; annotate older error separately rather than conflating with new successful runs. |
| **SNS notification** | Subscription for `AuraLips-DLQ-Alerts` shows `Confirmed`. | Confirmed that the endpoint can receive topic notifications. |
| **Cost** | Pricing Calculator CSV/JSON export: total estimate `0.321020009 USD` based on entered assumptions. | Estimate available; not actual billing, and export currently omits EventBridge Scheduler. |
| **Concurrency, MoMo/COD, and cancellation tests** | Defined in the proposal; evidence in exchange records is insufficient to mark all cases as executed. | Must be tested and results archived before declaring full proposal compliance. |

---

### 7. Cost Estimate

The AWS Pricing Calculator estimate **"Aura-Lips-Workshop"** was exported on 20/12/2026 (pre-discount pricing). Total estimated cost is **0.321020009 USD** for the entered configuration and usage amounts. Main line items include SES 2,000 recipients (0 USD), CloudWatch 1 alarm (0.10 USD), Lambda 3,000 requests and 281.25 Lambda-GB-Seconds, DynamoDB 3,000 read units / 6,000 write units / 1 GB-Mo, SQS 10,000 requests, SNS 10 requests / 10 email notifications, and log ingestion/storage.

---

### 8. Conclusion

The workshop has built and exercised the core AWS components for Aura Lips Store: DynamoDB for inventory and reservations, SQS and Lambda for order events, SES for email, EventBridge Scheduler for expiry events, and CloudWatch with SNS for DLQ monitoring and alerts. Current evidence confirms at least one successful email flow, the schedule configuration, the alarm, and a confirmed SNS subscription. This design decouples email processing from the checkout request and supports releasing stock when a reservation expires. End-to-end evidence for expiry and the concurrency, MoMo/COD, duplicate-event, and cancellation test cases is still needed before all criteria can be assessed. The current cost estimate also needs EventBridge Scheduler usage if it is to represent the full design. The Express backend continues to run outside AWS; ECR/ECS, CI/CD, and AWS Budget are outside the implemented scope. Overall, the proposal presents a practical path to asynchronous order processing with inventory controls and operational visibility, while identifying the evidence and implementation work still to complete.
