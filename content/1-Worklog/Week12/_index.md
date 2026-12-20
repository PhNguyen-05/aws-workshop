---
title: "Week 12 Worklog"
date: 2026-12-20
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---


### Week 12 Objectives:

* Consolidate and deepen hands-on skills in operational automation and EC2 cost optimization using **AWS Lambda (Python 3.14)**, **Amazon EventBridge Scheduler** (comparing Rate-based lab schedules with Cron-based business-hour schedules in production), and real-time notifications via **Slack Incoming Webhooks** (Lab 22).
* Reinforce event-driven **Serverless** application design combining **AWS Lambda**, **Amazon S3**, and **Amazon DynamoDB** (Lab 78): automated image resizing (`resize-image` on Node.js 24.x), NoSQL persistence (`book_create` on Python 3.14), and writing least-privilege **IAM Inline Policies** scoped to exact resource ARNs.
* Study the official **Amazon Simple Email Service (Amazon SES)** documentation: understand cloud-scale email sending and receiving architecture for transactional emails (order confirmations, OTPs, system alerts), notifications, and marketing campaigns.
* Master sender verification with **Identities**: distinguish **Email Address Identities** from **Domain Identities**, and configure email authentication protocols (**Easy DKIM**, **SPF**, **DMARC**) to protect sender reputation and improve inbox placement.
* Understand **Amazon SES Sandbox** restrictions (200 emails/24h quota, 1 email/sec send rate, verified recipients or Mailbox Simulator only) and the per-Region process to **Request Production Access**.
* Explore SES sending interfaces (**SES Console**, **SMTP Interface**, **SES API v1/v2** via AWS SDK/CLI), safe testing with the **Mailbox Simulator**, **Configuration Sets** & **Event Destinations** (tracking Bounces and Complaints to CloudWatch/SNS/EventBridge), and deliverability optimization via **Virtual Deliverability Manager (VDM)**.
* Audit and clean up all AWS resources across all 12 weeks of the internship and finalize the worklog index and report.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - **Review & Practice EC2 Cost Optimization with Lambda (Lab 22):** <br>&emsp; + Rebuild isolated infrastructure: VPC `lambda-lab` (auto-assign public IPv4 enabled), Security Group `lambda-lab`, EC2 `lambda-lab-instance` tagged `environment_auto=true` <br>&emsp; + Set up Slack workspace `aws-lambda-labs`, channel `#notification`, and App `Lambda-Notifier` to obtain the **Incoming Webhook URL** <br>&emsp; + Create IAM Role `dc-common-lambda-role` (`AmazonEC2FullAccess`, `CloudWatchFullAccessV2`) <br>&emsp; + Deploy Python 3.14 Lambda functions (`dc-common-lambda-auto-stop`, `dc-common-lambda-auto-start`) filtering EC2 instances by `environment_auto=true`, invoking `stop()`/`start()`, and posting instance IDs to Slack <br>&emsp; + Configure **EventBridge Scheduler** (9h/8h rate-based for staggered testing vs Cron-based schedules 08:00–18:00 Mon–Fri in production) and verify with Test Events | 21/12/2026 | 21/12/2026 | <https://000022.awsfcaj.com/> <br> <https://000022.awsfcaj.com/2-prerequiste/> <br> <https://000022.awsfcaj.com/3-createtagforinstance/> <br> <https://000022.awsfcaj.com/4-createroleforlambda/> <br> <https://000022.awsfcaj.com/5-createlambdafunction/> <br> <https://000022.awsfcaj.com/6-testingresults/> |
| 3 | - **Review & Practice Serverless S3 & DynamoDB Integration (Lab 78):** <br>&emsp; + Create source bucket `book-image-stores-by-myself` and destination bucket `book-image-resize-stores-by-myself` <br>&emsp; + Create `resize-image` Lambda (**Node.js 24.x**, `function.zip`, env vars `WIDTH=200px`, `HEIGHT=280px`, `DES_BUCKET`), attach S3 Trigger `All object create events` <br>&emsp; + Create least-privilege **IAM Inline Policy** `LambdaResizeImageS3Policy` scoped to exact ARNs (`s3:GetObject` & `s3:DeleteObject` on source bucket; `s3:PutObject` on destination bucket) <br>&emsp; + Upload test image, verify automatic source deletion and resized output, and apply a public-read Bucket Policy (`s3:GetObject`) on the destination bucket <br>&emsp; + Create DynamoDB table `Books` (`id`, On-demand mode) and `book_create` Lambda (**Python 3.14**) supporting API Gateway & Test Event payloads; run `Test_1` and verify persisted item | 22/12/2026 | 22/12/2026 | <https://000078.awsfcaj.com/> <br> <https://000078.awsfcaj.com/1-introduce/> <br> <https://000078.awsfcaj.com/2-resize-image-function/> <br> <https://000078.awsfcaj.com/3-write-data-to-dynaomodb/> |
| 4 | - **Learn Amazon SES Overview & Identity Management (AWS Docs):** <br>&emsp; + Study the **Amazon SES Developer Guide**: benefits of managed cloud email infrastructure without maintaining mail servers or IP reputation manually <br>&emsp; + Distinguish use cases: Transactional emails (order receipts, password resets), Notifications, Marketing emails, and Inbound email receiving (**Mail Manager**) <br>&emsp; + Study **Identities**: verifying an **Email Address Identity** (verification link) vs a **Domain Identity** (production best practice) <br>&emsp; + Understand domain authentication: **Easy DKIM** (DNS CNAME records), **SPF**, **DMARC**, and **Custom MAIL FROM domain** | 23/12/2026 | 23/12/2026 | <https://docs.aws.amazon.com/ses/> <br> <https://docs.aws.amazon.com/ses/latest/dg/Welcome.html> <br> <https://docs.aws.amazon.com/ses/latest/dg/creating-identities.html> |
| 5 | - **Learn SES Sandbox, Sending Emails, Configuration Sets & VDM (AWS Docs):** <br>&emsp; + Study **Amazon SES Sandbox** constraints (per-Region: max 200 emails/24h, 1 email/sec, verified recipients or simulator only) and how to **Request Production Access** <br>&emsp; + Compare 3 sending interfaces: **SES Console** (testing), **SMTP Interface** (existing mail clients/apps), and **SES API / API v2** (AWS CLI & Boto3 `send_email` for high-throughput apps) <br>&emsp; + Note multi-recipient behavior (`To`/`CC`/`BCC`): sending to one recipient per call prevents a single bad address from rejecting the whole message <br>&emsp; + Study **Mailbox Simulator** (`success@`, `bounce@`, `complaint@simulator.amazonses.com`), **Configuration Sets** & **Event Destinations** (SNS, EventBridge, CloudWatch bounce/complaint metrics), Suppression List, and **Virtual Deliverability Manager (VDM)** | 24/12/2026 | 24/12/2026 | <https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html> <br> <https://docs.aws.amazon.com/ses/latest/dg/send-email.html> |
| 6 | - **Audit, Resource Clean-up & End-of-Internship Wrap-up:** <br>&emsp; + Clean up all Lab 22 resources (Lambda functions, EventBridge Schedules, IAM Role, EC2, VPC, Slack App) and Lab 78 resources (`Books` DynamoDB table, Empty & Delete both S3 buckets, `resize-image` & `book_create` Lambda functions) <br>&emsp; + Review **AWS Billing Dashboard** across all 12 weeks to confirm zero stray billable resources remain <br>&emsp; + Consolidate all 12 weeks of internship knowledge (IAM, VPC, EC2, S3, CloudFront, RDS, Lightsail, ALB/ASG, CloudWatch, Route 53, DynamoDB, Lambda, SNS/SQS, SAM/CloudFormation, Amazon SES) <br>&emsp; + Finalize Week 12 Worklog and update the Worklog overview index | 25/12/2026 | 25/12/2026 | <https://000022.awsfcaj.com/7-cleanup/> <br> <https://000078.awsfcaj.com/4-cleanup/> <br> <https://docs.aws.amazon.com/ses/> |


