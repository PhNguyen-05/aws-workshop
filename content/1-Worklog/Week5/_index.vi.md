---
title: "Worklog Tuần 5"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---


### Mục tiêu tuần 5:

* Làm quen và sử dụng thành thạo AWS CloudShell: môi trường dòng lệnh tích hợp sẵn trên trình duyệt để quản lý tài nguyên AWS qua AWS CLI mà không cần cài đặt tại máy local.
* Hiểu sâu về dịch vụ lưu trữ đối tượng Amazon Simple Storage Service (Amazon S3): khái niệm S3 Bucket vs Object, các lớp lưu trữ (Storage Classes), tính sẵn sàng và độ bền dữ liệu (11 số 9 - 99.999999999%).
* Thực hành lưu trữ dữ liệu và triển khai Static Website Hosting trên Amazon S3; kiểm soát truy cập thông qua Block Public Access, Bucket Policy và Access Control Lists (ACLs).
* Tối ưu hóa hiệu năng, giảm độ trễ và tăng cường bảo mật cho Static Website bằng cách tích hợp Amazon CloudFront (CDN) với các Point of Presence (PoP) toàn cầu, giữ S3 bucket ở trạng thái private.
* Nắm vững các tính năng quản trị dữ liệu nâng cao trên S3: S3 Bucket Versioning (quản lý phiên bản và khôi phục dữ liệu), di chuyển dữ liệu giữa các bucket (Move objects), và sao chép dữ liệu đa vùng (Cross-Region Replication - CRR) theo trụ cột Reliability của AWS Well-Architected Framework.
* Hiểu tổng quan về dịch vụ cơ sở dữ liệu quan hệ được quản lý Amazon Relational Database Service (Amazon RDS): các database engine, tùy chọn lưu trữ (gp3 vs io1), tính năng sẵn sàng cao Multi-AZ và Read Replicas, cơ chế bảo mật và mã hóa dữ liệu với AWS KMS và SSL/TLS.
* Tự xây dựng hạ tầng mạng hoàn chỉnh cho hệ thống phân tầng (Multi-tier Architecture): VPC đa vùng (Multi-AZ), phân tách public subnets và private subnets, cấu hình Security Groups độc lập cho Web/App và Database, thiết lập DB Subnet Group.
* Khởi tạo cơ sở dữ liệu Amazon RDS MySQL (Multi-AZ Production deployment) và triển khai ứng dụng Web Node.js (CRUD application) trên EC2 kết nối tới RDS thông qua MySQL client và công cụ quản lý tiến trình PM2.
* Thực hành sao lưu và phục hồi dữ liệu trên RDS: giám sát Automated Backups, tạo Manual Snapshot và khôi phục database từ snapshot thành instance mới (`fcaj-2`).
* Nắm vững quy trình dọn dẹp tài nguyên đúng thứ tự để tối ưu chi phí và tránh các khoản phí phát sinh ngoài ý muốn.


### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Tìm hiểu tổng quan và thực hành **AWS CloudShell (Lab 49):** <br>&emsp; + Khái niệm môi trường dòng lệnh dựa trên trình duyệt, các công cụ tích hợp sẵn, lưu trữ liên tục 1 GB tại `$HOME` <br>&emsp; + Khởi tạo môi trường CloudShell trong AWS Management Console <br>&emsp; + Thực hành các lệnh Linux cơ bản: `pwd`, `ls -la` (phân quyền rwx), `mkdir`, `cd`, `touch`, `vi`, `cat` <br>&emsp; + Sử dụng AWS CLI: `aws --version`, liệt kê S3 bucket (`aws s3 ls`), liệt kê EC2 (`aws ec2 describe-instances`) <br>&emsp; + Thao tác Upload và Download file giữa CloudShell và máy tính cá nhân <br>&emsp; + Dọn dẹp tài nguyên CloudShell (Action -> Delete) <br> - Tìm hiểu tổng quan **Amazon S3 (Lab 57):** <br>&emsp; + Khái niệm Object Storage, độ bền 11 số 9 (99.999999999%), khả năng mở rộng <br>&emsp; + So sánh S3 Bucket và S3 Object, cấu trúc URL và phân quyền <br>&emsp; + Các lớp lưu trữ (S3 Standard, Intelligent-Tiering, Standard-IA, Glacier, Glacier Deep Archive) | 02/11/2026 | 02/11/2026 | <https://000049.awsfcaj.com/> <br> <https://000049.awsfcaj.com/1-createcloudshell/> <br> <https://000049.awsfcaj.com/2-basicfeature/> <br> <https://000049.awsfcaj.com/3-useawscli/> <br> <https://000049.awsfcaj.com/4-cleanup/> <br> <https://000057.awsfcaj.com/> <br> <https://000057.awsfcaj.com/1-introduce/> |
| 3 | - **Thực hành Amazon S3 - Lưu trữ và Static Website Hosting (Lab 57):** <br>&emsp; + Tạo S3 Bucket với tên duy nhất toàn cầu tại region Singapore (`ap-southeast-1`), thiết lập mặc định bảo mật Block Public Access <br>&emsp; + Tải và giải nén source code website du lịch, tải toàn bộ dữ liệu lên S3 Bucket <br>&emsp; + Kích hoạt tính năng **Static website hosting**, cấu hình index document (`index.html`) và ghi nhận S3 website endpoint URL <br>&emsp; + Cấu hình tắt **Block Public Access** để phục vụ việc truy cập công khai <br>&emsp; + Bật Object Ownership thành **Bucket owner preferred** với ACLs enabled <br>&emsp; + Thiết lập quyền công khai cho các file website bằng ACL (`Make public using ACL`) hoặc Bucket Policy <br>&emsp; + Truy cập website qua S3 website endpoint và đo kiểm độ trễ tải trang ban đầu (khoảng 136 ms) | 03/11/2026 | 03/11/2026 | <https://000057.awsfcaj.com/2-prerequiste/> <br> <https://000057.awsfcaj.com/3-staticwebsite/> <br> <https://000057.awsfcaj.com/4-blockpublicaccess/> <br> <https://000057.awsfcaj.com/5-publicobject/> <br> <https://000057.awsfcaj.com/6-testwebsite/> |
| 4 | - **Thực hành Amazon S3 nâng cao & Tăng tốc qua CloudFront (Lab 57 tiếp theo):** <br>&emsp; + Bật lại **Block all public access** trên S3 Bucket để bảo mật, chặn truy cập trực tiếp <br>&emsp; + Tạo **CloudFront Distribution** với Origin trỏ về S3 Bucket, đặt Default root object là `index.html` <br>&emsp; + Cập nhật S3 Bucket Policy cho phép CloudFront phân phối nội dung <br>&emsp; + Kiểm tra website qua CloudFront Domain Name và kiểm tra giảm độ trễ (xuống ~10 ms) qua PoP tại TP.HCM (`SGN50-P2`) hoặc Hà Nội <br>&emsp; + Kích hoạt **Bucket Versioning**, chỉnh sửa file `index.html` và upload phiên bản mới; tắt cache CloudFront để kiểm tra cập nhật; thực hiện xóa version mới để khôi phục phiên bản cũ <br>&emsp; + Thực hành di chuyển đối tượng (**Move objects**) sang bucket mới trong cùng account <br>&emsp; + Cấu hình sao chép đa vùng (**Cross-Region Replication - CRR**) từ Singapore (`ap-southeast-1`) sang N. Virginia (`us-east-1`) theo trụ cột Reliability của AWS Well-Architected Framework <br>&emsp; + Dọn dẹp tài nguyên Lab 57: Empty bucket, Delete bucket, Disable & Delete CloudFront distribution, nắm các Best Practices & Troubleshooting | 04/11/2026 | 04/11/2026 | <https://000057.awsfcaj.com/7-cloudfront/> <br> <https://000057.awsfcaj.com/8-versioning/> <br> <https://000057.awsfcaj.com/9-moveobject/> <br> <https://000057.awsfcaj.com/10-s3ccr/> <br> <https://000057.awsfcaj.com/11-cleanup/> <br> <https://000057.awsfcaj.com/12-notes/> |
| 5 | - **Tìm hiểu tổng quan Amazon RDS (Lab 5):** <br>&emsp; + Khái niệm dịch vụ cơ sở dữ liệu quan hệ được quản lý (Managed RDBMS), so sánh với cài DB trên EC2 <br>&emsp; + Các DB engine hỗ trợ (Aurora, MySQL, MariaDB, PostgreSQL, Oracle, SQL Server) <br>&emsp; + Tùy chọn lưu trữ: gp3/gp2 vs io1/io2; cơ chế Multi-AZ và Read Replica; tính năng bảo mật và mã hóa KMS <br> - **Chuẩn bị hạ tầng mạng cho RDS:** <br>&emsp; + Tạo VPC `rds-vpc` (`10.0.0.0/16`, 2 AZs, 2 public subnets, 2 private subnets) <br>&emsp; + Bật auto-assign public IPv4 cho public subnet <br>&emsp; + Tạo Security Group `ec2-sg` (mở port 22, 80, 443, 5000) và `rds-sg` (mở port 3306 chỉ nhận từ `ec2-sg`) <br>&emsp; + Tạo DB Subnet Group `rds-subnet-group` gồm subnets trên 2 AZs <br> - **Khởi tạo Amazon RDS MySQL Database:** <br>&emsp; + Khởi tạo DB instance `db-instance` chế độ Full configuration, template Production, Multi-AZ deployment (2 instances) <br>&emsp; + Cấu hình instance class `db.m5.large`, storage gp3 20 GiB, tài khoản `admin`, database khởi tạo `fcaj`, tắt Public access | 05/11/2026 | 05/11/2026 | <https://000005.awsfcaj.com/> <br> <https://000005.awsfcaj.com/1-introduce/> <br> <https://000005.awsfcaj.com/2-prerequiste/> <br> <https://000005.awsfcaj.com/3-create-rds/> |
| 6 | - **Khởi tạo EC2 và triển khai ứng dụng kết nối RDS (Lab 5 tiếp theo):** <br>&emsp; + Khởi chạy `ec2-instance` (Amazon Linux 2023, t3.micro) trong public subnet, gán `ec2-sg`, kết nối qua SSH (MobaXterm) <br>&emsp; + Cài đặt Git và MariaDB client trên EC2; kết nối tới RDS endpoint qua MySQL CLI <br>&emsp; + Tạo bảng `user` và nạp dữ liệu mẫu (danh sách người dùng) <br>&emsp; + Clone ứng dụng Node.js từ GitHub `000006-EC2`, cấu hình biến môi trường kết nối database trong file `.env` <br>&emsp; + Chạy script tự động cài đặt NVM, Node.js LTS, dependencies và process manager PM2 <br>&emsp; + Khởi chạy app trên port 5000 bằng PM2, kiểm tra thao tác CRUD trên trình duyệt qua IP public của EC2 <br> - **Thực hành Backup & Restore trên RDS:** <br>&emsp; + Kiểm tra cấu hình Automated Backups, tạo DB Snapshot thủ công <br>&emsp; + Khôi phục database từ snapshot thành instance mới `fcaj-2`, kiểm tra endpoint độc lập <br> - **Dọn dẹp tài nguyên:** Terminate EC2 instance, xóa RDS `db-instance` (tắt deletion protection) và `fcaj-2`, xóa DB Subnet Group, Internet Gateway, VPC `rds-vpc` <br> - Tổng hợp kiến thức tuần 5 và hoàn thiện worklog | 06/11/2026 | 06/11/2026 | <https://000005.awsfcaj.com/4-create-ec2/> <br> <https://000005.awsfcaj.com/5-deploy-app/> <br> <https://000005.awsfcaj.com/6-backup/> <br> <https://000005.awsfcaj.com/7-cleanup/> |


