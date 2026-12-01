---
title: "Worklog Tuần 6"
date: 2026-11-09
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---


### Mục tiêu tuần 6:

* Hiểu rõ vai trò và ưu điểm của **Amazon Lightsail**: dịch vụ máy chủ ảo cá nhân (VPS) đơn giản hóa của AWS, tích hợp sẵn compute, storage, networking và data transfer với chi phí cố định (flat rate), phù hợp tối ưu hóa chi phí cho cá nhân và doanh nghiệp vừa và nhỏ.
* Nắm vững hai mô hình triển khai ứng dụng trên Lightsail: sử dụng **OS Blueprint** (tự cài đặt và tùy biến cấu hình hệ thống) và **Application Blueprint** (các ứng dụng đóng gói sẵn như Bitnami PrestaShop, WordPress).
* Khởi tạo và quản trị cơ sở dữ liệu quan hệ được quản lý trên Lightsail (Managed MySQL Database), hiểu cơ chế sẵn sàng cao (High-Availability primary/standby) và cách chia sẻ một database instance cho nhiều ứng dụng độc lập nhằm tối ưu chi phí.
* Triển khai thành công 3 ứng dụng mã nguồn mở phổ biến:
  * **WordPress:** Website/Blog cá nhân triển khai trên Ubuntu 20.04 LTS với Apache, PHP 8.0, WP-CLI và kết nối tới database từ xa.
  * **PrestaShop:** Nền tảng thương mại điện tử hoàn chỉnh đóng gói theo Bitnami Application Blueprint.
  * **Akaunting:** Ứng dụng quản lý tài chính doanh nghiệp triển khai trên Ubuntu 20.04 LTS dùng chung cơ sở dữ liệu với WordPress.
* Áp dụng nguyên tắc bảo mật theo **AWS Well-Architected Framework**: thu hẹp bề mặt tấn công (attack surface) bằng cách đóng port 22 (SSH) trên cả IPv4 và IPv6 firewall sau khi hoàn tất cấu hình.
* Làm chủ chiến lược sao lưu và khôi phục trên Lightsail: phân biệt **Manual Snapshot** (sao lưu thủ công dài hạn) và **Automated Snapshot** (tự động hàng ngày, lưu 7 bản gần nhất).
* Thực hành mở rộng quy mô theo chiều dọc (**Vertical Scaling**): nâng cấp cấu hình instance từ snapshot và hoán đổi Static IP mà không làm gián đoạn tên miền truy cập.
* Thiết lập hệ thống cảnh báo và giám sát chủ động (**Create Alarms**) theo ngưỡng CPU burst capacity và nhận thông báo qua email.
* Làm quen với **Amazon Lightsail Containers**: mô hình triển khai ứng dụng container đơn giản, chi phí thấp, không cần quản trị cụm phức tạp.
* Thực hành triển khai Public Container Image (Nginx từ Docker Hub) và tự xây dựng Custom Container Image bằng Docker, sử dụng plugin `lightsailctl` để đẩy image lên Lightsail Container Store và kích hoạt deployment mới.
* Nắm vững quy trình dọn dẹp tài nguyên triệt để (Instances, Databases, Static IPs, Snapshots, Container Services, IAM Users) nhằm ngăn ngừa chi phí phát sinh.


### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Tìm hiểu tổng quan **Amazon Lightsail & Tối ưu chi phí trên AWS (Lab 45):** <br>&emsp; + Khái niệm VPS trọn gói, bảng giá cố định hàng tháng, so sánh với Amazon EC2 <br>&emsp; + Kiến trúc 3 ứng dụng (WordPress, PrestaShop, Akaunting) kết hợp database tập trung <br> - **Triển khai Managed Database trên Lightsail:** <br>&emsp; + Khởi tạo cơ sở dữ liệu MySQL (`Workshop-DB-Instance`, Standard Plan 1GB RAM/2 vCPUs $15/tháng) <br>&emsp; + Cấu hình tài khoản quản trị `LightsailAdmin` và database khởi tạo `WordPress` (`dbWordPress`) <br>&emsp; + Gán tag nhận diện tài nguyên (`dbname=dbWordPress`) và ghi nhận Endpoint URL để ứng dụng kết nối | 09/11/2026 | 09/11/2026 | <https://000045.awsfcaj.com/> <br> <https://000045.awsfcaj.com/1-database/> |
| 3 | - **Triển khai WordPress Instance (OS Blueprint):** <br>&emsp; + Khởi tạo instance `Workshop-WordPress` (Ubuntu 20.04 LTS, gói $5/tháng, 1GB RAM/1 vCPU) <br>&emsp; + Nhúng Launch Script tự động cài đặt Apache, PHP 8.0, tiện ích mở rộng, MySQL client, mã nguồn WordPress và công cụ WP-CLI <br>&emsp; + Cấu hình tệp `wp-config.php` thông qua WP-CLI kết nối tới remote MySQL database Endpoint <br>&emsp; + Gán Static IP cố định (`Workshop-WordPress-IP`) và hoàn tất cài đặt WordPress qua trình duyệt <br> - **Triển khai PrestaShop E-Commerce (Application Blueprint):** <br>&emsp; + Khởi tạo instance `Workshop-PrestaShop` (Bitnami PrestaShop Blueprint, gói $5/tháng) <br>&emsp; + Cấu hình Static IP (`PrestaShop-IP`) <br>&emsp; + Cập nhật domain/IP ứng dụng bằng `configure_app_domain`, lấy thông tin đăng nhập từ `~/bitnami_credentials` và quản trị cửa hàng | 10/11/2026 | 10/11/2026 | <https://000045.awsfcaj.com/2-wp-instance/> <br> <https://000045.awsfcaj.com/2-wp-instance/2.1-deploy-instance/> <br> <https://000045.awsfcaj.com/2-wp-instance/2.2-configure/> <br> <https://000045.awsfcaj.com/2-wp-instance/2.3-networking/> <br> <https://000045.awsfcaj.com/2-wp-instance/2.4-wp/> <br> <https://000045.awsfcaj.com/3-e-commerce-instance/> <br> <https://000045.awsfcaj.com/3-e-commerce-instance/3.1-deploy/> <br> <https://000045.awsfcaj.com/3-e-commerce-instance/3.2-networking/> <br> <https://000045.awsfcaj.com/3-e-commerce-instance/3.3-configure/> |
| 4 | - **Triển khai Akaunting Instance (OS Blueprint + Shared Database):** <br>&emsp; + Khởi tạo instance `Workshop-Akaunting` (Ubuntu 20.04 LTS, gói $5/tháng), gán Static IP (`Akaunting-IP`) <br>&emsp; + Cấu hình Apache VirtualHost và kích hoạt rewrite module <br>&emsp; + Kết nối SSH vào remote MySQL database, tạo database `akaunting` và user `accountant` dùng chung trên `Workshop-DB-Instance` <br>&emsp; + Hoàn tất cấu hình công ty và xuất hóa đơn đầu tiên trên Akaunting <br> - **Bảo mật và Vận hành nâng cao trên Lightsail:** <br>&emsp; + Đóng Port 22 (SSH) trên cả IPv4 và IPv6 firewall cho cả 3 instances để thu hẹp bề mặt tấn công <br>&emsp; + Thiết lập **Automated Snapshots** hàng ngày (Akaunting, PrestaShop) và tạo **Manual Snapshot** (WordPress, Database) <br>&emsp; + Thực hành nâng cấp quy mô (**Vertical Scaling**): tạo instance lớn hơn `Workshop-WordPress-Medium` (4GB RAM/2 vCPUs $20) từ snapshot và chuyển Static IP sang instance mới <br>&emsp; + Tạo cảnh báo (**Alarms**) theo dõi CPU burst capacity (<50% và <25%) gửi thông báo email <br>&emsp; + Dọn dẹp tài nguyên Lab 45 | 11/11/2026 | 11/11/2026 | <https://000045.awsfcaj.com/4-akaunting-instance/> <br> <https://000045.awsfcaj.com/5-secure-the-applications/> <br> <https://000045.awsfcaj.com/6-create-snapshots/> <br> <https://000045.awsfcaj.com/7-migrate-to-larger-instances/> <br> <https://000045.awsfcaj.com/8-create-alarms/> <br> <https://000045.awsfcaj.com/9-clean-up/> |
| 5 | - **Tìm hiểu tổng quan Amazon Lightsail Containers (Lab 46):** <br>&emsp; + Khái niệm dịch vụ container được quản lý trên Lightsail: đóng gói, mở rộng và chạy Docker image với trải nghiệm trực quan, chi phí dự đoán được <br>&emsp; + So sánh với Amazon ECS/EKS: đơn giản hóa tối đa, không cần quản lý cluster hay load balancer phức tạp <br> - **Khởi tạo Container Service và Triển khai Public Image:** <br>&emsp; + Tạo container service `lightsail-container` tại region Singapore (`ap-southeast-1`), lựa chọn dung lượng scale và power <br>&emsp; + Cấu hình Deployment đầu tiên sử dụng public image `nginx` từ Docker Hub <br>&emsp; + Khai báo mở port 80 HTTP và gán public endpoint định tuyến lưu lượng vào container <br>&emsp; + Truy cập Public Domain của deployment để kiểm tra giao diện Nginx mặc định | 12/11/2026 | 12/11/2026 | <https://000046.awsfcaj.com/> <br> <https://000046.awsfcaj.com/1-prepare/> <br> <https://000046.awsfcaj.com/2-create-containerservice/> <br> <https://000046.awsfcaj.com/3-deploy-publicimage/> |
| 6 | - **Chuẩn bị môi trường Build và Đóng gói Custom Container Image:** <br>&emsp; + Khởi tạo Lightsail build instance `Build-Instance` (Ubuntu 20.04 LTS) <br>&emsp; + Cài đặt AWS CLI v2 và tiện ích bổ sung **`lightsailctl`** (`/usr/local/bin/lightsailctl`) <br>&emsp; + Tạo IAM User (`awsstudent` / `aws-cli`) cấp quyền quản trị và cấu hình AWS CLI qua `aws configure` <br>&emsp; + Cài đặt Docker CE chính thức trên Ubuntu và kiểm thử dịch vụ <br>&emsp; + Viết `Dockerfile` tùy biến giao diện web Nginx với thông điệp *"Welcome to Amazon Lightsail Container workshop"* và build image `nginx-container` <br>&emsp; + Đẩy image lên Lightsail Container Store bằng lệnh `aws lightsail push-container-image` <br> - **Triển khai ứng dụng tùy chỉnh & Dọn dẹp:** <br>&emsp; + Kích hoạt New Deployment sử dụng image đã đăng ký `:lightsail-container.nginx-container-hello.1` <br>&emsp; + Kiểm tra website qua Public Domain để xác nhận thông điệp tùy chỉnh thành công <br>&emsp; + Thực hiện quy trình dọn dẹp toàn bộ tài nguyên (Container Service, Build Instance, IAM User) <br>&emsp; + Tổng kết kiến thức tuần 6 và hoàn thiện worklog | 13/11/2026 | 13/11/2026 | <https://000046.awsfcaj.com/4-deploy-yourimage/> <br> <https://000046.awsfcaj.com/4-deploy-yourimage/4.1-create-lightsailinstance/> <br> <https://000046.awsfcaj.com/4-deploy-yourimage/4.2-configure-awscli/> <br> <https://000046.awsfcaj.com/4-deploy-yourimage/4.3-install-docker/> <br> <https://000046.awsfcaj.com/4-deploy-yourimage/4.4-build-image/> <br> <https://000046.awsfcaj.com/4-deploy-yourimage/4.5-push-image/> <br> <https://000046.awsfcaj.com/4-deploy-yourimage/4.6-new-deploy/> <br> <https://000046.awsfcaj.com/5-clean-up/> |