### Practice and learning details:

#### Part 1: EC2 Cost Optimization Automation with AWS Lambda (Lab 22)

**1. Server Cost Optimization Problem**

* Development, testing, and internal tooling servers typically only need to run 8–10 hours on business days. Keeping them running 24/7 wastes 60–70%+ of compute spend (whereas steady 24/7 production workloads should instead leverage **Savings Plans** or Reserved Instances).
* **Solution Architecture:** Combines **Amazon EventBridge Scheduler**, **AWS Lambda (Python 3.14)**, **EC2 Resource Tags**, and **Slack Incoming Webhooks** to stop/start servers automatically on schedule and notify engineers in real time.

**2. Infrastructure, IAM Role, and Slack Webhook Setup**

* **Network & Target EC2:**
  * Created VPC `lambda-lab` (*VPC and more*) with **Auto-assign public IPv4 address** enabled on the public subnet, and created Security Group `lambda-lab`.
  * Launched `lambda-lab-instance` (Amazon Linux 2023, key pair `lambda-lab-key`) and tagged it `environment_auto = true`.
* **Slack Incoming Webhooks:** Created Slack workspace `aws-lambda-labs`, channel `#notification`, and Slack App `Lambda-Notifier` with **Incoming Webhooks** enabled (`https://hooks.slack.com/services/...`).
* **IAM Execution Role (`dc-common-lambda-role`):** Trusted entity `Lambda`, attached `AmazonEC2FullAccess` and `CloudWatchFullAccessV2`.

