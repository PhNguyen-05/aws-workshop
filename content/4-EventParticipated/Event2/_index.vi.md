---
title: "Event 2"
date: 2026-10-24
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# First Cloud AI Journey: Weekly Meet Up 24/10

### 1. Thông tin chung

* **Tên sự kiện:** First Cloud AI Journey: Weekly Meet Up 24/10
* **Thời gian:** 24/10/2026
* **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh
* **Diễn giả:**
  * **Anh Kiệt Trần**
  * **Anh Long Huỳnh** (DevSecOps, Styl Solution)
  * **Anh Thịnh**
  * **Anh Xuân An**
  * **Anh Khoa Kiều** (Technical Lead) và **Anh Danh Nghị** (AWS Community Builder)
* **Vai trò tham gia:** Người tham gia (Attendee) – theo dõi các phiên chia sẻ kỹ thuật, demo thực tế và Q&A cùng cộng đồng First Cloud AI Journey (FCJ)

---

### 2. Tổng quan buổi Meet Up

Buổi Weekly Meet Up gồm **4 phiên chia sẻ (sessions)**, đi từ bài toán ứng dụng AI trong doanh nghiệp đến quản trị hạ tầng, bảo mật và công cụ lập trình thế hệ mới trên AWS:

| Session | Chủ đề | Diễn giả |
|---|---|---|
| 1 | Xây dựng Voice AI Agent trong Contact Center & Tuyển dụng | Anh Kiệt Trần (Revve) |
| 2 | Quản lý và chia sẻ tài nguyên đa tài khoản với AWS RAM | Anh Long Huỳnh (Styl Solution) |
| 3 | Kiểm thử bảo mật tự động với AWS Security Agent | Anh Thịnh (Styl Solution) |
| 4 | Amazon Bedrock AgentCore và ứng dụng Kiro / Kiro Crew | Anh Xuân An, Anh Danh Nghị, Anh Khoa Kiều |

---

### 3. Nội dung chính tiếp thu

#### Session 1: Xây dựng Voice AI Agent thực tế trong Contact Center & Tuyển dụng

**a) Bài toán độ trễ**
* Trong giao tiếp tự nhiên giữa người với người, khoảng nghỉ trước khi bên kia phản hồi chỉ khoảng **200ms**.
* Voice AI phải giảm độ trễ (*latency*) tối đa để khách hàng không mất kiên nhẫn hay cảm thấy đang nói chuyện với "máy". Trong bài toán thực tế được chia sẻ, hệ thống đạt khoảng **1.8 giây** mỗi lượt phản hồi.

**b) 3 kiến trúc Voice AI phổ biến**
1. **Cascaded (phân tầng: STT → LLM → TTS):** là kiến trúc phổ biến nhất hiện nay. Trên AWS có thể dùng Amazon Transcribe (STT), Amazon Bedrock (LLM) và Amazon Polly (TTS).
   * *Nhược điểm:* độ trễ bị cộng dồn qua từng tầng.
   * *Ưu điểm lớn nhất:* dễ tinh chỉnh từng thành phần cho **tiếng Việt** và các từ đặc thù của từng nghiệp vụ.
2. **Speech-to-Speech (S2S):** nhận và trả audio trực tiếp nên rất nhanh và tự nhiên, nhưng hiện chỉ phù hợp tác vụ đơn giản, và khả năng hỗ trợ tiếng Việt còn hạn chế.
3. **Full Speech-to-Speech (kết hợp reasoning ngầm):** một model S2S đảm nhận phần giao tiếp, trong khi một model reasoning chạy ngầm để xử lý các tác vụ phức tạp, kéo dài. Đây được xem là xu hướng tương lai.

**c) Luồng xử lý cuộc gọi thực tế**

`Caller → SIP Server → Media Server (WebRTC trên UDP) → Noise Cancellation → VAD → LLM → TTS`

* **SIP Server:** tiếp nhận cuộc gọi từ mạng điện thoại.
* **Media Server (WebRTC trên UDP):** truyền audio theo thời gian thực. UDP được ưu tiên vì ưu tiên tốc độ hơn việc gửi lại gói tin bị mất.
* **Noise Cancellation:** lọc tiếng xe cộ và tạp âm để STT nhận dạng chính xác hơn.
* **VAD (Voice Activity Detection):** xác định khi nào người nói đã dứt câu để AI biết lúc nào nên trả lời, tránh nói chen ngang hoặc để im lặng quá lâu.

**d) Triển khai và chi phí thực tế**
* Hệ thống triển khai **Multi-AZ** để đảm bảo độ sẵn sàng, dùng **GPU** để host các model STT/TTS, và kết nối bảo mật qua **AWS PrivateLink**.
* Chi phí vận hành thực tế (hạ tầng, token, hosting) khoảng **3.000đ mỗi cuộc gọi**, một con số hữu ích để đánh giá tính khả thi khi so với chi phí nhân sự.