### Chi tiết nội dung thực hành và tìm hiểu:

#### Lab 45: Amazon Lightsail Workshop - Tối ưu hóa chi phí trên AWS (Cost Optimization on AWS)

**1. Tổng quan về Amazon Lightsail và Kiến trúc triển khai**

* Amazon Lightsail là dịch vụ điện toán đám mây dễ tiếp cận nhất của AWS, cung cấp các gói tài nguyên máy chủ ảo cá nhân (VPS) trọn gói bao gồm CPU, RAM, ổ cứng SSD, địa chỉ IP tĩnh và dung lượng truyền dữ liệu (data transfer allowance) chỉ với mức giá cố định hàng tháng (từ 3.50 USD/tháng).
* Mục tiêu của workshop là xây dựng hệ thống gồm 3 ứng dụng web độc lập:
  * **WordPress:** Ứng dụng Blog/Website nội dung tin tức.
  * **PrestaShop:** Cửa hàng thương mại điện tử chuyên nghiệp.
  * **Akaunting:** Hệ thống quản lý tài chính kế toán dành cho doanh nghiệp nhỏ.
* **Chiến lược tối ưu hóa chi phí (Cost Optimization):**
  * Thay vì khởi tạo riêng lẻ mỗi máy chủ một cơ sở dữ liệu local (gây lãng phí tài nguyên và khó quản lý backup), workshop sử dụng **một Managed Database duy nhất** trên Lightsail để phục vụ đồng thời cho cả WordPress và Akaunting.
  * Tách rời tầng tính toán (Compute) và tầng dữ liệu (Database) giúp ứng dụng hoạt động ổn định, dễ dàng mở rộng và bảo trì độc lập.

