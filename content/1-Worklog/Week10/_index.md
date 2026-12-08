---
title: "Week 10 Worklog"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---


### Week 10 Objectives:

* Understand the overview of **Amazon DynamoDB** – a fully managed NoSQL database service delivering fast, predictable single-digit millisecond performance with seamless scalability.
* Master core DynamoDB concepts: **Table / Item / Attribute**, **Primary Keys** (simple Partition Key vs composite Partition Key + Sort Key), **Secondary Indexes** (Global Secondary Index - GSI up to 20 and Local Secondary Index - LSI up to 5), data types (Scalar, Document, Set), **Read Consistency** (Eventually vs Strongly Consistent Reads), and capacity modes (**On-Demand** vs **Provisioned**).
* Gain hands-on proficiency operating DynamoDB across all three interfaces: **AWS Management Console**, **AWS CloudShell (AWS CLI)**, and **AWS SDK for Python (Boto3)** (table creation, CRUD, `Query` vs `Scan`, bulk JSON loading, and creating/querying GSIs).
* Understand **Serverless** computing with **AWS Lambda** and apply it to cost optimization: automate scheduled **EC2 Start/Stop** operations via **Amazon EventBridge Scheduler** using resource tags (`environment_auto=true`) and send real-time status notifications to **Slack** via **Incoming Webhooks**.
* Build a complete event-driven **Serverless Bookstore** pipeline: trigger an **AWS Lambda (Node.js 24.x)** function from **Amazon S3** object-creation events to resize and optimize images, enforcing least-privilege **IAM Inline Policies** (`GetObject`, `DeleteObject`, `PutObject` scoped to exact bucket ARNs).
* Build an **AWS Lambda (Python 3.14)** function to write book records into an **Amazon DynamoDB** table (On-demand capacity mode), handling payloads from both API Gateway and Lambda Test Events.
* Perform complete resource clean-up across all three labs (DynamoDB tables, S3 buckets, Lambda functions, EventBridge Schedules, IAM Roles, EC2, VPC, and Slack App) to prevent unintended charges.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Learn the overview of **Amazon DynamoDB (Lab 60):** <br>&emsp; + Core components (Table, Item, Attribute), naming rules, and data types (Scalar, Document, Set) <br>&emsp; + Primary Keys (Partition Key vs Composite Primary Key) and Secondary Indexes (GSI vs LSI) <br>&emsp; + Read Consistency (Eventually vs Strongly Consistent) and Capacity Modes (On-Demand vs Provisioned) <br> - **Practice DynamoDB via AWS Management Console:** <br>&emsp; + Create IAM Access Key for CLI/SDK configuration <br>&emsp; + Create `Music` table (Partition key `Artist`, Sort key `SongTitle`) <br>&emsp; + Write, read, update, and `Query` items by primary key <br>&emsp; + Create Global Secondary Index `AlbumTitle-index` and query items via the GSI | 07/12/2026 | 07/12/2026 | <https://000060.awsfcaj.com/> <br> <https://000060.awsfcaj.com/1-introduce/> <br> <https://000060.awsfcaj.com/2-prerequiste/> <br> <https://000060.awsfcaj.com/2-prerequiste/2.1-useawsmanagementconsole/> |
| 3 | - **Practice DynamoDB via AWS CloudShell (AWS CLI):** <br>&emsp; + Create `Music` table (`aws dynamodb create-table`), verify `ACTIVE` status <br>&emsp; + Write items (`put-item`), perform strongly consistent reads (`get-item --consistent-read`), update (`update-item`), and query (`query`) <br>&emsp; + Create and query GSI `AlbumTitle-index` using `update-table` and `query --index-name` <br> - **Practice Python & Boto3 with DynamoDB:** <br>&emsp; + Configure AWS CLI and install `boto3` (distinguish `Client` vs `Resource`) <br>&emsp; + Write Python scripts for `Movies` table (`year` - N, `title` - S): create table, put/get/update/delete items (`Decimal`, `ConditionalCheckFailedException`) <br>&emsp; + Bulk-load `moviedata.json`, `Query` 1985 movies, and `Scan` 1950s movies with `ProjectionExpression` & `FilterExpression` <br>&emsp; + Delete `Movies` and `Music` tables to clean up Lab 60 | 08/12/2026 | 08/12/2026 | <https://000060.awsfcaj.com/2-prerequiste/2.2-useawscloudshell/> <br> <https://000060.awsfcaj.com/3-gettingstartedwithawssdk/> <br> <https://000060.awsfcaj.com/4-cleanupresource/> |
| 4 | - **Optimize EC2 Cost with AWS Lambda (Lab 22):** <br>&emsp; + Compare cost optimization approaches: scheduled Lambda start/stop for part-time servers vs Savings Plans for 24/7 workloads <br>&emsp; + **Preparation:** create VPC `lambda-lab`, Security Group `lambda-lab`, and EC2 `lambda-lab-instance` (Amazon Linux 2023) tagged `environment_auto=true` <br>&emsp; + Create Slack workspace `aws-lambda-labs`, channel `#notification`, and App `Lambda-Notifier` to obtain **Incoming Webhook URL** <br>&emsp; + Create IAM Role `dc-common-lambda-role` (`AmazonEC2FullAccess`, `CloudWatchFullAccessV2`) <br>&emsp; + Create Python 3.14 Lambda functions (`dc-common-lambda-auto-stop`, `dc-common-lambda-auto-start`) with `environment_auto=true` env var to filter tagged EC2 instances and post Slack alerts <br>&emsp; + Schedule execution with **Amazon EventBridge Scheduler** (9h/8h rate-based for lab testing vs Cron-based schedules in production) <br>&emsp; + Test start/stop events and clean up all Lab 22 resources | 09/12/2026 | 09/12/2026 | <https://000022.awsfcaj.com/> <br> <https://000022.awsfcaj.com/2-prerequiste/> <br> <https://000022.awsfcaj.com/3-createtagforinstance/> <br> <https://000022.awsfcaj.com/4-createroleforlambda/> <br> <https://000022.awsfcaj.com/5-createlambdafunction/> <br> <https://000022.awsfcaj.com/6-testingresults/> <br> <https://000022.awsfcaj.com/7-cleanup/> |
| 5 | - **Serverless Bookstore - Lambda & S3 Integration (Lab 78 Part 1):** <br>&emsp; + Review Serverless architecture on AWS (Lambda, DynamoDB, API Gateway, S3/Amplify) <br>&emsp; + Create `resize-image` Lambda function (**Node.js 24.x**), upload `function.zip`, configure env vars `WIDTH`, `HEIGHT`, `DES_BUCKET` <br>&emsp; + Create two S3 buckets: `book-image-stores-by-myself` (source) and `book-image-resize-stores-by-myself` (destination) <br>&emsp; + Attach S3 Trigger (`All object create events`) on source bucket to invoke `resize-image` <br>&emsp; + Create least-privilege Inline IAM Policy `LambdaResizeImageS3Policy` (`GetObject` & `DeleteObject` on source bucket, `PutObject` on destination bucket) <br>&emsp; + Upload test image to verify resizing and source cleanup; add public-read Bucket Policy on destination bucket | 10/12/2026 | 10/12/2026 | <https://000078.awsfcaj.com/> <br> <https://000078.awsfcaj.com/1-introduce/> <br> <https://000078.awsfcaj.com/2-resize-image-function/> |
| 6 | - **Serverless Bookstore - Writing Data to DynamoDB via Lambda (Lab 78 Part 2):** <br>&emsp; + Create DynamoDB table `Books` (Partition key `id`, DynamoDB Standard, **On-demand** capacity mode) <br>&emsp; + Create `book_create` Lambda function (**Python 3.14**) parsing JSON payloads from either API Gateway or Test Events and executing `table.put_item` <br>&emsp; + Attach `AmazonDynamoDBFullAccess` policy to the function's IAM Role <br>&emsp; + Test with event `Test_1` (`Java Programming` sample item) and verify persisted data in `Books` <br> - **Clean up Lab 78 resources:** delete `Books` table, Empty & Delete both S3 buckets, delete `resize-image` and `book_create` Lambda functions <br> - Summarize week 10 knowledge and write the worklog | 11/12/2026 | 11/12/2026 | <https://000078.awsfcaj.com/3-write-data-to-dynaomodb/> <br> <https://000078.awsfcaj.com/4-cleanup/> |


