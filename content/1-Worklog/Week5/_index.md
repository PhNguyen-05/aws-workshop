---
title: "Week 5 Worklog"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---


### Week 5 Objectives:

* Become familiar with and master AWS CloudShell: a fully managed browser-based command-line environment to interact with AWS resources via AWS CLI without installing or configuring software locally.
* Deeply understand the object storage service Amazon Simple Storage Service (Amazon S3): S3 Bucket vs S3 Object concepts, storage classes, and high durability and availability (11 9's - 99.999999999%).
* Practice object storage and deploy Static Website Hosting on Amazon S3; manage access control through Block Public Access, Bucket Policies, and Access Control Lists (ACLs).
* Optimize static website performance, decrease latency, and enhance security by integrating Amazon CloudFront (CDN) with global Points of Presence (PoPs), keeping the S3 bucket private.
* Master advanced S3 data management features: S3 Bucket Versioning (change tracking and object recovery), moving objects between buckets (Move objects), and Cross-Region Replication (CRR) aligned with the Reliability pillar of the AWS Well-Architected Framework.
* Understand the core concepts of the managed relational database service Amazon Relational Database Service (Amazon RDS): supported database engines, storage options (`gp3` vs `io1`), Multi-AZ high availability deployments, Read Replicas, and data security/encryption using AWS KMS and SSL/TLS.
* Build a complete multi-tier network infrastructure: a multi-AZ VPC, dedicated public and private subnets, separate Security Groups for Web/App and Database tiers, and a DB Subnet Group.
* Provision an Amazon RDS MySQL database (Multi-AZ Production deployment) and deploy a full-stack Node.js CRUD application on an EC2 instance connected to RDS using MySQL client and PM2 process manager.
* Practice database backup and disaster recovery on RDS: monitor Automated Backups, take manual DB Snapshots, and restore a snapshot into a new independent database instance (`fcaj-2`).
* Master the systematic resource clean-up sequence across Compute, Database, and Network tiers to eliminate unnecessary costs.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Learn the overview of and practice **AWS CloudShell (Lab 49):** <br>&emsp; + Concepts of browser-based command-line environment, pre-installed tools, 1 GB persistent storage at `$HOME` <br>&emsp; + Create a CloudShell environment in the AWS Management Console <br>&emsp; + Practice basic Linux commands: `pwd`, `ls -la` (`rwx` permissions), `mkdir`, `cd`, `touch`, `vi`, `cat` <br>&emsp; + Use AWS CLI: `aws --version`, list S3 buckets (`aws s3 ls`), list EC2 instances (`aws ec2 describe-instances`) <br>&emsp; + Upload and download files between CloudShell and the local machine <br>&emsp; + Clean up CloudShell resources (Action -> Delete) <br> - Learn the overview of **Amazon S3 (Lab 57):** <br>&emsp; + Object storage concepts, 11 9's durability (99.999999999%), virtually unlimited scalability <br>&emsp; + Compare S3 Bucket and S3 Object, URL structures, and permission models <br>&emsp; + Storage classes (S3 Standard, Intelligent-Tiering, Standard-IA, Glacier, Glacier Deep Archive) | 02/11/2026 | 02/11/2026 | <https://000049.awsfcaj.com/> <br> <https://000049.awsfcaj.com/1-createcloudshell/> <br> <https://000049.awsfcaj.com/2-basicfeature/> <br> <https://000049.awsfcaj.com/3-useawscli/> <br> <https://000049.awsfcaj.com/4-cleanup/> <br> <https://000057.awsfcaj.com/> <br> <https://000057.awsfcaj.com/1-introduce/> |
| 3 | - **Practice Amazon S3 - Storage and Static Website Hosting (Lab 57):** <br>&emsp; + Create an S3 Bucket with a globally unique name in the Singapore region (`ap-southeast-1`), with default secure settings (Block Public Access, SSE-S3 encryption) <br>&emsp; + Download sample travel website source code, extract it, and upload all files to the S3 Bucket <br>&emsp; + Enable the **Static website hosting** feature, configure index document (`index.html`), and record the S3 website endpoint URL <br>&emsp; + Turn off **Block Public Access** settings for public web hosting <br>&emsp; + Change Object Ownership to **Bucket owner preferred** with ACLs enabled <br>&emsp; + Make website objects publicly readable using ACL (`Make public using ACL`) or Bucket Policy <br>&emsp; + Test the website via the S3 website endpoint and measure initial page load latency (~136 ms) | 03/11/2026 | 03/11/2026 | <https://000057.awsfcaj.com/2-prerequiste/> <br> <https://000057.awsfcaj.com/3-staticwebsite/> <br> <https://000057.awsfcaj.com/4-blockpublicaccess/> <br> <https://000057.awsfcaj.com/5-publicobject/> <br> <https://000057.awsfcaj.com/6-testwebsite/> |
| 4 | - **Practice Advanced S3 Management & Acceleration with CloudFront (Lab 57 continued):** <br>&emsp; + Re-enable **Block all public access** on the S3 Bucket to enforce security and block direct public access <br>&emsp; + Create a **CloudFront Distribution** with S3 Bucket as Origin, configure Default root object as `index.html` <br>&emsp; + Update S3 Bucket Policy to allow CloudFront Service Principal to distribute bucket content <br>&emsp; + Verify website access via CloudFront Domain Name and observe latency reduction (down to ~10 ms) via local PoP in Ho Chi Minh City (`SGN50-P2`) or Hanoi <br>&emsp; + Enable **Bucket Versioning**, modify `index.html` and upload the new version; disable CloudFront caching to view immediate updates; delete the latest version to restore the previous version <br>&emsp; + Practice moving objects (**Move objects**) to a new bucket within the same account <br>&emsp; + Configure **Cross-Region Replication (CRR)** from Singapore (`ap-southeast-1`) to N. Virginia (`us-east-1`) aligned with the Reliability pillar of the AWS Well-Architected Framework <br>&emsp; + Clean up Lab 57 resources: Empty bucket, Delete bucket, Disable & Delete CloudFront distribution, review S3 Best Practices & Troubleshooting | 04/11/2026 | 04/11/2026 | <https://000057.awsfcaj.com/7-cloudfront/> <br> <https://000057.awsfcaj.com/8-versioning/> <br> <https://000057.awsfcaj.com/9-moveobject/> <br> <https://000057.awsfcaj.com/10-s3ccr/> <br> <https://000057.awsfcaj.com/11-cleanup/> <br> <https://000057.awsfcaj.com/12-notes/> |
| 5 | - **Learn the overview of Amazon RDS (Lab 5):** <br>&emsp; + Concepts of Managed Relational Database Service (OLTP), comparison with self-managed databases on EC2 <br>&emsp; + Supported DB engines (Aurora, MySQL, MariaDB, PostgreSQL, Oracle, SQL Server) <br>&emsp; + Storage options: `gp3`/`gp2` vs `io1`/`io2`; Multi-AZ synchronous replication and Read Replicas; security and encryption with KMS <br> - **Prepare network infrastructure for RDS:** <br>&emsp; + Create VPC `rds-vpc` (`10.0.0.0/16`, 2 AZs, 2 public subnets, 2 private subnets) <br>&emsp; + Enable auto-assign public IPv4 for public subnets <br>&emsp; + Create Security Group `ec2-sg` (ports 22, 80, 443, 5000) and `rds-sg` (port 3306 restricted to `ec2-sg` source) <br>&emsp; + Create DB Subnet Group `rds-subnet-group` containing subnets in 2 AZs <br> - **Create Amazon RDS MySQL Database:** <br>&emsp; + Create DB instance `db-instance` using Full configuration, Production template, Multi-AZ deployment (2 instances) <br>&emsp; + Configure instance class `db.m5.large`, storage gp3 20 GiB, master username `admin`, initial database `fcaj`, disable Public access | 05/11/2026 | 05/11/2026 | <https://000005.awsfcaj.com/> <br> <https://000005.awsfcaj.com/1-introduce/> <br> <https://000005.awsfcaj.com/2-prerequiste/> <br> <https://000005.awsfcaj.com/3-create-rds/> |
| 6 | - **Launch EC2 and deploy application connected to RDS (Lab 5 continued):** <br>&emsp; + Launch `ec2-instance` (Amazon Linux 2023, t3.micro) in public subnet, attach `ec2-sg`, connect via SSH (MobaXterm) <br>&emsp; + Install Git and MariaDB client on EC2; connect to RDS endpoint via MySQL CLI <br>&emsp; + Create `user` table and insert sample user data (UFC fighters list) <br>&emsp; + Clone Node.js CRUD application from GitHub repo `000006-EC2`, configure database environment variables in `.env` <br>&emsp; + Run automated deployment script to install NVM, Node.js LTS, dependencies, and process manager PM2 <br>&emsp; + Start app on port 5000 with PM2, test CRUD operations from browser via EC2 public IP <br> - **Practice RDS Backup and Restore:** <br>&emsp; + Verify Automated Backups configuration, create manual DB Snapshot <br>&emsp; + Restore database from snapshot into a new DB instance `fcaj-2`, verify independent endpoint <br> - **Clean up resources:** Terminate EC2 instance, delete RDS `db-instance` (disable deletion protection) and `fcaj-2`, delete DB Subnet Group, Internet Gateway, VPC `rds-vpc` <br> - Summarize week 5 knowledge and complete the worklog | 06/11/2026 | 06/11/2026 | <https://000005.awsfcaj.com/4-create-ec2/> <br> <https://000005.awsfcaj.com/5-deploy-app/> <br> <https://000005.awsfcaj.com/6-backup/> <br> <https://000005.awsfcaj.com/7-cleanup/> |


### Practice and learning details:

#### Lab 49: Getting Started with AWS CloudShell

**1. AWS CloudShell overview**

* AWS CloudShell is a fully managed browser-based command-line environment that allows instant access to the AWS CLI and developer tools without installing software on the local machine.
* A secure terminal session is launched directly from the AWS Management Console with one click, inheriting all access permissions from the currently signed-in IAM User or IAM Role.
* CloudShell comes pre-installed with essential developer utilities: AWS CLI, AWS SDKs, Python, Node.js, Bash, Git, and popular package managers.
* Provides 1 GB of persistent storage in the `$HOME` directory per AWS Region, preserving scripts, configuration files, and data between sessions.
* Extremely useful for lab tutorials, quick AWS API tests, automation scripts, and administration tasks without requiring local development environment configuration.

**2. Create a CloudShell environment**

* Sign in to the AWS Management Console.
* Open CloudShell using the top navigation bar icon or by searching for **CloudShell**.
* Select the preferred AWS Region (e.g., `Open us-west-1 environment`). A web-based Linux shell is provisioned and ready for use in seconds.

**3. Basic Linux and CloudShell commands**

* Print working directory: `pwd`.
* List files and folders with detailed permissions: `ls -la`.
  * Permissions format `rwx`: read (`r`), write (`w`), execute (`x`) broken down into three sets: owner user, owner group, and others.
* Directory and file creation and editing:
  * Create folder: `mkdir project` and navigate into it: `cd project`.
  * Create file: `touch test.txt`.
  * Edit file using vi editor: `vi test.txt` (press `i` to enter insert mode, type content, press `Esc` then `:wq` to save and quit).
  * Display file contents: `cat test.txt`.

**4. Using AWS CLI and file transfer in CloudShell**

* Verify the pre-installed AWS CLI version: `aws --version`.
* Execute common AWS management commands:
  * List all S3 buckets in the account: `aws s3 ls`.
  * Describe EC2 instances in the region: `aws ec2 describe-instances`.
* Upload files from local computer to CloudShell:
  * Click **Actions** -> **Upload file**, select local file; file is saved into the current working directory.
* Download files from CloudShell to local computer:
  * Click **Actions** -> **Download file**, enter the file path/name to download to local storage.

**5. Clean up CloudShell resources**

* In the CloudShell menu, click **Actions** -> **Delete**.
* Confirm deletion to reset the environment storage when the lab is completed.


#### Lab 57: Getting Started with Amazon S3 (Start With Amazon S3)

**1. Amazon S3 overview**

* Amazon Simple Storage Service (Amazon S3) is an industry-leading object storage service designed for virtually unlimited scalability, data availability, security, and performance.
* Engineered for **99.999999999% (11 9's)** of durability, safeguarding data for millions of organizations worldwide.
* **Understanding S3 Buckets vs Objects:**
  * **S3 Bucket:** The top-level container holding stored objects. Bucket names must be **globally unique** across all AWS accounts worldwide; reside in a specific AWS Region; default limit of 100 buckets per account. Buckets manage versioning, encryption, access policies, logging, and lifecycle configurations.
  * **S3 Object:** The actual files stored inside buckets (HTML, images, videos, documents, backups). An object consists of object data (0 bytes to 5 TB), metadata (key-value pairs), key name (unique path identifier within the bucket), and version ID.
* **Storage Classes:**
  * **S3 Standard:** General-purpose storage for frequently accessed data with low latency and high throughput.
  * **S3 Intelligent-Tiering:** Automatically optimizes costs by moving data between access tiers based on changing access patterns without performance impact.
  * **S3 Standard-IA:** Designed for infrequently accessed data requiring rapid access when requested.
  * **S3 Glacier Flexible Archive / Glacier Deep Archive:** Extremely low-cost storage for long-term data archiving with retrieval times ranging from minutes to hours.

**2. Preparation and S3 Bucket creation**

* Access the Amazon S3 Console and select **Create bucket**.
* Select the Singapore region (`ap-southeast-1`), specify a globally unique bucket name following standard conventions (e.g., `aws-first-cloud-ai-journey-xxxx`).
* Set Object Ownership to **ACLs disabled (recommended)** as the secure default.
* Leave **Block Public Access** settings fully enabled (all four checkmarks active) adhering to AWS security best practices.
* Enable default server-side encryption with SSE-S3.

**3. Upload data and configure Static Website Hosting**

* Download the sample travel website source code package (`S3-Website-main`), unpack it, and upload all files and folders to the created S3 bucket.
* Configure Static Website Hosting:
  * In bucket **Properties**, scroll to **Static website hosting** and click **Edit**.
  * Choose **Enable**, select **Host a static website**, set Index document to `index.html` (and optional Error document `error.html`).
  * Save settings and obtain the **Bucket website endpoint** URL in format: `http://<bucket-name>.s3-website-<region>.amazonaws.com`.
  * *Note:* Initial access to this endpoint results in a `403 Forbidden` error because public access remains blocked.

**4. Configure public access for the static website**

* **Disable Block Public Access:**
  * In the **Permissions** tab, under **Block public access (bucket settings)**, click **Edit**, uncheck all boxes, and confirm changes.
* **Enable ACLs:**
  * Under **Object Ownership**, change from *Bucket owner enforced* to **Bucket owner preferred** with **ACLs enabled**.
* **Make objects publicly accessible:**
  * Select all website files in the **Objects** tab, click **Actions** -> **Make public using ACL** and confirm.
  * Alternatively, a JSON **Bucket Policy** can be applied to grant `s3:GetObject` to `*` for all objects (`arn:aws:s3:::bucket-name/*`).
* Verification: Reload the S3 website endpoint in a browser to view the travel website. Inspect network performance via Developer Tools: initial page load response time is approximately 136 ms.

**5. Accelerate and secure Static Websites with Amazon CloudFront**

* Disadvantages of direct S3 public hosting: No default HTTPS encryption, the S3 bucket is directly exposed to the public Internet, and latency depends heavily on user geographical distance to Singapore.
* **Deploy CloudFront Distribution:**
  * **Re-enable Block all public access** on the S3 Bucket to prevent any direct Internet access to the bucket.
  * Open the **Amazon CloudFront** console and click **Create distribution**.
  * Set the Origin to the S3 bucket.
  * Configure Default root object as `index.html`.
  * Copy the CloudFront-generated Bucket Policy and paste it into the S3 bucket's **Permissions** -> **Bucket policy**, granting the CloudFront Service Principal secure access.
* **Performance verification:**
  * Access the website via the HTTPS-enabled **Distribution domain name**.
  * Verify in Developer Tools Network tab: page load latency drops significantly to approximately **10 ms**.
  * Response header `x-amz-cf-pop` shows content is served directly from the nearest Edge Location / Point of Presence (e.g., `SGN50-P2` in Ho Chi Minh City or Hanoi PoP).

**6. Advanced management: Versioning, Move Objects, and Cross-Region Replication (CRR)**

* **S3 Bucket Versioning:**
  * In bucket **Properties**, enable **Bucket Versioning**.
  * Edit `index.html` locally (changing title to *"HỌC CLOUD AI VUI BIẾT BAO <3"*), then re-upload to the bucket.
  * Enable **Show versions** in the S3 console to see both versions with unique Version IDs.
  * Disable CloudFront behavior caching (set Cache policy to `CachingDisabled`) to observe changes immediately.
  * Restore the previous version by permanently deleting the latest version object; the original website content is immediately restored.
* **Move Objects:**
  * Create a new bucket in the same region: `aws-first-cloud-ai-journey-xxxx-move`.
  * Use **Calculate total size** to inspect object statistics (182 objects, ~21.2 MB).
  * Use the S3 console **Move** action to transfer all objects to the destination bucket securely and conveniently.
* **Cross-Region Replication (CRR):**
  * Configured according to the Reliability pillar of the AWS Well-Architected Framework for disaster recovery and geographic redundancy.
  * Target region chosen: N. Virginia (`us-east-1`) for cost optimization (S3 storage is ~2.05 USD/TB/month cheaper than Singapore).
  * Create destination bucket `aws-first-cloud-ai-journey-xxxx-cross` in `us-east-1` with Versioning enabled.
  * In the primary bucket (Singapore), create replication rule `PrimaryToSecondary` applying to all objects with an appropriate IAM role.
  * Upload a new image to the primary bucket; verify that it automatically replicates asynchronously to the N. Virginia bucket within minutes.

**7. Clean up and Best Practices for S3**

* Resource cleanup: Empty all objects from each bucket first, then delete the buckets; Disable the CloudFront distribution and wait for status to complete, then delete the distribution.
* Key Best Practices:
  * In production, **always keep Block Public Access enabled**; never expose buckets directly to the public Internet.
  * Use CloudFront with **Origin Access Control (OAC)** instead of public buckets or legacy OAI.
  * Configure S3 Lifecycle Policies to automatically expire old versions (`NoncurrentVersionExpiration`) to prevent unbounded storage costs when versioning is active.


#### Lab 5: Getting Started with Amazon RDS (Get Started with Amazon RDS)

**1. Amazon RDS overview**

* Amazon Relational Database Service (Amazon RDS) is a managed web service that simplifies the setup, operation, and scaling of relational databases in the cloud.
* Designed primarily for online transaction processing (**OLTP**), delivering high throughput, low latency, and ACID compliance.
* **Managed RDS vs Self-managed DB on EC2:**
  * *EC2 Self-managed:* Full OS root access and administrative control, but requires managing backups, OS patches, replication, and scaling manually.
  * *Amazon RDS:* AWS manages provisioning, OS maintenance, automated backups, security patching, and automatic failure detection/failover. Users do not have root access to the underlying OS (with the exception of Amazon RDS Custom).
* **Supported Database Engines:** Amazon Aurora, MySQL, MariaDB, PostgreSQL, Oracle, Microsoft SQL Server.
* **Storage Options:**
  * General Purpose SSD (`gp3`/`gp2`): Cost-effective baseline performance for most database workloads.
  * Provisioned IOPS SSD (`io1`/`io2`): High-performance I/O for mission-critical, high-traffic applications.
* **High Availability & Disaster Recovery:**
  * **Multi-AZ Deployments:** Provisions a synchronous standby replica in a distinct Availability Zone. In case of primary database failure, RDS performs automatic failover within 60-120 seconds with zero data loss and without changing the application endpoint.
  * **Read Replicas:** Asynchronous replication to offload intensive read traffic across multiple instances.
* **Security & Encryption:** Storage encryption at rest via AWS KMS (covering instances, backups, snapshots, and replicas); SSL/TLS encryption in transit; network isolation through Amazon VPC and Security Groups.

**2. Networking prerequisites for RDS**

* **Create VPC (`rds-vpc`):**
  * CIDR block: `10.0.0.0/16`.
  * Configured across 2 Availability Zones.
  * 2 Public Subnets (one per AZ) and 2 Private Subnets (one per AZ) for high availability architecture.
  * Enable *Auto-assign public IPv4 address* on public subnets for external reachability of compute instances.
* **Create Security Groups:**
  * `ec2-sg` (for EC2 Instances): Inbound rules for SSH (port 22 from My IP), HTTP (port 80), HTTPS (port 443), and Custom TCP (port 5000 for the Node.js application).
  * `rds-sg` (for RDS Instances): Inbound rule for MySQL/Aurora (port 3306) with source set strictly to `ec2-sg`. This implements defense-in-depth, allowing only authorized application servers to connect to the database.
* **Create DB Subnet Group (`rds-subnet-group`):**
  * Designates subnets across at least 2 Availability Zones within the VPC. This is a mandatory prerequisite for enabling Multi-AZ deployments.

**3. Create Amazon RDS MySQL Database**

* In the RDS console, select **Create database** with **Full configuration**.
* Engine: **MySQL**.
* Deployment template: **Production**, selecting **Multi-AZ DB instance deployment** (2 instances for high availability and automated failover).
* Settings and Credentials:
  * DB instance identifier: `db-instance`.
  * Master username: `admin`.
  * Master password: Secure password (`Aa12345#`).
* Hardware specifications:
  * DB instance class: `db.m5.large`.
  * Storage: General Purpose SSD (`gp3`), 20 GiB allocated storage.
* Network and Connectivity:
  * Attach to `rds-vpc` and `rds-subnet-group`.
  * **Public access: No** (private network isolation).
  * Security group: `rds-sg`.
  * Initial database name: `fcaj`.
* Once provisioned, note the connection **Endpoint** and Port (3306) under *Connectivity & security*. Review *Logs & events* and *Maintenance & backups* tabs for monitoring and lifecycle maintenance windows.

**4. Launch EC2 instance and connect to RDS**

* **Launch EC2 Instance:**
  * Launch `ec2-instance` running Amazon Linux 2023 AMI on a `t3.micro` instance type.
  * Create and download key pair `kp-linux.pem`.
  * Deploy into a Public Subnet of `rds-vpc`, enable Auto-assign Public IP, and attach `ec2-sg`.
  * Connect via SSH using MobaXterm or standard SSH terminal client.
* **Install client tools and initialize database:**
  * Update system packages: `sudo dnf update -y`.
  * Install Git and MariaDB client: `sudo dnf install git mariadb105 -y`.
  * Connect to RDS from EC2 CLI:
    ```bash
    mysql -h [RDS-ENDPOINT] -P 3306 -u admin -p
    ```
  * Confirm database `fcaj` (`SHOW DATABASES;`), switch context: `USE fcaj;`.
  * Create `user` table (id, first_name, last_name, email, phone, comments, status) and populate sample data for 18 UFC fighters.

**5. Deploy Node.js CRUD Application with PM2**

* Clone application repository from GitHub:
  ```bash
  git clone https://github.com/thienluhoan/000006-EC2.git
  cd 000006-EC2
  ```
* Configure `.env` environment variables with RDS connection parameters:
  ```ini
  DB_HOST='[RDS-ENDPOINT]'
  DB_NAME='fcaj'
  DB_USER='admin'
  DB_PASS='Aa12345#'
  ```
* Create and run automated deployment script `script.sh`:
  * Installs NVM (Node Version Manager) and Node.js LTS.
  * Installs process manager **PM2** globally (`npm install pm2 -g`).
  * Installs application dependencies (`express`, `dotenv`, `express-handlebars`, `body-parser`, `mysql`, `nodemon`).
  * Configures PM2 systemd startup for automatic restart on instance boot.
* Start application:
  ```bash
  source ~/.bashrc
  npm start
  pm2 save
  ```
* Monitor process health using `pm2 status`.
* Access the web application via browser at `http://<EC2-Public-IP>:5000`: Verify complete CRUD (Create, Read, Update, Delete) functionality with real-time persistence in Amazon RDS Multi-AZ MySQL.

**6. Backup and Restore on Amazon RDS**

* **Automated Backups:** Daily full backups combined with transaction log capture provide point-in-time recovery for up to 35 days.
* **Manual DB Snapshots:** Create on-demand point-in-time snapshots stored durably in Amazon S3 for long-term retention.
* **Restore from Snapshot:**
  * Select the snapshot and click **Restore**.
  * Specify a new DB instance identifier (e.g., `fcaj-2`), maintaining appropriate compute and network configurations.
  * Restoration provisions an independent database instance with its own endpoint.
  * Verify data integrity and understand connection string reconfiguration required when cutting over during disaster recovery scenarios.

**7. Resource cleanup order (Clean up)**

* Execute orderly cleanup to prevent dependency errors and stop billing:
  1. **Terminate EC2 Instance:** Terminate `ec2-instance`.
  2. **Delete RDS Databases:**
     * Modify `db-instance`, disable *Enable deletion protection*, choose *Apply immediately*, then select *Delete* (acknowledging deletion and skipping final snapshot).
     * Repeat deletion process for restored instance `fcaj-2`.
  3. **Delete DB Subnet Group:** Once DB instances are fully deleted, delete `rds-subnet-group`.
  4. **Delete Internet Gateway:** Detach `rds-igw` from VPC and delete it.
  5. **Delete VPC:** Delete `rds-vpc` (automatically removes subnets, route tables, and security groups).
  6. Review AWS Billing Dashboard to ensure zero dangling resources.


### Week 5 Achievements:

* **Regarding AWS CloudShell:**
  * Understood the benefits of CloudShell as a browser-based, zero-setup terminal environment with pre-configured AWS CLI and inherited IAM credentials.
  * Mastered terminal commands, file permissions (`rwx`), bi-directional file transfers (Upload/Download), and environment cleanup.

* **Regarding Amazon S3 & Static Website Hosting:**
  * Deepened comprehension of object storage architecture, S3 Buckets vs Objects, storage tiers, and lifecycle cost optimization strategies.
  * Mastered the complete workflow of hosting static websites on S3, understanding access control mechanisms (Block Public Access, ACLs, Bucket Policies).
  * Understood why direct S3 public hosting should be avoided in production; successfully integrated Amazon CloudFront with private S3 origins to provide HTTPS encryption and drastically reduce page load latency to ~10 ms via global Edge Locations.
  * Mastered advanced S3 data governance: Bucket Versioning for data protection and recovery, moving objects between buckets, and Cross-Region Replication (CRR) for disaster recovery aligned with the AWS Well-Architected Reliability pillar.

* **Regarding Amazon RDS:**
  * Clearly distinguished between self-managed databases on EC2 and fully managed Amazon RDS services.
  * Mastered Multi-AZ architecture, understanding synchronous replication and automatic failover within 60-120 seconds.
  * Successfully designed multi-tier network security: public/private subnet segmentation and least-privilege Security Group chaining (restricting MySQL port 3306 solely to the EC2 security group).
  * Deployed a production-ready Node.js CRUD web application connected to an Amazon RDS MySQL database, managed with PM2.
  * Mastered database backup and disaster recovery strategies (Automated Backups vs Manual Snapshots) and restoring snapshots into independent database instances.
  * Learned the exact cleanup sequence across compute, database, and networking resources to prevent unnecessary AWS billing.