**e) Live Demo và bài học thực tế**
* **Demo:** AI tên **Mai** gọi điện phỏng vấn sơ tuyển trực tiếp vị trí Cloud Engineer. Nội dung gồm hỏi kinh nghiệm EC2/S3/EKS, câu hỏi thiết kế ứng dụng 3-tier trong public/private subnet, mức lương mong muốn và hẹn lịch vòng sau.
* **Lưu ý cho tiếng Việt:**
  * Benchmark tiếng Anh không áp dụng nguyên xi được cho tiếng Việt, nhất là bộ VAD nhận diện ngắt câu và cách TTS đọc từ viết tắt (ví dụ "500k" cần được chuẩn hóa thành chữ trước khi đọc).
  * Luôn cần **guardrails** để kiểm duyệt nội dung trước khi phát ra cho khách hàng.

#### Session 2: Quản lý và chia sẻ tài nguyên đa tài khoản với AWS RAM

**a) Vấn đề doanh nghiệp**
* Trong mô hình **Multi-Account / Landing Zone**, tài khoản được phân tách theo các OU như Infrastructure, Security và Workload (Prod / Non-Prod / Data / AI). Doanh nghiệp không muốn cấu hình lặp đi lặp lại tài nguyên mạng hay chính sách cho từng tài khoản.

**b) AWS Resource Access Manager (RAM)**
* Cho phép chia sẻ tài nguyên cho một account cụ thể, một OU, toàn bộ Organization hoặc thậm chí ngoài Organization. Hỗ trợ hơn **40 loại dịch vụ**, và **không tính phí riêng cho RAM** (chỉ tính phí trên tài nguyên được sử dụng).
* Các nhóm tài nguyên tiêu biểu:
  * **Networking** (VPC Subnets, Security Groups, Transit Gateway...): các account con có thể chạy EC2/Lambda trực tiếp trên subnet do account cha quản lý tập trung.
  * **Reserved EC2 Instances:** tận dụng dung lượng còn dư giữa các account.

**c) Quản trị bảo mật và kiểm toán**
* Quyền truy cập thực tế là **giao** của ba lớp: **RAM Permissions**, **IAM Policy** và **SCP** (Service Control Policies, "trần quyền" của Organization).
* **Audit và theo dõi:** dùng **Amazon EventBridge** gửi thông báo khi có tài nguyên được chia sẻ, đồng thời lưu toàn bộ log vào **AWS CloudTrail**.
* **Triển khai:** ưu tiên **Terraform / CloudFormation** (Infrastructure as Code) thay vì thao tác thủ công trên Console.
* **Lưu ý chi phí:** khi chia sẻ liên account hoặc liên vùng, cần map đúng **AZ ID** (không dựa vào tên AZ) để tránh phát sinh phí truyền dữ liệu chéo AZ.

#### Session 3: Kiểm thử bảo mật tự động với AWS Security Agent

**a) 3 tính năng chính**
1. **Design Review:** đánh giá bản thiết kế kiến trúc hoặc code Terraform để phát hiện lỗ hổng, ví dụ đặt EC2 mở Internet trực tiếp ở public subnet. Free tier: 200 lượt/tháng trong 2 tháng đầu.
2. **Security Review:** tích hợp trực tiếp vào Pull Request trên GitHub/GitLab hoặc CI/CD để tự động quét luồng ứng dụng, comment lỗ hổng và đề xuất cách sửa. Free tier: 1.000 lượt/tháng.
3. **Automated Pentest:** tự động khám phá (*attack graph*) và tấn công thử nghiệm ứng dụng như một người dùng thật (tự điền form đăng nhập, thao tác trên giao diện). Free tier: 400 task hours/tháng trong 2 tháng trial.

**b) Lưu ý thực tế**
* Chỉ chạy pentest trên môi trường **SIT/UAT**, tuyệt đối không chạy trên **Production** vì agent có thể làm xáo trộn dữ liệu hệ thống.
* Kết quả đầu ra gồm mức độ rủi ro (High/Medium...), mô tả chi tiết, **reproduce steps** (các bước tái hiện lỗi) và **evidence** (bằng chứng) để kỹ sư tự xác minh.
* **Phần Q&A:** nhiều nhóm sinh viên vẫn vô tình đẩy **API key** lên Git công khai. Khi kết nối mã nguồn nội bộ (ví dụ self-hosted GitLab) với dịch vụ Cloud, cần tuân thủ **Shared Responsibility Model**, tức AWS chịu trách nhiệm bảo mật *của* Cloud, còn người dùng chịu trách nhiệm bảo mật *trên* Cloud.

#### Session 4: Amazon Bedrock AgentCore và ứng dụng Kiro / Kiro Crew

**a) Amazon Bedrock AgentCore** (giải quyết bài toán đưa AI Agent từ prototype lên production)
* **AgentCore Runtime:**
  * Môi trường serverless bảo mật, chạy mỗi session trên một **MicroVM** riêng biệt, giúp cách ly hoàn toàn giữa các người dùng.
  * Chạy trên EC2 Spot Instance để tối ưu chi phí, chỉ tính tiền CPU khi thực thi.
  * Lập trình viên chỉ cần đóng gói code thành Docker image (đẩy lên ECR) hoặc file zip (S3).
