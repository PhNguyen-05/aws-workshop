---
title: "Week 7 Worklog"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---


### Week 7 Objectives:

* Deeply understand **Amazon EC2 Auto Scaling** and **Elastic Load Balancing (ELB)**: critical components in building highly available, fault-tolerant, horizontally scalable, and cost-optimized web architectures on AWS.
* Construct an enterprise-grade multi-tier network architecture: a multi-AZ Virtual Private Cloud (VPC), segmented into public subnets for load balancing/web servers and private subnets for database workloads, implementing the least-privilege security principle through dedicated Security Groups.
* Provision an **Amazon RDS MySQL** database (Multi-AZ Production deployment) and deploy a Node.js CRUD web application (FCAJ Management) on a base EC2 instance managed as a persistent background service with PM2.
* Prepare synthetic historical performance metrics (**Custom CloudWatch Metrics**) and publish them to Amazon CloudWatch to enable Predictive Scaling testing.
* Master the end-to-end application packaging lifecycle: capture a full snapshot into an **Amazon Machine Image (AMI)** and define a versioned **Launch Template** for automated instance provisioning within Auto Scaling Groups.
* Configure an **Application Load Balancer (ALB)** and **Target Group** with automated Health Checks to intelligently distribute incoming HTTP traffic across healthy application instances.
* Establish an **Auto Scaling Group (ASG)** integrated with the ALB Target Group, configure capacity bounds (Desired, Min, Max), and set up Amazon SNS topic notifications for scaling lifecycle events.
* Implement, test, and comparatively analyze all 4 scaling strategies:
  * **Manual Scaling:** Directly adjusting capacity bounds to handle unexpected workload demands or cost-reduction simulations.
  * **Scheduled Scaling:** Pre-scheduling automated capacity adjustments for predictable, recurring traffic patterns (such as morning business surges or evening rush hours).
  * **Dynamic Scaling:** Real-time elastic scaling using Target Tracking policies based on Application Load Balancer request counts per target (`Request count per target`) or CPU utilization.
  * **Predictive Scaling:** Leveraging AWS Machine Learning forecasting models to evaluate historical usage patterns and anticipate compute requirements 48–72 hours in advance, pre-launching instances ahead of anticipated spikes.
