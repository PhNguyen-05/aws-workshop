---
title: "Week 11 Worklog"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---


### Week 11 Objectives:

* Deeply understand **Event-Driven Architecture (EDA)** on AWS: achieving loose coupling between producers and consumers through asynchronous messaging with **Amazon SNS** and **Amazon SQS**.
* Master core messaging patterns: **Pub/Sub & Fan-Out** (duplicating a single event in parallel to multiple heterogeneous targets such as Email and SQS queues) and infrastructure-level **Message Filtering** (numeric comparisons, string prefix matching, and multi-attribute **Boolean AND** evaluation without backend routing code).
* Clearly distinguish **SQS Standard Queues** vs **FIFO Queues**, understand why Standard Queues prevent *Head-of-Line Blocking* for parallel workloads, and implement fault tolerance with a **Dead-Letter Queue (DLQ)** to isolate *Poison Pill* messages after `maxReceiveCount = 3`.
* Deploy the complete *"The Cozy Brew"* serverless coffeehouse system via **AWS CloudFormation** (S3 Static Website Hosting, Lambda Function URL `order-publisher`, SNS `CoffeeOrders`, SQS `BaristaQueue`, `VIPExpressQueue`, `BaristaDLQ`), and manually configure an SQS Access Policy and multi-attribute Filter Policy for `ColdBrewExpressQueue`.
* Extend the **Serverless Bookstore** application (Lab 83) with an end-to-end order checkout and admin management pipeline using **AWS SAM** (`sam validate`, `sam build`, `sam deploy`), combining **Amazon API Gateway**, **AWS Lambda (Python 3.13)**, **Amazon SQS**, **Amazon SNS**, and **Amazon DynamoDB**.
* Build and test four order-lifecycle APIs and Lambda functions: `checkout_order` (`POST /order`), `order_management` (`GET /order`), `handle_order` (`POST /order/handle`), and `delete_order` (`DELETE /order`), integrated with a React frontend served over CloudFront, S3, ACM, and Route 53.
* Execute thorough resource clean-up across both workshops (deleting manual SQS/SNS resources, emptying S3 buckets prior to CloudFormation/SAM stack deletion, removing Route 53 records & Hosted Zone) to avoid deletion errors and ongoing charges.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Learn the overview of **Event-Driven Architecture with SNS & SQS (Lab 77):** <br>&emsp; + Producer/Consumer decoupling, Fan-Out Pattern, Infrastructure-Level Message Filtering, and Fault Tolerance with Dead-Letter Queues (DLQ) <br>&emsp; + Compare SQS **Standard Queue** vs **FIFO Queue**, and *Poison Pill* isolation via Redrive Policy (`maxReceiveCount = 3`) <br>&emsp; + Service roles in *"The Cozy Brew"*: S3 Static Website, Lambda Function URL (`order-publisher`), SNS (`CoffeeOrders`), SQS (`BaristaQueue`, `VIPExpressQueue`, `BaristaDLQ`) <br> - **Deploy Infrastructure & Web App (CloudFormation):** <br>&emsp; + Download `event-driven.yaml` and deploy stack `aws-event-driven-architectures` in `ap-southeast-1` <br>&emsp; + Upload `index.html` to the S3 bucket (Block Public Access = OFF) and save `OrderApiUrl` (Lambda Function URL) in the web app | 14/12/2026 | 14/12/2026 | <https://000077.awsfcaj.com/> <br> <https://000077.awsfcaj.com/1-introduce/> <br> <https://000077.awsfcaj.com/2-prerequiste/> |
| 3 | - **Practice Simple Pub/Sub & Fan-Out (Lab 77):** <br>&emsp; + Subscribe a personal email to SNS topic `CoffeeOrders` and confirm; inspect `BaristaQueue`'s Redrive Policy pointing to `BaristaDLQ` <br>&emsp; + Place a standard order (`quantity = 1`): verify instant email receipt delivery and `BaristaQueue` message Body & Attributes while `VIPExpressQueue` remains at 0 <br> - **Practice Message Filtering & Advanced Filtering:** <br>&emsp; + Inspect the numeric filter policy (`quantity >= 5`) on `VIPExpressQueue`; place a VIP order (`quantity = 5`) to verify dual-queue delivery, then run a negative test (`quantity = 4`) confirming SNS suppression <br>&emsp; + Manually create `ColdBrewExpressQueue`, attach an SQS Access Policy for SNS, subscribe to `CoffeeOrders` with a combined filter policy (`prefix: "Citrus"` AND `numeric: >= 2`), and test Scenarios A, B, and C <br> - **Clean up Lab 77:** delete `ColdBrewExpressQueue`, delete Email subscription, empty S3 bucket, delete stack `aws-event-driven-architectures` | 15/12/2026 | 15/12/2026 | <https://000077.awsfcaj.com/3-simplesubpub/> <br> <https://000077.awsfcaj.com/4-messagefiltering/> <br> <https://000077.awsfcaj.com/5-advancemessage/> <br> <https://000077.awsfcaj.com/6-cleanup/> |
| 4 | - **Prepare the Serverless Bookstore Environment (Lab 83):** <br>&emsp; + Review the serverless order processing architecture: API Gateway (`/books/order`, `/books/order/handle`), SQS, SNS, Lambda, and DynamoDB <br>&emsp; + Extract `fcaj-book-shop.zip`, deploy backend via **AWS SAM** (`sam validate`, `sam build`, `sam deploy --guided`) in `us-east-1` <br>&emsp; + Configure Route 53 NS records, uncomment ACM Certificate, CloudFront Distribution, and Route 53 A/AAAA/CNAME records in `template.yaml`, and redeploy <br>&emsp; + Clone frontend `FCAJ_Workshop-Serverless`, set `isAdmin: true`, update `APP_API_URL`, run `npm run build`, and upload to S3 (`aws s3 cp`) <br> - **Create Amazon SQS Queue & Amazon SNS Topic:** <br>&emsp; + Create Standard Queue `checkout-queue` and test send/poll/delete message <br>&emsp; + Create Standard SNS Topic `order-notice`, add an admin Email subscription, and confirm | 16/12/2026 | 16/12/2026 | <https://000083.awsfcaj.com/> <br> <https://000083.awsfcaj.com/1-preparation/> <br> <https://000083.awsfcaj.com/2-create-sqs-and-sns/> |
| 5 | - **Build DynamoDB Table & Order Processing APIs/Lambdas (Lab 83):** <br>&emsp; + Define `FCAJOrdersTable` (`OrdersTable`, `PAY_PER_REQUEST`, Partition key `id`, Sort key `book_id`) in SAM `template.yaml` and deploy <br>&emsp; + Create and deploy `checkout_order` Lambda (Python 3.13, `POST /books/order`): enqueues order in `checkout-queue` (`sqs.send_message`) and notifies admin via `order-notice` (`sns.publish`) <br>&emsp; + Create and deploy `order_management` Lambda (Python 3.13, `GET /books/order`): polls `Unprocessed` orders from SQS (`WaitTimeSeconds=20`) and scans `Processed` orders from DynamoDB `OrdersTable` <br>&emsp; + Create and deploy `handle_order` Lambda (Python 3.13, `POST /books/order/handle`): persists book items to `OrdersTable` and deletes the message from SQS (`sqs.delete_message`) <br>&emsp; + Create and deploy `delete_order` Lambda (Python 3.13, `DELETE /books/order`): removes an unprocessed order from SQS using `ReceiptHandle` | 17/12/2026 | 17/12/2026 | <https://000083.awsfcaj.com/3-create-api-lambda-function/> <br> <https://000083.awsfcaj.com/3-create-api-lambda-function/3-1-create-orders-table-dynamodb-table/> <br> <https://000083.awsfcaj.com/3-create-api-lambda-function/3-2-create-checkout-order-lambda-function/> <br> <https://000083.awsfcaj.com/3-create-api-lambda-function/3-3-create-order-management-lambda-function/> <br> <https://000083.awsfcaj.com/3-create-api-lambda-function/3-4-create-handle-order-lambda-function/> <br> <https://000083.awsfcaj.com/3-create-api-lambda-function/3-5-create-delete-order-lambda-function/> |
| 6 | - **End-to-End Web Operation Testing (Lab 83):** <br>&emsp; + Create two sample books (`Java` and `Let's Go`) with PNG cover images in the storefront <br>&emsp; + Add both books to cart and click **Checkout**: verify the order message in `checkout-queue` and the SNS email alert <br>&emsp; + Open **Orders**: click **Handle** on an order -> status changes to `Processed` and items appear in DynamoDB `OrdersTable`; test **Delete** on a remaining pending order <br> - **Clean up Lab 83 resources:** delete Route 53 records & Hosted zone, empty S3 buckets, run `sam delete` (`fcaj-book-store`, `aws-sam-cli-managed-default`), delete SQS `checkout-queue` and SNS topic `order-notice` <br> - Summarize week 11 knowledge and write the worklog | 18/12/2026 | 18/12/2026 | <https://000083.awsfcaj.com/4-test-operation/> <br> <https://000083.awsfcaj.com/5-cleanup/> |