### Chi tiết nội dung thực hành và tìm hiểu:

#### Lab 49: Bắt đầu với AWS CloudShell

**1. Tổng quan về AWS CloudShell**

* AWS CloudShell là một môi trường dòng lệnh (command-line environment) được quản lý hoàn toàn bởi AWS, cho phép truy cập trực tiếp vào AWS CLI ngay từ trình duyệt mà không cần cài đặt hoặc cấu hình thêm bất kỳ phần mềm nào trên máy tính cá nhân.
* Chỉ với một cú nhấp chuột trong AWS Management Console, phiên làm việc terminal an toàn được mở ra với đầy đủ quyền hạn kế thừa trực tiếp từ IAM User hoặc IAM Role hiện tại đang đăng nhập.
* CloudShell được cài sẵn các công cụ quan trọng: AWS CLI, AWS SDKs, cùng nhiều tiện ích lập trình và dòng lệnh phổ biến (Bash, Python, Node.js, Git, v.v.).
* Môi trường cung cấp dung lượng lưu trữ liên tục (persistent storage) dung lượng 1 GB tại thư mục `$HOME`, dữ liệu được giữ lại giữa các phiên làm việc trong cùng một AWS Region.
* Là công cụ cực kỳ tiện lợi để thực hiện các bài lab, thử nghiệm script tự động hóa, kiểm thử API nhanh mà không lo ngại xung đột môi trường cục bộ.

**2. Khởi tạo môi trường CloudShell**

* Đăng nhập vào AWS Management Console.
* Tìm kiếm từ khóa **CloudShell** trên thanh tìm kiếm hoặc nhấp vào biểu tượng terminal ở thanh công cụ phía trên.
* Nhấp chọn mở môi trường tại region mong muốn (ví dụ `Open us-west-1 environment`). Giao diện dòng lệnh Linux sẵn sàng thao tác trong vài giây.

**3. Các lệnh cơ bản trong CloudShell**

* Xem đường dẫn thư mục hiện tại: `pwd`.
* Xem danh sách file và thư mục kèm chi tiết quyền hạn: `ls -la`.
  * Cấu trúc quyền `rwx` (r: read, w: write, x: execute) gồm 3 nhóm: quyền của user sở hữu, quyền của group, quyền của người dùng khác (others).
* Thao tác tạo thư mục, file và soạn thảo văn bản:
  * Tạo thư mục dự án: `mkdir project` và chuyển vào thư mục: `cd project`.
  * Tạo file văn bản: `touch test.txt`.
  * Soạn thảo file với trình biên tập vi/vim: `vi test.txt` (nhấn phím `i` để bắt đầu nhập nội dung, nhấn `Esc` rồi gõ `:wq` để lưu và thoát).
  * Xem nội dung file vừa tạo: `cat test.txt`.

**4. Sử dụng AWS CLI và truyền file trong CloudShell**

* Kiểm tra phiên bản AWS CLI đã cài sẵn: `aws --version`.
* Thực thi các lệnh quản trị AWS cơ bản:
  * Liệt kê danh sách các S3 bucket trong tài khoản: `aws s3 ls`.
  * Liệt kê thông tin các EC2 instance đang có: `aws ec2 describe-instances`.