**3. Lambda Functions, EventBridge Scheduler & Verification**

* **Two Lambda Functions (`Python 3.14`, `x86_64`):** Both read the `environment_auto = true` environment variable and query tagged instances via `ec2_resource.instances.filter(Filters=[{'Name': 'tag:environment_auto', 'Values': [environment_auto]}])`:
  * `dc-common-lambda-auto-stop`: calls `instances.stop()`, parses `StoppingInstances`, and posts a JSON notification to Slack via `urllib3.PoolManager()`.
  * `dc-common-lambda-auto-start`: calls `instances.start()`, parses `StartingInstances`, and notifies `#notification`.
* **Scheduling with EventBridge Scheduler:**
  * The lab uses staggered **Rate-based schedules** (9h for stop, 8h for start, `Flexible time window: Off`) to verify execution quickly.
  * In **Production**, **Cron-based schedules** are used to match exact working hours (e.g., start at 08:00 AM and stop at 06:00 PM Monday–Friday).
* **Testing & Cleanup:** Verified state transitions (`Stopped`/`Running`) and Slack alerts via Test Events (`instance-stop`, `instance-start`), then cleaned up: Lambda functions → EventBridge Schedules → IAM Role → Terminate EC2 → Delete VPC `lambda-lab` → Delete Slack App.


#### Part 2: Serverless Architecture – Interaction between Lambda, S3, and DynamoDB (Lab 78)

**1. Automated Image Processing & Optimization (AWS Lambda + Amazon S3)**

* **`resize-image` Lambda (Node.js 24.x):** Uploaded `function.zip` and configured environment variables `WIDTH` (`200px`), `HEIGHT` (`280px`), and `DES_BUCKET` (`book-image-resize-stores-by-myself`).
* **S3 Buckets & Event Trigger:** Created source bucket `book-image-stores-by-myself` and destination bucket `book-image-resize-stores-by-myself`; added an S3 Trigger (`All object create events`) on the source bucket to invoke `resize-image`.
* **Least-Privilege IAM Inline Policy (`LambdaResizeImageS3Policy`):**
  * Scoped `s3:GetObject` and `s3:DeleteObject` exclusively to `arn:aws:s3:::book-image-stores-by-myself/*`.
  * Scoped `s3:PutObject` exclusively to `arn:aws:s3:::book-image-resize-stores-by-myself/*`.
