---
title: "AWS Cloud AI Journey: AI in Enterprise & Amazon Bedrock AgentCore"
menuTitle: "Event 3"
date: "2026-11-14"
weight: 3
chapter: false
pre: "<b> 4.3. </b>"
---

### 1. Thông tin chung

* **Tên sự kiện:** AWS Cloud AI Journey Workshop – Building Production-Ready AI Agents in Enterprise
* **Thời gian:** 14/11/2026 
* **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh
* **Vai trò tham gia:** Người tham gia (Attendee) – lắng nghe, trao đổi và tiếp thu kiến thức về kiến trúc Cloud và Amazon Bedrock AgentCore
* **Chủ đề chính:** Đưa AI Agent từ prototype lên production trong doanh nghiệp: nền tảng Cloud, bài toán thực tế (bảo mật, tích hợp, quan sát) và kiến trúc chi tiết của Amazon Bedrock AgentCore

---

### 2. Tổng quan workshop

Workshop đi theo một mạch liền: 
**(1)** Vì sao ứng dụng AI cần nền tảng Cloud tốt.
**(2)** Những thách thức khi triển khai AI Agent trong doanh nghiệp qua các case study thực tế.
**(3)** Kiến trúc chi tiết của Amazon Bedrock AgentCore (Strands SDK, Runtime, Identity, Memory, Observability).
**(4)** Một kiến trúc triển khai tham khảo trên AWS.

| Phần | Nội dung | Thông điệp chính |
|---|---|---|
| 1 | 4 trụ cột Cloud cho AI, "Restaurant Analogy", "Use AI Wisely" | AWS lo hạ tầng, bạn lo dữ liệu và cách sử dụng |
| 2 | 3 thách thức của AI in Enterprise + case study Cox Automotive, Mobileye | Bảo mật, tích hợp, quan sát và đánh giá quyết định thành bại |
| 3 | Bedrock AgentCore: Runtime, Identity, Memory, Observability | Phần "khó" của agent là vận hành, không phải gọi model |
| 4 | Kiến trúc Multi-AZ tham khảo | Kết hợp ECS, Bedrock, DynamoDB, IAM, CloudWatch, Budgets |

---

### 3. Nội dung chính tiếp thu

#### Phần 1: Bốn trụ cột Cloud cho ứng dụng AI và cách dùng AI hiệu quả ("Restaurant Analogy")

Diễn giả dùng hình ảnh một **chuỗi nhà hàng** để giải thích vai trò của AWS Cloud: **AWS quản lý hạ tầng (nhà bếp, thiết bị), còn bạn quản lý dữ liệu (công thức, khách hàng) và cách sử dụng**. Đây là cách diễn đạt trực quan của *Shared Responsibility Model*.

**a) Security (Bảo mật)**
* *Data privacy* – **AWS KMS**: mã hóa dữ liệu, giống như giữ bí mật công thức và thông tin khách hàng.
* *Access control* – **AWS IAM**: kiểm soát ai được vào kho, ai được phép nấu ăn, theo nguyên tắc đặc quyền tối thiểu.
* *Guardrails*: phòng chống rủi ro đặc thù của AI, ví dụ người dùng cố lừa "đầu bếp AI" làm sai (prompt injection) hoặc tạo ra nội dung không phù hợp.

**b) Elastic Scalability (Mở rộng linh hoạt)**
* So sánh **bếp cố định** (*Fixed kitchens*: 60 bếp luôn chạy dù vắng khách) với **bếp co giãn** (*Elastic kitchens*: tự tăng lên 52 lúc cao điểm 14h và giảm xuống 42 lúc 16h theo nhu cầu).
* Công cụ tương ứng: **AWS Lambda** (tự nhân bản theo số yêu cầu), **Auto Scaling** (tự thêm/bớt tài nguyên), **Load Balancer** (chia tải).