* Tải file từ máy tính lên CloudShell:
  * Chọn **Actions** -> **Upload file**, chọn file từ máy cục bộ. File sẽ được lưu trữ trực tiếp vào thư mục hiện hành trong CloudShell.
* Tải file từ CloudShell về máy tính cá nhân:
  * Tạo file trên terminal, sau đó chọn **Actions** -> **Download file**, nhập đường dẫn hoặc tên file cần tải về và xác nhận lưu file.

**5. Dọn dẹp tài nguyên CloudShell**

* Nhấp chọn menu **Actions** -> **Delete** trong giao diện CloudShell.
* Xác nhận xóa môi trường (reset lại không gian lưu trữ của phiên làm việc khi không còn nhu cầu sử dụng).


#### Lab 57: Bắt đầu với Amazon S3 (Start With Amazon S3)

**1. Tổng quan về Amazon S3**

* Amazon Simple Storage Service (Amazon S3) là dịch vụ lưu trữ đối tượng (Object Storage) cung cấp khả năng mở rộng không giới hạn theo nhu cầu, tính sẵn sàng cao, bảo mật và hiệu năng hàng đầu ngành.
* Được thiết kế để đạt độ bền dữ liệu (Durability) lên tới **99.999999999% (11 số 9)**, lưu trữ dữ liệu an toàn cho hàng triệu doanh nghiệp và ứng dụng trên toàn thế giới.
* **Phân biệt giữa S3 Bucket và S3 Object:**
  * **S3 Bucket:** Là vùng chứa cấp cao nhất (top-level container) chứa các đối tượng. Tên bucket phải là **duy nhất trên toàn cầu (globally unique)** trong tất cả các tài khoản AWS; nằm tại một AWS Region cụ thể; mỗi tài khoản mặc định tạo tối đa 100 bucket. Bucket quản lý các chính sách bảo mật, mã hóa, ghi log, versioning và phân quyền chung.
  * **S3 Object:** Là các tệp tin dữ liệu thực tế được lưu bên trong bucket (HTML, ảnh, video, tài liệu, backup...). Mỗi object bao gồm dữ liệu (kích thước từ 0 byte đến 5 TB), metadata (thông tin mô tả), key name (đường dẫn định danh duy nhất trong bucket), và version ID.
* **Các lớp lưu trữ (Storage Classes):**
  * **S3 Standard:** Dành cho dữ liệu truy cập thường xuyên, độ trễ thấp và băng thông cao.
  * **S3 Intelligent-Tiering:** Tự động tối ưu chi phí bằng cách di chuyển dữ liệu giữa các tầng truy cập dựa trên tần suất sử dụng thực tế mà không gây ảnh hưởng hiệu năng.
  * **S3 Standard-IA (Infrequent Access):** Dành cho dữ liệu ít truy cập nhưng cần tốc độ phản hồi tức thì khi có yêu cầu.
  * **S3 Glacier Flexible Archive / Glacier Deep Archive:** Lưu trữ lưu trữ dài hạn (archival) với chi phí thấp nhất, thời gian truy xuất từ vài phút đến vài giờ.

**2. Chuẩn bị và Tạo S3 Bucket**

* Đăng nhập AWS Console, truy cập dịch vụ Amazon S3 và chọn **Create bucket**.
* Chọn region Singapore (`ap-southeast-1`), đặt tên bucket duy nhất theo quy ước `aws-first-cloud-ai-journey-xxxx` (tên chỉ gồm chữ thường, số, dấu gạch ngang, từ 3-63 ký tự).
* Cấu hình Object Ownership: chọn **ACLs disabled (recommended)** làm mặc định ban đầu.
* Cấu hình **Block Public Access**: giữ nguyên toàn bộ 4 tùy chọn được bật (chặn hoàn toàn truy cập công khai ngoài ý muốn theo best practice bảo mật của AWS).
* Mã hóa mặc định: kích hoạt SSE-S3 (Server-Side Encryption with Amazon S3 managed keys).

**3. Tải dữ liệu và cấu hình Static Website Hosting**

* Tải gói mã nguồn website du lịch mẫu (`S3-Website-main`), giải nén và tải toàn bộ thư mục/tệp tin lên S3 Bucket vừa tạo.
* Kích hoạt Static Website Hosting:
  * Vào tab **Properties** của bucket, cuộn xuống mục **Static website hosting** và chọn **Edit**.
  * Chọn **Enable**, chọn **Host a static website**, nhập `index.html` vào mục Index document (và `error.html` nếu có).
  * Lưu cấu hình và nhận đường dẫn **Bucket website endpoint** có định dạng `http://<bucket-name>.s3-website-<region>.amazonaws.com`.
  * *Lưu ý:* Tại bước này, nếu truy cập ngay vào endpoint sẽ gặp lỗi `403 Forbidden` do dữ liệu vẫn đang bị chặn công khai.

**4. Mở quyền truy cập công khai (Public Access) cho website**

* **Cấu hình tắt Block Public Access:**
  * Vào tab **Permissions**, tại mục **Block public access (bucket settings)** chọn **Edit**, bỏ chọn toàn bộ và lưu thay đổi (nhập `confirm`).
