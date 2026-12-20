---
title: "Blog 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# CẢI THIỆN ĐỘ CHÍNH XÁC NHẬN DIỆN KHUÔN MẶT BẰNG AMAZON REKOGNITION USER VECTORS

> Bài viết tóm tắt, phân tích kiến trúc và thực hành thực tế dựa trên bài gốc **"Improve accuracy of Amazon Rekognition Face Search with user vectors"** (AWS Machine Learning Blog, tác giả Arik Porat và Eliran Efron).  
> Nguồn: <https://aws.amazon.com/blogs/machine-learning/improve-accuracy-of-amazon-rekognition-face-search-with-user-vectors/>

---

## 1. Bối cảnh: Face Search và bài toán định danh bằng vector

**Amazon Rekognition** là dịch vụ thị giác máy tính (Computer Vision) được quản lý hoàn toàn trên AWS, cho phép phát hiện, phân tích và tìm kiếm khuôn mặt thông qua API mà không cần tự huấn luyện hay vận hành mô hình học sâu.

Trong các hệ thống xác minh danh tính (IDV), điểm danh hoặc kiểm soát truy cập, Rekognition hoạt động theo cơ chế **Collection**:
- Khi đăng ký người dùng, API `IndexFaces` trích xuất các đặc trưng hình học của khuôn mặt (khoảng cách mắt, sống mũi, đường viền hàm...) thành **vector toán học (face vector)** gắn với một `FaceId`, lưu trong Collection mà **không lưu trữ tệp ảnh gốc**.
- Khi cần nhận diện một ảnh mới, Rekognition chuyển khuôn mặt đầu vào thành vector tạm thời và tính độ tương đồng (`Similarity`) với các vector đã lưu.

---

## 2. Vấn đề trước đây với Single Face Vector

Trước khi có **User Vectors**, hệ thống tìm kiếm khuôn mặt truyền thống thường lưu và đối chiếu theo từng ảnh đơn lẻ (*single face vector* — mỗi ảnh là một vector tách biệt). Cách làm này bộc lộ ba hạn chế rõ rệt trong môi trường thực tế:

- **Nhạy cảm với biến thiên điều kiện chụp:** Một người có thể thay đổi góc nghiêng khuôn mặt, biểu cảm, ánh sáng, độ sắc nét camera, hoặc đeo kính, thay đổi kiểu tóc theo thời gian. Nếu chỉ dựa vào một vector đơn lẻ, điểm tương đồng rất dễ tụt xuống dưới ngưỡng chấp nhận (*false non-match*).
- **Trả về nhiều kết quả trùng lặp:** Nếu khắc phục bằng cách index 3–5 ảnh khác nhau của cùng một người vào Collection rồi gọi `SearchFacesByImage`, API sẽ trả về tới 3–5 bản ghi `FaceMatches` rời rạc cho cùng một cá nhân. Tầng ứng dụng phía sau phải tự viết logic gom nhóm, lọc trùng và chọn điểm cao nhất.
- **Khó cân bằng giữa bảo mật và trải nghiệm:** Khi hạ ngưỡng `FaceMatchThreshold` để cứu các ảnh chụp góc khó, rủi ro nhận nhầm sang người khác (*false positive*) cũng tăng theo.

---

## 3. Amazon Rekognition User Vectors là gì?

**User Vectors** cho phép tổng hợp nhiều face vector (tối đa **100 face vector**) của cùng một người thành **một vector đại diện duy nhất (user vector)** gắn với một `UserId` trong Collection.

| Tiêu chí | Single Face Search (`SearchFacesByImage`) | User Vector Search (`SearchUsersByImage`) |
|---|---|---|
| **Đơn vị lưu trữ & đối chiếu** | Từng `FaceId` riêng lẻ (1 ảnh = 1 vector) | `UserId` tổng hợp nhiều `FaceId` (tối đa 100 ảnh/user) |
| **Đầu ra API** | Danh sách `FaceMatches` (dễ lặp nhiều lần cùng 1 người) | Danh sách `UserMatches` gọn theo từng `UserId` (`ACTIVE` / `UPDATING` / `CREATING`) |
| **Khả năng chịu biến thiên** | Phụ thuộc chất lượng và góc chụp của từng ảnh mẫu riêng lẻ | Tổng hợp đa góc chụp, ánh sáng và phụ kiện (kính, biểu cảm) thành biểu diễn bền vững hơn |
| **Cơ chế chống gộp nhầm** | Không có bước kiểm tra chéo khi index | `AssociateFaces` hỗ trợ `UserMatchThreshold` (mặc định `75`) để từ chối liên kết khuôn mặt sai người |

### Chuỗi API cốt lõi khi làm việc với User Vectors

