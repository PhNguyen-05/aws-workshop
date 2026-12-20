---
title: "AWS Cloud AI Journey: AI in Enterprise & Amazon Bedrock AgentCore"
menuTitle: "Event 3"
date: "2026-11-14"
weight: 3
chapter: false
pre: "<b> 4.3. </b>"
---

### 1. General Information

* **Event Name:** AWS Cloud AI Journey Workshop – Building Production-Ready AI Agents in Enterprise
* **Date:** November 14, 2026
* **Location:** 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
* **Role:** Attendee – listening, discussing and learning about cloud architecture and Amazon Bedrock AgentCore
* **Main Topic:** Moving AI agents from prototype to production in enterprises: cloud foundations, security, integration, observability and the architecture of Amazon Bedrock AgentCore

---

### 2. Workshop Overview

The workshop covered four connected topics:

| Part | Content | Main Message |
|---|---|---|
| 1 | Four cloud pillars for AI, the restaurant analogy and “Use AI Wisely” | AWS manages infrastructure; customers manage their data and usage. |
| 2 | Three enterprise AI challenges and the Cox Automotive and Mobileye cases | Security, integration, observability and evaluation shape success. |
| 3 | Bedrock AgentCore: Runtime, Identity, Memory and Observability | Operating agents is a major part of the production challenge. |
| 4 | Reference Multi-AZ architecture | Combine ECS, Bedrock, DynamoDB, IAM, CloudWatch and Budgets. |

---

### 3. Key Takeaways

#### Part 1: Four Cloud Pillars for AI and Using AI Wisely (“Restaurant Analogy”)

The speaker used a restaurant chain to illustrate the shared responsibility model: AWS manages the kitchen and equipment, while customers manage their recipes, customer data and how the kitchen is used.

**a) Security**

* **AWS KMS:** encrypt data, like protecting recipes and customer information.
* **AWS IAM:** control access according to least privilege, like deciding who may enter the kitchen.
* **Guardrails:** help address AI specific risks such as prompt injection and inappropriate output.

**b) Elastic Scalability**

* A fixed kitchen keeps 60 stations running even when demand is low. An elastic kitchen can scale to 52 at 2 p.m. and down to 42 at 4 p.m. as demand changes.
* AWS Lambda runs code in response to events, Auto Scaling adjusts capacity, and load balancers distribute traffic.

**c) Reliability and Cost Efficiency**

* Reliability uses health checks, retries, failover and alarms, like keeping a spare oven ready.
* Cost efficiency uses pay per use pricing, right sizing and caching to avoid unnecessary resource consumption.

**d) AWS Tools for AI**

| Service | Role | Restaurant Analogy |
|---|---|---|
| **AWS Lambda** | Run event driven code without managing servers | Temporary staff |
| **Amazon Bedrock** | Access foundation models through APIs | Hire a skilled chef |
| **Amazon Bedrock AgentCore** | Operate agents with runtime, memory and identity capabilities | Restaurant manager |

**e) “Use AI Wisely”**

* Use a large model as the head chef or orchestrator for coordination and decisions.
* Delegate smaller tasks to smaller, less expensive models.
* Cache repeated requests where appropriate to reduce model calls, cost and latency.

#### Part 2: Enterprise AI – Three Challenges and Case Studies

The workshop grouped the challenges into security and scalability, integration and context, and observability and evaluation.

**Case Study 1 – Cox Automotive (Security and Scalability)**

* Cox manages multiple brands, including Autotrader, Kelley Blue Book, Dealertrack and vAuto. Agents need access to sensitive customer data, making consistent security, least privilege and reference architectures important.
* The shared platform reportedly brought 17 of 57 initial agent ideas into production. FleetMate reduced fleet repair estimates from 8–48 hours to 30 minutes; its first version took four days to build.
* The case reported handling a tenfold load increase without a proportional cost increase and reaching a production application within one month of starting with agents.
* A shared security and architecture foundation helps teams scale solutions consistently.

**Case Study 2 – Mobileye (Integration and Context)**

* With more than 230 million EyeQ chips deployed, 66% of support tickets concerned routine status questions. Engineers needed about 15 clicks across backend systems to answer them; rules alone did not cover the variety of questions.
* The hybrid design kept a local orchestrator on premises to retrieve tickets and post responses, without opening inbound access from AWS to the internal network.
* A support agent on AgentCore used a data pipeline through MCP (Model Context Protocol) to access live data, logs and errors at inference time. AWS Secrets Manager managed secrets and an LLM gateway for Claude controlled quotas.
* Useful agents need current context and secure integration with internal systems.