* **Bật quyền quản lý ACL:**
  * Tại mục **Object Ownership**, chuyển từ *Bucket owner enforced* sang **Bucket owner preferred** với **ACLs enabled** để cho phép cấp quyền đọc công khai cho từng object.
* **Cấp quyền công khai cho đối tượng (Make public using ACL):**
  * Chọn toàn bộ các tệp tin và thư mục trong tab **Objects**, chọn menu **Actions** -> **Make public using ACL** và xác nhận.
  * Ngoài ra, có thể sử dụng **Bucket Policy** dạng JSON để cấp quyền `s3:GetObject` cho tất cả đối tượng (`arn:aws:s3:::bucket-name/*`) với `Principal: *`.
* Kiểm tra website: Truy cập lại S3 website endpoint qua trình duyệt, website du lịch tải thành công. Sử dụng công cụ Developer Tools (F12) để đo thời gian phản hồi: độ trễ tải trang ban đầu là khoảng 136 ms.

**5. Tăng tốc và bảo mật Static Website với Amazon CloudFront**

* Hạn chế của việc mở public trực tiếp S3: Không hỗ trợ HTTPS mặc định, bucket bị lộ công khai ra Internet, độ trễ phụ thuộc vào khoảng cách địa lý tới region lưu trữ (Singapore).
* **Quy trình triển khai CloudFront:**
  * **Bật lại Block all public access** trên S3 Bucket để khóa hoàn toàn truy cập trực tiếp từ Internet vào S3.
  * Mở console **Amazon CloudFront**, chọn **Create distribution**.
  * Chọn Origin Domain trỏ tới S3 Bucket vừa tạo.
  * Cấu hình **Default root object** là `index.html`.
  * Sao chép chính sách truy cập (Bucket Policy) do CloudFront sinh ra và dán vào tab **Permissions** -> **Bucket policy** của S3 Bucket, cấp quyền cho CloudFront Service Principal truy cập S3 một cách an toàn.
* **Kiểm tra hiệu năng và độ trễ:**
  * Truy cập website thông qua **Distribution domain name** (hỗ trợ bảo mật HTTPS).
  * Kiểm tra qua Network tab trong Developer Tools: thời gian tải giảm mạnh xuống chỉ còn khoảng **10 ms** (nhanh hơn gấp nhiều lần so với truy cập trực tiếp S3).
  * Tiêu đề HTTP `x-amz-cf-pop` cho thấy nội dung được phục vụ trực tiếp từ Edge Location/PoP gần nhất (ví dụ `SGN50-P2` tại TP.HCM hoặc Edge Location tại Hà Nội).

**6. Quản trị nâng cao: Versioning, Di chuyển đối tượng và Cross-Region Replication (CRR)**

* **S3 Bucket Versioning:**
  * Vào tab **Properties** -> **Bucket Versioning** -> **Enable**.
  * Chỉnh sửa file `index.html` cục bộ (thay đổi tiêu đề thành *"HỌC CLOUD AI VUI BIẾT BAO <3"*), sau đó upload đè lên bucket.
  * Bật chế độ **Show versions** trên S3 console để thấy cả phiên bản cũ và mới với Version ID riêng biệt.
  * Chỉnh sửa Behavior của CloudFront (tắt bộ nhớ đệm hoặc đặt Cache policy thành `CachingDisabled`) để thấy ngay giao diện mới.
  * Khôi phục phiên bản cũ bằng cách xóa phiên bản mới nhất (`permanently delete`), website lập tức hiển thị lại nội dung ban đầu.
* **Move Objects (Di chuyển đối tượng):**
  * Tạo bucket mới cùng region: `aws-first-cloud-ai-journey-xxxx-move`.
  * Dùng tính năng **Calculate total size** trên S3 để thống kê dung lượng (182 objects, ~21.2 MB).
  * Sử dụng tính năng **Move** tích hợp sẵn của S3 console để di chuyển toàn bộ tệp tin sang bucket đích an toàn và nhanh chóng.
* **Cross-Region Replication (CRR):**
  * Thiết lập theo trụ cột Reliability (Độ tin cậy) của AWS Well-Architected Framework: sao chép dữ liệu tự động giữa 2 region địa lý khác nhau để sẵn sàng khôi phục thảm họa (Disaster Recovery).
  * Chọn region đích là N. Virginia (`us-east-1`) để tối ưu chi phí (chi phí S3 tại us-east-1 rẻ hơn Singapore khoảng 2.05 USD/TB/tháng).
  * Tạo bucket đích `aws-first-cloud-ai-journey-xxxx-cross` tại `us-east-1`, bật Versioning.
  * Tại bucket nguồn (Singapore), tạo Replication rule đặt tên `PrimaryToSecondary`, chọn sao chép toàn bộ object, cấp IAM role phù hợp.
  * Tải ảnh mới lên bucket nguồn, sau vài phút kiểm tra bucket đích tại us-east-1 đã tự động nhận bản sao hoàn chỉnh.

**7. Dọn dẹp tài nguyên và Best Practices S3**