### Practice and learning details:

#### Lab 77: Building an Event-Driven Architecture with Amazon SNS and Amazon SQS

**1. Event-Driven Architecture Overview & SQS Queue Selection**

* In traditional synchronous ordering systems, a slow mail server or an offline kitchen display causes customer checkout to hang or fail. **Event-Driven Architecture (EDA)** resolves this by decoupling producers from consumers: the checkout layer simply emits an `OrderPlaced` event, while downstream services process it asynchronously at their own pace.
* **"The Cozy Brew" Event Flow Breakdown:**
  1. **Client Layer (Amazon S3 Static Website Hosting):** Hosts the static ordering web app (`index.html`), allowing beverage selection, cup size (S/M/L), quantity, and brewing notes.
  2. **Compute Layer (AWS Lambda Function URL - `order-publisher`):** A built-in HTTP(S) endpoint with native CORS support that validates requests, generates a unique `COZY-XXXXXX` Order ID, attaches **Message Attributes** (`drink`, `size`, `quantity`, `is_vip`), and calls `sns:Publish`.
  3. **Messaging Layer (Amazon SNS Topic - `CoffeeOrders`):** Acts as the central event bus performing parallel **Fan-Out**.
  4. **Consumer Layer:** Customer email receipts, `BaristaQueue` (all orders), `VIPExpressQueue` (`quantity >= 5`), `ColdBrewExpressQueue` (multi-attribute filtered), and `BaristaDLQ` (fault isolation).
