---
title: "Worklog Tuần 7"
date: 2026-11-16
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---


### Mục tiêu tuần 7:

* Hiểu sâu về dịch vụ **Amazon EC2 Auto Scaling** và **Elastic Load Balancing (ELB)**: vai trò cốt lõi trong việc xây dựng kiến trúc ứng dụng web có khả năng tự động mở rộng, chịu lỗi cao (Fault Tolerance), độ sẵn sàng cao (High Availability) và tối ưu hóa chi phí vận hành.
* Xây dựng kiến trúc phân tầng chuẩn doanh nghiệp (Multi-tier Architecture): VPC đa vùng sẵn sàng (Multi-AZ), phân chia public subnets cho tầng cân bằng tải/ứng dụng và private subnets cho cơ sở dữ liệu, áp dụng nguyên tắc bảo mật đặc quyền tối thiểu với các Security Groups phân tách độc lập.
* Khởi tạo cơ sở dữ liệu quan hệ **Amazon RDS MySQL** (Multi-AZ Production deployment) và triển khai ứng dụng web Node.js CRUD (FCAJ Management) trên máy chủ EC2 cơ sở, duy trì tiến trình chạy ngầm với PM2.
* Chuẩn bị dữ liệu lịch sử tải tùy biến (**Custom CloudWatch Metrics**) và tải lên Amazon CloudWatch phục vụ cho tính năng Predictive Scaling.
* Nắm vững quy trình đóng gói ứng dụng: tạo **Amazon Machine Image (AMI)** từ máy chủ mẫu và định cấu hình **Launch Template** hỗ trợ quản lý phiên bản (versioning) cho các đợt mở rộng quy mô tự động.
* Cấu hình **Application Load Balancer (ALB)** và **Target Group** với tính năng kiểm tra tình trạng sức khỏe (Health Checks), đóng vai trò phân phối đồng đều lưu lượng truy cập HTTP/HTTPS tới các instance phía sau.
* Thiết lập **Auto Scaling Group (ASG)** tích hợp trực tiếp với ALB Target Group, quản trị số lượng instance (Desired, Min, Max capacity) và cấu hình cảnh báo qua Amazon SNS.
* Thực hành và đánh giá thực tế cả 4 chiến lược mở rộng quy mô (Scaling Strategies):
  * **Manual Scaling:** Điều chỉnh dung lượng thủ công để đáp ứng các tình huống khẩn cấp hoặc kiểm thử.
  * **Scheduled Scaling:** Lên lịch mở rộng tự động đón đầu lưu lượng có quy luật định kỳ (ví dụ: khung giờ cao điểm Rush Hour).
  * **Dynamic Scaling:** Tự động co giãn theo thời gian thực sử dụng chính sách Target Tracking dựa trên số lượng request trên mỗi target (`Request count per target`) hoặc mức độ sử dụng CPU.
  * **Predictive Scaling:** Ứng dụng mô hình máy học (Machine Learning) của AWS để phân tích dữ liệu tải lịch sử và đưa ra dự báo dung lượng cho 48-72 giờ tiếp theo, chủ động khởi chạy trước máy chủ (Pre-launch instances) đón đầu lưu lượng.
* Sử dụng công cụ kiểm thử tải chuyên nghiệp (**Apache JMeter**) để giả lập hàng chục nghìn người dùng đồng thời, theo dõi các chỉ số hiệu năng trên CloudWatch và phân tích hành vi co giãn (Scale-out / Scale-in) của hệ thống.
* Nắm vững thứ tự dọn dẹp toàn bộ tài nguyên (ASG, ALB, Target Group, Launch Template, AMI, Snapshots, EC2, RDS, VPC) nhằm tránh phát sinh chi phí ngoài ý muốn.


### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Tìm hiểu tổng quan **Auto Scaling Group & Elastic Load Balancing (Lab 6):** <br>&emsp; + Lợi ích của ASG: High Availability, Flexible Scalability, Load Distribution, Cost Optimization <br>&emsp; + So sánh 4 chiến lược scaling: Manual, Scheduled, Dynamic, Predictive Scaling <br>&emsp; + Khái niệm Application Load Balancer, Target Group và Launch Template <br> - **Chuẩn bị hạ tầng mạng (Network Setup):** <br>&emsp; + Tạo VPC `AutoScaling-Lab` (CIDR `10.0.0.0/16`, 2 AZs, 2 public subnets, 2 private subnets) <br>&emsp; + Bật auto-assign public IPv4 cho các public subnets <br>&emsp; + Tạo Security Group `fcaj-sg` (mở port 22 SSH, 80 HTTP, 443 HTTPS, 5000) và `fcaj-db-sg` (mở port 3306 MySQL từ `fcaj-sg`) <br>&emsp; + Tạo DB Subnet Group `fcaj-subnet-group` gồm các private subnets trên 2 AZs | 16/11/2026 | 16/11/2026 | <https://000006.awsfcaj.com/> <br> <https://000006.awsfcaj.com/1-introduction/> <br> <https://000006.awsfcaj.com/2-preparation/> <br> <https://000006.awsfcaj.com/2-preparation/2.1-setup-network/> |
| 3 | - **Khởi tạo RDS Database và máy chủ cơ sở EC2:** <br>&emsp; + Tạo RDS MySQL instance `fcaj-db-instance` (Multi-AZ 2 instances, `db.m5d.large`, gp3 20 GiB, gán `fcaj-db-sg`, database ban đầu `fcaj`) <br>&emsp; + Khởi chạy `fcaj-instance` (Amazon Linux 2023, t3.micro, public subnet, gán `fcaj-sg`, key `fcaj-key`) <br>&emsp; + SSH vào EC2, cài Git và MariaDB client (`mariadb105`), kết nối tới RDS Endpoint <br>&emsp; + Tạo bảng `fcaj.user` và nạp danh sách dữ liệu mẫu 18 võ sĩ UFC <br> - **Triển khai ứng dụng Web Node.js:** <br>&emsp; + Cài đặt NVM, Node.js v24, clone mã nguồn `000006-EC2` từ GitHub <br>&emsp; + Cấu hình tệp `.env` kết nối RDS, cài đặt dependencies và PM2 globally <br>&emsp; + Khởi chạy app port 5000 bằng PM2, thiết lập systemd auto-restart (`pm2 startup`, `pm2 save`) <br>&emsp; + Kiểm tra ứng dụng hoạt động ổn định qua IP public của EC2 trên port 5000 <br> - **Chuẩn bị dữ liệu metric cho Predictive Scaling:** <br>&emsp; + Tải script `prepare-metric-data.sh` và các file metric CPU, Instance mẫu <br>&emsp; + Dùng AWS CLI đẩy dữ liệu lên CloudWatch namespace `FCAJ Custom Metrics` cho ASG `FCAJ-ASG` | 17/11/2026 | 17/11/2026 | <https://000006.awsfcaj.com/2-preparation/2.2-launch-ec2-instance/> <br> <https://000006.awsfcaj.com/2-preparation/2.3-launch-db-instance/> <br> <https://000006.awsfcaj.com/2-preparation/2.4-add-data-to-db/> <br> <https://000006.awsfcaj.com/2-preparation/2.5-deploy-web-server/> <br> <https://000006.awsfcaj.com/2-preparation/2.6-prepare-metrics-for-predictive-scaling/> |
| 4 | - **Tạo AMI và Launch Template:** <br>&emsp; + Tạo AMI `fcaj-ami` từ máy chủ `fcaj-instance` đã cài đặt hoàn chỉnh ứng dụng <br>&emsp; + Tạo Launch Template `fcaj-template` sử dụng `fcaj-ami`, cấu hình instance type `t3.micro`, key pair `fcaj-key`, security group `fcaj-sg` <br> - **Cấu hình Elastic Load Balancing (ELB):** <br>&emsp; + Tạo Target Group `fcaj-tg` (loại Instances, giao thức HTTP port 5000, VPC `AutoScaling-Lab`, health check `/`) <br>&emsp; + Tạo Application Load Balancer `fcaj-alb` (Internet-facing, public subnets trên 2 AZs, security group `fcaj-sg`, listener port 80 chuyển tiếp tới `fcaj-tg`) <br>&emsp; + Kiểm tra truy cập ứng dụng và các thao tác CRUD thông qua ALB DNS Name <br> - **Khởi tạo Auto Scaling Group (ASG):** <br>&emsp; + Tạo ASG `fcaj-asg` gắn với Launch Template `fcaj-template` <br>&emsp; + Phân bổ trên các public subnets, gắn vào Target Group `fcaj-tg`, bật ELB health check <br>&emsp; + Cấu hình kích thước: Desired = 1, Min = 1, Max = 3; cấu hình SNS topic `asg-topic` nhận cảnh báo qua email | 18/11/2026 | 18/11/2026 | <https://000006.awsfcaj.com/3-create-launch-template/> <br> <https://000006.awsfcaj.com/4-setup-load-balancer/> <br> <https://000006.awsfcaj.com/4-setup-load-balancer/4.1-create-target-group/> <br> <https://000006.awsfcaj.com/4-setup-load-balancer/4.2-create-load-balancer/> <br> <https://000006.awsfcaj.com/5-test/> <br> <https://000006.awsfcaj.com/6-create-auto-scaling-group/> |
| 5 | - **Thực hành kiểm thử các giải pháp Scaling:** <br>&emsp; + Cài đặt môi trường kiểm thử tải: Java Runtime Environment và Apache JMeter <br>&emsp; + **1. Kiểm thử Manual Scaling:** Điều chỉnh Desired capacity thủ công từ 1 về 0 hoặc tăng lên 2, chạy load test JMeter (20,000 threads, ramp-up 100s, 600s), quan sát biểu đồ phân bổ tải CPU, Network In/Out giữa các instances trên CloudWatch <br>&emsp; + **2. Kiểm thử Scheduled Scaling:** Tạo Scheduled action `Rush hour` (desired 1, min 1, max 3, theo múi giờ Bangkok `Asia/Bangkok`), khởi động tải thử nghiệm trước 5 phút, quan sát ASG tự động kích hoạt tạo instance mới tại thời điểm cấu hình và phân bổ tải giúp hạ nhiệt CPU <br>&emsp; + **3. Kiểm thử Dynamic Scaling:** Thiết lập Target Tracking policy `Request Over 500 per target` dựa trên metric `Application Load Balancer request count per target` với ngưỡng 500 requests, warmup 60s. Chạy load test, quan sát hệ thống tự động scale-out lên 3 instances; sau khi dừng test, quan sát quá trình scale-in dọn dẹp instance thừa sau thời gian cooldown | 19/11/2026 | 19/11/2026 | <https://000006.awsfcaj.com/7-test-solutions/> <br> <https://000006.awsfcaj.com/7-test-solutions/7.1-test-manual-scaling-solution/> <br> <https://000006.awsfcaj.com/7-test-solutions/7.2-test-scheduled-scaling-solution/> <br> <https://000006.awsfcaj.com/7-test-solutions/7.3-test-dynamic-scaling-solution/> |
| 6 | - **Kiểm thử Predictive Scaling & Đọc biểu đồ dự báo:** <br>&emsp; + Xóa dynamic policy, cấu hình Predictive Scaling policy `PredictCPUUtilizationAt15Percent` với tùy chọn *Scale based on forecast*, thiết lập Pre-launch instances = 1 phút <br>&emsp; + Nạp các truy vấn Custom CloudWatch Metric (Load metric Sum, Scaling metric Average, Capacity metric Average) <br>&emsp; + Phân tích biểu đồ dự báo Load và Capacity: đọc giá trị tải dự đoán theo thời gian UTC+0 (quy đổi sang UTC+7) và số lượng instance dự kiến được khởi chạy đón đầu tải <br> - **Dọn dẹp toàn bộ tài nguyên (Clean up):** <br>&emsp; + Xóa Auto Scaling Group `fcaj-asg` <br>&emsp; + Xóa Application Load Balancer `fcaj-alb` và Target Group `fcaj-tg` <br>&emsp; + Xóa Launch Template `fcaj-template`, Deregister AMI `fcaj-ami` và xóa EBS snapshots <br>&emsp; + Terminate EC2 instance `fcaj-instance`, xóa RDS database `fcaj-db-instance` và DB Subnet Group <br>&emsp; + Detach và xóa Internet Gateway, xóa VPC `AutoScaling-Lab` <br>&emsp; + Tổng kết kiến thức tuần 7 và hoàn thiện worklog | 20/11/2026 | 20/11/2026 | <https://000006.awsfcaj.com/7-test-solutions/7.4-test-predictive-scaling-solution/> <br> <https://000006.awsfcaj.com/8-cleanup/> |


