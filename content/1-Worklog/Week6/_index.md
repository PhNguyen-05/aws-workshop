---
title: "Week 6 Worklog"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---


### Week 6 Objectives:

* Understand the core value and capabilities of **Amazon Lightsail**: AWS's easy-to-use virtual private server (VPS) solution bundling compute, storage, networking, and data transfer with flat, predictable monthly pricing, ideal for cost optimization for individuals and small-to-medium businesses.
* Master the two primary deployment models on Lightsail: **OS Blueprints** (custom OS installation and software stack configuration) and **Application Blueprints** (pre-packaged applications such as Bitnami PrestaShop and WordPress).
* Provision and manage a managed relational database on Lightsail (Managed MySQL Database), understand high-availability concepts (active/standby failover), and share a single database instance among multiple distinct applications to optimize costs.
* Successfully deploy 3 open-source business applications:
  * **WordPress:** Personal blog/content website deployed on Ubuntu 20.04 LTS using Apache, PHP 8.0, WP-CLI, and connected to a remote managed database.
  * **PrestaShop:** Production-grade e-commerce storefront deployed using the Bitnami Application Blueprint.
  * **Akaunting:** Business financial management application deployed on Ubuntu 20.04 LTS sharing the remote database instance with WordPress.
* Apply security best practices from the **AWS Well-Architected Framework**: minimize the application attack surface by restricting and disabling port 22 (SSH) on both IPv4 and IPv6 firewalls after configuration.
* Implement robust backup and recovery strategies on Lightsail: distinguish between **Manual Snapshots** (long-term, on-demand backups) and **Automated Snapshots** (daily scheduled backups retaining the 7 most recent copies).
* Perform **Vertical Scaling**: upgrade an existing instance plan to a larger tier from a snapshot, seamlessly reattaching the Static IP to preserve DNS mappings with minimal downtime.
* Configure proactive monitoring and alerting (**Create Alarms**) based on CPU burst capacity thresholds and receive email alerts.
* Explore and master **Amazon Lightsail Containers**: a simplified serverless container deployment model that eliminates the operational complexity of managing Kubernetes or ECS clusters.
* Deploy applications using both public Docker images (Nginx from Docker Hub) and custom-built container images using Docker, leveraging the `lightsailctl` plugin to push images to the Lightsail Container Store and manage deployments.
* Execute a systematic and thorough resource clean-up sequence across all Lightsail and IAM resources to prevent lingering charges.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Learn the overview of **Amazon Lightsail & Cost Optimization on AWS (Lab 45):** <br>&emsp; + All-in-one VPS bundles, predictable flat pricing, comparison with Amazon EC2 <br>&emsp; + Multi-application architecture (WordPress, PrestaShop, Akaunting) with shared database <br> - **Deploy a Managed Database on Lightsail:** <br>&emsp; + Create a MySQL database (`Workshop-DB-Instance`, Standard Plan 1GB RAM/2 vCPUs $15/month) <br>&emsp; + Configure master credentials (`LightsailAdmin`) and initial database `WordPress` (`dbWordPress`) <br>&emsp; + Add identifying key-value tags (`dbname=dbWordPress`) and record the Endpoint URL | 09/11/2026 | 09/11/2026 | <https://000045.awsfcaj.com/> <br> <https://000045.awsfcaj.com/1-database/> |
| 3 | - **Deploy WordPress Instance (OS Blueprint):** <br>&emsp; + Launch instance `Workshop-WordPress` (Ubuntu 20.04 LTS, $5/month plan, 1GB RAM/1 vCPU) <br>&emsp; + Use a custom Launch Script to automatically install Apache, PHP 8.0, extensions, MySQL client, WordPress core, and WP-CLI <br>&emsp; + Configure `wp-config.php` via WP-CLI to connect to the remote MySQL database Endpoint <br>&emsp; + Allocate and attach a Static IP (`Workshop-WordPress-IP`), then complete WordPress installation in browser <br> - **Deploy PrestaShop E-Commerce (Application Blueprint):** <br>&emsp; + Launch instance `Workshop-PrestaShop` (Bitnami PrestaShop Blueprint, $5/month plan) <br>&emsp; + Allocate and attach a Static IP (`PrestaShop-IP`) <br>&emsp; + Run `configure_app_domain` to update domain/IP, retrieve initial credentials from `~/bitnami_credentials`, and manage the store | 10/11/2026 | 10/11/2026 | <https://000045.awsfcaj.com/2-wp-instance/> <br> <https://000045.awsfcaj.com/2-wp-instance/2.1-deploy-instance/> <br> <https://000045.awsfcaj.com/2-wp-instance/2.2-configure/> <br> <https://000045.awsfcaj.com/2-wp-instance/2.3-networking/> <br> <https://000045.awsfcaj.com/2-wp-instance/2.4-wp/> <br> <https://000045.awsfcaj.com/3-e-commerce-instance/> <br> <https://000045.awsfcaj.com/3-e-commerce-instance/3.1-deploy/> <br> <https://000045.awsfcaj.com/3-e-commerce-instance/3.2-networking/> <br> <https://000045.awsfcaj.com/3-e-commerce-instance/3.3-configure/> |
| 4 | - **Deploy Akaunting Instance (OS Blueprint + Shared Database):** <br>&emsp; + Launch instance `Workshop-Akaunting` (Ubuntu 20.04 LTS, $5/month plan), attach Static IP (`Akaunting-IP`) <br>&emsp; + Configure Apache VirtualHost and enable rewrite module <br>&emsp; + Connect via SSH to the remote MySQL database, create database `akaunting` and grant user `accountant` privileges on `Workshop-DB-Instance` <br>&emsp; + Complete web setup and generate the first business invoice in Akaunting <br> - **Application Security & Advanced Operations on Lightsail:** <br>&emsp; + Close Port 22 (SSH) on both IPv4 and IPv6 firewalls across all 3 instances to minimize attack surface <br>&emsp; + Configure **Automated Snapshots** daily for Akaunting and PrestaShop; create **Manual Snapshots** for WordPress and Database <br>&emsp; + Perform **Vertical Scaling**: launch larger instance `Workshop-WordPress-Medium` (4GB RAM/2 vCPUs $20) from snapshot and reattach Static IP <br>&emsp; + Configure **Alarms** tracking CPU burst capacity (<50% and <25%) with email notifications <br>&emsp; + Clean up Lab 45 resources | 11/11/2026 | 11/11/2026 | <https://000045.awsfcaj.com/4-akaunting-instance/> <br> <https://000045.awsfcaj.com/5-secure-the-applications/> <br> <https://000045.awsfcaj.com/6-create-snapshots/> <br> <https://000045.awsfcaj.com/7-migrate-to-larger-instances/> <br> <https://000045.awsfcaj.com/8-create-alarms/> <br> <https://000045.awsfcaj.com/9-clean-up/> |
| 5 | - **Learn overview of Amazon Lightsail Containers (Lab 46):** <br>&emsp; + Container-as-a-Service model on Lightsail: package, scale, and run Docker images with simple UI and predictable pricing <br>&emsp; + Comparison with Amazon ECS/EKS: zero cluster management, built-in HTTPS endpoints <br> - **Create Container Service & Deploy Public Image:** <br>&emsp; + Create container service `lightsail-container` in Singapore region (`ap-southeast-1`), configure scale and power <br>&emsp; + Create initial deployment using public image `nginx` from Docker Hub <br>&emsp; + Open port 80 (HTTP) and route public endpoint to the container <br>&emsp; + Verify default Nginx welcome page via public domain URL | 12/11/2026 | 12/11/2026 | <https://000046.awsfcaj.com/> <br> <https://000046.awsfcaj.com/1-prepare/> <br> <https://000046.awsfcaj.com/2-create-containerservice/> <br> <https://000046.awsfcaj.com/3-deploy-publicimage/> |
| 6 | - **Prepare Build Environment & Package Custom Container Image:** <br>&emsp; + Launch build instance `Build-Instance` (Ubuntu 20.04 LTS) <br>&emsp; + Install AWS CLI v2 and the **`lightsailctl`** plugin (`/usr/local/bin/lightsailctl`) <br>&emsp; + Create an IAM User (`awsstudent` / `aws-cli`) with admin permissions, configure via `aws configure` <br>&emsp; + Install Docker CE official release on Ubuntu and verify with `hello-world` <br>&emsp; + Write `Dockerfile` with custom Nginx HTML page *"Welcome to Amazon Lightsail Container workshop"* and build `nginx-container` <br>&emsp; + Push image to Lightsail Container Store via `aws lightsail push-container-image` <br> - **Deploy Custom Image & Clean up:** <br>&emsp; + Execute New Deployment using registered image `:lightsail-container.nginx-container-hello.1` <br>&emsp; + Verify updated web content via Public Domain <br>&emsp; + Perform full cleanup (Container Service, Build Instance, IAM User) <br>&emsp; + Summarize week 6 knowledge and complete worklog | 13/11/2026 | 13/11/2026 | <https://000046.awsfcaj.com/4-deploy-yourimage/> <br> <https://000046.awsfcaj.com/4-deploy-yourimage/4.1-create-lightsailinstance/> <br> <https://000046.awsfcaj.com/4-deploy-yourimage/4.2-configure-awscli/> <br> <https://000046.awsfcaj.com/4-deploy-yourimage/4.3-install-docker/> <br> <https://000046.awsfcaj.com/4-deploy-yourimage/4.4-build-image/> <br> <https://000046.awsfcaj.com/4-deploy-yourimage/4.5-push-image/> <br> <https://000046.awsfcaj.com/4-deploy-yourimage/4.6-new-deploy/> <br> <https://000046.awsfcaj.com/5-clean-up/> |