1. **`CreateCollection`**: Khởi tạo không gian lưu trữ vector khuôn mặt theo Region (trong lab sử dụng Face Model Version `7.0`).
2. **`IndexFaces`**: Trích xuất face vector từ từng ảnh mẫu và cấp `FaceId`.
3. **`CreateUser`**: Tạo thực thể người dùng logic với mã định danh `UserId` duy nhất trong Collection (tối đa 128 ký tự).
4. **`AssociateFaces`**: Liên kết danh sách `FaceId` vào `UserId` để Rekognition tự tổng hợp thành **User Vector**.
5. **`SearchUsersByImage`**: Tìm kiếm `UserId` khớp nhất từ ảnh đầu vào thay vì đối chiếu từng khuôn mặt lẻ.
6. **API quản trị vòng đời:** `DisassociateFaces` (gỡ ảnh lỗi khỏi user), `DeleteUser` (xóa user vector), `ListUsers`, `ListFaces` và `DeleteCollection`.

---

## 4. Kiến trúc quy trình đăng ký và đối chiếu

![Pipeline nhận diện khuôn mặt với Amazon Rekognition User Vectors](/images/blog3/pipeline-vi.png)
*Hình: Pipeline 8 bước đăng ký User Vector, đối chiếu song song và dọn dẹp tài nguyên trên Amazon Rekognition*

```text
[GIAI ĐOẠN 1: ĐĂNG KÝ USER VECTOR (index_user.py)]
  Ảnh mẫu 1..N (nhiều góc/ánh sáng)
        │  (Chuẩn hóa RGB + JPEG qua Pillow)
        ▼
  Rekognition: IndexFaces ──▶ FaceId_1, FaceId_2, FaceId_3
        │
        ▼
  Rekognition: CreateUser ("Keria") + AssociateFaces (UserMatchThreshold = 75.0)
        │
        ▼
  [User Vector tổng hợp trong Collection "blog3-face-lab"]

---------------------------------------------------------------------

[GIAI ĐOẠN 2: NHẬN DIỆN & SO SÁNH (analyze_face.py + draw_face_bbox.py)]
  Ảnh kiểm thử (test_face.jpg)
        ├──▶ SearchFacesByImage ──▶ 3 FaceMatches (Single Face Vector)
        └──▶ SearchUsersByImage ──▶ 1 UserMatch   (User Vector)
                │
                ▼
  outputs/result.json (UserId, Similarity, BoundingBox 0.0–1.0)
                │
                ▼
  Quy đổi BoundingBox sang pixel (Pillow) ──▶ outputs/result_bbox.jpg
```

---

## 5. Những điều cần lưu ý

1. **Quy đổi hệ tọa độ Bounding Box:** `BoundingBox` của Rekognition trả về tỷ lệ chuẩn hóa trong đoạn `[0.0, 1.0]` theo 4 khóa `Left`, `Top`, `Width`, `Height`. Khi vẽ khung bằng Pillow cần quy đổi sang tọa độ pixel thực tế: `x1 = Left * W`, `y1 = Top * H`, `x2 = (Left + Width) * W`, `y2 = (Top + Height) * H`.
2. **Bảo vệ tính sạch dữ liệu bằng `UserMatchThreshold`:** Khi gọi `AssociateFaces`, luôn thiết lập ngưỡng `UserMatchThreshold` phù hợp (mặc định `75.0`) để tránh việc vô tình gộp ảnh của người khác vào chung một User Vector, làm suy giảm độ chính xác của cả hồ sơ.
3. **Không dùng `UserId` để lưu trực tiếp tên có dấu hoặc PII nhạy cảm:** `UserId` chỉ hỗ trợ ký tự chuẩn (`[a-zA-Z0-9_.\-:]+`). Trong kiến trúc thực tế (ví dụ kết hợp AWS Lambda và Amazon DynamoDB), `UserId` nên là mã định danh ẩn danh, còn họ tên đầy đủ và thông tin cá nhân sẽ được ánh xạ qua DynamoDB.
4. **Hạn mức AWS Free Tier:** Trong 12 tháng đầu của AWS Free Tier, Amazon Rekognition Image miễn phí **5.000 ảnh/tháng** và lưu trữ miễn phí **1.000 face vectors/tháng**. Tuy nhiên cần xóa Collection bằng `DeleteCollection` sau khi kết thúc thử nghiệm để không lưu trữ vector dư thừa.
5. **Quản lý qua API/CLI thay vì giao diện Web:** Trang Console của Amazon Rekognition tập trung vào *Try Demo* và *Custom Labels*; việc liệt kê Collection, `FaceId` hay `UserId` được thực hiện qua AWS CLI (`list-collections`, `list-faces`, `list-users`) hoặc AWS SDK.

---

## 6. Thực hành của mình