* **Verification:** Uploading an image to the source bucket triggered Lambda to resize it into the destination bucket and delete the original file. Added a public-read **Bucket Policy** (`s3:GetObject`, `Principal: *`) on the destination bucket so the resized Object URL renders in the browser.

**2. Persisting Book Records to Amazon DynamoDB via Lambda**

* **DynamoDB Table `Books`:** Partition key `id`, Table class `DynamoDB Standard`, Capacity mode `On-demand` for unpredictable traffic patterns.
* **`book_create` Lambda (Python 3.14):** Uses `boto3.resource("dynamodb")` to execute `table.put_item(Item=book_item)`, handling `event.get("body")` whether serialized as a JSON string (API Gateway) or passed as a `dict` (Test Event), and returning HTTP `200`/`400`.
* **Permissions, Testing & Cleanup:** Attached `AmazonDynamoDBFullAccess` to `book_create`'s role, ran Test Event `Test_1` (`Java Programming`), and verified the item in **Explore table items**. Cleaned up by deleting `Books`, emptying and deleting both S3 buckets, and deleting `resize-image` and `book_create`.


#### Part 3: Studying Amazon Simple Email Service (Amazon SES) via AWS Documentation

**1. Amazon SES Overview & Architecture**

* **Amazon Simple Email Service (Amazon SES)** is a reliable, scalable, and cost-effective cloud email platform built on the same email infrastructure Amazon.com uses for its global customer base.
* **Key Benefits:** Eliminates the operational overhead of managing mail servers (Postfix/Exchange), network configuration, and IP address reputation, as well as upfront contracts with third-party email providers.
* **Common Use Cases:**
  * **Transactional Emails:** Order confirmations, invoices, OTP codes, password resets, and system alerts (integrating seamlessly with Lambda, EventBridge, and SNS).
  * **Notification & Marketing Emails:** Newsletters, promotional campaigns, and product announcements.
  * **Inbound Email Receiving:** Automating autoresponders, unsubscribe workflows, and support ticket creation from incoming emails, along with **Amazon SES Mail Manager** for enterprise email routing and compliance.

**2. Identities & Email Authentication**

* Before sending email through Amazon SES, you must create and verify ownership of an **Identity**:
  * **Email Address Identity:** Verified by clicking a confirmation link sent to that specific address; quick for testing, but only that exact email address can send mail.
  * **Domain Identity (Production Best Practice):** Verified via DNS records for an entire domain (e.g., `example.com`), allowing sending from any address or subdomain under that domain.
* **Authentication Protocols & Sender Reputation:**
  * **DKIM (DomainKeys Identified Mail) / Easy DKIM:** Cryptographically signs outbound messages (2048-bit keys recommended) using DNS **CNAME** records so receiving mail servers verify authenticity and integrity.
  * **SPF (Sender Policy Framework) & Custom MAIL FROM domain:** Specifies authorized sending servers for the domain.
  * **DMARC:** Defines policy enforcement and reporting when messages fail SPF/DKIM checks.

**3. The Amazon SES Sandbox & Requesting Production Access**

* To prevent fraud and abuse and protect shared IP reputation, every new AWS account starts in the **Amazon SES sandbox** independently in each AWS Region.
* **Sandbox Restrictions:**
  * You can only send email to **verified email addresses/domains** or the **Amazon SES Mailbox Simulator**.
  * Sending quota is limited to a maximum of **200 messages per 24-hour period**.
  * Maximum send rate is **1 message per second**.
  * Sending authorization to unverified recipients and account-level suppression list management APIs are disabled.