* **AgentCore Memory:**
  * **Short-term Memory:** lưu hội thoại thô theo *session ID*, hỗ trợ phân nhánh (*branch*) như Git để tránh lẫn ngữ cảnh giữa các sub-agent (ví dụ agent đặt vé máy bay và agent đặt khách sạn).
  * **Long-term Memory:** tự động trích xuất bất đồng bộ thành **Summary**, **User Preferences**, **Semantic Facts** và **Episodic Memory**, giúp giảm token và cá nhân hóa trải nghiệm.

**b) Kiro và Kiro Crew (demo tự động hóa cho Tech Lead)**
* **Spec-driven Development:** triết lý phát triển bắt đầu từ đặc tả (spec) rõ ràng, kèm bộ **steering files** (file Markdown hướng dẫn AI về quy ước, tiêu chuẩn của dự án).
* **Kiro Crew:** chạy 24/7 trên VPS/EC2, kết nối qua **Telegram / Slack / Discord**. Lập trình viên có thể theo dõi tình trạng AWS (RDS CPU, storage), nhận báo cáo tin tức theo lịch (*cron job*) hoặc ra lệnh tạo Pull Request từ xa khi không mở máy tính.
* **Lớp bảo mật (Guardrails):**
  * Tự động che (*mask*) các biến secret/Access Key trong lịch sử chat.
  * Chặn các lệnh xóa tài nguyên hạ tầng nguy hiểm nếu chưa có sự phê duyệt (*approve*) của con người.
* **Demo Custom Code Review App:** Tech Lead xây dựng một ứng dụng nhỏ trên Kiro để tự động review các tiêu chuẩn bảo mật, logging, REST API dựa trên tài liệu nội bộ và comment thẳng vào GitHub Pull Request, giúp Tech Lead dành thời gian cho logic nghiệp vụ.
* **Quản lý Context và chi phí:** chủ động dọn dẹp các file memory/steering thừa và bật chế độ *auto-compact* để tránh phình context window, vì context quá lớn vừa tốn token vừa làm giảm chất lượng phản hồi.

---

### 4. Hình ảnh tham gia sự kiện

![Session 1 – Hear, Think, Speak: Building a Vietnamese voice-AI contact center on AWS](/images/4-Event/event2/event2-session1-voice-ai.jpg)

![Session 1 – Why contact centers, why now](/images/4-Event/event2/event2-session1-contact-center.jpg)

![Session 2 – AWS Resource Access Manager (Multi-Account)](/images/4-Event/event2/event2-session2-aws-ram.jpg)

![Session 3 – Meet the Frontier Agent (AWS Security Agent)](/images/4-Event/event2/event2-session3-security-agent.jpg)

![Session 4 – Kiro Crew: All in One Your Companion](/images/4-Event/event2/event2-session4-kiro-crew.jpg)

---

### 5. Bài học rút ra và Đóng góp cá nhân

#### Bài học rút ra

1. **Đưa AI vào production là bài toán hệ thống, không chỉ là gọi API LLM.** Cần giải quyết độ trễ (latency), lọc nhiễu, bảo vệ dữ liệu (masking secrets), quản lý bộ nhớ ngắn/dài hạn (Memory và Context Window) và chi phí trên mỗi lượt tương tác (ví dụ khoảng 3.000đ/cuộc gọi ở Session 1).
2. **Kiến trúc phải phù hợp ngôn ngữ và bài toán.** Cascaded dễ tinh chỉnh cho tiếng Việt hơn S2S. Benchmark tiếng Anh không thể áp dụng nguyên xi cho tiếng Việt.
3. **Quản trị hạ tầng và bảo mật ngay từ đầu.** Multi-Account với AWS RAM + SCP + CloudTrail giúp chia sẻ tài nguyên an toàn, có kiểm soát và tiết kiệm công sức; nên dùng IaC (Terraform/CloudFormation) thay vì thao tác thủ công.
4. **Bảo mật là thói quen, không phải bước cuối.** Không để lộ API Key trên Git; tận dụng công cụ tự động (Design Review, Security Review trong CI/CD) từ sớm và chỉ pentest trên môi trường test.
5. **Dùng AI có kỷ luật.** Với các công cụ như Kiro: duy trì steering files, dọn dẹp context định kỳ và luôn giữ **human-in-the-loop** cho các thao tác ảnh hưởng đến hạ tầng hoặc xóa dữ liệu.

#### Đóng góp / Ứng dụng cá nhân

* Ghi chép và hệ thống hóa chi tiết cả 4 session thành tài liệu báo cáo chuẩn FCJ để ôn tập và chia sẻ lại cho các thành viên trong cộng đồng.
* Ứng dụng vào dự án cá nhân:
  * Kiểm tra kỹ cấu hình subnet public/private và quản lý biến môi trường/API key (không commit lên Git).
  * Cân nhắc độ trễ và chi phí khi tích hợp các mô hình AI vào dự án web/cloud.
  * Thử áp dụng cách làm spec-driven và steering files khi làm việc với công cụ AI hỗ trợ lập trình.