- **Môi trường thực hành:**
  - **Region:** `us-east-1` (US East - N. Virginia).
  - **Công cụ & Thư viện:** `Python 3.10.10`, `boto3`, `Pillow`, `aws-cli/2.43.4` (xác thực qua IAM User `blog3-rekognition-lab`).
  - **Collection & Model:** `blog3-face-lab`, `FaceModelVersion: 7.0`.
  - **Chi phí thực tế:** `0 USD` (nằm trong hạn mức Free Tier của Amazon Rekognition Image).

- **Các bước đã thực hiện:**
  1. **Chuẩn bị dữ liệu mẫu:** Chuẩn bị 3 ảnh chân dung của cùng một người (`user1_1.jpg`, `user1_2.jpg`, `user1_3.jpg`) với góc chụp và ánh sáng khác nhau, cùng 1 ảnh kiểm thử `test_face.jpg` (nhân vật đeo kính, góc hơi nghiêng).
  2. **Đăng ký Collection và tạo User Vector (`index_user.py`):**
     - Dùng `Pillow` chuẩn hóa ảnh sang hệ màu `RGB`, thu gọn tối đa `1024 x 1024` và nén JPEG (`quality=90`) rồi gửi trực tiếp dạng `Bytes` (không cần tạo S3 bucket trung gian).
     - Gọi `create_collection` tạo `blog3-face-lab`.
     - Gọi `index_faces` cho 3 ảnh mẫu thu được 3 `FaceId` độc lập với độ tin cậy phát hiện khuôn mặt đều trên `99.99%`.
     - Gọi `create_user` với `UserId="Keria"`, sau đó gọi `associate_faces` (`UserMatchThreshold=75.0`) để gộp cả 3 `FaceId` thành một User Vector.
  3. **Kiểm chứng tài nguyên trực tiếp trên AWS qua AWS CLI:**
     - Chạy `aws rekognition list-collections --region us-east-1` xác nhận `blog3-face-lab` tồn tại với `FaceModelVersions: ["7.0"]`.
     - Chạy `aws rekognition list-faces --collection-id blog3-face-lab --region us-east-1` xác nhận cả 3 `FaceId` đã gắn `UserId: "Keria"`.
     - Chạy `aws rekognition list-users --collection-id blog3-face-lab --region us-east-1` xác nhận `UserId: "Keria"` ở trạng thái `ACTIVE`.
  4. **Chạy đối chiếu song song (`analyze_face.py`) & vẽ kết quả (`draw_face_bbox.py`):**
     - Gọi đồng thời `search_faces_by_image` (`FaceMatchThreshold=70.0`, `MaxFaces=3`) và `search_users_by_image` (`UserMatchThreshold=70.0`, `MaxUsers=3`) trên ảnh `test_face.jpg` (kích thước sau chuẩn hóa `736 x 981`, dung lượng `245,801 bytes`).
     - Lưu kết quả phân tích ra `outputs/result.json` và dùng `Pillow` (`ImageDraw`, `ImageFont`) vẽ Bounding Box kèm nhãn so sánh lên ảnh thành `outputs/result_bbox.jpg`.
  5. **Dọn dẹp tài nguyên (Cleanup):** Sau khi hoàn tất kiểm thử, chạy `aws rekognition delete-collection --collection-id blog3-face-lab --region us-east-1` để xóa toàn bộ face vector và user vector khỏi tài khoản AWS.

- **Kết quả quan sát được (Output thực tế từ phiên chạy):**

  1. Kết quả đăng ký (`index_user.py`):
     ```text
     Đã tạo collection: blog3-face-lab
     Đã index user1_1.jpg -> FaceId: d659329a-fb32-4018-bf03-49875f7532a7
     Đã index user1_2.jpg -> FaceId: e2bc9c50-7f11-4fd6-b591-bb4802911804
     Đã index user1_3.jpg -> FaceId: 649c8924-2365-444f-8f7e-01722f5f8a81
     Đã tạo User: Keria
     AssociatedFaces: 3
     Unsuccessful: []
     ```

  2. Kết quả kiểm tra bằng AWS CLI (`list-collections`, `list-faces`, `list-users`):
     ```json
     {
         "CollectionIds": [
             "blog3-face-lab"
         ],
         "FaceModelVersions": [
             "7.0"
         ]
     }
     ```
     ```json
     {
         "Users": [
             {
                 "UserId": "Keria",
                 "UserStatus": "ACTIVE"
             }
         ]
     }
     ```
     *(Cả 3 bản ghi từ `list-faces` đều hiển thị `Confidence` từ `99.994%` đến `99.9999%` và đồng loạt gắn `"UserId": "Keria"`.)*

  3. Kết quả so sánh JSON (`outputs/result.json` từ `analyze_face.py`):
     ```json
     {
       "source": "amazon-rekognition",
       "collection_id": "blog3-face-lab",
       "faces": [
         {
           "user_id": "Keria",
           "user_similarity": 99.99,
           "single_face_similarity": 99.99,
           "bbox": {
             "Width": 0.22064441442489624,
             "Height": 0.2034011334180832,
             "Left": 0.3724493086338043,
             "Top": 0.2041245698928833
           }
         }
       ],
       "raw_face_matches_count": 3,
       "raw_user_matches_count": 1
     }
     ```

  ![Kết quả nhận diện khuôn mặt và so sánh User Vector vs Single Face Vector](/images/blog3/result_bbox.jpg)
  *Hình 1: Ảnh đầu ra `result_bbox.jpg` hiển thị Bounding Box khuôn mặt và kết quả so sánh `User: 100.0% | Face: 100.0%` (làm tròn hiển thị từ `99.99%`)*

