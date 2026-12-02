---
title: "Week 9 Worklog"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---


### Week 9 Objectives:

* Understand the overview of **Hybrid DNS** architecture on AWS and the role of **Amazon Route 53** and **Route 53 Resolver** in integrating an on-premises DNS system with AWS cloud infrastructure.
* Clearly distinguish the three core components of Route 53 Resolver: **Outbound Endpoints** (forwarding DNS queries from AWS to on-premises), **Inbound Endpoints** (receiving DNS queries from on-premises into AWS), and **Route 53 Resolver Rules** (`Forward` vs `System`).
* Master internal VPC DNS resolution via the default **VPC+2** address (e.g., `10.0.0.2` for a `10.0.0.0/16` VPC) and understand how AWS automatically injects Elastic Network Interfaces (ENIs) across multiple Availability Zones.
* Practice deploying a secure, high-availability (HA) network infrastructure via **AWS Quick Starts** and **AWS CloudFormation** (`HybridDNS` stack and nested stacks), generating key pair `hybrid-DNS.pem`, and hardening Security Group rules for the Remote Desktop Gateway (RDGW).
* Connect to a Windows **Remote Desktop Gateway (RDGW)** server using an `.rdp` file and decrypt the `StackAdmin` password using the `.pem` private key.
* Deploy **AWS Directory Service (AWS Managed Microsoft Active Directory)** (`onprem.example.com`) across private subnets in two Availability Zones to simulate an on-premises DNS environment.
* Configure bidirectional hybrid DNS resolution: create an Outbound Endpoint (`R53-OutboundEndpoint`), a Resolver Rule (`ForwardToOnPremAD`), and an Inbound Endpoint (`R53-InboundEndpoint`).
* Verify domain resolution for `onprem.example.com` directly from the RDGW server using `nslookup` and `Resolve-DnsName`.
* Master the dependency-aware resource clean-up order (Inbound Endpoint → Disassociate & Delete Resolver Rule → Outbound Endpoint → AWS Managed Microsoft AD → CloudFormation Stack `HybridDNS`) to avoid deletion errors and ongoing charges.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Learn the overview of **Hybrid DNS with Route 53 Resolver (Lab 10):** <br>&emsp; + Hybrid DNS concepts and integrating existing on-premises DNS systems with Amazon Route 53 <br>&emsp; + Roles of Outbound Endpoints, Inbound Endpoints, and Route 53 Resolver Rules <br> - **Preparation:** <br>&emsp; + Generate EC2 Key Pair `hybrid-DNS` (RSA, `.pem`) in Singapore (`ap-southeast-1`) to decrypt the Windows RDGW administrator password <br>&emsp; + Learn about AWS Quick Starts, AWS CloudFormation, and AWS Directory Service <br>&emsp; + Clone template from GitHub `000010-HybridDNS-Route53-Template` | 30/11/2026 | 30/11/2026 | <https://000010.awsfcaj.com/> <br> <https://000010.awsfcaj.com/1-introduce/> <br> <https://000010.awsfcaj.com/2-prerequiste/> <br> <https://000010.awsfcaj.com/2-prerequiste/2.1-createkeypair/> |
| 3 | - **Initialize CloudFormation Stack & Harden Security Group:** <br>&emsp; + Deploy stack `HybridDNS` across `ap-southeast-1a` and `ap-southeast-1c`, set RDGW instance type `t3.2xlarge`, `Number of RDGW Hosts = 1`, key pair `hybrid-DNS`, user `StackAdmin` <br>&emsp; + Wait ~15 minutes for the root stack and 2 nested stacks to reach `CREATE_COMPLETE` <br>&emsp; + Edit Security Group `Enable RDP access from the Internet`: remove unused rules (ports `3391`, `443`), restrict RDP and ICMP source to `My IP` <br> - **Connect to Remote Desktop Gateway (RDGW):** <br>&emsp; + Download RDP file, decrypt `StackAdmin` password with `hybrid-DNS.pem`, and sign in to the Windows RDGW server | 01/12/2026 | 01/12/2026 | <https://000010.awsfcaj.com/2-prerequiste/2.2-launchcloudformation/> <br> <https://000010.awsfcaj.com/2-prerequiste/2.3-security/> <br> <https://000010.awsfcaj.com/3-connecttordgw/> |
| 4 | - **Deploy AWS Managed Microsoft Active Directory (Simulating On-premises DNS):** <br>&emsp; + Open Directory Service Console in `ap-southeast-1`, select **AWS Managed Microsoft AD** (Standard Edition) <br>&emsp; + Configure Directory DNS name `onprem.example.com`, NetBIOS name `onprem` <br>&emsp; + Deploy into VPC `HybridDNS-VPCStack-` across two private subnets (`Private subnet 1A`, `Private subnet 2A`) <br>&emsp; + Wait ~20 minutes for AWS to provision two Domain Controllers; record the two assigned DNS IP addresses (ENIs) | 02/12/2026 | 02/12/2026 | <https://000010.awsfcaj.com/4-setupad/> |
| 5 | - **Set up Hybrid DNS with Route 53 Resolver:** <br>&emsp; + Understand DNS query routing across EC2 (`VPC+2`), Route 53 Resolver, Outbound/Inbound Endpoints, and AWS Managed Microsoft AD <br>&emsp; + Create **Outbound Endpoint** `R53-OutboundEndpoint` (IPv4, `Do53` protocol, SG `d-..._controllers`, auto-assigned IPs in `Private subnet 1A` and `Private subnet 2A`) <br>&emsp; + Create **Route 53 Resolver Rule** `ForwardToOnPremAD` (`Forward` type) for domain `onprem.example.com`, associate VPC `HybridDNS-VPCStack`, and target the two Microsoft AD DNS IP addresses <br>&emsp; + Create **Inbound Endpoint** `R53-InboundEndpoint` (IPv4, `Do53`, two ENIs in private subnets) to receive DNS queries from on-premises into AWS | 03/12/2026 | 03/12/2026 | <https://000010.awsfcaj.com/5-setuphyriddns/> <br> <https://000010.awsfcaj.com/5-setuphyriddns/5.1-createoe/> <br> <https://000010.awsfcaj.com/5-setuphyriddns/5.2-createroute53/> <br> <https://000010.awsfcaj.com/5-setuphyriddns/5.3-createie/> |
| 6 | - **Verify DNS Resolution & Clean Up Resources:** <br>&emsp; + Connect to the RDGW server, verify `onprem.example.com` resolution via `nslookup onprem.example.com` (CMD) and `Resolve-DnsName onprem.example.com` (PowerShell) <br>&emsp; + **Clean up resources in order:** <br>&emsp;&emsp; 1. Delete Inbound Endpoint `R53-InboundEndpoint` <br>&emsp;&emsp; 2. Disassociate VPC from Resolver Rule `ForwardToOnPremAD`, wait 1–2 minutes, then delete Rule <br>&emsp;&emsp; 3. Delete Outbound Endpoint `R53-OutboundEndpoint` <br>&emsp;&emsp; 4. Delete AWS Managed Microsoft AD directory `onprem.example.com` <br>&emsp;&emsp; 5. Delete CloudFormation Stack `HybridDNS` (also deletes both nested stacks) <br> - Summarize week 9 knowledge and write the worklog | 04/12/2026 | 04/12/2026 | <https://000010.awsfcaj.com/5-setuphyriddns/5.4-results/> <br> <https://000010.awsfcaj.com/6-cleanup/> |


