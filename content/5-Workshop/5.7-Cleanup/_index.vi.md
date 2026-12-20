---
title: "Dọn dẹp tài nguyên và Tài liệu tham khảo"
date: 2026-12-20
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

> **Cảnh báo dữ liệu:** Dọn dẹp có thể xóa dữ liệu đơn hàng/tồn kho và làm ngừng backend. Sao lưu dữ liệu cần giữ và chỉ thực hiện sau khi demo/chấm điểm kết thúc.

### Các bước dọn dẹp tài nguyên

1. Dừng frontend/backend local và các tiến trình publisher/reconciliation.
2. Disable rồi xóa các **EventBridge schedules** còn lại; xóa schedule group riêng nếu workshop đã tạo. Không xóa `default` nếu còn schedule khác cần dùng.
3. Disable **SQS event source mapping**; sau đó xóa **Lambda function** (`aura-lips-order-events-handler`) nếu không còn dùng.
4. Xác nhận DLQ/main queue không còn message cần giữ. Chỉ purge khi chắc chắn không cần dữ liệu; sau đó xóa queue chính (`aura-lips-order-events`) và DLQ (`aura-lips-order-events-dlq`).
5. Xóa **CloudWatch Alarm** (`AuraLips-DLQ-Has-Messages`) và **SNS topic/subscription** (`AuraLips-DLQ-Alerts`) nếu không còn cần nhận cảnh báo. Xóa log group `/aws/lambda/aura-lips-order-events-handler` hoặc đặt retention phù hợp.
6. Xóa Scheduler/Lambda/backend **IAM roles và policies** chỉ sau khi đã xác nhận không có ứng dụng khác sử dụng.
7. Stack CloudFormation **DynamoDB** đặt `DeletionPolicy: Retain`; xóa stack không xóa bảng (`aura-lips-inventory-InventoryTable-...`). Nếu muốn xóa bảng, backup trước và xóa table riêng sau khi xác nhận không còn phụ thuộc.
8. Xóa/revoke access key và IAM user dành riêng cho workshop nếu không còn cần. Không để credentials lâu dài hoạt động sau workshop.
9. Kiểm tra **AWS Billing / Cost Explorer** sau cleanup để xác nhận không còn tài nguyên phát sinh phí.

---

### Tài liệu tham khảo

1. [FCAJ — Quy định về Workshop](https://hcm-rules.awsfcaj.com/project/) — Quy định về nội dung song ngữ, kiến trúc, hướng dẫn tái lập, kiểm thử, chi phí, dọn dẹp và minh chứng demo.
2. [FCAJ — FCJ Workshop Template](https://github.com/thienluhoan/fcj-workshop-template) — Cấu trúc báo cáo; nội dung Workshop được điều chỉnh cho Aura Lips Store, không sao chép use-case mẫu.
3. `backend/AWS_WORKSHOP_DEPLOYMENT.md` — Hướng dẫn triển khai và bằng chứng theo workshop trong repository ứng dụng.
4. `backend/DYNAMODB_SETUP.md` — Mô hình tồn kho/reservation và cấu hình.
5. Mã nguồn triển khai nghiệp vụ và hạ tầng trong repository ứng dụng: `backend/src/services/inventoryService.js`, `backend/src/services/orderExpiryScheduler.js`, `backend/src/services/orderEventService.js`, `backend/src/services/orderStatusService.js`, `backend/lambda/order-events/index.js` và `backend/infra/inventory.yaml`.
6. [Mã nguồn thực hành Workshop Aura Lips Store](https://github.com/PhNguyen-05/Aura-lips-store.git) — repository ứng dụng và phần tích hợp AWS được trình bày trong workshop.