### Practice and learning details:

#### Lab 60: Work with Amazon DynamoDB

**1. Amazon DynamoDB Overview**

* **Amazon DynamoDB** is a fully managed NoSQL database service offering fast, predictable performance and seamless horizontal scaling without hardware provisioning, replication setup, patching, or cluster management.
* Provides encryption at rest, on-demand backups, Point-in-Time Recovery (PITR up to 35 days), and **Time to Live (TTL)** for automatic expiration and removal of stale items to reduce storage costs.
* **Core Components:**
  * **Table:** A collection of items.
  * **Item:** A group of attributes uniquely identifiable among other items (similar to a row/record); tables have no item count limit.
  * **Attribute:** A fundamental data element (similar to a column); items in the same table can have flexible schemas.
* **Primary Keys:**
  * **Partition Key (Simple Primary Key):** A single attribute hashed internally to determine physical partition placement. No two items can share the same partition key value.
  * **Composite Primary Key (Partition Key + Sort Key):** Uses the partition key to locate the partition and sorts items sharing that partition key by sort key value. Multiple items can share a partition key as long as their sort keys differ.
* **Secondary Indexes:**
  * Enable fast, cost-effective `Query` access patterns on alternate attributes instead of expensive full-table `Scan` operations.
  * **Global Secondary Index (GSI):** Uses a partition key and optional sort key different from the base table's (default limit: 20 GSIs per table).
  * **Local Secondary Index (LSI):** Shares the base table's partition key with a different sort key (limit: 5 LSIs per table).