**2. Khởi tạo Cơ sở dữ liệu dùng chung (Managed MySQL Database)**

* Truy cập Lightsail Console -> tab **Databases** -> chọn **Create database**.
* Chọn phiên bản mặc định MySQL.
* Cấu hình thông tin đăng nhập:
  * Username: `LightsailAdmin`.
  * Password: đặt mật khẩu bảo mật (`Sunny2DAY!`).
  * Master database name: `WordPress` (Lightsail sẽ tự động thêm tiền tố `db`, tạo thành database có tên thực tế là `dbWordPress`).
* Chọn gói cơ sở dữ liệu: Chọn **Standard plan** ($15 USD/tháng, 1 GB RAM, 2 vCPUs) để tối ưu chi phí học tập. (Trong môi trường thực tế cần cân nhắc chọn gói *High-Availability* để có standby replica tự động chuyển đổi khi gặp sự cố).
* Định danh tài nguyên: Đặt tên `Workshop-DB-Instance`.
* Gán Tag: Thêm key-value tag `dbname = dbWordPress` để dễ dàng nhận biết tên database chứa bên trong mà không cần kết nối vào dòng lệnh.
* Quá trình khởi tạo database mất khoảng 10-15 phút. Sau khi hoàn tất, ghi nhận giá trị **Endpoint URL** của database instance (dạng `ls-xxx.chi6kqvuuhir.us-west-2.rds.amazonaws.com`).

**3. Triển khai WordPress Instance sử dụng OS Blueprint**

* **Khởi tạo Instance:**
  * Chọn cùng AWS Region với database instance.
  * Blueprint: chọn **OS Only** -> **Ubuntu 20.04 LTS**.
  * Chọn gói phần cứng $5 USD/tháng (1 vCPU, 1 GB RAM, 40 GB SSD).
  * Đặt tên instance: `Workshop-WordPress`.
* **Sử dụng Launch Script (Tự động hóa cài đặt):**
  * Khai báo tập lệnh khởi chạy để tự động cập nhật hệ thống, thêm PPA repository, cài đặt Apache, PHP 8.0 cùng các extension cần thiết (`php8.0-mysql`, `php8.0-curl`, `php8.0-gd`, v.v.), tải mã nguồn WordPress mới nhất từ `wordpress.org`, giải nén vào `/var/www/html/`, cấp quyền sở hữu thư mục cho user `www-data`, và cài đặt tiện ích **WP-CLI** (`/usr/local/bin/wp`).
* **Cấu hình kết nối Database bằng WP-CLI:**
  * Mở trình duyệt kết nối SSH trực tiếp vào instance.
  * Sử dụng các lệnh WP-CLI để trỏ WordPress tới remote MySQL database Endpoint:
    ```bash
    sudo wp config set DB_USER LightsailAdmin --allow-root
    sudo wp config set DB_PASSWORD Sunny2DAY! --allow-root
    sudo wp config set DB_NAME dbWordPress --allow-root
    sudo wp config set DB_HOST YOUR_DATABASE_ENDPOINT_URL --allow-root
    ```
