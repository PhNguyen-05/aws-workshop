---
title: "Event 1"
date: 2026-10-02
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam

### Thông tin chung

* **Tên sự kiện:** Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam
* **Thời gian:** 02/10/2026
* **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh
* **Diễn giả:** Dr. Werner Vogels (VP & CTO, Amazon)
* **Vai trò tham gia:** Người tham dự – thành viên cộng đồng AWS Study Group / FCJ
* **Chủ đề:** Hành trình xây dựng hệ thống quy mô lớn tại Amazon/AWS, vai trò của lập trình viên trong kỷ nguyên AI và định hướng phát triển Cloud & AI tại Việt Nam

---

### Tổng quan buổi chia sẻ

Buổi Fireside Chat là cuộc trò chuyện mở giữa **Dr. Werner Vogels** và cộng đồng lập trình viên Việt Nam, xoay quanh 3 nội dung chính:

1. Vì sao và bằng cách nào AWS/DynamoDB ra đời.
2. Một lập trình viên giỏi trong thời đại mới cần những phẩm chất nào.
3. Nên sử dụng AI như thế nào để vừa làm việc nhanh hơn vừa không đánh mất trách nhiệm với sản phẩm.

---

### Nội dung chính tiếp thu

#### 1. Văn hóa kỹ thuật & sự ra đời của AWS/DynamoDB

* **Vì sao Amazon phải tự xây dựng hệ thống:**
  * Khi Amazon tăng trưởng theo cấp số nhân, các phần mềm thương mại có sẵn (đặc biệt là cơ sở dữ liệu quan hệ) không còn chịu nổi quy mô và tải của hệ thống.
  * Thay vì chấp nhận giới hạn của công cụ có sẵn, đội ngũ chọn cách tự xây dựng giải pháp phù hợp với bài toán thực tế. DynamoDB là kết quả của quá trình này.
* **Dữ liệu dẫn dắt quyết định thiết kế:**
  * Qua phân tích các truy vấn thực tế, nhóm nhận thấy khoảng **70% truy vấn cơ sở dữ liệu là dạng key-value**, không cần đến toàn bộ sức mạnh của mô hình quan hệ (join phức tạp, ràng buộc nhiều bảng).
  * Từ đó, việc thiết kế một hệ thống chuyên biệt, đơn giản và có khả năng mở rộng gần như không giới hạn cho nhu cầu key-value là hướng đi hợp lý hơn so với cố "ép" một cơ sở dữ liệu quan hệ phục vụ mọi thứ.
  * Bài học: **quyết định kiến trúc nên bắt đầu từ việc đo đạc và hiểu cách hệ thống thực sự được sử dụng**, không phải từ giả định.
* **Tập trung vào Metrics:**
  * Thay vì chỉ nhìn giá trị trung vị (median) của độ trễ, đội ngũ theo dõi các phân vị rất cao như **P99.9**.
  * Lý do: trung vị che giấu trải nghiệm của nhóm người dùng chậm nhất. Ở quy mô lớn, 0,1% yêu cầu vẫn là một số lượng người dùng rất lớn, và thường chính các trường hợp biên này mới bộc lộ lỗi thiết kế.
* **Loại bỏ Single Point of Failure và Game Days:**
  * Nguyên tắc: không để một thành phần đơn lẻ nào có thể làm sập cả hệ thống.
  * **Game Days** là các buổi diễn tập chủ động gây lỗi, ví dụ cố ý ngắt kết nối mạng của một Data Center để kiểm tra hệ thống có tự chuyển sang (failover) và phục hồi đúng như thiết kế hay không.
  * Ý nghĩa: độ tin cậy không thể chỉ "tin là sẽ ổn"; phải được kiểm chứng bằng thực nghiệm trước khi sự cố thật xảy ra.
* **Thay đổi mô hình kinh tế của ngành IT:**
  * Trước đây doanh nghiệp phải trả tiền trước và ký hợp đồng dài hạn cho hạ tầng, dễ dẫn đến mua dư hoặc thiếu năng lực.
  * Mô hình **Pay-as-you-go** cho phép khách hàng chỉ trả cho những gì sử dụng, linh hoạt tăng giảm theo nhu cầu, trao quyền kiểm soát chi phí và tốc độ thử nghiệm cho khách hàng, kể cả các nhóm nhỏ và startup.

#### 2. Khái niệm "Renaissance Developer" (Lập trình viên thời Phục Hưng)

* **5 phẩm chất cốt lõi:**
  1. **Tò mò / Học hỏi suốt đời (Curiosity):** công nghệ thay đổi liên tục, người học nhanh và chủ động đặt câu hỏi sẽ thích nghi tốt nhất.
  2. **Tư duy hệ thống (System Thinker):** nhìn sản phẩm như một tổng thể gồm nhiều thành phần tác động lẫn nhau, không chỉ tối ưu từng đoạn code riêng lẻ.
  3. **Giao tiếp (Communicator):** truyền đạt ý tưởng, lắng nghe và làm rõ yêu cầu.
  4. **Tinh thần làm chủ (Owner):** chịu trách nhiệm đến cùng với kết quả của mình.
  5. **Đa lĩnh vực (Polymath):** theo mô hình **T-shaped developer**, tức có chuyên môn sâu ở một mảng (trục dọc) và hiểu biết rộng ở các mảng liên quan (trục ngang).
