---
title: "Kiểm thử và Giám sát"
date: 2026-12-20
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### Ca 1 — Đặt đơn và gửi email thành công

1. Đăng nhập website bằng tài khoản test, tạo một đơn mới và ghi `orderId`, event ID, thời gian.
2. Xác nhận event xuất hiện trong SQS chính rồi được Lambda xử lý.
3. Trong CloudWatch Logs, tìm invocation đúng timestamp; kiểm tra không có `Order event failed`.
4. Trong DynamoDB, kiểm tra `pk=EVENT#<eventId>`, `sk=EMAIL`, trạng thái `SENT`.
5. Kiểm tra email tương ứng trong Gmail/hộp thư nhận test.

**Kết quả đã ghi nhận:** Workshop đã có lượt nhận email đơn hàng và item `SENT` được quan sát. Các ảnh bên dưới là minh chứng hiện có; cần đối chiếu mã đơn/event ID và thời gian để xác nhận chúng thuộc cùng một lượt test.


**Ảnh 5.2 — Đơn hàng mới.**

![Ảnh 5.2 — Đơn hàng mới](/images/5-Workshop/test-order-created.png)
**Ảnh 5.3 — Lambda thành công.**

![Ảnh 5.3 — Lambda thành công](/images/5-Workshop/test-lambda-success.png)
**Ảnh 5.4 — DynamoDB SENT.**

![Ảnh 5.4 — DynamoDB SENT](/images/5-Workshop/test-dynamodb-email-sent.png)
**Ảnh 5.5 — Email nhận được.**

![Ảnh 5.5 — Email nhận được](/images/5-Workshop/test-ses-email.png)

---

### Ca 2 — Reservation hết hạn

Ghi lại order ID và thời hạn; kiểm tra schedule trong EventBridge. Sau thời hạn, đối chiếu Lambda log cho `reservation.expire`, DynamoDB reservation `HELD` → `RELEASED`, stock `reservedStock` giảm và `availableStock` tăng đúng số lượng; kiểm tra MongoDB order được reconciliation cập nhật cancelled nếu luồng đó áp dụng. Không khẳng định end-to-end chỉ từ ảnh schedule.


---

### Ca 3 — DLQ, Alarm và SNS

Kiểm tra DLQ message count và CloudWatch metric. Workshop hiện có message lỗi cũ; ghi rõ chúng là backlog cũ và không dùng để đánh giá lượt order success mới. Mở alarm và SNS subscription để chứng minh alarm condition và subscription `Confirmed`. Chỉ chèn email cảnh báo nếu đã nhận email tương ứng.


---

### Ma trận kiểm thử

| Ca kiểm thử | Trạng thái theo bằng chứng hiện có |
| :--- | :--- |
| Tạo đơn mới → SQS → Lambda → DynamoDB `SENT` → SES email | Đã quan sát ít nhất một lượt thành công; chèn ảnh cùng timestamp/order ID. |
| Scheduler one-time schedule cấu hình đúng | Schedule đã tạo/kiểm tra; cần ảnh Lambda + DynamoDB sau expiry để chứng minh trọn luồng. |
| DLQ metric và alarm khi message visible | Đã thấy DLQ backlog cũ và trạng thái `In alarm`. |
| SNS subscription | Trạng thái `Confirmed` đã thấy trong console. |
| Hai khách tranh sản phẩm cuối (Concurrency) | Chưa có bằng chứng được cung cấp trong hồ sơ này; chạy và chụp kết quả trước khi tuyên bố đạt. |
| MoMo success/failure, COD expiry, duplicate event, hủy trước/sau xuất kho | Chưa đủ bằng chứng trong hồ sơ; bổ sung từng ca nếu rubric yêu cầu. |

---

### Minh chứng sản phẩm chạy thực tế
* **Video demo:** [Xem video demo trên YouTube](https://youtu.be/mc7IFNZcDag)
---