### Practice and learning details:

#### Lab 10: Set up Hybrid DNS with Route 53 Resolver

**1. Overview of Amazon Route 53 and Hybrid DNS Architecture**

* Most enterprise organizations operate an existing on-premises DNS infrastructure. When deploying workloads on AWS, **Hybrid DNS** enables seamless name resolution between on-premises DNS systems and **Amazon Route 53**.
* **Amazon Route 53** offers public domain registration, Private Hosted Zones, traffic routing, and recursive domain resolution through **Route 53 Resolver**.
* **Three Core Route 53 Resolver Components for Hybrid DNS:**
  * **Outbound Endpoints:** Send DNS queries from Route 53 Resolver outward to an on-premises DNS system.
  * **Inbound Endpoints:** Act as targets receiving DNS queries from an on-premises DNS system for domains hosted in AWS (such as Private Hosted Zones).
  * **Route 53 Resolver Rules:** Define how specific domain queries are handled:
    * *Forward:* Forwards DNS queries for matching domains (e.g., `onprem.example.com`) through an Outbound Endpoint to target external/on-premises resolvers.
    * *System:* Resolves queries internally using Route 53 (Private DNS zones, VPC DNS, and Public DNS).
* **VPC DNS Traffic Flow:**
  * EC2 instances inside a VPC communicate with Route 53 Resolver at the default **VPC+2** IP address (for example, `10.0.0.2` in a `10.0.0.0/16` VPC).
  * Route 53 Resolver evaluates Resolver Rules to forward matching queries via the Outbound Endpoint to the on-premises DNS server (and receives external queries via the Inbound Endpoint to resolve AWS services or Private Hosted Zones).