* Execute high-concurrency load testing using **Apache JMeter** (simulating 20,000 concurrent threads), analyze CloudWatch performance graphs, and verify automated scale-out and scale-in behaviors.
* Execute an orderly, dependency-aware resource teardown sequence (ASG, ALB, Target Group, Launch Template, AMI, Snapshots, EC2, RDS, VPC) to ensure zero lingering costs.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Learn the overview of **Auto Scaling Group & Elastic Load Balancing (Lab 6):** <br>&emsp; + Core benefits of ASG: High Availability, Flexible Scalability, Load Distribution, Cost Optimization <br>&emsp; + Compare 4 scaling strategies: Manual, Scheduled, Dynamic, and Predictive Scaling <br>&emsp; + Core concepts: Application Load Balancer, Target Group, and Launch Template <br> - **Setup Network Infrastructure:** <br>&emsp; + Create VPC `AutoScaling-Lab` (CIDR `10.0.0.0/16`, 2 AZs, 2 public subnets, 2 private subnets) <br>&emsp; + Enable auto-assign public IPv4 address for public subnets <br>&emsp; + Create Security Group `fcaj-sg` (ports 22 SSH, 80 HTTP, 443 HTTPS, 5000) and `fcaj-db-sg` (port 3306 MySQL restricted to `fcaj-sg`) <br>&emsp; + Create DB Subnet Group `fcaj-subnet-group` containing private subnets across 2 AZs | 16/11/2026 | 16/11/2026 | <https://000006.awsfcaj.com/> <br> <https://000006.awsfcaj.com/1-introduction/> <br> <https://000006.awsfcaj.com/2-preparation/> <br> <https://000006.awsfcaj.com/2-preparation/2.1-setup-network/> |
| 3 | - **Provision RDS Database and Base EC2 Instance:** <br>&emsp; + Create RDS MySQL instance `fcaj-db-instance` (Multi-AZ 2 instances, `db.m5d.large`, gp3 20 GiB, attach `fcaj-db-sg`, initial database `fcaj`) <br>&emsp; + Launch base instance `fcaj-instance` (Amazon Linux 2023, t3.micro, public subnet, attach `fcaj-sg`, key `fcaj-key`) <br>&emsp; + Connect via SSH, install Git and MariaDB client (`mariadb105`), connect to RDS Endpoint <br>&emsp; + Create `fcaj.user` table and insert sample dataset of 18 UFC fighters <br> - **Deploy Node.js Web Application:** <br>&emsp; + Install NVM, Node.js v24, clone application repository `000006-EC2` from GitHub <br>&emsp; + Configure `.env` database connection, install dependencies, install PM2 globally <br>&emsp; + Start app on port 5000 with PM2, configure systemd startup script (`pm2 startup`, `pm2 save`) <br>&emsp; + Verify web application accessibility via EC2 public IP on port 5000 <br> - **Prepare Metric Data for Predictive Scaling:** <br>&emsp; + Download `prepare-metric-data.sh` script and sample CPU/instance JSON metric files <br>&emsp; + Use AWS CLI to push metric data to CloudWatch namespace `FCAJ Custom Metrics` for ASG `FCAJ-ASG` | 17/11/2026 | 17/11/2026 | <https://000006.awsfcaj.com/2-preparation/2.2-launch-ec2-instance/> <br> <https://000006.awsfcaj.com/2-preparation/2.3-launch-db-instance/> <br> <https://000006.awsfcaj.com/2-preparation/2.4-add-data-to-db/> <br> <https://000006.awsfcaj.com/2-preparation/2.5-deploy-web-server/> <br> <https://000006.awsfcaj.com/2-preparation/2.6-prepare-metrics-for-predictive-scaling/> |
| 4 | - **Create AMI and Launch Template:** <br>&emsp; + Create AMI `fcaj-ami` from configured `fcaj-instance` <br>&emsp; + Create Launch Template `fcaj-template` referencing `fcaj-ami`, instance type `t3.micro`, key pair `fcaj-key`, security group `fcaj-sg` <br> - **Configure Elastic Load Balancing (ELB):** <br>&emsp; + Create Target Group `fcaj-tg` (Instances target type, HTTP port 5000, VPC `AutoScaling-Lab`, health check path `/`) <br>&emsp; + Create Application Load Balancer `fcaj-alb` (Internet-facing, public subnets in 2 AZs, security group `fcaj-sg`, listener port 80 forwarding to `fcaj-tg`) <br>&emsp; + Verify application access and CRUD operations via ALB DNS Name <br> - **Create Auto Scaling Group (ASG):** <br>&emsp; + Create ASG `fcaj-asg` referencing Launch Template `fcaj-template` <br>&emsp; + Spread across public subnets, integrate with Target Group `fcaj-tg`, enable ELB health checks <br>&emsp; + Set capacity: Desired = 1, Min = 1, Max = 3; configure Amazon SNS topic `asg-topic` for email alerts | 18/11/2026 | 18/11/2026 | <https://000006.awsfcaj.com/3-create-launch-template/> <br> <https://000006.awsfcaj.com/4-setup-load-balancer/> <br> <https://000006.awsfcaj.com/4-setup-load-balancer/4.1-create-target-group/> <br> <https://000006.awsfcaj.com/4-setup-load-balancer/4.2-create-load-balancer/> <br> <https://000006.awsfcaj.com/5-test/> <br> <https://000006.awsfcaj.com/6-create-auto-scaling-group/> |
| 5 | - **Practice Scaling Solutions Testing:** <br>&emsp; + Set up testing environment: install Java Runtime Environment and Apache JMeter <br>&emsp; + **1. Test Manual Scaling:** Manually edit Desired capacity from 1 to 0 or 2, execute JMeter load test (20,000 threads, 100s ramp-up, 600s duration), monitor CloudWatch metrics for CPU utilization, Network In/Out distribution <br>&emsp; + **2. Test Scheduled Scaling:** Create Scheduled action `Rush hour` (desired 1, min 1, max 3, timezone `Asia/Bangkok`), trigger load test 5 minutes prior, observe automated scale-out at scheduled time and resulting CPU relief <br>&emsp; + **3. Test Dynamic Scaling:** Create Target Tracking policy `Request Over 500 per target` using metric `Application Load Balancer request count per target` (target value 500, warmup 60s); run load test to observe automated scale-out up to 3 instances; stop load test to observe scale-in termination after cooldown | 19/11/2026 | 19/11/2026 | <https://000006.awsfcaj.com/7-test-solutions/> <br> <https://000006.awsfcaj.com/7-test-solutions/7.1-test-manual-scaling-solution/> <br> <https://000006.awsfcaj.com/7-test-solutions/7.2-test-scheduled-scaling-solution/> <br> <https://000006.awsfcaj.com/7-test-solutions/7.3-test-dynamic-scaling-solution/> |
| 6 | - **Test Predictive Scaling & Read Forecast Charts:** <br>&emsp; + Delete dynamic policy, configure Predictive Scaling policy `PredictCPUUtilizationAt15Percent` with *Scale based on forecast*, set Pre-launch instances = 1 minute <br>&emsp; + Supply Custom Metric JSON specifications (Load metric Sum, Scaling metric Average, Capacity metric Average) <br>&emsp; + Analyze Load and Capacity forecast graphs: evaluate predicted load curves in UTC+0 (convert to UTC+7) and forecasted instance provisioning <br> - **Clean Up All Resources:** <br>&emsp; + Delete Auto Scaling Group `fcaj-asg` <br>&emsp; + Delete Application Load Balancer `fcaj-alb` and Target Group `fcaj-tg` <br>&emsp; + Delete Launch Template `fcaj-template`, deregister AMI `fcaj-ami`, and delete EBS snapshots <br>&emsp; + Terminate EC2 base instance `fcaj-instance`, delete RDS database `fcaj-db-instance` and DB Subnet Group <br>&emsp; + Detach and delete Internet Gateway, delete VPC `AutoScaling-Lab` <br>&emsp; + Summarize week 7 knowledge and finalize worklog | 20/11/2026 | 20/11/2026 | <https://000006.awsfcaj.com/7-test-solutions/7.4-test-predictive-scaling-solution/> <br> <https://000006.awsfcaj.com/8-cleanup/> |


