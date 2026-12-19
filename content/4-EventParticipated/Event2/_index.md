---
title: "Event 2"
date: 2026-10-24
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# First Cloud AI Journey: Weekly Meet Up 24/10

### 1. General Information

* **Event Name:** First Cloud AI Journey: Weekly Meet Up 24/10
* **Date:** October 24, 2026
* **Location:** 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
* **Speakers:**
  * **Kiet Tran** (Revve)
  * **Long Huynh** (DevSecOps, Styl Solution)
  * **Thinh** (Styl Solution)
  * **Xuan An**
  * **Khoa Kieu** (Technical Lead) and **Nghi Danh** (AWS Community Builder)
* **Role:** Attendee – participating in technical sessions, live demos, and Q&A with the First Cloud AI Journey (FCJ) community

---

### 2. Meet Up Overview

The Weekly Meet Up featured **4 technical sessions**, progressing from enterprise AI applications to multi-account infrastructure governance, automated security testing, and next-generation AI coding tools on AWS:

| Session | Topic | Speaker(s) |
|---|---|---|
| 1 | Building a Production Voice AI Agent for Contact Centers & Recruiting | Kiet Tran (Revve) |
| 2 | Multi-Account Resource Management and Sharing with AWS RAM | Long Huynh (Styl Solution) |
| 3 | Automated Security Testing with AWS Security Agent | Thinh (Styl Solution) |
| 4 | Amazon Bedrock AgentCore and Kiro / Kiro Crew Applications | Xuan An, Nghi Danh, Khoa Kieu |

---

### 3. Key Takeaways

#### Session 1: Building a Production Voice AI Agent for Contact Centers & Recruiting

**a) The Latency Challenge**
* In natural human-to-human conversation, the pause before the other person responds is only around **200ms**.
* A Voice AI system must minimize *latency* so callers do not grow impatient or feel like they are talking to a machine. In the real-world system shared during the session, response latency reached roughly **1.8 seconds** per turn.

**b) 3 Common Voice AI Architectures**
1. **Cascaded (STT → LLM → TTS):** the most widely adopted architecture today. On AWS, this can be built with Amazon Transcribe (STT), Amazon Bedrock (LLM), and Amazon Polly (TTS).
   * *Drawback:* latency accumulates across each stage.
   * *Biggest advantage:* easy to fine-tune each component individually for **Vietnamese** and domain-specific vocabulary.
2. **Speech-to-Speech (S2S):** accepts and generates audio directly for very fast, natural interactions, but is currently best suited for simple tasks, with limited Vietnamese language support.
3. **Full Speech-to-Speech (with background reasoning):** an S2S model handles real-time conversation while a background reasoning model executes complex, long-running tasks. This is seen as the future direction.

**c) Production Call-Processing Flow**

`Caller → SIP Server → Media Server (WebRTC over UDP) → Noise Cancellation → VAD → LLM → TTS`

* **SIP Server:** receives incoming calls from the telephone network.
* **Media Server (WebRTC over UDP):** streams audio in real time. UDP is preferred because it prioritizes speed over retransmitting dropped packets.
* **Noise Cancellation:** filters out traffic and background noise so STT transcribes more accurately.
* **VAD (Voice Activity Detection):** detects when the caller finishes speaking so the AI knows when to reply, avoiding interruptions or awkward silences.

**d) Deployment and Real-World Costs**
* The platform is deployed **Multi-AZ** for high availability, uses **GPUs** to host STT/TTS models, and connects securely over **AWS PrivateLink**.
* Actual operating cost (infrastructure, tokens, hosting) is around **3,000 VND per call**, a practical benchmark for comparing feasibility against human staffing costs.

**e) Live Demo and Practical Lessons**
* **Demo:** an AI recruiter named **Mai** placed a live preliminary interview call for a Cloud Engineer role—asking about EC2/S3/EKS experience, a 3-tier application design question across public/private subnets, salary expectations, and scheduling the next round.
* **Notes for Vietnamese:**
  * English benchmarks do not translate directly to Vietnamese, especially for VAD turn-taking detection and TTS handling of abbreviations (e.g., "500k" must be normalized into spoken words before synthesis).
  * **Guardrails** are always required to validate and moderate responses before speaking them to customers.

#### Session 2: Multi-Account Resource Management and Sharing with AWS RAM

**a) Enterprise Challenge**
* In a **Multi-Account / Landing Zone** setup, accounts are separated into OUs such as Infrastructure, Security, and Workloads (Prod / Non-Prod / Data / AI). Organizations want to avoid repeatedly configuring networking resources and policies for every single account.

**b) AWS Resource Access Manager (RAM)**
* Enables sharing resources with a specific account, an OU, an entire Organization, or even external accounts outside the Organization. Supports over **40 service types**, with **no additional charge for RAM itself** (you only pay for the underlying resources used).
* Representative resource groups:
  * **Networking** (VPC Subnets, Security Groups, Transit Gateway, etc.): member accounts can launch EC2/Lambda directly into subnets centrally managed by a shared services account.
  * **Reserved EC2 Instances:** share unused capacity across accounts.