### Practice and learning details:

#### Lab 45: Amazon Lightsail Workshop - Cost Optimization on AWS

**1. Amazon Lightsail overview and Architecture**

* Amazon Lightsail is the easiest way to get started with AWS, providing low-cost, all-in-one virtual private servers (VPS) that package compute, SSD storage, networking, and generous data transfer allowances into predictable, flat-rate monthly plans (starting from $3.50/month).
* The goal of this workshop is to build a complete multi-application ecosystem comprising:
  * **WordPress:** A high-traffic blog and content publishing platform.
  * **PrestaShop:** A feature-rich open-source e-commerce storefront.
  * **Akaunting:** A self-hosted business accounting and invoicing application.
* **Cost Optimization Strategy:**
  * Rather than running separate local databases on each application server (which causes memory bloat, high instance tier costs, and fragmented backups), the architecture decouples compute and database tiers.
  * A **single managed MySQL database** instance on Lightsail serves multiple independent applications (WordPress and Akaunting), optimizing resource utilization and minimizing monthly expenses.

**2. Deploy a Managed Database on Lightsail**

* In the Lightsail console, navigate to the **Databases** tab and click **Create database**.
* Engine selection: Default MySQL version.
* Credentials configuration:
  * Master username: `LightsailAdmin`.
  * Master password: Secure custom password (`Sunny2DAY!`).
  * Master database name: `WordPress` (Lightsail prefixes this with `db`, resulting in `dbWordPress`).