### Practice and learning details:

#### Lab 6: Deploying FCAJ Management with Auto Scaling Group

**1. Overview of Amazon EC2 Auto Scaling and Elastic Load Balancing**

* In real-world enterprise environments, application traffic fluctuates significantly over time. Maintaining a static pool of instances leads either to performance degradation during sudden traffic surges or unnecessary infrastructure expenses during lulls.
* **Amazon EC2 Auto Scaling (ASG):** Automatically adjusts compute capacity based on workload demand, performing Scale-out (adding instances) during peak demand and Scale-in (terminating instances) during low-traffic periods. It also automatically detects and replaces unhealthy instances across multiple Availability Zones to ensure uninterrupted availability.
* **Elastic Load Balancing (ELB):** Distributes incoming traffic across multiple targets (such as EC2 instances) in multiple AZs, eliminating single points of failure and preventing bottlenecks.
* **Four Core Scaling Strategies:**
  1. **Manual Scaling:** Directly modifying the Desired capacity of the Auto Scaling Group. Best suited for planned maintenance or temporary traffic adjustments.
  2. **Scheduled Scaling:** Automatically scaling capacity based on date and time schedules. Ideal for predictable, recurring traffic patterns (such as business hours or recurring flash sales).
  3. **Dynamic Scaling:** Real-time demand-driven scaling using CloudWatch metrics. Approaches include:
     * *Target Tracking Scaling:* Maintains a specified metric value (e.g., keeping request count per target at 500 or CPU utilization at 50%).
     * *Step Scaling:* Adjusts capacity in steps based on predefined metric thresholds.
     * *Simple Scaling:* Adjusts capacity based on a single metric threshold.
  4. **Predictive Scaling:** Analyzes historical traffic patterns using machine learning algorithms to forecast demand for the upcoming 48–72 hours, proactively pre-launching instances prior to expected demand spikes.