* **Standard Queue vs. FIFO Queue:**
  * **Standard Queue (used in this lab):** Nearly unlimited throughput, best-effort ordering, at-least-once delivery. Ideal for coffee preparation where brew times differ drastically (Cold Brew takes 15s vs Espresso/Pour-over 3–4 min); strict FIFO ordering would cause **Head-of-Line Blocking**.
  * **FIFO Queue (`.fifo` suffix):** Strict First-In-First-Out ordering and exactly-once processing (up to 300–3,000 msg/sec), requiring `MessageGroupId` and `MessageDeduplicationId`; suited for financial ledgers, trading engines, and ticketing.
* **Fault Tolerance with Dead-Letter Queue (DLQ):**
  * Without a DLQ, a malformed *"Poison Pill"* message crashes the consumer worker, reappears after Visibility Timeout, and loops infinitely.
  * `BaristaQueue` uses an automated Redrive Policy pointing to `BaristaDLQ` with `maxReceiveCount = 3`: after 3 failed attempts, SQS isolates the poison message in `BaristaDLQ`, keeping healthy orders flowing smoothly.

**2. Infrastructure Deployment & Simple Pub/Sub Fan-Out**

* **CloudFormation Provisioning (`aws-event-driven-architectures`):**
  * Uploaded and deployed `event-driven.yaml` in `ap-southeast-1` (completes in 30–60 seconds).
  * Inspected stack Outputs (`WebsiteURL`, `S3BucketName`, `OrderApiUrl`, `CoffeeOrdersTopicArn`, `BaristaQueueUrl`, `BaristaDLQUrl`, `VIPExpressQueueUrl`).
  * Uploaded `index.html` to the S3 bucket (Block Public Access = OFF) and saved `OrderApiUrl` in the web app's endpoint bar (persisted in localStorage).
* **Subscribe & Verify Fan-Out:**
  * Created and confirmed a personal Email subscription on the `CoffeeOrders` SNS topic.
  * Verified `BaristaQueue`'s Dead-letter queue tab (`BaristaDLQ`, `Maximum receives: 3`).
  * Placed a standard order (`Vietnamese Iced Latte`, size M, `quantity = 1`):
    * The live architecture diagram illuminated Browser → Lambda → SNS → Email & `BaristaQueue` simultaneously.
    * Received `[The Cozy Brew] Order Confirmation - COZY-XXXXXX` in the email inbox within 2–3 seconds.
    * Polled `BaristaQueue` in SQS Console to inspect the JSON Body and Message Attributes (`drink`, `size`, `quantity`, `is_vip`), while confirming `VIPExpressQueue` remained at `0` messages; then purged `BaristaQueue`.