* **Naming Rules & Data Types:**
  * Table/index names must be 3–255 UTF-8 case-sensitive characters (`a-z`, `A-Z`, `0-9`, `_`, `-`, `.`).
  * Data type categories: **Scalar** (Number, String, Binary, Boolean, Null), **Document** (List, Map), and **Set** (String Set, Number Set, Binary Set).
* **Read Consistency & Read/Write Capacity Modes:**
  * **Eventually Consistent Reads (default):** Fast and cost-efficient, though responses may briefly return stale data right after a write.
  * **Strongly Consistent Reads:** Guarantees the most up-to-date data after all successful writes, at double the RCU cost and higher latency; **not supported on GSIs**.
  * **On-Demand Mode:** Pay-per-request pricing suited for unknown or unpredictable workloads without capacity planning.
  * **Provisioned Mode:** Specify required RCUs and WCUs per second (with optional Auto Scaling or Reserved Capacity for predictable, steady workloads).

**2. Managing DynamoDB via AWS Console and AWS CloudShell**

* **Create IAM Access Key:** Generated an access key pair and downloaded the `.csv` file for CLI and SDK authentication.
* **AWS Management Console:**
  * Created the `Music` table with Partition Key `Artist` and Sort Key `SongTitle` using default settings.
  * Inserted sample items (`No One You Know - Call Me Today`, `Acme Band - Happy Day`, `Acme Band - PartiQL Rocks`) with attributes `AlbumTitle` and `Awards`.
  * Ran `Query` operations by primary key, updated `AlbumTitle` via Explore Items, created GSI `AlbumTitle-index` (partition key `AlbumTitle`), and queried by `AlbumTitle = Somewhat Famous`.
* **AWS CloudShell (AWS CLI):**
  * Created `Music` via `aws dynamodb create-table` (`ReadCapacityUnits=10`, `WriteCapacityUnits=5`) and checked `TableStatus: ACTIVE` via `describe-table`.
  * Executed `put-item` for 4 items, `get-item --consistent-read` for strongly consistent reads, `update-item` (`SET AlbumTitle = :newval`, `--return-values ALL_NEW`), and `query` (`--key-condition-expression`).
  * Added GSI `AlbumTitle-index` via `update-table --global-secondary-index-updates` and queried it with `aws dynamodb query --table-name Music --index-name AlbumTitle-index`.

**3. AWS SDK for Python (Boto3) with DynamoDB**