- **Khó khăn / Điểm cần lưu ý gặp phải khi thực hành:**
  - *Không thấy giao diện xem Collection trên Rekognition Web Console:* Ban đầu khi mở Amazon Rekognition trên AWS Management Console, giao diện không hiển thị danh sách `blog3-face-lab` hay danh sách `FaceId` như bên EC2 hoặc S3. Cách kiểm chứng chính xác là sử dụng bộ lệnh AWS CLI (`list-collections`, `list-faces`, `list-users`) và theo dõi lượt gọi API thành công qua **CloudWatch Metrics (`AWS/Rekognition` -> `SuccessfulRequestCount`)** hoặc nhật ký thao tác tại **CloudTrail Event history**.
  - *Sai khác định dạng làm tròn và tọa độ:* Khi chuyển đổi từ mô hình LLM Vision sang Amazon Rekognition, hệ tọa độ chuyển từ `[x1, y1, x2, y2]` thang `0–1000` sang từ điển `Left, Top, Width, Height` thang `0.0–1.0`; đồng thời mức `99.99%` khi format `.1f%` trên nhãn ảnh sẽ hiển thị thành `100.0%`, nên cần lưu giá trị gốc trong `result.json` để đánh giá chính xác.

---

## 7. Nhận xét của mình

- **Độ gọn của API và trải nghiệm tích hợp ứng dụng:**  
  Điểm khác biệt thấy ngay trong kết quả JSON là `raw_face_matches_count: 3` so với `raw_user_matches_count: 1`. Với phương pháp cũ, dù chỉ tìm một người, hệ thống vẫn nhận lại 3 bản ghi trùng lặp ứng với 3 ảnh mẫu đã index. Khi chuyển sang `SearchUsersByImage`, toàn bộ phần logic khử trùng lặp và tổng hợp điểm ở tầng backend được loại bỏ hoàn toàn, giúp code ứng dụng gọn và nhất quán hơn.
- **Chất lượng dữ liệu đầu vào quyết định sức mạnh của User Vector:**  
  Với ảnh kiểm thử đủ sáng và rõ nét (`736 x 981`), cả Single Face và User Vector đều đạt `99.99%`. Giá trị thực sự của User Vector phát huy rõ nhất trong các kịch bản khó hơn (góc nghiêng lớn, thiếu sáng, thay đổi phụ kiện) và khi danh bạ mở rộng lên hàng nghìn người dùng — lúc đó một ảnh mẫu đơn lẻ dễ trượt ngưỡng, còn vector tổng hợp từ nhiều góc độ vẫn giữ được độ ổn định.
- **Bảo mật dữ liệu sinh trắc học và chi phí (FinOps):**  
  Việc Rekognition chỉ lưu vector toán học trong Collection (không yêu cầu giữ ảnh gốc trên S3 nếu gửi trực tiếp qua `Bytes`) giúp giảm đáng kể diện tích bề mặt rủi ro về dữ liệu riêng tư (PII). Kết hợp cùng hạn mức **5.000 ảnh/tháng** và **1.000 face vectors/tháng** miễn phí trong 12 tháng đầu của AWS Free Tier, đây là giải pháp rất phù hợp để xây dựng các hệ thống điểm danh thông minh hoặc xác thực nội bộ với chi phí khởi điểm bằng `0 USD`.

---

## 8. Tài liệu tham khảo

- [Improve accuracy of Amazon Rekognition Face Search with user vectors (AWS Machine Learning Blog)](https://aws.amazon.com/blogs/machine-learning/improve-accuracy-of-amazon-rekognition-face-search-with-user-vectors/)
- [AWS Samples – rekognition-user-vectors (GitHub)](https://github.com/aws-samples/rekognition-user-vectors)
- [Searching for users in a collection (Amazon Rekognition Developer Guide)](https://docs.aws.amazon.com/rekognition/latest/dg/search-user-in-collection-procedure.html)
- [Amazon Rekognition Pricing & AWS Free Tier](https://aws.amazon.com/rekognition/pricing/)
- Bài đăng trên nhóm AWS Study Group: <https://www.facebook.com/share/p/1A45HaBzqC/>