**c) Reliability và Cost Efficiency (Độ tin cậy và tối ưu chi phí)**
* *Reliability:* một lò hỏng thì đã có lò dự phòng, thể hiện qua Health check, Retry, Failover và Alarm.
* *Cost:* không chạy toàn bộ tài nguyên khi vắng khách, áp dụng Pay-per-use, Right-size và Caching.

**d) AWS Toolbox cho AI**

| Dịch vụ | Vai trò | Ví dụ ẩn dụ |
|---|---|---|
| **AWS Lambda** | Chạy code theo sự kiện, không quản lý server | Nhân viên thời vụ |
| **Amazon Bedrock** | Gọi các Foundation Model có sẵn qua API | Thuê đầu bếp hàng đầu |
| **Amazon Bedrock AgentCore** | Vận hành AI Agent: Runtime, Memory, Identity... | Quản lý nhà hàng |

**e) Chiến lược "Use AI Wisely" (tối ưu mô hình và chi phí)**
* Dùng **mô hình lớn** làm *Head Chef / Orchestrator* để điều phối và ra quyết định.
* Các tác vụ con (món chính, tráng miệng, thu ngân) giao cho **mô hình nhỏ, chi phí thấp**.
* Kết hợp **Cache** cho các câu hỏi lặp lại để giảm số lần gọi model.
* Ý nghĩa: không phải bài toán nào cũng cần model mạnh nhất; chọn đúng cỡ model cho đúng việc là cách giảm chi phí và độ trễ hiệu quả nhất.

#### Phần 2: AI in Enterprise – 3 thách thức và case study thực tế

Khi đưa AI Agent vào doanh nghiệp có **3 thách thức cốt lõi**: **(1) Security và Scalability**, **(2) Integration và Context**, **(3) Observability và Evaluation**.

**Case Study 1 – Cox Automotive (Security và Scalability)**
* *Bài toán:* quản lý nhiều thương hiệu (Autotrader, Kelley Blue Book, Dealertrack, vAuto...). Agent cần truy cập dữ liệu khách hàng nhạy cảm nhưng chưa có mô hình bảo mật chuẩn, thiếu phân quyền tối thiểu (*least-privilege*) và thiếu kiến trúc tham chiếu khi mở rộng.
* *Kết quả sau khi có nền tảng chung:*
  * Đưa **17 giải pháp agent** lên production (từ 57 ý tưởng ban đầu).
  * Rút ngắn thời gian ước tính sửa chữa đội xe (FleetMate) từ **8–48 giờ xuống 30 phút**; bản đầu tiên được xây trong **4 ngày**.
  * Hấp thụ mức tăng tải **10x** mà chi phí không tăng tương ứng.
  * Từ chưa có kinh nghiệm agentic đến app production chỉ trong **1 tháng**.
* *Bài học:* một nền tảng chung về bảo mật và kiến trúc giúp nhân rộng nhiều agent nhanh hơn nhiều so với mỗi nhóm tự làm một kiểu.

**Case Study 2 – Mobileye (Integration và Context)**
* *Bài toán:* hơn 230 triệu chip EyeQ đã triển khai; **66% ticket hỗ trợ** chỉ là câu hỏi trạng thái thường nhật, nhưng kỹ sư phải thực hiện khoảng **15 cú click** trên nhiều hệ thống backend mới trả lời được. Hệ thống rule-based không đáp ứng được sự đa dạng câu hỏi thực tế.
* *Giải pháp kiến trúc Hybrid:*
  * **On-premises:** chạy *Local orchestrator* (kéo ticket, đăng phản hồi), **không mở đường inbound từ AWS vào mạng nội bộ**, giảm bề mặt tấn công.
  * **Trên AWS (AgentCore):** chạy *Support agent* kết nối **Data pipeline qua MCP** (Model Context Protocol, giao thức chuẩn để agent gọi tool/dữ liệu) để lấy dữ liệu live, log, error ngay lúc suy luận (*inference time*).
  * Quản lý secrets bằng **AWS Secrets Manager**; giới hạn quota qua **LLM Gateway (Claude)**.