* Dọn dẹp: Thực hiện Empty toàn bộ dữ liệu trong các bucket trước, sau đó xóa các S3 bucket; Disable CloudFront distribution, chờ chuyển sang trạng thái đã vô hiệu hóa hoàn toàn rồi chọn Delete.
* Các Best Practices quan trọng:
  * Trong môi trường thực tế (Production), **luôn luôn bật Block Public Access** trên S3, không bao giờ mở public bucket hay dùng ACL đại trà.
  * Sử dụng CloudFront kết hợp **Origin Access Control (OAC)** để bảo mật truy cập S3 bằng HTTPS và giảm chi phí truyền dữ liệu ra ngoài (Data Transfer Out).
  * Thiết lập Lifecycle Policy để dọn dẹp các phiên bản cũ không còn dùng (NoncurrentVersionExpiration) nhằm tránh đội chi phí lưu trữ khi bật Versioning.


#### Lab 5: Khởi đầu với Amazon RDS (Get Started with Amazon RDS)

**1. Tổng quan về Amazon RDS**

* Amazon Relational Database Service (Amazon RDS) là dịch vụ cơ sở dữ liệu quan hệ được quản lý (Managed Service) giúp việc thiết lập, vận hành và mở rộng cơ sở dữ liệu trên cloud trở nên đơn giản và hiệu quả.
* Được thiết kế tối ưu cho các tác vụ xử lý giao dịch trực tuyến (**OLTP - Online Transaction Processing**), đảm bảo tính toàn vẹn dữ liệu chuẩn ACID.
* **So sánh giữa RDS (Managed) và tự cài đặt Database trên EC2 (Self-managed):**
  * *Tự cài trên EC2:* Toàn quyền can thiệp hệ điều hành (root access), nhưng phải tự quản lý toàn bộ việc sao lưu, cập nhật bản vá bảo mật, cấu hình đồng bộ dữ liệu và mở rộng quy mô.
  * *Amazon RDS:* AWS chịu trách nhiệm quản lý phần cứng, hệ điều hành, cài đặt bản vá tự động, sao lưu dự phòng theo chu kỳ và chuyển đổi dự phòng (failover) tự động. Người dùng không có root access vào hệ điều hành (trừ dịch vụ chuyên biệt Amazon RDS Custom).
* **Các DB Engine được hỗ trợ:** Amazon Aurora, MySQL, MariaDB, PostgreSQL, Oracle, Microsoft SQL Server.
* **Các tùy chọn lưu trữ:**
  * General Purpose SSD (`gp3`/`gp2`): Tối ưu chi phí và hiệu năng cân bằng, cấu hình IOPS và băng thông linh hoạt.
  * Provisioned IOPS SSD (`io1`/`io2`): Dành cho các tác vụ đòi hỏi hiệu năng đọc/ghi I/O cực cao và ổn định.
* **Tính sẵn sàng cao và khả năng phục hồi thảm họa:**
  * **Multi-AZ Deployment:** Khởi tạo một database chính (primary) và một bản sao dự phòng (standby replica) đặt tại một Availability Zone khác. Dữ liệu được đồng bộ liên tục (synchronous replication). Khi có sự cố với instance chính, RDS tự động chuyển đổi sang instance phụ trong vòng 60-120 giây mà không cần thay đổi endpoint ứng dụng.
  * **Read Replicas:** Nhân bản bất đồng bộ (asynchronous replication) phục vụ mở rộng khả năng xử lý cho các tác vụ đọc dữ liệu nặng.
* **Bảo mật:** Mã hóa dữ liệu khi lưu trữ (at rest) bằng AWS KMS; mã hóa đường truyền (in transit) qua giao thức SSL/TLS; phân tách mạng riêng với Amazon VPC và bảo vệ bằng Security Groups.

**2. Chuẩn bị hạ tầng mạng cho RDS (Prerequisites)**

* **Tạo VPC (`rds-vpc`):**
  * Dải địa chỉ CIDR: `10.0.0.0/16`.
  * Chọn 2 Availability Zones (AZs).
  * Cấu hình 2 Public Subnets (mỗi AZ một subnet) và 2 Private Subnets (mỗi AZ một subnet) để đảm bảo tiêu chuẩn sẵn sàng cao.
  * Bật tính năng *Auto-assign public IPv4 address* cho public subnet để EC2 có thể truy cập Internet.
* **Tạo Security Group:**
  * `ec2-sg` (cho EC2 Server): Mở Inbound port 22 (SSH từ My IP), port 80 (HTTP), port 443 (HTTPS), và Custom TCP port 5000 (cổng chạy ứng dụng Web Node.js).
  * `rds-sg` (cho Database): Mở Inbound port 3306 (MySQL/Aurora) với nguồn (Source) là chính Security Group `ec2-sg`. Đây là nguyên tắc bảo mật tối quan trọng, đảm bảo cơ sở dữ liệu chỉ chấp nhận kết nối từ các máy chủ ứng dụng nội bộ hợp lệ, chặn hoàn toàn truy cập trực tiếp từ bên ngoài.