**c) Security Governance and Auditing**
* Effective access is the **intersection** of three layers: **RAM Permissions**, **IAM Policies**, and **SCPs** (Service Control Policies, acting as the Organization's permission guardrails).
* **Auditing and monitoring:** use **Amazon EventBridge** to send alerts when resources are shared, and log all activity to **AWS CloudTrail**.
* **Deployment:** prefer **Terraform / CloudFormation** (Infrastructure as Code) over manual Console changes.
* **Cost note:** when sharing across accounts or Regions, always map the exact **AZ ID** (not the AZ name) to avoid unexpected cross-AZ data transfer charges.

#### Session 3: Automated Security Testing with AWS Security Agent

**a) 3 Core Capabilities**
1. **Design Review:** evaluates architecture diagrams or Terraform code to detect vulnerabilities—such as an EC2 instance exposed directly to the Internet in a public subnet. Free tier: 200 reviews/month for the first 2 months.
2. **Security Review:** integrates directly into GitHub/GitLab Pull Requests or CI/CD pipelines to automatically scan application flows, comment on vulnerabilities, and propose fixes. Free tier: 1,000 reviews/month.
3. **Automated Pentest:** automatically maps an *attack graph* and tests the application like a real user (filling in login forms, interacting with the UI). Free tier: 400 task hours/month during a 2-month trial.

**b) Practical Guidelines**
* Run pentests **only on SIT/UAT** environments—never on **Production**, as the agent can modify or disrupt live data.
* Output includes severity levels (High/Medium, etc.), detailed descriptions, **reproduce steps**, and **evidence** so engineers can verify findings independently.
* **Q&A takeaway:** many student teams still accidentally push **API keys** to public Git repositories. When connecting internal source control (e.g., self-hosted GitLab) to cloud services, follow the **Shared Responsibility Model**—AWS is responsible for security *of* the Cloud, while customers are responsible for security *in* the Cloud.

#### Session 4: Amazon Bedrock AgentCore and Kiro / Kiro Crew Applications

**a) Amazon Bedrock AgentCore** (bridging AI Agents from prototype to production)
* **AgentCore Runtime:**
  * A secure serverless runtime that runs each session inside an isolated **MicroVM**, ensuring complete separation between users.
  * Runs on EC2 Spot Instances for cost efficiency, billing CPU only while executing.
  * Developers simply package their code as a Docker image (pushed to ECR) or a zip archive (S3).
* **AgentCore Memory:**
  * **Short-term Memory:** stores raw conversation history per *session ID*, supporting Git-style *branching* so sub-agents do not pollute each other's context (e.g., a flight-booking agent vs. a hotel-booking agent).
  * **Long-term Memory:** asynchronously extracts **Summaries**, **User Preferences**, **Semantic Facts**, and **Episodic Memory**, reducing token usage and personalizing user experiences.

**b) Kiro and Kiro Crew (Automation Demo for Tech Leads)**
* **Spec-driven Development:** a development approach that starts with clear specifications, supported by **steering files** (Markdown files instructing the AI on project conventions and standards).
* **Kiro Crew:** runs 24/7 on a VPS/EC2 instance and connects through **Telegram / Slack / Discord**. Developers can monitor AWS status (RDS CPU, storage), receive scheduled news digests (*cron jobs*), or trigger Pull Requests remotely without opening a laptop.
* **Security Guardrails:**
  * Automatically *masks* secrets and Access Keys in chat history.
  * Blocks destructive infrastructure deletion commands unless explicitly *approved* by a human.
* **Custom Code Review App Demo:** a Tech Lead built a lightweight Kiro app to automatically review security standards, logging, and REST API conventions against internal docs and post comments directly onto GitHub Pull Requests—freeing the Tech Lead to focus on business logic.
* **Context and Cost Management:** proactively prune outdated memory/steering files and enable *auto-compact* to prevent context window bloat, since oversized contexts both waste tokens and degrade response quality.

---

### 4. Event Photos

![Session 1 – Hear, Think, Speak: Building a Vietnamese voice-AI contact center on AWS](/images/4-Event/event2/event2-session1-voice-ai.jpg)

![Session 1 – Why contact centers, why now](/images/4-Event/event2/event2-session1-contact-center.jpg)

![Session 2 – AWS Resource Access Manager (Multi-Account)](/images/4-Event/event2/event2-session2-aws-ram.jpg)

![Session 3 – Meet the Frontier Agent (AWS Security Agent)](/images/4-Event/event2/event2-session3-security-agent.jpg)

![Session 4 – Kiro Crew: All in One Your Companion](/images/4-Event/event2/event2-session4-kiro-crew.jpg)

---

### 5. Lessons Learned and Personal Contributions

#### Lessons Learned

1. **Shipping AI to production is a systems engineering problem, not just calling an LLM API.** It requires addressing latency, noise cancellation, data protection (masking secrets), short/long-term memory and context window management, and per-interaction costs (e.g., ~3,000 VND/call in Session 1).
2. **Architecture must fit the language and use case.** Cascaded pipelines are easier to tune for Vietnamese than S2S models, and English benchmarks cannot be applied verbatim to Vietnamese.
3. **Govern infrastructure and security from day one.** Multi-Account setups with AWS RAM + SCP + CloudTrail enable safe, controlled, and efficient resource sharing; prefer IaC (Terraform/CloudFormation) over manual configuration.
4. **Security is a habit, not a final step.** Never expose API keys in Git; adopt automated checks (Design Review, Security Review in CI/CD) early, and run pentests only in test environments.
5. **Use AI with discipline.** With tools like Kiro, maintain steering files, regularly compact/clean context, and always keep a **human-in-the-loop** for actions affecting infrastructure or deleting data.

#### Personal Contributions & Application

* Took detailed notes and structured all 4 sessions into an FCJ-standard report for personal review and sharing with the community.
* Applying to personal projects:
  * Carefully review public/private subnet configurations and manage environment variables/API keys securely (never committing them to Git).
  * Evaluate latency and operating costs when integrating AI models into web/cloud applications.
  * Experiment with spec-driven development and steering files when working with AI coding assistants.
