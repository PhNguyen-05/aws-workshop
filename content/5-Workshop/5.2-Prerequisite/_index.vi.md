---
title: "Điều kiện tiên quyết"
date: 2026-12-20
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

Trước khi triển khai hoặc tái lập workshop, cần chuẩn bị đầy đủ các điều kiện sau:

* Tài khoản AWS có quyền tạo DynamoDB, SQS, Lambda, EventBridge Scheduler, SES, CloudWatch, SNS và IAM role/policy trong region `ap-southeast-1` (Singapore).
* **Node.js / npm** cho backend và Lambda package; **Git** để lấy mã nguồn. Docker, SAM/CDK/Terraform và ECR không được dùng trong quy trình triển khai hiện tại.
* **MongoDB Atlas** replica set/transaction đã cấu hình cho backend.
* **AWS CLI profile** riêng nếu chạy backend local. Không lưu access key, secret, MongoDB URI hay SMTP password trong Git hoặc ảnh/video.
* **SES sender identity** đã xác minh; nếu tài khoản SES còn Sandbox thì email nhận thử cũng phải được xác minh.
* Đọc `backend/AWS_WORKSHOP_DEPLOYMENT.md` và `backend/DYNAMODB_SETUP.md` trong repository ứng dụng trước khi dựng lại.