* **Tạo DB Subnet Group (`rds-subnet-group`):**
  * Nhóm các subnets thuộc ít nhất 2 Availability Zones trong VPC dành riêng cho việc triển khai instance RDS. Đây là điều kiện bắt buộc để có thể kích hoạt tính năng Multi-AZ.

**3. Khởi tạo Amazon RDS MySQL Database**

* Truy cập RDS Console -> **Create database** -> chọn phương pháp **Full configuration**.
* Engine type: **MySQL**.
* Deployment template: **Production template**, chọn kiến trúc **Multi-AZ DB instance deployment** (khởi tạo 2 instances trên 2 AZs khác nhau để đảm bảo High Availability).
* Cấu hình định danh và thông tin đăng nhập:
  * DB instance identifier: `db-instance`.
  * Master username: `admin`.
  * Master password: đặt mật khẩu bảo mật (`Aa12345#`).
* Cấu hình phần cứng:
  * DB instance class: `db.m5.large`.
  * Storage: General Purpose SSD (`gp3`), dung lượng khởi tạo 20 GiB.
* Cấu hình mạng và bảo mật:
  * Gắn vào VPC `rds-vpc` và Subnet Group `rds-subnet-group`.
  * **Public access: No** (tuyệt đối không mở IP public cho database).
  * Security Group: chọn `rds-sg`.
  * Additional configuration: đặt tên cơ sở dữ liệu khởi tạo ban đầu là `fcaj`.
* Sau khi khởi tạo thành công, ghi nhận thông tin kết nối (**Endpoint** và Port 3306) tại tab *Connectivity & security*. Theo dõi các thông số trong tab *Logs & events* và lịch trình bảo trì trong *Maintenance & backups*.

**4. Khởi tạo EC2 Instance và kết nối ứng dụng tới RDS**

* **Khởi chạy máy chủ EC2:**
  * Tạo `ec2-instance` sử dụng AMI Amazon Linux 2023, instance type `t3.micro`.
  * Tạo key pair mới `kp-linux.pem`.
  * Đặt máy chủ vào Public Subnet của VPC `rds-vpc`, bật Auto-assign Public IP, gán Security Group `ec2-sg`.
  * Kết nối vào EC2 qua giao thức SSH bằng MobaXterm hoặc terminal.
* **Cài đặt công cụ và kiểm tra kết nối Database:**
  * Cập nhật hệ điều hành: `sudo dnf update -y`.
  * Cài đặt Git và MariaDB Client: `sudo dnf install git mariadb105 -y`.
  * Kết nối trực tiếp vào RDS instance từ EC2 bằng lệnh:
    ```bash
    mysql -h [RDS-ENDPOINT] -P 3306 -u admin -p
    ```
  * Nhập mật khẩu, kiểm tra database `fcaj` (`SHOW DATABASES;`), chuyển sang sử dụng database `USE fcaj;`.
  * Tạo bảng `user` chứa thông tin người dùng (id, first_name, last_name, email, phone, comments, status) và nạp danh sách dữ liệu mẫu của 18 võ sĩ UFC.

**5. Triển khai ứng dụng Web Node.js với PM2**

* Clone mã nguồn dự án quản lý người dùng từ GitHub:
  ```bash
  git clone https://github.com/thienluhoan/000006-EC2.git
  cd 000006-EC2
  ```
* Tạo và cấu hình biến môi trường kết nối trong file `.env`:
  ```ini
  DB_HOST='[RDS-ENDPOINT]'
  DB_NAME='fcaj'
  DB_USER='admin'
  DB_PASS='Aa12345#'
  ```
* Soạn thảo và cấp quyền thực thi cho script tự động hóa `script.sh` để:
  * Cài đặt NVM (Node Version Manager) và bản Node.js LTS mới nhất.
  * Cài đặt toàn cục trình quản lý tiến trình **PM2** (`npm install pm2 -g`).
  * Cài đặt các thư viện phụ thuộc: `express`, `dotenv`, `express-handlebars`, `body-parser`, `mysql`, `nodemon`.
  * Cấu hình PM2 tự động khởi chạy cùng hệ thống (systemd).
* Khởi chạy ứng dụng:
  ```bash
  source ~/.bashrc
  npm start
  pm2 save
  ```
* Giám sát trạng thái hoạt động của tiến trình ứng dụng bằng `pm2 status`.
* Truy cập ứng dụng từ trình duyệt qua địa chỉ `http://<EC2-Public-IP>:5000`: Kiểm tra đầy đủ các tính năng CRUD (Create, Read, Update, Delete) người dùng, dữ liệu được thao tác trực tiếp và lưu trữ bền vững trên cụm RDS Multi-AZ.

**6. Thực hành Backup và Restore trên Amazon RDS**