* Select database plan: Choose the **Standard plan** ($15/month, 1 GB RAM, 2 vCPUs) for learning purposes. (In production, the *High-Availability* plan provides automatic standby failover in a secondary Availability Zone).
* Resource identification: Name the resource `Workshop-DB-Instance`.
* Key-value tagging: Add `dbname = dbWordPress` to easily identify internal database names from the console without logging in.
* Creation takes approximately 10-15 minutes. Once active, record the **Endpoint URL** (e.g., `ls-xxx.chi6kqvuuhir.us-west-2.rds.amazonaws.com`).

**3. Deploy WordPress Instance (OS Blueprint)**

* **Launch Instance:**
  * Ensure the instance region matches the database instance.
  * Blueprint: **OS Only** -> **Ubuntu 20.04 LTS**.
  * Plan: $5/month (1 vCPU, 1 GB RAM, 40 GB SSD).
  * Name: `Workshop-WordPress`.
* **Automated Launch Script:**
  * Use the launch script to update package repositories, add PHP 8.0 PPA, install Apache, PHP 8.0 with required extensions (`php8.0-mysql`, `php8.0-curl`, `php8.0-gd`), download and extract latest WordPress into `/var/www/html/`, set permissions to `www-data`, and install **WP-CLI** (`/usr/local/bin/wp`).