**2. Setup Network Infrastructure**

* **VPC Configuration (`AutoScaling-Lab`):**
  * IPv4 CIDR block: `10.0.0.0/16`.
  * Multi-AZ Architecture: 2 Availability Zones (`us-east-1a` and `us-east-1b`).
  * Subnet Segmentation: 2 Public Subnets (one per AZ) for the ALB and web instances, and 2 Private Subnets (one per AZ) dedicated to the database tier.
  * NAT Gateways and VPC Endpoints: Set to *None* to minimize cost in the lab environment.
* **Public Subnet Configuration:**
  * Enabled **Auto-assign public IPv4 address** on both public subnets to ensure newly launched compute instances receive public IP addresses for direct administrative and outbound communication.
* **Security Group Segmentation:**
  * **`fcaj-sg` (Application & Load Balancer Tier):**
    * Inbound rules: Port 22 SSH (restricted to My IP), Port 80 HTTP (Anywhere IPv4), Port 443 HTTPS (Anywhere IPv4), and Custom TCP Port 5000 (FCAJ Management application port).
  * **`fcaj-db-sg` (Database Tier):**
    * Inbound rule: Port 3306 MySQL/Aurora with source restricted exclusively to `fcaj-sg`.
    * *Security Benefit:* Enforces strict network isolation by allowing database queries solely from authorized application servers.
* **DB Subnet Group (`fcaj-subnet-group`):**
  * Configured across private subnets in 2 Availability Zones, meeting the mandatory requirement for Multi-AZ RDS deployments.

**3. Provision RDS Database and Deploy Node.js Web Application**

* **Provision Amazon RDS MySQL (`fcaj-db-instance`):**
  * Engine: MySQL, Production template with **Multi-AZ DB instance deployment (2 instances)** for high availability and automatic failover.
  * Instance class: `db.m5d.large`, Storage: General Purpose SSD (`gp3`) 20 GiB.
  * Credentials: Master user `admin`, secure password (`Aa12345#`).
  * Network: Attached to `AutoScaling-Lab` and `fcaj-subnet-group`, Public access disabled, attached to `fcaj-db-sg`.
  * Initial database: `fcaj`. Once provisioned, recorded the DB Endpoint URL.
* **Launch Base EC2 Instance (`fcaj-instance`):**
  * AMI: Amazon Linux 2023, instance type `t3.micro`, key pair `fcaj-key`, launched into public subnet with `fcaj-sg`.
  * Connected via SSH, updated system packages, and installed Git and MariaDB client tools:
    ```bash
    sudo yum install git -y
    sudo dnf install mariadb105 -y
    ```
  * Connected to RDS MySQL Endpoint via CLI:
    ```bash
    mysql -h [YOUR-RDS-ENDPOINT] -P 3306 -u admin -p
    ```
  * Created `user` table in database `fcaj` and populated a seed dataset of 18 UFC fighters.
* **Deploy Application with PM2:**
  * Installed Node.js v24 using NVM:
    ```bash
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
    export NVM_DIR="$HOME/.nvm"
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
    nvm install 24
    ```
  * Cloned application repository:
    ```bash
    git clone https://github.com/thienluhoan/000006-EC2.git
    cd 000006-EC2
    ```
  * Created `.env` configuration file containing RDS connection parameters.
  * Installed application dependencies and PM2 globally:
    ```bash
    npm init -y
    npm install pm2 -g && npm install
    pm2 start app.js
    ```
  * Configured PM2 systemd daemon to persist across server reboots:
    ```bash
    sudo env PATH=$PATH:/home/ec2-user/.nvm/versions/node/v24.13.1/bin /home/ec2-user/.nvm/versions/node/v24.13.1/lib/node_modules/pm2/bin/pm2 startup systemd -u ec2-user --hp /home/ec2-user
    pm2 save
    ```
  * Verified application response on port 5000: `http://<EC2-Public-IP>:5000`.