**2. Network Infrastructure and Security Preparation**

* **2.1. Generate Key Pair (`hybrid-DNS`):**
  * Navigated to **EC2 -> Key Pairs -> Create key pair** in Singapore (`ap-southeast-1`), named it `hybrid-DNS`, type **RSA**, format **`.pem`**.
  * Saved `hybrid-DNS.pem` securely, as it is required to decrypt the Windows RDGW Administrator password.
* **2.2. Initialize CloudFormation Template (`HybridDNS`):**
  * Leveraged **AWS Quick Starts** (pre-built HA architectures designed by AWS Solution Architects) and **AWS CloudFormation** (IaC).
  * Cloned the template from GitHub: `https://github.com/quywork62/000010-HybridDNS-Route53-Template.git`.
  * Created stack `HybridDNS` in CloudFormation with:
    * Availability Zones: `ap-southeast-1a` and `ap-southeast-1c`.
    * Allowed Remote Desktop Gateway External Access CIDR: `0.0.0.0/0` initially (hardened post-deployment).
    * Key Pair: `hybrid-DNS`; RDGW Instance Type: `t3.2xlarge`; Number of RDGW Hosts: `1` (deployed inside an Auto Scaling Group); Admin User Name: `StackAdmin`.
  * Waited ~15 minutes for the root stack and its two nested stacks (`HybridDNS-VPCStack-...`) to reach `CREATE_COMPLETE`.
* **2.3. Harden Security Group:**
  * In **EC2 -> Security Groups**, selected the group described as *"Enable RDP access from the Internet"*.
  * Under **Edit inbound rules**, deleted unused ports (`3391` and `443`) and restricted both **RDP** and **ICMP** rules to **My IP** to follow least-privilege security.

**3. Connecting to the Remote Desktop Gateway (RDGW)**

* In **EC2 -> Instances**, selected the RDGW instance and clicked **Connect -> RDP Client**.
* Clicked **Download Remote Desktop File** and **Get Password**.
* Uploaded `hybrid-DNS.pem` to **Decrypt Password** for `StackAdmin`.
* Opened the downloaded `.rdp` file and logged into the Windows RDGW desktop session.

**4. Deploying AWS Managed Microsoft Active Directory**

* Used **AWS Directory Service** to deploy **AWS Managed Microsoft AD** across two private subnets to simulate an on-premises DNS system.
* Navigated to **Directory Service Console** (`ap-southeast-1`) -> **Directories -> Set up directory -> AWS Managed Microsoft AD -> Create new AWS managed AD domain**.
* Configured directory details:
  * Edition: **Standard Edition**.
  * Directory DNS name: `onprem.example.com`.
  * Directory NetBIOS name: `onprem`.
  * Set a compliant Admin Password.
* Selected VPC `HybridDNS-VPCStack-` and two private subnets (`Private subnet 1A` and `Private subnet 2A`) across separate AZs.
* Waited ~20 minutes for AWS to provision and promote two Windows Domain Controllers (`Active` status).
* Recorded the **two DNS IP addresses** (ENIs injected into the private subnets) from the Directory ID details page.

**5. Configuring Hybrid DNS with Route 53 Resolver**

* **5.1. Create Route 53 Outbound Endpoint (`R53-OutboundEndpoint`):**
  * Navigated to **Route 53 -> Outbound Endpoints -> Create Outbound Endpoint**.
  * Endpoint name: `R53-OutboundEndpoint`; VPC: `HybridDNS-VPCStack-`; Security group: `d-###....#_controllers` (protecting connections to AWS Managed Microsoft AD).
  * Endpoint Type: **IPv4**; Protocols: **Do53**; RNI Enhanced Metrics & Target Name Server Metrics: **Disable**.
  * Configured automatic IP addresses in `ap-southeast-1a` (`Private subnet 1A`) and `ap-southeast-1c` (`Private subnet 2A`), creating an ENI in each AZ. Waited ~5 minutes for provisioning.