* **Giao tiếp – kỹ năng bị đánh giá thấp nhất nhưng quan trọng nhất:**
  * Lập trình viên cần biết hỏi để làm rõ **bài toán thực sự** của khách hàng/doanh nghiệp, thay vì vội vàng thực hiện đúng từng chữ của yêu cầu.
  * Cần biết giải thích các **đánh đổi (trade-off)** bằng ngôn ngữ mà người không chuyên cũng hiểu. Ví dụ: chọn độ sẵn sàng 99,99% thay vì 99,9% sẽ kéo theo chi phí cao hơn đáng kể, và khách hàng cần được biết để quyết định mức nào thực sự phù hợp với nhu cầu của họ.

#### 3. Làm chủ AI & tư duy xây dựng sản phẩm

* **AI là công cụ, không phải người chịu trách nhiệm:**
  * AI có thể được so sánh với trình biên dịch ở chỗ nó giúp chuyển ý định thành code, nhưng khác ở chỗ đầu vào là **ngôn ngữ tự nhiên** vốn mơ hồ, nên kết quả không thể tin tưởng tuyệt đối.
  * Vì vậy lập trình viên không thể "giao hết" cho AI mà không kiểm tra.
* **Ownership và kiểm duyệt theo mức độ rủi ro:**
  * Người lập trình vẫn chịu trách nhiệm về sản phẩm cuối cùng.
  * Mức độ review nên tương xứng với rủi ro: những phần liên quan đến **bảo mật, dữ liệu cá nhân (PII), tài chính, y tế** cần được kiểm tra kỹ hơn nhiều so với một đoạn code giao diện đơn giản.
* **Working Backwards kết hợp AI prototyping:**
  * *Working Backwards* là quy trình bắt đầu từ khách hàng: viết PR/FAQ (thông cáo báo chí và câu hỏi thường gặp) cho sản phẩm **trước khi viết code** để làm rõ giá trị mang lại.
  * Nay có thể kết hợp với việc tạo mẫu nhanh bằng AI để kiểm chứng ý tưởng sớm hơn, với chi phí thấp hơn, rồi mới quyết định có đầu tư xây dựng thật hay không.
* **Niềm tự hào nghề nghiệp:**
  * Nhiều thành quả kỹ thuật tốt nhất (chống gian lận, tối ưu hệ thống, giữ hệ thống luôn ổn định) lại **vô hình** với người dùng cuối, vì khi chúng hoạt động tốt thì không ai nhận ra.
  * Lập trình viên nên giữ niềm tự hào về những đóng góp thầm lặng này.

---

### Hình ảnh check-in chứng minh tham gia

![Ảnh check-in tham gia sự kiện Fireside Chat with Dr. Werner Vogels](/images/4-Event/event1/event1-checkin.jpg)

![Màn hình giới thiệu sự kiện Fireside Chat with Dr. Werner Vogels – 02/10/2026](/images/4-Event/event1/event1-title-screen.jpg)

![Toàn cảnh buổi chia sẻ của Dr. Werner Vogels tại văn phòng AWS Việt Nam](/images/4-Event/event1/event1-session.jpg)

![Khoảnh khắc giao lưu cùng Dr. Werner Vogels và cộng đồng First Cloud AI Journey](/images/4-Event/event1/event1-networking.jpg)

---

### Bài học rút ra & Đóng góp cá nhân

#### Bài học rút ra

1. **Bắt đầu từ vấn đề, không phải từ công nghệ.** Không chạy theo công nghệ một cách mù quáng, chẳng hạn cố áp dụng AI cho mọi bài toán. Cần hiểu đúng vấn đề của người dùng trước, rồi chọn công cụ phù hợp và tiết kiệm chi phí nhất.
2. **Quyết định dựa trên dữ liệu.** Ví dụ 70% truy vấn là key-value cho thấy việc đo đạc cách hệ thống được dùng thực tế giúp tránh thiết kế thừa hoặc sai hướng.
3. **Rèn luyện tư duy T-shaped.** Giữ vững chuyên môn sâu nhưng mở rộng sang các mảng liên quan (UI/UX, nghiệp vụ, bảo mật) để giao tiếp và phối hợp hiệu quả hơn trong team.
4. **Giao tiếp là kỹ năng kỹ thuật cốt lõi.** Biết đặt câu hỏi, làm rõ yêu cầu và giải thích trade-off (độ sẵn sàng, chi phí, độ phức tạp) quan trọng không kém việc viết code đúng.
5. **Chịu trách nhiệm khi dùng AI.** Khi dùng AI để viết code hoặc dựng prototype, luôn phải review kỹ và chịu hoàn toàn trách nhiệm về chất lượng, độ tin cậy của sản phẩm, đặc biệt với các phần nhạy cảm về bảo mật và dữ liệu.
6. **Thiết kế cho sự cố.** Hệ thống tốt không phải hệ thống không bao giờ lỗi, mà là hệ thống được kiểm chứng để phục hồi khi lỗi xảy ra (tinh thần của Game Days).

#### Đóng góp / Ứng dụng cá nhân

* **Chia sẻ kiến thức:** tổng hợp ghi chú và các ý chính của buổi Fireside Chat, chia sẻ lại cho các thành viên trong nhóm và cộng đồng FCJ.
* **Áp dụng vào dự án:**
  * Theo dõi **metrics** có ý nghĩa (tập trung vào trải nghiệm thực tế và các trường hợp biên, không chỉ giá trị trung bình) khi đánh giá hiệu năng hệ thống.
  * Thiết kế kiến trúc theo hướng **hạn chế điểm lỗi đơn lẻ** trong dự án thực tập trên AWS.
  * Viết mô tả ngắn về giá trị sản phẩm (theo tinh thần Working Backwards) trước khi bắt tay vào code các tính năng mới.
  * Review kỹ code do AI hỗ trợ, ưu tiên kiểm tra các phần liên quan đến bảo mật và dữ liệu người dùng.
