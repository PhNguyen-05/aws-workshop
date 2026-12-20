---
title: "Cleanup and References"
date: 2026-12-20
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

> **Data Warning:** Cleanup may delete order/inventory data and stop the backend. Back up required data and perform cleanup only after the demo/review is complete.

### Resource Cleanup Steps

1. Stop the local frontend/backend and publisher/reconciliation processes.
2. Disable and delete remaining **EventBridge schedules**; delete any dedicated schedule group if one was created. Do not delete `default` if other schedules still depend on it.
3. Disable the **SQS event source mapping**, then delete the **Lambda function** (`aura-lips-order-events-handler`) if it is no longer needed.
4. Confirm that no main queue/DLQ message must be retained. Purge only when messages are no longer needed, then delete the main queue (`aura-lips-order-events`) and DLQ (`aura-lips-order-events-dlq`).
5. Delete the **CloudWatch Alarm** (`AuraLips-DLQ-Has-Messages`) and **SNS topic/subscription** (`AuraLips-DLQ-Alerts`) if alerts are no longer needed. Delete `/aws/lambda/aura-lips-order-events-handler` or configure appropriate log retention.
6. Delete Scheduler/Lambda/backend **IAM roles and policies** only after confirming no other application uses them.
7. The **DynamoDB** CloudFormation stack uses `DeletionPolicy: Retain`; deleting the stack does not delete the table (`aura-lips-inventory-InventoryTable-...`). Back up and delete the table separately only after confirming there are no dependencies.
8. Revoke/delete workshop-only access keys and IAM users when no longer needed. Do not leave long-lived credentials active.
9. Review **AWS Billing / Cost Explorer** after cleanup to confirm no billable resources remain.
---

### References

1. [FCAJ — Workshop Guidelines](https://hcm-rules.awsfcaj.com/project/) — Required bilingual report sections, workshop content, architecture, reproducibility, testing, cost, cleanup, and real-product demo evidence.
2. [FCAJ — FCJ Workshop Template](https://github.com/thienluhoan/fcj-workshop-template) — Report structure; this report adapts the Workshop section to Aura Lips Store rather than copying the sample project.
3. `backend/AWS_WORKSHOP_DEPLOYMENT.md` — Account-specific deployment and evidence steps in the application repository.
4. `backend/DYNAMODB_SETUP.md` — Inventory/reservation model and configuration notes.
5. Source code in the application repository: `backend/src/services/inventoryService.js`, `backend/src/services/orderExpiryScheduler.js`, `backend/src/services/orderEventService.js`, `backend/src/services/orderStatusService.js`, `backend/lambda/order-events/index.js`, and `backend/infra/inventory.yaml`.
6. [Aura Lips Store workshop implementation](https://github.com/PhNguyen-05/Aura-lips-store.git) — application repository and AWS integration covered by this workshop.