* **Automated Backups:** RDS tự động sao lưu dữ liệu toàn bộ và nhật ký giao dịch (transaction logs) cho phép khôi phục về bất kỳ thời điểm nào trong vòng lưu trữ (Point-in-time recovery lên đến 35 ngày).
* **Manual DB Snapshots:** Tạo bản sao chụp dữ liệu thủ công tại một thời điểm xác định để lưu trữ dài hạn hoặc trước các đợt nâng cấp lớn.
* **Restore từ DB Snapshot:**
  * Chọn snapshot đã tạo, chọn thao tác **Restore**.
  * Đặt tên định danh instance mới là `fcaj-2`, giữ nguyên các cấu hình mạng và thông số phù hợp.
  * Quá trình phục hồi tạo ra một database instance hoàn toàn mới với Endpoint độc lập.
  * Kiểm tra tính toàn vẹn dữ liệu trên instance mới và hiểu được nguyên tắc cập nhật chuỗi kết nối ứng dụng khi chuyển đổi sang DB mới trong kế hoạch Disaster Recovery.

**7. Quy trình dọn dẹp tài nguyên (Clean up)**

* Thực hiện xóa tài nguyên theo đúng thứ tự phụ thuộc để tránh xung đột và dừng phát sinh chi phí:
  1. **Terminate EC2 Instance:** Chấm dứt máy chủ `ec2-instance`.
  2. **Xóa RDS Databases:**
     * Với `db-instance`: chọn *Modify*, bỏ chọn *Enable deletion protection*, chọn *Apply immediately*; sau đó chọn *Actions* -> *Delete*, xác nhận xóa và bỏ qua final snapshot.
     * Xóa database phục hồi `fcaj-2` với quy trình tương tự.
  3. **Xóa DB Subnet Group:** Chờ khi các instance RDS đã xóa hoàn tất, vào *Subnet groups* và xóa `rds-subnet-group`.
  4. **Xóa Internet Gateway:** Detach `rds-igw` khỏi VPC, sau đó thực hiện xóa.
  5. **Xóa VPC:** Xóa `rds-vpc` (hệ thống sẽ tự động giải phóng các subnets, route tables và security groups liên quan).
  6. Kiểm tra lại Billing Dashboard để đảm bảo không còn tài nguyên dư thừa hoạt động.


### Kết quả đạt được tuần 5:

* **Về AWS CloudShell:**
  * Hiểu rõ ưu thế của CloudShell như một môi trường dòng lệnh an toàn, nhanh chóng, tích hợp sẵn AWS CLI và quyền hạn IAM mà không phụ thuộc vào thiết bị cá nhân.
  * Thành thạo các thao tác terminal cơ bản, quản lý quyền hạn tệp tin (`rwx`), truyền nhận dữ liệu thông qua tính năng Upload/Download file và dọn dẹp môi trường khi hoàn thành.

* **Về Amazon S3 & Static Website Hosting:**
  * Hiểu sâu kiến trúc lưu trữ đối tượng (Object Storage), cấu trúc Bucket vs Object, các lớp lưu trữ và cách thức tối ưu chi phí theo chu kỳ sống của dữ liệu.
  * Nắm vững quy trình cấu hình Static Website Hosting trên S3 và các phương pháp kiểm soát truy cập (Block Public Access, ACLs, Bucket Policy).
  * Hiểu rõ tại sao không nên public S3 trực tiếp trong môi trường sản xuất; thành thạo việc kết hợp Amazon CloudFront với S3 Bucket Private để cung cấp chứng chỉ HTTPS, giảm độ trễ tải trang xuống chỉ còn ~10 ms qua hệ thống Edge Locations/PoPs toàn cầu.
  * Làm chủ các tính năng quản trị dữ liệu nâng cao trên S3: S3 Bucket Versioning để bảo vệ dữ liệu chống xóa nhầm, Move Objects để tái cấu trúc dữ liệu, và Cross-Region Replication (CRR) nhằm đáp ứng trụ cột Reliability trong AWS Well-Architected Framework.

* **Về Amazon RDS:**
  * Phân biệt rõ ràng giữa mô hình cơ sở dữ liệu tự quản lý (Self-managed trên EC2) và dịch vụ cơ sở dữ liệu được quản lý toàn diện (Managed RDS).
  * Hiểu sâu cơ chế sẵn sàng cao Multi-AZ với sao chép đồng bộ (Synchronous replication) và cơ chế tự động chuyển đổi dự phòng (Automatic failover) trong thời gian từ 60-120 giây.
  * Thành thạo việc thiết kế hạ tầng mạng an toàn cho cơ sở dữ liệu: tách biệt public/private subnets, cấu hình Security Group nhiều tầng theo nguyên tắc đặc quyền tối thiểu (chỉ cho phép EC2 security group kết nối tới cổng database 3306).
  * Triển khai thành công ứng dụng thực tế Node.js Full-stack kết nối với Amazon RDS MySQL, duy trì dịch vụ bền bỉ với PM2.
  * Nắm vững các phương thức sao lưu dự phòng (Automated Backups vs Manual Snapshots) và quy trình phục hồi cơ sở dữ liệu độc lập khi xảy ra sự cố.
  * Nắm vững thứ tự dọn dẹp tài nguyên từ tầng Compute -> Database -> Network để đảm bảo an toàn tài khoản và tối ưu hóa chi phí học tập.
