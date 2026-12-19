---
title: "Event 1"
date: 2026-10-02
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam

### General Information

* **Event Name:** Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam
* **Date:** October 2, 2026
* **Location:** 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City
* **Speaker:** Dr. Werner Vogels (VP & CTO, Amazon)
* **Role:** Attendee – AWS Study Group / First Cloud AI Journey (FCJ) Community Member
* **Topic:** Building large-scale systems at Amazon/AWS, the role of developers in the AI era, and the direction of Cloud & AI development in Vietnam

---

### Session Overview

The Fireside Chat was an open conversation between **Dr. Werner Vogels** and the Vietnamese developer community, centered around three main topics:

1. Why and how AWS and Amazon DynamoDB were born.
2. What qualities define a strong developer in the new era.
3. How to leverage AI to move faster without losing ownership and accountability for the product.

---

### Key Takeaways

#### 1. Engineering Culture & the Birth of AWS/DynamoDB

* **Why Amazon had to build its own systems:**
  * As Amazon experienced exponential growth, off-the-shelf commercial software (especially relational databases) could no longer handle the scale and load of the platform.
  * Rather than accepting the limitations of existing tools, the engineering team chose to build custom solutions tailored to real-world workloads. DynamoDB emerged from this effort.
* **Data-driven design decisions:**
  * By analyzing production query patterns, the team discovered that roughly **70% of database queries were key-value lookups** that did not require the full complexity of the relational model (complex joins, multi-table constraints).
  * Consequently, designing a specialized, simple, and virtually infinitely scalable system for key-value workloads made far more sense than forcing a relational database to serve every use case.
  * Lesson: **architectural decisions should begin by measuring and understanding how a system is actually used**, not by making assumptions.
* **Focus on Meaningful Metrics:**
  * Instead of looking only at median latency, the team tracks extreme tail percentiles such as **P99.9**.
  * Why: medians hide the experience of the slowest users. At large scale, 0.1% of requests still represents a massive number of users, and edge cases are often where design flaws first surface.
* **Eliminating Single Points of Failure & Game Days:**
  * Core principle: no single component should be able to bring down the entire system.
  * **Game Days** are proactive fault-injection exercises—such as intentionally disconnecting a Data Center's network—to verify that the system fails over and recovers as designed.
  * Significance: reliability cannot be assumed ("hoping it will work"); it must be empirically validated before real incidents occur.
* **Transforming the Economics of IT:**
  * Previously, organizations had to pay upfront and sign long-term infrastructure contracts, often resulting in over-provisioning or capacity shortages.
  * The **Pay-as-you-go** model allows customers to pay only for what they use and scale elastically with demand, empowering small teams and startups with cost control and faster experimentation.

#### 2. The "Renaissance Developer" Concept

* **5 Core Qualities:**
  1. **Curiosity / Lifelong Learning:** technology evolves continuously; those who learn rapidly and proactively ask questions adapt best.
  2. **System Thinker:** viewing the product as a holistic system of interacting components rather than optimizing isolated snippets of code.
  3. **Communicator:** conveying ideas clearly, listening actively, and clarifying requirements.
  4. **Owner:** taking end-to-end accountability for outcomes.
  5. **Polymath:** following the **T-shaped developer** model—deep expertise in one domain (vertical bar) paired with broad familiarity across adjacent domains (horizontal bar).
* **Communication – the most underrated yet critical skill:**
  * Developers must ask the right questions to uncover the customer's or business's **real problem**, rather than blindly implementing literal specifications.
  * They must also explain **trade-offs** in language non-technical stakeholders can understand. For instance, choosing 99.99% availability over 99.9% incurs substantially higher costs, and customers need that clarity to decide which level truly fits their needs.

#### 3. Mastering AI & Product-Building Mindset

* **AI is a tool, not an accountable owner:**
  * AI can be compared to a compiler in that it translates intent into code, but differs fundamentally because its input is ambiguous **natural language**—meaning its output cannot be blindly trusted.
  * Therefore, developers cannot simply "hand everything off" to AI without thorough verification.
* **Ownership and risk-proportional review:**
  * The developer remains accountable for the final product.
  * Review rigor should match risk: code touching **security, personally identifiable information (PII), finance, or healthcare** requires far deeper scrutiny than a simple UI component.
* **Working Backwards combined with AI prototyping:**
  * *Working Backwards* is a customer-centric process: writing a PR/FAQ (Press Release and Frequently Asked Questions) for a product **before writing code** to clarify its value proposition.
  * Today, this pairs naturally with AI-assisted rapid prototyping to validate ideas earlier and at lower cost before committing to full engineering investment.
* **Pride in engineering craftsmanship:**
  * Many of the finest engineering achievements (fraud prevention, system optimization, keeping services consistently reliable) remain **invisible** to end users—when they work well, nobody notices.
  * Developers should take pride in this quiet, foundational work.

---

### Event Photos & Check-in Proof

![Check-in photo at Fireside Chat with Dr. Werner Vogels](/images/4-Event/event1/event1-checkin.jpg)

![Event title screen for Fireside Chat with Dr. Werner Vogels – October 2, 2026](/images/4-Event/event1/event1-title-screen.jpg)

![Dr. Werner Vogels speaking during the Fireside Chat session at the AWS Vietnam office](/images/4-Event/event1/event1-session.jpg)

![Networking moment with Dr. Werner Vogels and the First Cloud AI Journey community](/images/4-Event/event1/event1-networking.jpg)

---

### Lessons Learned & Personal Application

#### Lessons Learned

1. **Start with the problem, not the technology.** Avoid chasing hype blindly, such as forcing AI onto every problem. Understand the user's real problem first, then choose the most suitable and cost-effective tool.
2. **Make data-driven decisions.** The 70% key-value query insight demonstrates that measuring actual usage prevents over-engineering and misguided designs.
3. **Cultivate a T-shaped mindset.** Maintain deep core expertise while broadening knowledge across adjacent areas (UI/UX, business domain, security) to communicate and collaborate better within a team.
4. **Communication is a core engineering skill.** Asking clarifying questions, refining requirements, and explaining trade-offs (availability, cost, complexity) matter just as much as writing correct code.
5. **Maintain accountability when using AI.** When using AI to write code or build prototypes, always review carefully and take full responsibility for quality and reliability—especially around security and user data.
6. **Design for failure.** A resilient system is not one that never fails, but one verified to recover gracefully when failures happen (the Game Days mindset).

#### Personal Contributions & Application

* **Knowledge sharing:** compiled session notes and key takeaways from the Fireside Chat to share with teammates and the FCJ community.
* **Applying to projects:**
  * Track meaningful **metrics** (focusing on real user experience and tail latencies/edge cases rather than averages alone) when evaluating system performance.
  * Design architectures to **minimize single points of failure** in internship AWS projects.
  * Write a brief value statement (in the spirit of Working Backwards) before implementing new features.
  * Thoroughly review AI-assisted code, prioritizing checks on security and user data handling.