**3. Message Filtering & Advanced Multi-Attribute Filtering**

* **Numeric Filter Policy (`VIPExpressQueue`):**
  * Inspected the pre-configured filter policy on the `VIPExpressQueue` subscription:
    ```json
    { "quantity": [ { "numeric": [ ">=", 5 ] } ] }
    ```
  * Placed a VIP order (`Espresso Doppio`, size L, `quantity = 5`): verified both `BaristaQueue` and `VIPExpressQueue` received the message (`is_vip: true`).
  * Executed a negative test with `quantity = 4`: `BaristaQueue` received the message while `VIPExpressQueue` remained unchanged, proving SNS silently drops non-matching events at the messaging fabric layer.
* **Advanced Filter Policy (`ColdBrewExpressQueue`):**
  * Created Standard Queue `ColdBrewExpressQueue` in SQS with an **Access Policy** granting `sns.amazonaws.com` `sqs:SendMessage` permission conditioned on `aws:SourceArn` matching `CoffeeOrders`.
  * Subscribed the queue to `CoffeeOrders` and configured a **Message attributes** filter policy combining string prefix matching and numeric comparison (**Boolean AND**):
    ```json
    {
      "drink": [ { "prefix": "Citrus" } ],
      "quantity": [ { "numeric": [ ">=", 2 ] } ]
    }
    ```
  * Verified 3 test scenarios in the storefront:
    * *Scenario A* (`Citrus Peach Cold Brew`, `qty = 1`): matches drink prefix only → filtered out (`0`).
    * *Scenario B* (`Caramel Macchiato`, `qty = 3`): matches quantity only → filtered out (`0`).
    * *Scenario C* (`Citrus Peach Cold Brew`, `qty = 2`): matches both AND conditions → delivered to `ColdBrewExpressQueue`!
* **Clean up Lab 77:** Deleted `ColdBrewExpressQueue`, deleted the Email subscription, emptied the S3 bucket (`aws s3 rm ... --recursive` / Console), and deleted the `aws-event-driven-architectures` CloudFormation stack.


#### Lab 83: Serverless – Processing Orders with Amazon SQS and Amazon SNS

**1. Architecture Overview & AWS SAM Environment Setup**

* Extended the **Serverless Bookstore** application with asynchronous checkout and admin order management using **AWS SAM (Serverless Application Model)**.
* **Four Core Order APIs under `/books/order`:**
  * `POST /books/order` (`checkout_order`): enqueues checkout payloads into SQS `checkout-queue` and notifies admins via SNS `order-notice`.
  * `GET /books/order` (`order_management`): fetches `Unprocessed` orders from SQS and aggregates `Processed` orders from DynamoDB `OrdersTable`.
  * `POST /books/order/handle` (`handle_order`): persists order line items to DynamoDB `OrdersTable` and deletes the processed message from SQS via `ReceiptHandle`.
  * `DELETE /books/order` (`delete_order`): deletes an unprocessed order directly from SQS via `ReceiptHandle`.
* **Backend & Frontend Setup:**
  * Updated `route53HostedZoneName` in `fcaj-book-shop`'s `template.yaml` and deployed via `sam validate && sam build && sam deploy --guided` (`us-east-1`).
  * Configured NS records with the domain registrar, uncommented `FCAJCertificate` (ACM), `FCAJCloudFrontDistribution` (`Managed-CachingOptimized` cache policy ID, `cloudFrontHostedZoneId` `Z2FDTNDATAQYW2`), and Route 53 alias records in `template.yaml`, then redeployed.
  * Cloned `FCAJ_Workshop-Serverless`, enabled `isAdmin: true` in `src/App.js`, set `APP_API_URL` (staging Invoke URL of `fcaj-serverless-api`) in `src/config.js`, ran `npm install --force && npm run build`, and uploaded `build` to S3.

**2. Creating SQS Queue, SNS Topic, and DynamoDB OrdersTable**

