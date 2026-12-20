---
title: "Step-by-Step Deployment"
date: 2026-12-20
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

> **Note:** ARNs and URLs are account-specific. Use the deployed account's AWS Console outputs; do not paste secrets or credentials into this report.

### Step 1 — Create DynamoDB

Select Singapore (`ap-southeast-1`), open AWS CloudFormation, and deploy `backend/infra/inventory.yaml`. Wait for `CREATE_COMPLETE`, record `TableName`/`TableArn`, then configure `DYNAMODB_INVENTORY_TABLE` and `INVENTORY_TABLE`. The template uses `PAY_PER_REQUEST`, encryption, and Point-in-Time Recovery (PITR); `DeletionPolicy: Retain` keeps the table when the stack is deleted.

![DynamoDB stack and table](/images/5-Workshop/01-dynamodb-stack-table.png)

---

### Step 2 — Create the Main SQS Queue and DLQ

Create the Standard queue `aura-lips-order-events-dlq`, then the Standard queue `aura-lips-order-events`. Configure the main queue's redrive policy to point to the DLQ with the workshop receive count. Attach Lambda to the main queue, not directly to the DLQ. Record the queue URL and ARN.

![SQS redrive policy](/images/5-Workshop/02-sqs-redrive.png)

---

### Step 3 — Configure IAM

* Create a **Lambda execution role** trusting `lambda.amazonaws.com`; grant least-privilege permissions to poll/delete messages from the main queue, write CloudWatch Logs, access required DynamoDB items, and call `ses:SendEmail` on the verified sender identity.
* Create a **Scheduler execution role** trusting `scheduler.amazonaws.com` with only `sqs:SendMessage` on the main queue.
* The **backend identity** needs DynamoDB/SQS permissions, `scheduler:CreateSchedule`, `scheduler:DeleteSchedule` for the schedule pattern, and `iam:PassRole` limited to the Scheduler role.

![IAM roles and policies](/images/5-Workshop/03-iam-roles-policies.png)

---

### Step 4 — Deploy Lambda and Event Source Mapping

In `backend/lambda/order-events`, install dependencies, package the code, and upload it to `aura-lips-order-events-handler`. The handler is `index.handler`; set `INVENTORY_TABLE` and `SES_FROM_EMAIL`. Create/enable the SQS event source mapping for the main queue and enable **Report batch item failures**.

Example Windows PowerShell packaging commands:

```powershell
Set-Location backend/lambda/order-events
npm ci --omit=dev
Compress-Archive -Path index.js,node_modules,package.json -DestinationPath order-events.zip -Force
```

Upload `order-events.zip` in the Lambda Console or use a dedicated AWS CLI profile.

![Lambda configuration and event source mapping](/images/5-Workshop/04-lambda-config-mapping.png)

---

### Step 5 — Configure the Backend

Create `backend/.env` from `.env.example` and set the AWS region, table name, queue URL, and Scheduler queue/role ARNs. Set `ORDER_EMAIL_TRANSPORT=ses` only when that backend email path is configured; workshop order-event emails are handled by Lambda/SES. Run the backend locally or in its existing environment; Express is not deployed to ECS.

Required variable names:

```dotenv
AWS_REGION=ap-southeast-1
DYNAMODB_INVENTORY_TABLE=<deployed-table-name>
SQS_ORDER_EVENTS_URL=<main-queue-url>
ORDER_EXPIRY_QUEUE_ARN=<main-queue-arn>
ORDER_EXPIRY_SCHEDULER_ROLE_ARN=<scheduler-execution-role-arn>
ORDER_EXPIRY_SCHEDULE_GROUP=default
```

Do not expose real `.env` values in screenshots or commits.

---

### Step 6 — Configure EventBridge Scheduler

Verify that the role trusts `scheduler.amazonaws.com` and can send messages to the main queue. Create a test order using the configured expiry or use a dedicated prepared test order. Verify `aura-order-expire-<orderId>`: `at(...)` expression, UTC timezone, flexible window `Off`, main queue target, and `Delete` after completion.

![EventBridge Scheduler](/images/5-Workshop/05-scheduler-detail.png)

---

### Step 7 — Create the CloudWatch Alarm and SNS Subscription

Create `AuraLips-DLQ-Has-Messages` using namespace `AWS/SQS`, metric `ApproximateNumberOfMessagesVisible`, queue dimension `aura-lips-order-events-dlq`, `Maximum` statistic, 1-minute period, and `>= 1` threshold. Select topic `AuraLips-DLQ-Alerts`; verify that the email endpoint's SNS subscription status is **Confirmed**.

![CloudWatch Alarm and confirmed SNS subscription](/images/5-Workshop/06-alarm-sns-confirmed.png)