* **5.2. Create Route 53 Resolver Rule (`ForwardToOnPremAD`):**
  * Navigated to **Route 53 -> Rules -> Create rule**.
  * Name: `ForwardToOnPremAD`; Rule type: **Forward**; Domain name: `onprem.example.com`.
  * Selected VPC `HybridDNS-VPCStack` and Outbound Endpoint `R53-OutboundEndpoint`.
  * Entered both **AWS Managed Microsoft AD DNS IP addresses** as targets (using *Add target* for the second IP) and clicked **Submit**.
* **5.3. Create Route 53 Inbound Endpoint (`R53-InboundEndpoint`):**
  * Navigated to **Route 53 -> Inbound endpoints -> Create inbound endpoint** to allow on-premises DNS systems to query Route 53 Private Hosted Zones.
  * Endpoint name: `R53-InboundEndpoint`; VPC: `HybridDNS-VPCStack-`; Security group: `d-###....#_controllers`; Endpoint Type: **IPv4**; Protocols: **Do53**.
  * Configured automatic IPs in `Private subnet 1A` and `Private subnet 2A`. Recorded the assigned Inbound Endpoint ENI IP addresses (which an on-premises DNS forwarder would target in production).
* **5.4. Verify DNS Resolution Results:**
  * Connected to the Windows RDGW server and tested name resolution:
    * Command Prompt: `nslookup onprem.example.com`
    * PowerShell: `Resolve-DnsName onprem.example.com`
  * Both commands successfully resolved `onprem.example.com` to the two AWS Managed Microsoft AD DNS IP addresses, confirming end-to-end forwarding from EC2 (`VPC+2`) through Route 53 Resolver, `ForwardToOnPremAD`, and `R53-OutboundEndpoint`.

**6. Resource Clean-up Order**

* Executed cleanup in strict dependency order so ENIs and VPC dependencies clear cleanly and ongoing charges (especially Managed AD, Resolver Endpoints, and `t3.2xlarge`) stop:
  1. **Delete Inbound Endpoint:** In Route 53 -> Inbound endpoints, selected `R53-InboundEndpoint` -> **Delete** (typed `delete`).
  2. **Disassociate and Delete Resolver Rule:** In Route 53 -> Rules, opened `ForwardToOnPremAD`, selected the VPC and clicked **Disassociate** (typed `disassociate`), waited 1–2 minutes, then clicked **Delete** (typed `delete`).
  3. **Delete Outbound Endpoint:** In Route 53 -> Outbound Endpoints, selected `R53-OutboundEndpoint` -> **Delete** (typed `delete`).
  4. **Delete AWS Managed Microsoft AD:** In Directory Service -> Directories, selected the lab directory -> **Actions -> Delete directory** (typed `confirm`).
  5. **Delete CloudFormation Stack:** In CloudFormation -> Stacks, selected `HybridDNS` -> **Delete**, automatically removing both nested stacks, VPC, Auto Scaling Group, RDGW instance, and Security Groups.


### Week 9 Achievements:

* **Regarding Hybrid DNS Architecture on AWS:**
  * Understood how **Amazon Route 53 Resolver** bridges bidirectional DNS resolution between AWS VPCs and on-premises DNS systems.
  * Distinguished the exact roles of **Outbound Endpoints** (AWS → On-premises), **Inbound Endpoints** (On-premises → AWS), and **Resolver Rules** (`Forward` vs `System`), as well as default VPC DNS resolution via **VPC+2**.

* **Regarding Implementation & Service Integration:**
  * Practiced deploying HA multi-AZ infrastructure rapidly via **AWS Quick Starts** and **CloudFormation** (including nested stacks).
  * Applied post-deployment security hardening by removing unused ports (`3391`, `443`) and locking RDP/ICMP access down to `My IP`.
  * Deployed **AWS Managed Microsoft Active Directory** (`onprem.example.com`) across private subnets and configured Route 53 Resolver forwarding rules.
  * Verified DNS resolution end-to-end from the RDGW server using `nslookup` and `Resolve-DnsName`.

* **Regarding Lifecycle Management & Cost Control:**
  * Mastered the ordered teardown of ENI-dependent hybrid networking resources (Endpoints → Disassociate & Delete Rules → Managed AD → CloudFormation Stack) to prevent deletion blocks and unnecessary charges.
