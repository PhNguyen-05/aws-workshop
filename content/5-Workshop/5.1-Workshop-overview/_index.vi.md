---
title: "Tổng quan Workshop"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

Aura Lips Store là website thương mại điện tử hiện có, dùng React/Vite ở frontend, Node.js/Express ở backend và MongoDB Atlas cho dữ liệu ứng dụng. Workshop bổ sung AWS cho quản lý tồn kho/reservation, xử lý sự kiện đơn hàng, gửi email và xử lý reservation hết hạn. Backend Express vẫn chạy độc lập; workshop **không triển khai Express trên ECS/ECR** và chưa có CI/CD pipeline.

Mục tiêu của workshop là kiểm tra tồn kho theo dữ liệu dùng chung trước khi nhận đơn, tách việc gửi email khỏi request đặt hàng, thử lại sự kiện lỗi qua SQS/DLQ và giải phóng reservation hết hạn bằng EventBridge Scheduler với reconciliation làm phương án dự phòng.

### Các dịch vụ sử dụng

| Dịch vụ | Vai trò trong workshop |
| :--- | :--- |
| **Amazon DynamoDB** | Lưu stock và reservation; ghi trạng thái xử lý email theo event ID. |
| **Amazon SQS + DLQ** | Nhận event đơn hàng và event hết hạn; giữ message lỗi sau khi vượt ngưỡng retry. |
| **AWS Lambda** | Xử lý SQS, cập nhật DynamoDB và gửi email qua SES. |
| **Amazon EventBridge Scheduler** | Tạo lịch chạy một lần cho reservation hết hạn, target là SQS chính. |
| **Amazon SES** | Gửi email trạng thái đơn hàng đến khách hàng. |
| **Amazon CloudWatch** | Lưu Lambda logs và đánh giá metric số message trong DLQ. |
| **Amazon SNS** | Phát cảnh báo CloudWatch Alarm tới email subscription đã xác nhận. |

### Ánh xạ AWS Well-Architected Framework

| Pillar | Áp dụng trong workshop |
| :--- | :--- |
| **Security** | IAM role/policy tách theo backend, Scheduler và Lambda; giới hạn quyền theo tài nguyên; credentials nằm ngoài mã nguồn. |
| **Reliability** | DynamoDB conditional transactions, SQS retries/DLQ, xử lý partial batch failure trong Lambda, Scheduler expiry và backend reconciliation fallback. |
| **Performance Efficiency** | SQS tách xử lý email khỏi request checkout; DynamoDB `PAY_PER_REQUEST` và Lambda co giãn theo lượt gọi. |
| **Cost Optimization** | Ước tính bằng Pricing Calculator, dùng dịch vụ trả phí theo mức sử dụng, có quy trình cleanup; Scheduler chưa được thêm vào bản export hiện tại. |
| **Operational Excellence** | Hướng dẫn tái lập, CloudWatch Logs/Alarm, SNS endpoint Confirmed và test cases có đối chiếu ID. |