**Observability and Evaluation – “Agents don't throw errors”**

* An agent can return a plausible but incorrect answer without a traditional error. Trace inputs, tool calls, outputs, latency and token usage.
* Validate schemas and business rules in code, use an LLM as a judge with a rubric, and conduct red teaming before release.
* The workshop reported that Mobileye reached 98% against a 95% target; Duolingo evaluated actual output differences rather than prose.

#### Part 3: Amazon Bedrock AgentCore Architecture

**a) AgentCore and Strands Agents SDK**

* The model interprets and generates responses; the agent application built with Strands coordinates models and tools; AgentCore provides production operations capabilities.
* Managed Runtime handles compute, session isolation and scaling. Developers own business rules, data, tools and testing.

**b) AgentCore Identity – Inbound and Outbound Authentication**

* Inbound authentication verifies and authorizes users entering the agent, for example with JWT or IAM and Amazon Cognito.
* Outbound authentication controls the agent's access to resources and tools on behalf of a user.
* A Workload Access Token (WAT) supports workload identity and user context in the identity flow. The flow includes inbound authentication, identity capture, agent execution, outbound credential retrieval and the tool call to an API or gateway.

**c) AgentCore Memory – Context for Agents**

* Context can include system prompts, retrieved documents, tools, instructions, message history and memory.
* Challenges include storage scale, refresh, integration complexity, privacy, security, retrieval accuracy and observability.
* Short term memory stores interaction events; long term memory asynchronously extracts information using strategies such as semantic memory, user preferences, summarization and episodic memory.
* Enterprise designs should account for encryption, namespace isolation and network controls.

**d) AgentCore Observability – “You cannot fix what you cannot see!”**

* Observability supports compliance, governance, traceability, lineage, cost visibility, troubleshooting, latency analysis and explainability.
* OpenTelemetry can connect agent telemetry (runtime, framework and evaluations) with service telemetry (memory, identity, gateway, browser and code interpreter).
* Data can be sent to dashboards or third party tools to inspect trajectories, spans, token usage, latency, model calls and tool inputs and outputs.

#### Part 4: Reference AWS Multi-AZ Architecture

* **Network and compute:** a VPC spans two Availability Zones, with public subnets for ALB and NAT gateways and private subnets for Amazon ECS running a Strands agent. Images come from Amazon ECR.
* **AI, data and integration:** Amazon Bedrock, Amazon DynamoDB for state and data, and Tavily for search.
* **Security:** AWS IAM and AWS Secrets Manager.
* **Monitoring:** Amazon CloudWatch and Langfuse.
* **Cost management:** AWS Cost Explorer and AWS Budgets.

---

### 4. Event Photos

![AWS Cloud AI Journey check-in, November 14](/images/4-Event/event3/event3-checkin.jpg)

![AI in the Enterprise slide](/images/4-Event/event3/event3-ai-enterprise.jpg)
*Slide on AI in the enterprise.*

![From prototype to production slide](/images/4-Event/event3/event3-prototype-to-production.jpg)
*Slide on moving from prototype to production.*

![The Core of Agent slide](/images/4-Event/event3/event3-agent-core.jpg)
*Slide on the core components of an agent.*

---

### 5. Lessons Learned and Personal Contributions

#### Lessons Learned

1. **Use AI wisely.** Combine a large orchestrator with smaller models and caching to manage cost and latency.
2. **Separate agent security boundaries.** Understand inbound and outbound authentication, WAT and hybrid designs that avoid inbound access to internal networks.
3. **Context determines agent quality.** Short and long term memory, RAG and live data through MCP help agents answer in context.
4. **Agents need continuous evaluation.** Use tracing with OpenTelemetry, CloudWatch or Langfuse, and evaluate outputs with rules, schemas, model judges and red teaming.
5. **Production needs a shared foundation.** Cox Automotive illustrates how standard platforms can help teams scale agents safely and quickly.

#### Personal Contributions and Application

* Organized more than 30 technical workshop slides into a detailed Hugo report using the `fcj-workshop-template` structure for personal reference and sharing with the FCJ community.
* Apply Multi-AZ architecture, public and private subnets, IAM, Secrets Manager, CloudWatch and Budgets to personal AWS projects.
* Design memory and observability for AI applications and measure output quality as well as whether the application runs.