### Chi tiết nội dung thực hành và tìm hiểu:

#### Lab 6: Triển khai ứng dụng quản lý FCAJ với Auto Scaling Group (Deploying FCAJ Management with Auto Scaling Group)

**1. Tổng quan về Amazon EC2 Auto Scaling và Elastic Load Balancing**

* Trong môi trường sản xuất thực tế, lưu lượng truy cập của người dùng luôn biến động liên tục theo thời gian. Nếu chỉ duy trì một số lượng máy chủ cố định, hệ thống sẽ đối mặt với hai rủi ro lớn: bị quá tải gây nghẽn dịch vụ vào giờ cao điểm, hoặc lãng phí chi phí hạ tầng vào các khung giờ thấp điểm.
* **Amazon EC2 Auto Scaling (ASG):** Tự động điều chỉnh số lượng máy chủ ảo EC2 dựa trên nhu cầu thực tế của ứng dụng. ASG có thể mở rộng (Scale-out) khi lưu lượng tăng và thu hẹp (Scale-in) khi lưu lượng giảm, đồng thời tự động thay thế các instance bị lỗi (unhealthy) để duy trì tính sẵn sàng cao.
* **Elastic Load Balancing (ELB):** Tự động phân phối đồng đều lưu lượng truy cập từ người dùng tới nhiều máy chủ đích (EC2 instances, containers, IP addresses) trải dài trên nhiều Availability Zones, ngăn chặn tình trạng một máy chủ đơn lẻ bị quá tải và đảm bảo khả năng chịu lỗi (Fault Tolerance).
* **Bốn chiến lược mở rộng quy mô cốt lõi:**
  1. **Manual Scaling (Mở rộng thủ công):** Quản trị viên tự tay điều chỉnh tham số Desired capacity của ASG khi có nhu cầu đột xuất.
  2. **Scheduled Scaling (Mở rộng theo lịch trình):** Thiết lập lịch định sẵn để tự động tăng hoặc giảm số lượng máy chủ vào các khung giờ xác định có tính quy luật (ví dụ: giờ mở/đóng cửa sàn giao dịch, khung giờ mua sắm cao điểm).
  3. **Dynamic Scaling (Mở rộng động theo thời gian thực):** Tự động điều chỉnh dung lượng máy chủ theo các chỉ số giám sát trực tiếp từ CloudWatch (CPU utilization, số lượng request/target). Bao gồm ba cơ chế chính: Target Tracking Scaling, Step Scaling, và Simple Scaling.
  4. **Predictive Scaling (Mở rộng dự đoán):** Sử dụng các mô hình học máy (Machine Learning) để phân tích mô hình tải trong quá khứ (từ 2 ngày trở lên) và dự báo nhu cầu lưu lượng trong 48-72 giờ tiếp theo, chủ động khởi chạy máy chủ trước khi lưu lượng thực tế ập đến.