**4. Prepare Metrics for Predictive Scaling (Data Simulation)**

* Predictive Scaling algorithms require historical metrics spanning at least 48 hours to generate accurate machine learning forecasts. In this lab, historical metrics were simulated:
  * Downloaded `prepare-metric-data.sh` and raw metric sample files (`metric-cpu.json`, `metric-instances.json`).
  * Processed metric data mapped to the Auto Scaling Group identifier `FCAJ-ASG`:
    ```bash
    bash prepare-metric-data.sh metric-cpu.json FCAJ-ASG
    bash prepare-metric-data.sh metric-instances.json FCAJ-ASG
    ```
  * Uploaded custom metric datasets to CloudWatch via AWS CLI:
    ```bash
    aws cloudwatch put-metric-data --namespace 'FCAJ Custom Metrics' --metric-data file://metric-cpu.json
    aws cloudwatch put-metric-data --namespace 'FCAJ Custom Metrics' --metric-data file://metric-instances.json
    ```
  * Verified custom metrics in CloudWatch console under namespace `FCAJ Custom Metrics` with dimension `AutoScalingGroupName = FCAJ-ASG`.

**5. Create AMI and Launch Template**

* **Create Custom AMI (`fcaj-ami`):**
  * Created an image from `fcaj-instance`, capturing the complete operating system state, Node.js runtime, application code, PM2 service, and database connection settings.
* **Create Launch Template (`fcaj-template`):**
  * Configured with `fcaj-ami`, instance type `t3.micro`, key pair `fcaj-key`, and security group `fcaj-sg`.
  * *Operational Benefit:* Launch Templates provide version control, allowing seamless upgrades and configuration management across the entire auto scaling cluster.

**6. Configure Elastic Load Balancing (Target Group & ALB)**

* **Create Target Group (`fcaj-tg`):**
  * Target type: **Instances**.
  * Protocol: **HTTP**, Port: **5000**.
  * VPC: `AutoScaling-Lab`.
  * Health check: Protocol HTTP, Path `/`. Registered base instance `fcaj-instance`.
* **Create Application Load Balancer (`fcaj-alb`):**
  * Scheme: **Internet-facing**, IPv4.
  * Subnets: Selected all public subnets across `us-east-1a` and `us-east-1b`.
  * Security group: `fcaj-sg`.
  * Listener: Port **HTTP 80** configured to forward traffic to `fcaj-tg`.
* **Testing Load Balancer Delivery:**
  * Accessed application using ALB DNS name (`fcaj-alb-xxx.us-east-1.elb.amazonaws.com`). Verified full CRUD operations and confirmed seamless routing through ALB to the backend EC2 and RDS instances.

**7. Create Auto Scaling Group (ASG)**

* In the EC2 console, created Auto Scaling Group `fcaj-asg` (matching `FCAJ-ASG`).
* Attached Launch Template `fcaj-template` (Version 1).
* Configured network across all public subnets in the VPC.
* Attached to existing Target Group `fcaj-tg` and enabled **Elastic Load Balancing health checks**.
* Group capacity configuration:
  * **Desired capacity:** 1.
  * **Minimum capacity:** 1.
  * **Maximum capacity:** 3.
* Notifications: Created Amazon SNS topic `asg-topic` with email subscription for instance launch, termination, and error events. Confirmed subscription via email.

**8. Testing Scaling Solutions**

* **Load Testing Setup:**
  * Configured Java Runtime Environment and launched **Apache JMeter**.
  * Configured test plan: 20,000 threads, 100-second ramp-up, 600-second duration, 1,000 ms constant timer delay targeting ALB DNS.
* **Scenario 1: Manual Scaling:**
  * Manually updated Desired capacity from 1 to 0. Observed ASG Activity tab executing instance termination to simulate off-peak cost reduction.
  * Observed ALB Resource Map update to single target. Restored Desired capacity to launch replacements automatically.