* **Moving Out of the Sandbox (Production Access):**
  * Submit a **Request production access** case via the SES Console describing the email use case, opt-in process, and bounce/complaint handling.
  * Once approved, you can send mail to **any recipient address** globally with much higher quotas and send rates (while *From*/*Sender* addresses must still be verified identities).

**4. Sending Interfaces, Testing & Deliverability Management**

* **Three Sending Methods:**
  * **Amazon SES Console:** Used for quick test emails and monitoring sending activity.
  * **SMTP Interface:** Integrates existing mail servers or SMTP-enabled applications using generated IAM SMTP credentials.
  * **Amazon SES API / API v2 (AWS CLI & SDK):** Programmatic HTTP(S) sending (e.g., `boto3.client('ses')` or `sesv2` `send_email`) ideal for high-volume and serverless Lambda workflows.
  * *Multi-Recipient Best Practice:* When sending a single call with multiple recipients (`To`, `CC`, `BCC`), if the call fails, the entire email is rejected for all recipients; AWS recommends **sending to one recipient at a time**.
* **Mailbox Simulator:**
  * Dedicated test addresses (`success@simulator.amazonses.com`, `bounce@simulator.amazonses.com`, `complaint@simulator.amazonses.com`) let developers test delivery, bounce, and complaint handlers safely without impacting real account metrics or quotas.
* **Configuration Sets, Event Destinations & Virtual Deliverability Manager (VDM):**
  * **Configuration Sets:** Groups of rules applied to email sending to publish granular events (*Sends, Deliveries, Opens, Clicks, Bounces, Complaints*) to **Event Destinations** such as **Amazon SNS**, **Amazon EventBridge**, **Amazon Data Firehose**, or **Amazon CloudWatch** (for bounce/complaint rate alarms).
  * **Account Suppression List:** Automatically suppresses future sends to hard-bounced addresses to protect reputation.
  * **Virtual Deliverability Manager (VDM):** Provides deliverability dashboards across ISPs, identities, and configuration sets, plus an **Advisor** that checks DKIM key strength and DNS records to maximize inbox placement.


### Week 12 Achievements:

* **Regarding Serverless Automation & Cost Optimization (Lab 22 & Lab 78):**
  * Reinforced practical infrastructure automation using AWS Lambda (Python), EventBridge Scheduler, EC2 Tags, and Slack Incoming Webhooks, understanding Cron vs Rate-based scheduling for production.
  * Solidified event-driven Serverless design across Lambda (Node.js & Python), S3 `ObjectCreated` triggers, and On-demand DynamoDB tables with strict ARN-scoped **IAM Inline Policies**.

* **Regarding Amazon Simple Email Service (Amazon SES):**
  * Understood SES architecture, sending/receiving capabilities, and why managed cloud email eliminates mail server and IP reputation overhead.
  * Distinguished **Email Address Identities** from **Domain Identities**, and learned how **Easy DKIM**, **SPF**, and **DMARC** safeguard sender reputation.
  * Mastered **Amazon SES Sandbox** limits, the **Production Access** request workflow, choosing between Console, SMTP, and SES API v2, and single-recipient sending best practices.
  * Learned safe testing via the **Mailbox Simulator**, real-time Bounce/Complaint monitoring via **Configuration Sets** & **Event Destinations**, and inbox optimization using **Virtual Deliverability Manager (VDM)**.

* **12-Week Internship Wrap-up:**
  * Audited the AWS account and **Billing Dashboard** to confirm complete teardown across all labs, and completed comprehensive bilingual Worklogs covering all 12 weeks from core AWS foundations (IAM, VPC, EC2, S3, RDS, Lightsail) to scaling, observability, hybrid networking (ALB/ASG, CloudWatch, Route 53), and serverless event-driven systems (DynamoDB, Lambda, SNS, SQS, SAM, Amazon SES).