**2. Chuẩn bị hạ tầng mạng (Network Setup)**

* **Khởi tạo VPC `AutoScaling-Lab`:**
  * Dải địa chỉ CIDR: `10.0.0.0/16`.
  * Kiến trúc: 2 Availability Zones (đảm bảo tính sẵn sàng cao).
  * Phân tách tầng mạng: 2 Public Subnets (mỗi AZ một subnet dành cho ALB và EC2 instances) và 2 Private Subnets (mỗi AZ một subnet dành riêng cho RDS Database).
  * NAT Gateway / VPC Endpoint: Chọn *None* để tối ưu chi phí trong môi trường lab.
* **Kích hoạt gán IP công khai:**
  * Vào cài đặt của cả 2 Public Subnet, kích hoạt tính năng **Enable auto-assign public IPv4 address** để các máy chủ EC2 khi khởi chạy tự động nhận địa chỉ IP public kết nối Internet.
* **Cấu hình Security Groups bảo mật phân tầng:**
  * **`fcaj-sg` (cho Application & Load Balancer):**
    * Inbound: Port 22 (SSH từ My IP), Port 80 (HTTP từ `0.0.0.0/0`), Port 443 (HTTPS từ `0.0.0.0/0`), và Custom TCP Port 5000 (cổng chạy ứng dụng FCAJ Management).
  * **`fcaj-db-sg` (cho RDS Database):**
    * Inbound: Port 3306 (MySQL/Aurora) với nguồn (Source) là Security Group `fcaj-sg`.
    * *Ý nghĩa bảo mật:* Cơ sở dữ liệu nằm trong private subnet và chỉ chấp nhận kết nối từ các máy chủ ứng dụng thuộc `fcaj-sg`, cô lập hoàn toàn khỏi Internet bên ngoài theo nguyên tắc đặc quyền tối thiểu (least privilege).