* **Amazon SQS (`checkout-queue`):** Created a Standard queue and tested sending, polling, and deleting a sample message.
* **Amazon SNS (`order-notice`):** Created a Standard topic, added an admin Email subscription, and confirmed it via `no-reply@sns.amazonaws.com`.
* **Amazon DynamoDB (`OrdersTable`):** Added `FCAJOrdersTable` (`BillingMode: PAY_PER_REQUEST`, Partition key `id` String, Sort key `book_id` String) to SAM `template.yaml` and deployed.

**3. Deploying 4 Lambda Functions & API Gateway Methods via SAM**

* For each new API endpoint, temporarily commented `BookApiDeployment` to deploy cleanly, added the Lambda function, scoped IAM policies, API Gateway `OPTIONS` (CORS mock) and `AWS_PROXY` methods, and `AWS::Lambda::Permission`, then uncommented `BookApiDeployment` with updated `DependsOn` and ran `sam validate && sam build && sam deploy`:
  1. **`checkout_order` (`checkout_order.py`, Python 3.13):** Granted `sqs:*` on `checkout-queue` and `sns:Publish` on `order-notice`. Calls `sqs.send_message` and `sns.publish`, returning `sqs_message_id` and `sns_message_id`.
  2. **`order_management` (`order_management.py`, Python 3.13):** Granted `dynamodb:Scan`/`Query` on `OrdersTable` and `sqs:*` on `checkout-queue`. Uses long polling (`WaitTimeSeconds=20`, `MaxNumberOfMessages=10`) to collect `Unprocessed` SQS messages (with `receiptHandle`) and scans/aggregates `Processed` items from DynamoDB by `id`.
  3. **`handle_order` (`handle_order.py`, Python 3.13):** Granted `dynamodb:PutItem`/`BatchWriteItem` on `OrdersTable` and `sqs:*` on `checkout-queue`. Writes each book item in the order to `OrdersTable` and removes the message via `sqs.delete_message`.
  4. **`delete_order` (`delete_order.py`, Python 3.13):** Granted `sqs:*` on `checkout-queue`. Validates `receiptHandle` and calls `sqs.delete_message`.

**4. End-to-End Testing & Resource Clean-up**

* **Web Application Verification:**
  * Accessed the storefront over HTTPS via CloudFront and created two books (`Java` with `Java.png` and `Let's Go` with `LetGoBook.png`).
  * Added both books to the cart and clicked **Checkout**: verified the order payload inside `checkout-queue` in the SQS Console and received the SNS email notification from `order-notice`.
  * Opened **Orders**: clicked **Handle** on an order → status updated to `Processed` and line items appeared in DynamoDB `OrdersTable`; clicked **Delete** on a pending order to confirm removal from SQS.
* **Clean up Lab 83:**
  * Deleted non-NS/SOA records and the Hosted Zone in Route 53.
  * Emptied all workshop S3 buckets prior to stack teardown.
  * Executed `sam delete --stack-name fcaj-book-store` and `sam delete --stack-name aws-sam-cli-managed-default` (or deleted via CloudFormation Console).
  * Deleted SQS `checkout-queue` and SNS topic `order-notice`.


### Week 11 Achievements:

* **Regarding Event-Driven Architecture (EDA) with SNS & SQS:**
  * Mastered asynchronous decoupling using SNS topics as central event buses and SQS queues as resilient buffers.
  * Applied **Fan-Out** and **SNS Subscription Filter Policies** (numeric comparisons, string prefix matching, and multi-attribute Boolean AND logic) to filter traffic at the messaging layer without consumer overhead.
  * Understood the trade-offs between **Standard** and **FIFO** queues (avoiding *Head-of-Line Blocking* for parallel workloads) and implemented *Poison Pill* isolation with **Dead-Letter Queues (DLQ)**.

* **Regarding Serverless Order Processing with AWS SAM:**
  * Practiced full-stack serverless development and deployment using **AWS SAM** (`sam validate`, `sam build`, `sam deploy`, `sam delete`), integrating API Gateway (CORS, Lambda Proxy), ACM, CloudFront, Route 53, Lambda, SQS, SNS, and DynamoDB.
  * Coordinated hybrid order state across transient SQS queues (`Unprocessed` orders via `ReceiptHandle`) and persistent DynamoDB tables (`Processed` orders).
  * Executed complex multi-service resource teardown in the proper order (Route 53 → Empty S3 buckets → SAM/CloudFormation stacks → manual SQS/SNS resources) to prevent errors and lingering costs.