* **Database Connection Configuration via WP-CLI:**
  * Open browser-based SSH terminal and configure `wp-config.php` using WP-CLI to target the remote database Endpoint:
    ```bash
    sudo wp config set DB_USER LightsailAdmin --allow-root
    sudo wp config set DB_PASSWORD Sunny2DAY! --allow-root
    sudo wp config set DB_NAME dbWordPress --allow-root
    sudo wp config set DB_HOST YOUR_DATABASE_ENDPOINT_URL --allow-root
    ```
* **Networking & Static IP:**
  * Under the **Networking** tab, create and attach a Static IP named `Workshop-WordPress-IP`.
  * *Important Concept:* Static IPs ensure that instance reboots or migrations do not change public IPs, preventing DNS re-propagation delays (which can take up to 24-48 hours across the Internet).
  * Open the Static IP in a browser, complete the initial WordPress admin setup, and log into the administrative dashboard.

**4. Deploy PrestaShop E-Commerce (Application Blueprint)**

* **Launch Instance:**
  * Blueprint: **Apps + OS** -> **PrestaShop** (packaged by Bitnami).
  * Plan: $5/month (1 vCPU, 1 GB RAM).
  * Name: `Workshop-PrestaShop`.
* **Networking & Domain Configuration:**
  * Create and attach Static IP `PrestaShop-IP`.
  * In the SSH terminal, run Bitnami's domain configuration tool to bind the application to the static IP:
    ```bash
    sudo /opt/bitnami/configure_app_domain --domain <your_static_IP_address>
    ```
* **Application Management:**
  * Retrieve the generated Bitnami admin password:
    ```bash
    cat ~/bitnami_credentials
    ```
  * Access the administration URL at `http://<PrestaShop-IP>/administration`, log in as `user@example.com`, and update credentials under *Advanced Parameters -> Team*.
  * Preview the active e-commerce storefront via *View My Shop*.

**5. Deploy Akaunting Instance and Shared Database**

* **Launch Instance:**
  * Blueprint: **OS Only** -> **Ubuntu 20.04 LTS**, $5/month plan. Name: `Workshop-Akaunting`.
  * Allocate and attach Static IP `Akaunting-IP`.
* **Apache VirtualHost Configuration:**
  * Edit `/etc/apache2/sites-available/akaunting.conf` with the static IP, enable the virtual host, activate `rewrite` module, and restart Apache:
    ```bash
    sudo a2ensite akaunting
    sudo a2enmod rewrite
    sudo systemctl restart apache2
    ```
* **Provision Second Database on Shared Instance:**
  * Connect via SSH from `Workshop-Akaunting` to the remote Lightsail database:
    ```bash
    mysql -u LightsailAdmin -pSunny2DAY! -h YOUR_DATABASE_ENDPOINT
    ```
  * Create dedicated database and grant privileges to a new user:
    ```sql
    CREATE DATABASE akaunting;
    CREATE USER 'accountant'@'localhost' IDENTIFIED BY 'Exnte3x!';
    GRANT ALL PRIVILEGES ON akaunting.* TO 'accountant'@'localhost';
    FLUSH PRIVILEGES;
    EXIT;
    ```
* **Complete Setup:**
  * Open `http://<Akaunting-IP>` in browser, enter database connection details, configure company profile (`admin@example.com`), and issue a test invoice.
  * Tag `Workshop-DB-Instance` with key-only tag `Akaunting` to track resource ownership.

**6. Application Security according to AWS Well-Architected Framework**