* **Tạo DB Subnet Group (`fcaj-subnet-group`):**
  * Nhóm các private subnets trên 2 AZs khác nhau trong VPC `AutoScaling-Lab` để phục vụ triển khai cụm RDS Multi-AZ.

**3. Khởi tạo Cơ sở dữ liệu RDS và Triển khai Ứng dụng Node.js**

* **Khởi tạo Amazon RDS MySQL (`fcaj-db-instance`):**
  * Chọn phương thức **Full configuration**, Engine **MySQL**, Template **Production**.
  * Chọn cơ chế **Multi-AZ DB instance deployment (2 instances)** đảm bảo High Availability và tự động chuyển đổi dự phòng (failover).
  * Instance class: `db.m5d.large`, Storage: General Purpose SSD (`gp3`) 20 GiB.
  * Master user: `admin`, mật khẩu an toàn (`Aa12345#`).
  * Gắn vào VPC `AutoScaling-Lab`, subnet group `fcaj-subnet-group`, không mở Public access, gắn Security Group `fcaj-db-sg`.
  * Tên database ban đầu: `fcaj`. Sau khi tạo xong, ghi nhận **Endpoint URL**.
* **Khởi chạy và cấu hình máy chủ mẫu (`fcaj-instance`):**
  * AMI: Amazon Linux 2023, instance type `t3.micro`, key pair `fcaj-key.pem`, gắn Security Group `fcaj-sg` trong public subnet.
  * Kết nối SSH bằng MobaXterm, cập nhật hệ thống và cài đặt công cụ:
    ```bash
    sudo yum install git -y
    sudo dnf install mariadb105 -y
    ```
  * Kết nối vào RDS Endpoint qua MySQL CLI:
    ```bash
    mysql -h [YOUR-RDS-ENDPOINT] -P 3306 -u admin -p
    ```
  * Chuyển vào database `fcaj`, tạo bảng `user` (gồm các cột id tự tăng, first_name, last_name, email, phone, comments, status) và nạp danh sách 18 võ sĩ UFC mẫu.
* **Triển khai ứng dụng Web FCAJ Management:**
  * Cài đặt NVM và Node.js v24:
    ```bash
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
    export NVM_DIR="$HOME/.nvm"
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
    nvm install 24
    ```
  * Clone mã nguồn dự án:
    ```bash
    git clone https://github.com/thienluhoan/000006-EC2.git
    cd 000006-EC2
    ```
  * Khởi tạo file môi trường `.env` chứa thông tin kết nối RDS:
    ```ini
    DB_HOST='[YOUR-RDS-ENDPOINT]'
    DB_NAME='fcaj'
    DB_USER='admin'
    DB_PASS='Aa12345#'
    ```
  * Cài đặt dependencies và PM2 globally:
    ```bash
    npm init -y
    npm install pm2 -g && npm install
    pm2 start app.js
    ```
  * Cấu hình PM2 tự động khởi động cùng hệ điều hành:
    ```bash
    sudo env PATH=$PATH:/home/ec2-user/.nvm/versions/node/v24.13.1/bin /home/ec2-user/.nvm/versions/node/v24.13.1/lib/node_modules/pm2/bin/pm2 startup systemd -u ec2-user --hp /home/ec2-user
    pm2 save
    ```
  * Kiểm tra ứng dụng hoạt động ổn định trên cổng 5000 qua trình duyệt: `http://<EC2-Public-IP>:5000`.

**4. Chuẩn bị Metric cho Predictive Scaling (Data Simulation)**