* *Bài học:* agent chỉ hữu ích khi có ngữ cảnh thật (dữ liệu live), và có thể tích hợp với hệ thống nội bộ mà không phải hy sinh bảo mật.

**Observability và Evaluation – "Agents don't throw errors"**
* AI Agent thường **không báo lỗi theo cách truyền thống**: nó vẫn trả lời, chỉ là trả lời sai hoặc kém. Vì vậy phải chủ động đo lường.
* *Observe:* trace mọi bước (input, tool call, output, latency, tokens).
* *Evaluate:*
  * Kiểm tra schema và business rules bằng code.
  * Dùng **LLM-as-a-judge** chấm điểm theo rubric.
  * Thực hiện **Red teaming** trước khi đưa cho người dùng.
* *Ví dụ:* Mobileye đặt mục tiêu 95% và đạt **98%**; Duolingo chấm điểm trên output thực tế (*diffs*) thay vì văn xuôi.

#### Phần 3: Amazon Bedrock AgentCore – Đi sâu vào kiến trúc

**a) Vị trí của AgentCore và Strands Agents SDK**
* Ba tầng: **Model** (hiểu và phản hồi) → **Agent Application** (xây bằng **Strands Agents SDK**, điều phối model và tools) → **Amazon Bedrock AgentCore** (năng lực quản lý agent ở môi trường production).
* **Managed Runtime** lo phần compute, cách ly session và scaling; nhà phát triển vẫn làm chủ business rules, dữ liệu, tools và việc kiểm thử.

**b) AgentCore Identity – tách biệt Inbound và Outbound Auth**
* **Nguyên lý "2 cửa – 2 khóa":**
  * **Inbound Auth:** xác thực *người dùng* đi vào agent (AuthN/AuthZ bằng JWT/IAM, ví dụ qua Amazon Cognito).
  * **Outbound Auth:** xác thực *agent* khi truy cập tài nguyên/tool thay mặt người dùng.
* **Workload Access Token (WAT):** token định danh kép, chứa đồng thời **Agent Identity** và **End-User Identity**, để biết "agent nào đang hành động thay cho người dùng nào".
* **Khung 5 bước xác thực phổ quát:**
  1. Inbound Auth.
  2. Identity capture (tạo WAT).
  3. Agent code thực thi và giữ WAT.
  4. Outbound Auth (đổi WAT lấy credential/OAuth token từ *secure token vault*).
  5. Tool call tới API/Gateway (MCP Client).

**c) AgentCore Memory – xây dựng agent hiểu ngữ cảnh**
* *Các thành phần của Context Window:* System Prompt, Documents (RAG), Tools, Instructions, Message History và **Memory** (yếu tố thường bị bỏ quên).
* *Thách thức hiện tại:* Storage Scalability, Memory refresh, Integration Complexity, Privacy và Security, Retrieval Accuracy, Observability.
* *Kiến trúc bộ nhớ 2 tầng:*
  * **Short-term Memory:** lưu trữ thô các tương tác/sự kiện theo thời gian thực (*sync*), có thể cấu hình TTL hết hạn tới **365 ngày**.
  * **Long-term Memory:** tự động trích xuất bất đồng bộ (*async*) vào Vector Store theo các chiến lược **Semantic**, **User Preferences**, **Summarization**, **Episodic** (hoặc custom strategy), hỗ trợ Batch API.
* Bảo mật cấp doanh nghiệp: mã hóa, tách biệt theo namespace/VPC.

**d) AgentCore Observability – "You cannot fix what you cannot see!"**
* Giải quyết các nhu cầu: Compliance, Governance và traceability, Lineage, Cost visibility, Troubleshooting (luồng không tất định – *non-deterministic*), Latency và Explainability.
* Tự động liên kết hai loại telemetry theo chuẩn **OTEL (OpenTelemetry)**:
  * **AI Agent Telemetry:** Runtime, Framework, Evaluations.
  * **Service Telemetry:** Memory, Identity, Gateway, Browser và Code Interpreter.