* **Scenario 2: Scheduled Scaling:**
  * Created scheduled action `Rush hour`: Desired = 1, Min = 1, Max = 3, Timezone `Asia/Bangkok`, start time set 5 minutes ahead.
  * Initiated JMeter load test 5 minutes prior to schedule.
  * Observed ASG automatically trigger instance provisioning at the scheduled time. CloudWatch charts confirmed load distribution, causing CPU utilization to decline as the new instance began serving requests.
* **Scenario 3: Dynamic Scaling (Target Tracking):**
  * Configured dynamic policy `Request Over 500 per target`:
    * Metric type: *Application Load Balancer request count per target*.
    * Target group: `fcaj-tg`.
    * Target value: **500 requests**, Instance warmup: 60 seconds.
  * Started JMeter load test: As request count exceeded 500, CloudWatch triggered scale-out, launching instances up to the maximum limit of 3. Traffic was evenly balanced across all targets.
  * Stopped load test: Following the cooldown period, ASG performed scale-in, terminating excess instances to restore minimal capacity.
* **Scenario 4: Predictive Scaling:**
  * Configured Predictive Scaling policy `PredictCPUUtilizationAt15Percent` with *Scale based on forecast*, setting Pre-launch instances = 1 minute.
  * Supplied custom metric JSON queries for Load metric (`WSCustomCPUUTILIZATION` Sum), Scaling metric (`WSCustomCPUUTILIZATION` Average), and Capacity metric (`WSCustomGroupInstances` Average).
  * Evaluated Load and Capacity forecast graphs: CloudWatch machine learning forecast curves projected load spikes (e.g., at 15:00 UTC / 22:00 UTC+7 load of 1,565) and calculated an optimal provisioned capacity of 10 instances ahead of time.

**9. Resource Cleanup Sequence**

* Executed systematic resource cleanup in reverse dependency order:
  1. **Delete Auto Scaling Group:** Deleted `fcaj-asg` (automatically terminates all ASG-managed instances).
  2. **Delete Application Load Balancer:** Deleted `fcaj-alb`.
  3. **Delete Target Group:** Deleted `fcaj-tg`.
  4. **Delete Launch Template:** Deleted `fcaj-template`.
  5. **Deregister AMI and Delete Snapshots:** Deregistered `fcaj-ami` and deleted associated EBS snapshots.
  6. **Terminate EC2 Instance:** Terminated base server `fcaj-instance`.
  7. **Delete RDS Database:** Disabled deletion protection on `fcaj-db-instance` and deleted without final snapshot; deleted `fcaj-subnet-group`.
  8. **Delete VPC:** Detached and deleted Internet Gateway `fcaj-igw`, then deleted VPC `AutoScaling-Lab`.


### Week 7 Achievements:

* **Regarding Elastic Load Balancing & Auto Scaling Architecture:**
  * Mastered the integration of Application Load Balancers and Auto Scaling Groups to build elastic, highly available web architectures.
  * Standardized instance provisioning via custom AMIs and versioned Launch Templates.
  * Understood the role of Target Groups and ELB Health Checks in routing requests strictly to healthy instances.

* **Regarding Scaling Strategies & Performance Evaluation:**
  * Gained comprehensive practical experience across all 4 scaling strategies: Manual, Scheduled, Dynamic, and Predictive Scaling.
  * Mastered Target Tracking dynamic policies, understanding the role of warmup and cooldown parameters in preventing rapid oscillations.
  * Understood the mechanics of AWS Predictive Scaling, reading machine learning forecast charts and pre-launching capacity ahead of anticipated peak traffic.

* **Regarding Load Testing & Operations:**
  * Mastered high-concurrency load generation using Apache JMeter simulating 20,000 virtual users.
  * Developed deep competency in analyzing real-time CloudWatch metrics: CPU Utilization, Request Count per Target, and Network I/O.
  * Executed strict, dependency-aware resource teardown across Compute, Database, and Network tiers to ensure account hygiene and cost optimization.