* Do Predictive Scaling cần tối thiểu 2 ngày dữ liệu lịch sử tải để thuật toán học máy phân tích dự báo, bài lab thực hiện giả lập dữ liệu tải:
  * Tải tập lệnh chuẩn bị dữ liệu `prepare-metric-data.sh` và các tệp JSON metric mẫu (`metric-cpu.json`, `metric-instances.json`).
  * Chạy script định dạng dữ liệu metric gắn với tên Auto Scaling Group dự kiến (`FCAJ-ASG`):
    ```bash
    bash prepare-metric-data.sh metric-cpu.json FCAJ-ASG
    bash prepare-metric-data.sh metric-instances.json FCAJ-ASG
    ```
  * Sử dụng AWS CLI với IAM User có quyền CloudWatch để đẩy dữ liệu lịch sử lên dịch vụ:
    ```bash
    aws cloudwatch put-metric-data --namespace 'FCAJ Custom Metrics' --metric-data file://metric-cpu.json
    aws cloudwatch put-metric-data --namespace 'FCAJ Custom Metrics' --metric-data file://metric-instances.json
    ```
  * Kiểm tra trên CloudWatch Console: Namespace `FCAJ Custom Metrics` ghi nhận thành công các metric với chiều `AutoScalingGroupName = FCAJ-ASG`.

**5. Đóng gói AMI và Thiết lập Launch Template**

* **Tạo Amazon Machine Image (AMI):**
  * Tại EC2 Console, chọn máy chủ `fcaj-instance` -> chọn **Actions** -> **Image and templates** -> **Create image**.
  * Đặt tên image là `fcaj-ami`. Quá trình tạo image mất khoảng 3 phút, lưu lại toàn bộ hệ điều hành, Node.js, mã nguồn ứng dụng, cấu hình kết nối DB và tiến trình PM2.
* **Tạo Launch Template (`fcaj-template`):**
  * Vào **Launch Templates** -> **Create launch template**.
  * Chọn AMI: chọn `fcaj-ami` trong mục *My AMIs*.
  * Instance type: `t3.micro`.
  * Key pair: `fcaj-key`.
  * Security group: `fcaj-sg`.
  * *Ưu điểm:* Launch Template cho phép quản lý phiên bản (versioning), giúp dễ dàng nâng cấp ứng dụng hoặc thay đổi cấu hình phần cứng cho cụm Auto Scaling trong tương lai.

**6. Cấu hình Elastic Load Balancing (Target Group & ALB)**

* **Tạo Target Group (`fcaj-tg`):**
  * Target type: **Instances**.
  * Giao thức: **HTTP**, Port: **5000**.
  * VPC: `AutoScaling-Lab`.
  * Health check: Giao thức HTTP, đường dẫn kiểm tra `/`.
  * Đăng ký máy chủ `fcaj-instance` ban đầu vào Target Group.
* **Tạo Application Load Balancer (`fcaj-alb`):**
  * Schema: **Internet-facing** (cho phép người dùng Internet truy cập).
  * VPC: `AutoScaling-Lab`, chọn cả 2 Public Subnets ở `us-east-1a` và `us-east-1b`.
  * Security group: `fcaj-sg`.
  * Listeners and routing: Cổng **HTTP 80** chuyển tiếp (forward) lưu lượng tới Target Group `fcaj-tg`.
* **Kiểm tra hoạt động:**
  * Truy cập DNS Name của Load Balancer (dạng `fcaj-alb-xxx.us-east-1.elb.amazonaws.com`) trên trình duyệt.
  * Xác nhận giao diện ứng dụng FCAJ Management tải thành công, thử nghiệm thao tác chỉnh sửa thông tin người dùng (Update) và thêm mới (Create) để kiểm chứng luồng dữ liệu đi qua ALB vào backend EC2 và lưu trữ tại RDS.

**7. Khởi tạo Auto Scaling Group (ASG)**

* Vào EC2 Console -> **Auto Scaling Groups** -> **Create Auto Scaling group**.
* Tên ASG: `fcaj-asg` (hoặc `FCAJ-ASG`).
* Launch template: chọn `fcaj-template` (phiên bản mặc định 1).
* Mạng: Chọn VPC `AutoScaling-Lab` và chọn tất cả các public subnets trên các AZs.
* Tích hợp Load Balancer: Gắn vào Target Group hiện có `fcaj-tg`, kích hoạt tính năng **Turn on Elastic Load Balancing health checks**.
* Cấu hình quy mô cụm (Group Size):
  * **Desired capacity:** 1.
  * **Minimum capacity:** 1.
  * **Maximum capacity:** 3.
