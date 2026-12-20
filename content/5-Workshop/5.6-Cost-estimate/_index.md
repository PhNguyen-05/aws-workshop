---
title: "Cost Estimate and Optimization"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

The **"Aura-Lips-Workshop"** AWS Pricing Calculator estimate was exported to CSV/JSON on **December 20, 2026**. Its estimated total is **USD 0.321020009** for the entered usage assumptions. This is a pre-discount estimate, not an actual bill or guaranteed monthly charge.

| Service | Usage Assumptions in Export | Estimated Cost (USD) |
| :--- | :--- | ---: |
| **Amazon CloudWatch** | 0.01 GB log ingest; 0.0015 GB-Mo storage; 1 alarm | 0.107045 |
| **AWS Lambda** | 3,000 requests; 281.25 Lambda-GB-Seconds | 0.005288 |
| **Amazon DynamoDB** | 3,000 read units; 6,000 write units; 1 GB-Mo | 0.004688 |
| **Amazon SES** | 2,000 recipients sent | 0.200000 |
| **Amazon SNS** | 10 requests; 10 SMTP delivery attempts | 0.000000 |
| **Amazon SQS** | 10,000 requests | 0.004000 |
| **Total** | | **0.321020** |

### Estimate Limitations

The current export has no **EventBridge Scheduler** line item, so Scheduler usage is not modeled in this total. The 2,000 SES recipients and request counts are calculator assumptions, not observed production traffic. No evidence of an AWS Budget or billing alert has been provided yet.

### Cost Optimization

* Use DynamoDB **on-demand (`PAY_PER_REQUEST`)** for the workshop's low traffic.
* Let **Lambda** and **SQS** scale strictly with actual demand.
* Set suitable **CloudWatch log retention** policies to avoid unbounded storage costs.
* Remove or disable test resources after completing the lab.
* Configure an **AWS Budget** if budget alerts are required.
* Add **EventBridge Scheduler** usage to the Pricing Calculator before finalizing the cost section.