* Dữ liệu có thể đẩy lên AgentCore dashboard hoặc công cụ bên thứ ba.
* Xem trực quan *Trajectory*, *Spans*, token usage, latency, inspect các LLM call và debug input/output của từng tool call.

#### Phần 4: Kiến trúc triển khai tham khảo trên AWS (Multi-AZ)

* **Mạng và Compute:** triển khai trong **VPC** trải dài **2 Availability Zones**. Mỗi AZ có *Public Subnet* (ALB, NAT Gateway) và *Private Subnet* (**Amazon ECS** chạy **Strands Agent**), image được kéo từ **Amazon ECR**.
* **AI, Dữ liệu và Tích hợp:** kết nối **Amazon Bedrock**, lưu trạng thái/dữ liệu trên **Amazon DynamoDB**, tích hợp tìm kiếm với **Tavily**.
* **Bảo mật:** AWS IAM, AWS Secrets Manager.
* **Giám sát:** Amazon CloudWatch kết hợp **LangFuse**.
* **Tối ưu chi phí:** AWS Cost Explorer, AWS Budgets.

---

### 4. Hình ảnh check-in và minh họa tham gia

**Ảnh check-in rõ mặt:**

![Check-in AWS Cloud AI Journey 14/11](/images/4-Event/event3/event3-checkin.jpg)

**Ảnh minh họa nội dung:**

![Slide AI in the Enterprise](/images/4-Event/event3/event3-ai-enterprise.jpg)
*Slide về AI trong doanh nghiệp.*

![Slide From prototype to production](/images/4-Event/event3/event3-prototype-to-production.jpg)
*Slide về hành trình từ prototype đến production.*

![Slide The Core of Agent](/images/4-Event/event3/event3-agent-core.jpg)
*Slide về các thành phần cốt lõi của agent.*

---

### 5. Bài học rút ra và Đóng góp cá nhân

#### Bài học rút ra

1. **Tư duy kiến trúc Cloud và AI thực dụng ("Use AI Wisely").** Không dùng mô hình lớn cho mọi thứ; phối hợp orchestrator (model lớn) với các sub-agent/model nhỏ, kết hợp caching để tối ưu chi phí và độ trễ.
2. **Phân tách rõ bảo mật cho Agent.** Hiểu cơ chế tách *Inbound Auth* và *Outbound Auth* qua Workload Access Token (WAT), và mô hình Hybrid không mở inbound port vào mạng nội bộ để đảm bảo đặc quyền tối thiểu.
3. **Ngữ cảnh quyết định chất lượng agent.** Memory ngắn hạn/dài hạn, RAG và dữ liệu live (qua MCP) là những mảnh ghép giúp agent trả lời đúng; thiếu chúng thì agent chỉ là model "không biết gì về bạn".
4. **Agent không báo lỗi như phần mềm truyền thống.** Bắt buộc phải xây dựng hệ thống trace (OTEL/CloudWatch/LangFuse) và đánh giá liên tục (LLM-as-a-judge, kiểm tra rule/schema, red teaming) trước và sau khi triển khai.
5. **Đi từ ý tưởng đến production cần nền tảng chung.** Case Cox Automotive cho thấy có nền tảng chuẩn thì nhân rộng nhiều agent nhanh và an toàn hơn nhiều.

#### Đóng góp / Ứng dụng cá nhân

* Hệ thống hóa hơn 30 slide kỹ thuật của buổi workshop thành bài tổng hợp chi tiết theo chuẩn Hugo (`fcj-workshop-template`) để làm tài liệu tham khảo cho bản thân và chia sẻ lại trong cộng đồng FCJ.
* Áp dụng vào đồ án và thực hành AWS cá nhân:
  * Kiến trúc Multi-AZ (Public/Private subnet, IAM, Secrets Manager, CloudWatch, Budgets).
  * Cách thiết kế bộ nhớ và observability cho ứng dụng có AI.
  * Thói quen đo lường và đánh giá chất lượng đầu ra của AI thay vì chỉ kiểm tra "chạy được hay không".