* **Attack Surface Reduction:**
  * Port 22 (SSH) is frequently targeted by brute-force bots on the public Internet. Once configuration is complete, close port 22.
  * In the **Networking** tab of each instance (`Workshop-WordPress`, `Workshop-PrestaShop`, `Workshop-Akaunting`), delete the SSH rule under both **IPv4 Firewall** and **IPv6 Firewall** (or restrict to trusted IP ranges).
  * Port 22 can easily be re-enabled on demand from the console when further administrative access is required.
  * In production environments, always install SSL/TLS certificates (Let's Encrypt / `bncert-tool`) and open port 443 (HTTPS).

**7. Backup Strategies and Vertical Scaling**

* **Snapshot Strategies:**
  * **Automated Snapshots:** Enable daily automated backups on `Workshop-Akaunting` and `Workshop-PrestaShop` with designated UTC backup windows. Lightsail automatically keeps the 7 most recent backups ($0.05/GB/month for storage exceeding free tier).
  * **Manual Snapshots:** Create on-demand persistent snapshots for WordPress (`Workshop-WordPress-Manual-Snapshot`) and Database (`Workshop-HA-Instance-Backup`) that persist until explicitly deleted.
* **Vertical Scaling:**
  * When application traffic surges, scale up compute resources seamlessly without rebuilding the application from scratch.
  * From `Workshop-WordPress-Manual-Snapshot`, choose **Create new instance**.
  * Select the **Medium plan** ($20/month, 2 vCPUs, 4 GB RAM, 80 GB SSD), named `Workshop-WordPress-Medium`.
  * **Reattach Static IP:** Detach `Workshop-WordPress-IP` from the old instance and attach it to the new instance. Traffic immediately redirects to the upgraded server with zero DNS modification.
  * Terminate the obsolete instance `Workshop-WordPress` to eliminate dual-billing.

**8. Proactive Monitoring with Alarms**

* On `Workshop-PrestaShop` -> **Metrics**, inspect **CPU burst capacity (percentage)** (evaluated every 5 minutes).
* Create dual-tier threshold alerts:
  * Alarm 1: Trigger when burst capacity falls below 50% for 2 consecutive periods (10 minutes).
  * Alarm 2: Trigger when burst capacity drops below critical threshold 25%.
* Register an email contact to receive real-time notifications before performance degradation impacts end users.

**9. Resource Cleanup for Lab 45**

* Delete all 3 virtual machine instances in the Instances tab.
* Delete database `Workshop-DB-Instance` in the Databases tab.
* Delete all allocated Static IPs (`Workshop-WordPress-IP`, `PrestaShop-IP`, `Akaunting-IP`) in the Networking tab (unattached static IPs incur charges).
* Delete manual snapshots in the Snapshots tab.


#### Lab 46: Amazon Lightsail Container - Run Apps on Lightsail Container

**1. Amazon Lightsail Containers overview**

* Amazon Lightsail Containers offers an effortless way to deploy and run containerized applications (Docker) in the cloud with simple point-and-click operations and transparent, predictable pricing.
* Eliminates the overhead of provisioning Kubernetes clusters, managing container orchestration engines (like ECS/EKS), writing complex Task Definitions, or configuring Application Load Balancers.
* Automatically provisions container compute nodes, provides public HTTPS domain endpoints, handles TLS termination, and manages health checks.

**2. Create Container Service & Deploy Public Image**

* In the Lightsail console, go to **Containers** -> **Create container service**.
* Choose AWS Region (e.g., Singapore `ap-southeast-1`).
* Configure service capacity:
  * **Scale:** Number of container replicas for redundancy/load balancing (e.g., 1 node).
  * **Power:** Compute capacity per node (Nano: 512 MB RAM / 0.25 vCPU, Micro: 1 GB RAM / 0.5 vCPU, etc.).
* Name: `lightsail-container` and create the service. Wait for status to reach *Ready*.
* **Deploy Public Container Image:**
  * Select **Deployments** -> **Create your first deployment**.
  * Set container name to `nginx` and image to `nginx` (sourced directly from official Docker Hub repository).
  * Open port **80 (HTTP)**.
  * In the **Public endpoint** configuration, designate the `nginx` container to handle incoming web traffic on port 80 with health check path `/`.
  * Click **Save and deploy**. Once status transitions to *Active*, open the **Public domain** URL (e.g., `https://lightsail-container.xxx.ap-southeast-1.cs.amazonlightsail.com`) to verify default Nginx web page delivery over HTTPS.

**3. Setup Build Environment & Package Custom Container Image**

* **Launch Build Instance:**
  * Create a Lightsail instance running Ubuntu 20.04 LTS named `Build-Instance`.
  * SSH into the instance and install required utilities:
    ```bash
    sudo apt-get update && sudo apt-get install -y unzip
    # Install AWS CLI v2
    sudo curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
    sudo unzip awscliv2.zip && sudo ./aws/install
    # Install lightsailctl plugin
    sudo curl "https://s3.us-west-2.amazonaws.com/lightsailctl/latest/linux-amd64/lightsailctl" -o "/usr/local/bin/lightsailctl"
    sudo chmod +x /usr/local/bin/lightsailctl
    ```
* **Configure AWS CLI Credentials:**
  * Create an IAM User (e.g., `awsstudent` or `aws-cli`) with `AdministratorAccess` policy on AWS IAM console.
  * Generate an Access Key ID and Secret Access Key.
  * Run `aws configure` on `Build-Instance`, entering credentials, region `ap-southeast-1`, and `json` output format.
* **Install Docker Engine on Ubuntu:**
  * Add Docker's official GPG key and repository:
    ```bash
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
    sudo apt update && sudo apt install -y docker-ce
    ```
  * Verify Docker engine operation via `sudo docker run hello-world`.

**4. Build, Push, and Deploy Custom Image**

* **Build Custom Container Image:**
  * Prepare workspace directory: `mkdir lightsail-workshop-nginx && cd lightsail-workshop-nginx`.
  * Create custom HTML landing page:
    ```bash
    echo "Welcome to Amazon Lightsail Container workshop" > index.html
    ```
  * Create `Dockerfile` based on Nginx:
    ```dockerfile
    FROM nginx:latest
    COPY ./index.html /usr/share/nginx/html/index.html
    ```
  * Build local image:
    ```bash
    sudo docker build -t nginx-container .
    ```
  * Verify container locally: `sudo docker run -p 8080:80 nginx-container &` and probe with `curl localhost:8080`.
* **Push Image to Lightsail Container Store:**
  * Use AWS CLI with the `lightsailctl` plugin to push the image directly:
    ```bash
    sudo aws lightsail push-container-image --service-name lightsail-container --label nginx-container-hello --image nginx-container
    ```
  * Lightsail registers the image and returns reference tag: `:lightsail-container.nginx-container-hello.1`.
* **Deploy Custom Image to Container Service:**
  * In Lightsail Console -> `lightsail-container` -> **Deployments** -> **Modify your deployment**.
  * Switch image to `:lightsail-container.nginx-container-hello.1`, retaining port 80 routing.
  * Click **Save and deploy**. Wait for deployment to transition to *Active*.
  * Refresh the **Public domain** URL: The web page now displays the custom message *"Welcome to Amazon Lightsail Container workshop"*.

**5. Clean up Lab 46 Resources**

* Delete Container Service `lightsail-container` in Lightsail console.
* Delete build instance `Build-Instance`.
* Delete IAM User `aws-cli` and access keys to maintain account security.


### Week 6 Achievements:

* **Regarding Amazon Lightsail & VPS Management:**
  * Mastered Amazon Lightsail as an economical, predictable, flat-rate cloud computing solution ideal for web hosting and small-business architectures.
  * Understood the practical trade-offs between **OS Blueprints** (customizability and control) and **Application Blueprints** (turnkey deployment speed).
  * Implemented decoupled database architecture by sharing a single Lightsail Managed Database across multiple applications (WordPress, Akaunting), cutting hosting expenses significantly.

* **Regarding Web Application Security, Scaling & Operations:**
  * Realized the necessity of **Static IPs** for preserving persistent network identity and eliminating DNS propagation overhead during server maintenance.
  * Applied security hardening according to the Well-Architected Security Pillar by disabling port 22 (SSH) on firewalls to eliminate unauthorized intrusion attempts.
  * Mastered dual-mode backup mechanisms: scheduled Automated Snapshots and persistent on-demand Manual Snapshots.
  * Successfully performed **Vertical Scaling** by provisioning a larger instance tier from a snapshot and swapping the Static IP with zero domain downtime.
  * Configured proactive metric monitoring and alarm notifications based on CPU burst capacity exhaustion.

* **Regarding Amazon Lightsail Containers:**
  * Gained a solid understanding of serverless container hosting on Lightsail, deploying containerized microservices without orchestration cluster overhead.
  * Mastered deploying from both public registries (Docker Hub) and custom-built private container images.
  * Configured build environments with AWS CLI, Docker CE, and the **`lightsailctl`** plugin to streamline pushing container images to the Lightsail Container Store.
  * Mastered end-to-end resource lifecycle management across compute, containers, databases, networking, and IAM credentials to prevent unexpected charges.
