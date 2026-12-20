---
title: "Prerequisites"
date: 2026-12-20
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

Before deploying or reproducing the workshop, ensure the following requirements are met:

* An AWS account authorized to create DynamoDB, SQS, Lambda, EventBridge Scheduler, SES, CloudWatch, SNS, and IAM roles/policies in `ap-southeast-1` (Singapore).
* **Node.js / npm** for the backend and Lambda package, and **Git** for source control. Docker, SAM/CDK/Terraform, and ECR are not part of the current deployment procedure.
* **MongoDB Atlas** configured as a replica set to support backend transactions.
* A dedicated **AWS CLI profile** when running the backend locally. Do not commit or expose access keys, secrets, MongoDB URIs, or SMTP passwords in screenshots or videos.
* A verified **SES sender identity**. If SES is still in Sandbox mode, verify the test recipient email address as well.
* Review `backend/AWS_WORKSHOP_DEPLOYMENT.md` and `backend/DYNAMODB_SETUP.md` in the application repository before rebuilding.