* **Cấu hình Static IP và Hoàn thiện:**
  * Tại tab **Networking**, tạo và gán Static IP `Workshop-WordPress-IP`.
  * *Lưu ý quan trọng:* Nếu không dùng Static IP, mỗi lần restart máy chủ sẽ nhận một IP public mới làm hỏng các bản ghi DNS đã trỏ tới website.
  * Truy cập Static IP qua trình duyệt, tiến hành cấu hình thông tin quản trị ban đầu của WordPress và đăng nhập bảng điều khiển thành công.

**4. Triển khai PrestaShop E-Commerce sử dụng Application Blueprint**

* **Khởi tạo Instance:**
  * Blueprint: chọn **Apps + OS** -> **PrestaShop** (được Bitnami đóng gói sẵn toàn bộ môi trường).
  * Gói phần cứng: $5 USD/tháng (1 vCPU, 1 GB RAM).
  * Đặt tên instance: `Workshop-PrestaShop`.
* **Cấu hình mạng và tên miền:**
  * Gán Static IP: tạo và gắn IP tĩnh `PrestaShop-IP`.
  * Mở SSH terminal, thực thi lệnh cấu hình IP/Domain cho ứng dụng Bitnami:
    ```bash
    sudo /opt/bitnami/configure_app_domain --domain <your_static_IP_address>
    ```
* **Quản trị ứng dụng:**
  * Lấy thông tin tài khoản admin mặc định được tạo ngẫu nhiên bằng lệnh:
    ```bash
    cat ~/bitnami_credentials
    ```
  * Truy cập đường dẫn quản trị `http://<PrestaShop-IP>/administration`, đăng nhập với tài khoản `user@example.com` và đổi mật khẩu an toàn trong mục *Advanced Parameters -> Team*.
  * Kiểm tra giao diện cửa hàng trực tuyến thông qua tính năng *View My Shop*.

**5. Triển khai Akaunting Instance và Chia sẻ Database**

* **Khởi tạo Instance:**
  * Blueprint: **OS Only** -> **Ubuntu 20.04 LTS**, gói $5 USD/tháng. Đặt tên: `Workshop-Akaunting`.
  * Gán Static IP: tạo và gắn `Akaunting-IP`.
* **Cấu hình Web Server Apache:**
  * Cập nhật file cấu hình Apache VirtualHost `/etc/apache2/sites-available/akaunting.conf` với địa chỉ Static IP của instance.
  * Kích hoạt site và module rewrite:
    ```bash
    sudo a2ensite akaunting
    sudo a2enmod rewrite
    sudo systemctl restart apache2
    ```
* **Tạo Database thứ hai trên cùng một Database Instance:**
  * Kết nối từ SSH của `Workshop-Akaunting` sang remote MySQL database:
    ```bash
    mysql -u LightsailAdmin -pSunny2DAY! -h YOUR_DATABASE_ENDPOINT
    ```
  * Thực thi tạo database mới và phân quyền cho user kế toán:
    ```sql
    CREATE DATABASE akaunting;
    CREATE USER 'accountant'@'localhost' IDENTIFIED BY 'Exnte3x!';
    GRANT ALL PRIVILEGES ON akaunting.* TO 'accountant'@'localhost';
    FLUSH PRIVILEGES;
    EXIT;
    ```
* **Hoàn tất thiết lập Akaunting:**
  * Truy cập trình duyệt theo IP `http://<Akaunting-IP>`, nhập thông tin kết nối database (Endpoint, user `LightsailAdmin`, mật khẩu, database `akaunting`).
  * Khởi tạo tài khoản doanh nghiệp `admin@example.com`, hoàn tất onboarding và tạo hóa đơn bán hàng đầu tiên.
  * Gán key-only tag `Akaunting` cho `Workshop-DB-Instance` trên Lightsail console để đánh dấu instance đang phục vụ ứng dụng này.

**6. Bảo mật ứng dụng theo AWS Well-Architected Framework**