* Cấu hình cảnh báo: Tạo Amazon SNS topic `asg-topic`, nhập email nhận thông báo về các sự kiện khởi chạy (launch), chấm dứt (terminate) instance của ASG. Xác nhận đăng ký email qua đường link trong hộp thư.

**8. Kiểm thử các giải pháp mở rộng quy mô (Testing Scaling Solutions)**

* **Chuẩn bị công cụ kiểm thử tải:**
  * Cài đặt Java Runtime Environment (JRE) và cấu hình biến môi trường hệ thống.
  * Cài đặt phần mềm **Apache JMeter**, tạo kịch bản kiểm thử tải:
    * Number of Threads (Users): 20,000.
    * Ramp-up period: 100 giây.
    * Duration: 600 giây (10 phút).
    * Constant Timer: 1,000 ms.
    * Target URL: DNS Name của ALB `fcaj-alb`.
* **Kịch bản 1: Kiểm thử Manual Scaling (Mở rộng thủ công):**
  * Điều chỉnh trực tiếp Desired capacity từ 1 xuống 0 trong bảng điều khiển ASG để mô phỏng cắt giảm chi phí giờ thấp điểm.
  * Quan sát tab **Activity** của ASG ghi nhận sự kiện terminate instance; kiểm tra Resource Map của ALB chỉ còn 1 target hoạt động.
  * Điều chỉnh lại Desired capacity lên 1 hoặc 2, ASG lập tức khởi chạy instance mới đồng bộ theo Launch Template.
* **Kịch bản 2: Kiểm thử Scheduled Scaling (Mở rộng theo lịch trình):**
  * Tạo Scheduled action tên `Rush hour`: Desired = 1, Min = 1, Max = 3, Recurrence: Once, Múi giờ: `Asia/Bangkok`, đặt thời gian bắt đầu sau thời điểm hiện tại khoảng 5-10 phút.
  * Kích hoạt tải giả lập từ JMeter trước thời điểm lên lịch 5 phút.
  * Đến giờ hẹn, ASG tự động kích hoạt hành động lên lịch `Executing scheduled action Rush hour` và khởi chạy thêm instance mới.
  * Quan sát biểu đồ CPU Utilization trên CloudWatch: mức sử dụng CPU tăng đột biến khi bắt đầu test tải, nhưng sau khi instance mới được thêm vào, tải được ALB phân phối đều giúp đường biểu diễn CPU hạ nhiệt rõ rệt.
* **Kịch bản 3: Kiểm thử Dynamic Scaling (Target Tracking Policy):**
  * Tạo chính sách Target Tracking Scaling tên `Request Over 500 per target`:
    * Metric type: *Application Load Balancer request count per target*.
    * Target group: `fcaj-tg`.
    * Target value: **500 requests**.
    * Instance warmup: 60 giây.
  * Chạy kịch bản tải JMeter: Khi lượng request/target vượt ngưỡng 500, CloudWatch kích hoạt cảnh báo, ASG tự động thực hiện **Scale-out** khởi chạy tối đa lên 3 instances để san sẻ lưu lượng.
  * Biểu đồ hiệu năng cho thấy lưu lượng request được phân phối đều cho các target mới gia nhập cụm.
  * Dừng kịch bản tải: Sau thời gian làm nguội (Cooldown period), ASG tự động thực hiện **Scale-in**, chấm dứt các instance dư thừa để đưa số lượng máy chủ về mức tối thiểu, tiết kiệm chi phí.
