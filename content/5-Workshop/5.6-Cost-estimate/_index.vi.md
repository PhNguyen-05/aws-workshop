---
title: "Ước tính chi phí và Tối ưu"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

AWS Pricing Calculator estimate **"Aura-Lips-Workshop"** được export thành CSV/JSON ngày **20/12/2026**; tổng ước tính hiển thị là **0.321020009 USD** theo giả định usage đã nhập. Con số này là dự toán trước discount, không phải hóa đơn thực tế hay cam kết chi phí tháng.

| Dịch vụ | Giả định usage trong export | Estimated cost (USD) |
| :--- | :--- | ---: |
| **Amazon CloudWatch** | 0.01 GB log ingest; 0.0015 GB-Mo storage; 1 alarm | 0.107045 |
| **AWS Lambda** | 3,000 requests; 281.25 Lambda-GB-Second | 0.005288 |
| **Amazon DynamoDB** | 3,000 read units; 6,000 write units; 1 GB-Mo | 0.004688 |
| **Amazon SES** | 2,000 recipients sent | 0.200000 |
| **Amazon SNS** | 10 requests; 10 SMTP delivery attempts | 0.000000 |
| **Amazon SQS** | 10,000 requests | 0.004000 |
| **Tổng** | | **0.321020** |

### Giới hạn của bản ước tính

File export hiện không có dòng **EventBridge Scheduler**; tổng trên chưa mô hình hóa usage của Scheduler. Lượng SES 2,000 recipients và các request count là giả định calculator, không phải lưu lượng quan sát thực tế. AWS Budgets/chi phí alert chưa có bằng chứng đã cấu hình.

### Biện pháp tối ưu chi phí

* Dùng DynamoDB **on-demand (`PAY_PER_REQUEST`)** cho workshop tải thấp.
* Giữ **Lambda** và **SQS** xử lý theo nhu cầu thực tế.
* Đặt **CloudWatch log retention** phù hợp để tránh lưu trữ log vĩnh viễn.
* Xóa/tắt tài nguyên thử nghiệm sau khi hoàn thành lab.
* Tạo **AWS Budget** nếu cần cảnh báo ngân sách.
* Cập nhật calculator với usage của **EventBridge Scheduler** trước khi nộp bản cost cuối.