* **Giảm thiểu bề mặt tấn công (Minimize Attack Surface):**
  * Port 22 (SSH) là mục tiêu hàng đầu của các cuộc tấn công quét cổng tự động (brute force). Sau khi hoàn thành việc triển khai và cấu hình, cần đóng Port 22.
  * Truy cập tab **Networking** của từng instance (`Workshop-WordPress`, `Workshop-PrestaShop`, `Workshop-Akaunting`).
  * Tại mục **IPv4 Firewall** và **IPv6 Firewall**, xóa rule SSH (Port 22) hoặc giới hạn chỉ cho phép từ địa chỉ IP cá nhân đáng tin cậy. Khi cần quản trị lại, quản trị viên chỉ cần mở lại port trên console.
  * Trong môi trường sản xuất, luôn cấu hình chứng chỉ bảo mật SSL/TLS (Let's Encrypt / `bncert-tool`) và mở port 443 (HTTPS).

**7. Chiến lược Sao lưu, Khôi phục và Nâng cấp quy mô (Scaling)**

* **Quản lý Snapshot:**
  * **Automated Snapshots:** Kích hoạt sao lưu tự động hàng ngày cho `Workshop-Akaunting` và `Workshop-PrestaShop`, chọn khung giờ sao lưu (UTC). Lightsail tự động lưu giữ 7 bản snapshot gần nhất (chi phí $0.05/GB/tháng cho phần vượt mức).
  * **Manual Snapshots:** Tạo bản chụp thủ công cho WordPress (`Workshop-WordPress-Manual-Snapshot`) và Database (`Workshop-HA-Instance-Backup`) để lưu giữ lâu dài độc lập với vòng đời máy chủ.
* **Nâng cấp phần cứng máy chủ (Vertical Scaling):**
  * Khi lượng người dùng tăng cao, máy chủ $5 (1 vCPU, 1 GB RAM) có thể bị quá tải.
  * Từ bản snapshot `Workshop-WordPress-Manual-Snapshot`, chọn **Create new instance**.
  * Nâng cấp lên gói **Medium** ($20 USD/tháng, 2 vCPUs, 4 GB RAM, 80 GB SSD), đặt tên `Workshop-WordPress-Medium`.
  * **Hoán đổi Static IP:** Gỡ `Workshop-WordPress-IP` khỏi máy chủ cũ và gắn ngay vào máy chủ mới `Workshop-WordPress-Medium`. Nhờ đó, người dùng và tên miền DNS không bị gián đoạn truy cập.
  * Sau khi kiểm tra máy chủ mới hoạt động hoàn hảo, xóa máy chủ cũ `Workshop-WordPress` để tránh phát sinh chi phí kép.

**8. Thiết lập Cảnh báo Giám sát (Create Alarms)**

* Truy cập instance `Workshop-PrestaShop` -> tab **Metrics** -> chọn chỉ số **CPU burst capacity (percentage)** (được đánh giá mỗi 5 phút một lần).
* Tạo 2 cảnh báo chủ động:
  * Cảnh báo 1: CPU burst capacity còn dưới 50% trong 2 chu kỳ đo liên tiếp (10 phút).
  * Cảnh báo 2: CPU burst capacity chạm mức nguy hiểm dưới 25%.
* Đăng ký địa chỉ email nhận thông báo cảnh báo để quản trị viên kịp thời can thiệp hoặc nâng cấp gói tài nguyên trước khi người dùng bị ảnh hưởng gián đoạn dịch vụ.

**9. Dọn dẹp tài nguyên Lab 45**

* Xóa toàn bộ 3 máy chủ ảo (Instances) trong tab Instances.
* Xóa cơ sở dữ liệu `Workshop-DB-Instance` trong tab Databases.
* Xóa các Static IP đã tạo (`Workshop-WordPress-IP`, `PrestaShop-IP`, `Akaunting-IP`) trong tab Networking (IP tĩnh không gắn với instance đang chạy sẽ bị tính phí).
* Xóa toàn bộ Manual Snapshots trong tab Snapshots để đưa tài khoản về trạng thái sạch sẽ.


#### Lab 46: Amazon Lightsail Container - Triển khai ứng dụng Container trên Lightsail

**1. Tổng quan về Amazon Lightsail Containers**

* Amazon Lightsail Containers cung cấp giải pháp điện toán đám mây cho phép đóng gói, triển khai và vận hành các ứng dụng chạy trong container (Docker) với trải nghiệm cực kỳ đơn giản và mức phí cố định, rõ ràng.
* Không giống như Amazon ECS hoặc EKS đòi hỏi cấu hình cụm máy chủ, task definition, service, và load balancer phức tạp; với Lightsail Containers, người dùng chỉ cần chọn dung lượng tính toán (scale & power), khai báo container image và cổng mạng là ứng dụng lập tức có sẵn địa chỉ truy cập công khai bảo mật với HTTPS.

**2. Khởi tạo Container Service và Triển khai Public Image**

* Truy cập Lightsail Console -> tab **Containers** -> chọn **Create container service**.
* Chọn AWS Region gần người dùng (ví dụ: Singapore `ap-southeast-1`).
* Lựa chọn cấu hình dung lượng container service:
  * **Scale:** Số lượng bản sao container chạy song song để chia tải (ví dụ: 1 node).
  * **Power:** Năng lực CPU và RAM của mỗi node (Nano: 512 MB RAM / 0.25 vCPU, Micro: 1 GB RAM / 0.5 vCPU, v.v.).
* Đặt tên dịch vụ: `lightsail-container` và khởi tạo. Chờ vài phút để dịch vụ chuyển sang trạng thái *Ready*.
* **Triển khai Public Container Image:**
  * Chọn **Deployments** -> **Create your first deployment**.
  * Đặt tên container là `nginx`, image nguồn là `nginx` (lấy tự động từ thư viện chính thức Docker Hub).
  * Khai báo cổng: mở port **80 (HTTP)**.
  * Public endpoint: chỉ định container `nginx` tiếp nhận lưu lượng truy cập từ Internet trên port 80 với đường dẫn health check `/`.
  * Chọn **Save and deploy**. Sau khi deployment chuyển sang trạng thái *Active*, truy cập vào **Public domain** URL (dạng `https://lightsail-container.xxx.ap-southeast-1.cs.amazonlightsail.com`) và xác nhận trang chào mặc định của máy chủ web Nginx hiển thị thành công qua HTTPS.

**3. Xây dựng môi trường Build và Đóng gói Custom Container Image**

* **Khởi tạo máy chủ Build (Build-Instance):**
  * Tạo một Lightsail instance chạy hệ điều hành Ubuntu 20.04 LTS, đặt tên `Build-Instance`.
  * Kết nối SSH vào máy chủ và cài đặt các công cụ cần thiết:
    ```bash
    sudo apt-get update && sudo apt-get install -y unzip
    # Cài đặt AWS CLI v2
    sudo curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
    sudo unzip awscliv2.zip && sudo ./aws/install
    # Cài đặt plugin lightsailctl
    sudo curl "https://s3.us-west-2.amazonaws.com/lightsailctl/latest/linux-amd64/lightsailctl" -o "/usr/local/bin/lightsailctl"
    sudo chmod +x /usr/local/bin/lightsailctl
    ```
* **Cấu hình thông tin xác thực AWS CLI:**
  * Tạo một IAM User (ví dụ: `awsstudent` hoặc `aws-cli`) trên AWS IAM Console với quyền `AdministratorAccess`.
  * Tạo Access Key / Secret Access Key cho giao diện CLI.
  * Trên `Build-Instance`, thực hiện chạy `aws configure`, nhập Access Key ID, Secret Access Key, region `ap-southeast-1` và định dạng đầu ra `json`.
* **Cài đặt Docker Engine trên Ubuntu:**
  * Thêm GPG key và kho lưu trữ chính thức của Docker:
    ```bash
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
    sudo apt update && sudo apt install -y docker-ce
    ```
  * Xác minh dịch vụ Docker hoạt động bình thường qua lệnh `sudo docker run hello-world`.

**4. Xây dựng, Đẩy và Triển khai Custom Image**

* **Đóng gói Custom Container Image:**
  * Tạo thư mục làm việc: `mkdir lightsail-workshop-nginx && cd lightsail-workshop-nginx`.
  * Tạo tệp HTML tùy chỉnh:
    ```bash
    echo "Welcome to Amazon Lightsail Container workshop" > index.html
    ```
  * Soạn thảo `Dockerfile` kế thừa từ Nginx base image và nạp tệp HTML tùy chỉnh:
    ```dockerfile
    FROM nginx:latest
    COPY ./index.html /usr/share/nginx/html/index.html
    ```
  * Build image cục bộ:
    ```bash
    sudo docker build -t nginx-container .
    ```
  * Chạy thử nghiệm trên máy chủ build: `sudo docker run -p 8080:80 nginx-container &` và kiểm tra phản hồi bằng `curl localhost:8080`.
* **Đẩy Image lên Lightsail Container Store:**
  * Sử dụng lệnh AWS CLI kết hợp plugin `lightsailctl`:
    ```bash
    sudo aws lightsail push-container-image --service-name lightsail-container --label nginx-container-hello --image nginx-container
    ```
  * Hệ thống phản hồi image đã được đăng ký thành công với định danh tham chiếu: `:lightsail-container.nginx-container-hello.1`.
* **Kích hoạt New Deployment trên Lightsail:**
  * Truy cập Lightsail Console -> Container Service `lightsail-container` -> tab **Deployments** -> chọn **Modify your deployment**.
  * Chọn image tùy biến `:lightsail-container.nginx-container-hello.1`, giữ cấu hình cổng 80 và endpoint.
  * Chọn **Save and deploy**. Chờ trạng thái chuyển sang *Active*.
  * Truy cập lại **Public domain** URL: Trang web đã cập nhật hiển thị nội dung tùy chỉnh *"Welcome to Amazon Lightsail Container workshop"*.

**5. Dọn dẹp tài nguyên Lab 46**

* Xóa Container Service `lightsail-container` trong Lightsail console.
* Xóa máy chủ build `Build-Instance`.
* Truy cập IAM Console, xóa IAM User `aws-cli` và các Access Key liên quan để bảo mật tài khoản.


### Kết quả đạt được tuần 6:

* **Về giải pháp Amazon Lightsail & Quản trị VPS trọn gói:**
  * Hiểu sâu ưu thế của Amazon Lightsail như một giải pháp điện toán đám mây trọn gói, tiết kiệm chi phí, giúp dễ dàng dự toán ngân sách hạ tầng cho các dự án vừa và nhỏ.
  * Phân biệt rõ sự khác nhau và ngữ cảnh sử dụng giữa **OS Blueprints** (cho phép tùy biến cấu hình hệ điều hành và ngăn xếp ứng dụng linh hoạt) và **Application Blueprints** (đóng gói sẵn giúp rút ngắn tối đa thời gian triển khai ứng dụng thương mại).
  * Nắm vững kiến trúc tách rời (Decoupled Architecture): chia sẻ một Lightsail Managed Database cho nhiều ứng dụng độc lập (WordPress, Akaunting) nhằm tối đa hóa hiệu suất sử dụng tài nguyên và tiết kiệm chi phí vận hành.

* **Về Vận hành, Mở rộng và Bảo mật ứng dụng:**
  * Hiểu vai trò sống còn của **Static IP** trong việc duy trì kết nối mạng ổn định và cấu hình DNS cho website.
  * Nắm vững phương pháp bảo mật cơ bản theo Well-Architected Framework: chủ động đóng port 22 (SSH) trên tường lửa để ngăn chặn các cuộc tấn công rà quét mạng khi không cần thiết.
  * Thành thạo quy trình sao lưu dữ liệu toàn diện với cả hai cơ chế: Automated Snapshot định kỳ và Manual Snapshot độc lập.
  * Thực hành thành công bài toán mở rộng quy mô theo chiều dọc (**Vertical Scaling**): nâng cấp máy chủ lên gói cấu hình lớn hơn thông qua snapshot và chuyển đổi IP tĩnh mà không làm gián đoạn hệ thống.
  * Biết cách thiết lập hệ thống cảnh báo tự động (**Alarms**) theo dõi ngưỡng suy hao CPU burst capacity qua email.

* **Về Amazon Lightsail Containers:**
  * Nắm bắt mô hình serverless container trên Lightsail: triển khai ứng dụng microservices nhanh chóng mà không cần bận tâm đến việc cấu hình cụm container orchestrator, load balancer hay SSL certificate phức tạp.
  * Thành thạo quy trình triển khai ứng dụng từ cả hai nguồn: Public image từ Docker Hub và Custom container image tự đóng gói.
  * Nắm vững quy trình thiết lập môi trường build, tích hợp Docker Engine và tiện ích bổ sung **`lightsailctl`** để kết nối AWS CLI với Lightsail Container Registry.
  * Thực hiện thành thạo quy trình dọn dẹp tài nguyên theo đúng trình tự từ Container -> Compute -> Networking -> IAM để giữ tài khoản an toàn và tối ưu chi phí.