* Installed Python and `boto3`, configured credentials via `aws configure`.
* Distinguished **Boto3 Client** (low-level 1:1 mapping to AWS service APIs shared with `botocore`) from **Boto3 Resource** (higher-level object-oriented abstraction).
* **Implemented Python CRUD & Query Scripts on `Movies` (`year` - N, `title` - S):**
  * `MoviesCreateTable.py`: created `Movies` table with 10 RCUs/WCUs.
  * `MoviesItemOps01.py` – `04.py`: practiced `put_item`, `get_item` (`ClientError` handling), `update_item` (nested updates on `info.rating`, `info.plot`, `info.actors` using `Decimal` and `UPDATED_NEW`), and `delete_item` (`ConditionalCheckFailedException` handling).
  * `MoviesLoadData.py`: parsed `moviedata.json` (`parse_float=Decimal`) to batch-populate the `Movies` table.
  * `MoviesQuery01.py`: retrieved all 1985 movies via `Key('year').eq(1985)`.
  * `MoviesScan.py`: paginated across ~5,000 items using `LastEvaluatedKey`/`ExclusiveStartKey`, filtered 1950–1959 films with `FilterExpression`, and projected `#yr, title, info.rating` via `ProjectionExpression`.
  * `MoviesDeleteTable.py`: deleted `Movies` and removed `Music` via Console/CloudShell to finish cleanup.


#### Lab 22: Optimizing EC2 Costs with AWS Lambda

**1. Cost Optimization Architecture**

* Development, testing, and internal servers often only need to run during business hours; running them 24/7 wastes compute budget (whereas steady 24/7 workloads are best optimized with **Savings Plans**).
* This lab uses **Amazon EventBridge Scheduler** to trigger two **AWS Lambda (Python 3.14)** functions that filter EC2 instances by tag (`environment_auto: true`), invoke `stop()` or `start()`, and post status updates to a **Slack** channel via **Incoming Webhooks**.

**2. Infrastructure & Slack Webhook Preparation**

* **Network & EC2 Setup:**
  * Created VPC `lambda-lab` via *VPC and more*, enabled **auto-assign public IPv4 address** on the public subnet, and created Security Group `lambda-lab`.
  * Launched `lambda-lab-instance` (Amazon Linux 2023, key pair `lambda-lab-key`) and tagged it `environment_auto = true`.
* **Slack Webhook Configuration:**
  * Created Slack workspace `aws-lambda-labs` with public channel `#notification`.
  * Created Slack App `Lambda-Notifier`, enabled **Incoming Webhooks**, authorized posting to `#notification`, and saved the generated Webhook URL (`https://hooks.slack.com/services/...`).

**3. IAM Role, Lambda Functions, and EventBridge Scheduler**

* **IAM Role (`dc-common-lambda-role`):**
  * Trusted entity: `Lambda`, attached `AmazonEC2FullAccess` and `CloudWatchFullAccessV2`.
* **Lambda Functions (Python 3.14, `x86_64`, role `dc-common-lambda-role`):**
  * Configured environment variable `environment_auto = true`.
  * **`dc-common-lambda-auto-stop`:** Uses `boto3.resource('ec2')` to filter instances tagged `environment_auto=true`, calls `instances.stop()`, extracts `InstanceId`s from `StoppingInstances`, and sends a JSON POST request to Slack via `urllib3.PoolManager()`.
  * **`dc-common-lambda-auto-start`:** Mirrors the stop function, calling `instances.start()` and reporting `StartingInstances` to Slack.
* **EventBridge Scheduler Configuration:**
  * Created two recurring Rate-based schedules (`Flexible time window: Off`): `dc-common-lambda-auto-stop` (every 9 hours) and `dc-common-lambda-auto-start` (every 8 hours).
  * *Production note:* Staggered rate-based intervals help verify functionality during a short lab; in production, organizations use **Cron-based schedules** (e.g., start at 08:00 AM and stop at 06:00 PM Monday–Friday).
* **Testing & Cleanup:**
  * Executed `instance-stop` and `instance-start` test events in Lambda Console, confirming EC2 state transitions (`Stopped`/`Running`) and Slack notifications in `#notification`.
  * Cleaned up in order: Lambda functions → EventBridge Schedules → IAM Role `dc-common-lambda-role` → Terminate EC2 instance → Delete VPC `lambda-lab` → Delete Slack App `Lambda-Notifier`.


#### Lab 78: Serverless Bookstore – Interaction between Lambda, S3, and DynamoDB

**1. Serverless Computing Overview**

