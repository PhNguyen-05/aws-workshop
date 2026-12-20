---
title: "Workshop Overview"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

Aura Lips Store is an existing e-commerce application built with React/Vite, Node.js/Express, and MongoDB Atlas. This workshop adds AWS services for inventory reservations, asynchronous order events, email notifications, and reservation expiry. The Express backend runs independently; this workshop **does not deploy Express on ECS/ECR** and does not yet include a CI/CD pipeline.

The workshop aims to check shared inventory before accepting an order, move email work out of the checkout request, retry failed events through SQS/DLQ, and release expired reservations through EventBridge Scheduler with backend reconciliation as a fallback.

### Services Used

| Service | Purpose |
| :--- | :--- |
| **Amazon DynamoDB** | Stores stock and reservations; records email-processing state keyed by event ID. |
| **Amazon SQS + DLQ** | Receives order and expiry events; retains messages after failed retries. |
| **AWS Lambda** | Processes SQS messages, updates DynamoDB, and sends emails through SES. |
| **Amazon EventBridge Scheduler** | Creates a one-time expiry schedule targeting the main SQS queue. |
| **Amazon SES** | Sends order-status emails to customers. |
| **Amazon CloudWatch** | Stores Lambda logs and evaluates the DLQ visible message metric. |
| **Amazon SNS** | Delivers CloudWatch Alarm notifications to a confirmed email subscription. |

### AWS Well-Architected Mapping

| Pillar | Workshop Implementation |
| :--- | :--- |
| **Security** | Separate backend, Scheduler, and Lambda IAM roles/policies; scope permissions to specific resources; keep credentials out of source code. |
| **Reliability** | Conditional DynamoDB transactions, SQS retries/DLQ, Lambda partial-batch failure handling, Scheduler expiry, and backend reconciliation fallback. |
| **Performance Efficiency** | SQS decouples email processing from checkout; DynamoDB `PAY_PER_REQUEST` and Lambda scale by request volume. |
| **Cost Optimization** | Pricing Calculator estimate, usage-based services, cleanup steps; Scheduler usage is not yet included in the current export. |
| **Operational Excellence** | Reproducible deployment guide, CloudWatch Logs/Alarm, Confirmed SNS endpoint, and tests correlated by order/event IDs. |