* **Kịch bản 4: Đọc số liệu Predictive Scaling (Mở rộng dự đoán):**
  * Xóa dynamic scaling policy để tránh xung đột, vào tab **Automatic scaling** tạo chính sách **Predictive scaling policy** `PredictCPUUtilizationAt15Percent` với tùy chọn *Scale based on forecast*.
  * Cấu hình Pre-launch instances = 1 phút (khởi chạy instance trước thời điểm đỉnh tải 1 phút).
  * Khai báo cặp chỉ số tùy biến (Custom metric pair) dạng JSON cho Load metric (`WSCustomCPUUTILIZATION` Sum), Scaling metric (`WSCustomCPUUTILIZATION` Average) và Capacity metric (`WSCustomGroupInstances` Average).
  * Phân tích hai biểu đồ dự báo (Load chart và Capacity chart):
    * Đường biểu diễn dự báo màu tím cho thấy mô hình học máy tính toán trước các đỉnh tải trong 24-48 giờ tới.
    * Ví dụ: Tại thời điểm 15:00 UTC (tức 22:00 giờ Việt Nam), hệ thống dự báo tổng tải đạt 1,565 đơn vị và tính toán cần sẵn sàng 10 instances để đáp ứng lưu lượng này.

**9. Quy trình dọn dẹp tài nguyên (Clean up)**

* Thực hiện xóa tài nguyên theo đúng thứ tự phụ thuộc ngược lại với lúc tạo:
  1. **Xóa Auto Scaling Group:** Chọn `fcaj-asg` -> chọn Delete (hệ thống tự động chấm dứt các instances do ASG quản lý).
  2. **Xóa Application Load Balancer:** Chọn `fcaj-alb` -> chọn Delete.
  3. **Xóa Target Group:** Chọn `fcaj-tg` -> chọn Delete.
  4. **Xóa Launch Template:** Chọn `fcaj-template` -> chọn Delete template.
  5. **Hủy đăng ký AMI và xóa Snapshot:** Deregister `fcaj-ami`, sau đó vào mục Snapshots xóa các EBS snapshot gắn với AMI này.
  6. **Terminate EC2 Instance:** Chấm dứt máy chủ cơ sở `fcaj-instance`.
  7. **Xóa RDS Database:** Vào RDS console, sửa instance `fcaj-db-instance` tắt *Deletion protection*, tiến hành xóa bỏ qua snapshot cuối cùng; sau đó xóa `fcaj-subnet-group`.
  8. **Xóa VPC:** Detach và xóa Internet Gateway `fcaj-igw`, sau đó xóa VPC `AutoScaling-Lab`.


### Kết quả đạt được tuần 7:

* **Về kiến trúc Elastic Load Balancing và Auto Scaling:**
  * Hiểu rõ cơ chế phối hợp giữa Application Load Balancer và Auto Scaling Group trong việc phân phối lưu lượng và tự động co giãn tài nguyên theo nhu cầu thực tế.
  * Nắm vững quy trình đóng gói toàn bộ trạng thái ứng dụng vào AMI và chuẩn hóa việc triển khai máy chủ tự động thông qua Launch Template có hỗ trợ versioning.
  * Hiểu sâu vai trò của Target Group và cơ chế kiểm tra sức khỏe (Health Checks) trong việc chỉ định tuyến lưu lượng tới các máy chủ lành mạnh (healthy instances).

* **Về các chiến lược mở rộng quy mô (Scaling Strategies):**
  * Phân biệt rõ ưu, nhược điểm và tình huống ứng dụng của cả 4 mô hình: Manual Scaling, Scheduled Scaling, Dynamic Scaling và Predictive Scaling.
  * Hiểu cách cấu hình chính sách Target Tracking Scaling dựa trên số lượng request/target hoặc mức sử dụng CPU, cùng ý nghĩa của các tham số Warmup và Cooldown period trong việc chống rung lắc hệ thống (oscillation).
  * Tiếp cận mô hình Predictive Scaling dựa trên AI/Machine Learning của AWS, hiểu cách đọc biểu đồ dự báo tải và năng lực tính toán để chủ động mở rộng hệ thống trước giờ cao điểm.

* **Về kỹ năng kiểm thử và giám sát hiệu năng:**
  * Thành thạo việc sử dụng Apache JMeter để xây dựng kịch bản kiểm thử tải thực tế với hàng chục nghìn người dùng ảo.
  * Nắm vững kỹ năng theo dõi và phân tích các chỉ số tài nguyên trọng yếu trên Amazon CloudWatch: CPU Utilization, Request Count per Target, Network In/Out.
  * Nắm vững quy trình dọn dẹp tài nguyên bài bản theo từng tầng kiến trúc, ngăn chặn nguy cơ phát sinh chi phí cho tài khoản.