* **Serverless** removes infrastructure management overhead (OS patching, capacity planning, server scaling) with pay-per-use billing.
* A typical AWS Serverless web stack pairs **AWS Lambda** (compute, 128 MB–10 GB RAM, up to 15-minute execution timeout), **Amazon DynamoDB** (NoSQL storage), **Amazon API Gateway** (HTTP API routing), and **Amazon S3 / AWS Amplify** (static frontend hosting).

**2. Automated Image Processing & Optimization (Lambda + S3)**

* **Create Lambda Function (`resize-image`):**
  * Runtime: **Node.js 24.x**; uploaded `function.zip` deployment package.
  * Configured environment variables: `WIDTH` (`200px`), `HEIGHT` (`280px`), and `DES_BUCKET` (`book-image-resize-stores-by-myself`).
* **Create S3 Buckets & Trigger:**
  * Created source bucket `book-image-stores-by-myself` and destination bucket `book-image-resize-stores-by-myself` (unblocked public access for lab verification).
  * Configured an **S3 Trigger** (`All object create events`) on the source bucket to invoke `resize-image`.
* **Least-Privilege IAM Inline Policy (`LambdaResizeImageS3Policy`):**
  * Attached an inline policy to `resize-image`'s execution role scoped to specific bucket ARNs:
    * `s3:GetObject` and `s3:DeleteObject` on `arn:aws:s3:::book-image-stores-by-myself/*`.
    * `s3:PutObject` on `arn:aws:s3:::book-image-resize-stores-by-myself/*`.
* **Testing & Public Read Policy:**
  * Uploaded a test image to the source bucket; verified the original file was automatically deleted after Lambda wrote the resized image to `book-image-resize-stores-by-myself`.
  * Added a Bucket Policy allowing `s3:GetObject` for `Principal: *` on the destination bucket so the resized image Object URL loads without `Access Denied`.

**3. Writing Data to Amazon DynamoDB via AWS Lambda**

* **Create DynamoDB Table (`Books`):**
  * Partition key: `id`, Table class: **DynamoDB Standard**, Capacity mode: **On-demand** (suited for irregular or unpredictable workloads).
* **Create Lambda Function (`book_create`):**
  * Runtime: **Python 3.14** (`x86_64`), using `boto3.resource("dynamodb")` against the `Books` table.
  * Implemented `lambda_handler` to parse `event.get("body")` whether passed as a JSON string (API Gateway) or dict (Test Event), execute `table.put_item(Item=book_item)`, and return structured `200`/`400` JSON responses.
  * Attached `AmazonDynamoDBFullAccess` to `book_create`'s IAM Role.
* **Testing & Cleanup:**
  * Ran test event `Test_1` with sample book metadata (`id: "1"`, `name: "Java Programming"`, `author`, `category`, `price`, `description`, `image`) and verified the new item in DynamoDB **Explore table items**.
  * Cleaned up Lab 78: deleted `Books` table, emptied and deleted both S3 buckets, and deleted `resize-image` and `book_create` Lambda functions.


### Week 10 Achievements:

* **Regarding Amazon DynamoDB:**
  * Mastered DynamoDB's NoSQL data model (Table, Item, Attribute) and primary key design (simple Partition Key vs Composite Primary Key).
  * Understood the performance and cost trade-offs between `Query` and `Scan`, GSI vs LSI, Eventually vs Strongly Consistent Reads, and On-Demand vs Provisioned capacity modes.
  * Practiced full CRUD, index creation, and querying across AWS Management Console, AWS CloudShell (CLI), and Python **Boto3** scripts.

* **Regarding EC2 Cost Optimization with Lambda & EventBridge:**
  * Learned how to build an automated start/stop scheduler using EventBridge Scheduler, Lambda (Python), and EC2 tags to eliminate idle non-production server costs.
  * Integrated serverless operational alerts with **Slack Incoming Webhooks**.

* **Regarding Serverless Event-Driven Applications (Lambda + S3 + DynamoDB):**
  * Built an automated S3-triggered image resizing workflow using Node.js Lambda and enforced least-privilege **IAM Inline Policies** scoped to exact S3 bucket ARNs.
  * Built a Python Lambda function writing structured JSON items into an On-demand DynamoDB table and completed full cleanup across all three workshops.
