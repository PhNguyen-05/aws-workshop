---
title: "Worklog Tuần 9"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---


### Mục tiêu tuần 9:

* Hiểu tổng quan về kiến trúc **Hybrid DNS** trên AWS và vai trò của **Amazon Route 53** cùng **Route 53 Resolver** trong việc tích hợp hệ thống DNS tại chỗ (on-premises) với hạ tầng đám mây AWS.
* Phân biệt rõ 3 thành phần cốt lõi của Route 53 Resolver: **Outbound Endpoints** (chuyển tiếp truy vấn DNS từ AWS ra on-premises), **Inbound Endpoints** (tiếp nhận truy vấn DNS từ on-premises vào AWS), và **Route 53 Resolver Rules** (`Forward` vs `System`).
* Nắm vững cơ chế phân giải DNS nội bộ trong VPC qua địa chỉ mặc định **VPC+2** (ví dụ `10.0.0.2` với CIDR `10.0.0.0/16`) và cách thức AWS tự động tạo Elastic Network Interface (ENI) trên nhiều Availability Zones.
* Thực hành triển khai hạ tầng mạng sẵn sàng cao (High Availability) qua **AWS Quick Starts** và **AWS CloudFormation** (stack `HybridDNS` cùng các nested stacks), tạo cặp khóa `hybrid-DNS.pem` và cấu hình bảo mật Security Group cho Remote Desktop Gateway (RDGW).
* Biết cách kết nối vào máy chủ Windows **Remote Desktop Gateway (RDGW)** bằng tệp RDP và giải mã mật khẩu Administrator bằng private key `.pem`.
* Triển khai **AWS Directory Service (AWS Managed Microsoft Active Directory)** (`onprem.example.com`) trong các private subnets trên 2 AZs để mô phỏng hệ thống DNS on-premises.
* Cấu hình hoàn chỉnh luồng phân giải DNS hai chiều: tạo Outbound Endpoint (`R53-OutboundEndpoint`), Resolver Rule (`ForwardToOnPremAD`), và Inbound Endpoint (`R53-InboundEndpoint`).
* Kiểm chứng kết quả phân giải tên miền `onprem.example.com` trực tiếp từ máy chủ RDGW qua `nslookup` và `Resolve-DnsName`.
* Nắm vững trình tự dọn dẹp tài nguyên đúng chuẩn phụ thuộc (Inbound Endpoint → Disassociate & Delete Resolver Rule → Outbound Endpoint → AWS Managed Microsoft AD → CloudFormation Stack `HybridDNS`) để tránh lỗi xóa và phát sinh chi phí.


### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Tìm hiểu tổng quan **Hybrid DNS với Route 53 Resolver (Lab 10):** <br>&emsp; + Khái niệm Hybrid DNS, nhu cầu kết nối giữa hệ thống DNS on-premises và Amazon Route 53 <br>&emsp; + Vai trò của Outbound Endpoints, Inbound Endpoints và Route 53 Resolver Rules <br> - **Chuẩn bị (Preparation):** <br>&emsp; + Tạo EC2 Key Pair `hybrid-DNS` (RSA, `.pem`) tại region Singapore (`ap-southeast-1`) để phục vụ giải mã mật khẩu Windows RDGW <br>&emsp; + Tìm hiểu về AWS Quick Starts, AWS CloudFormation và AWS Directory Service <br>&emsp; + Clone template từ GitHub `000010-HybridDNS-Route53-Template` | 30/11/2026 | 30/11/2026 | <https://000010.awsfcaj.com/> <br> <https://000010.awsfcaj.com/1-introduce/> <br> <https://000010.awsfcaj.com/2-prerequiste/> <br> <https://000010.awsfcaj.com/2-prerequiste/2.1-createkeypair/> |
| 3 | - **Khởi tạo hạ tầng bằng CloudFormation & Bảo mật Security Group:** <br>&emsp; + Triển khai stack `HybridDNS` trên `ap-southeast-1a` và `ap-southeast-1c`, chọn RDGW instance type `t3.2xlarge`, `Number of RDGW Hosts = 1`, key pair `hybrid-DNS`, user `StackAdmin` <br>&emsp; + Chờ khoảng 15 phút để stack chính và 2 nested stacks hoàn tất trạng thái `CREATE_COMPLETE` <br>&emsp; + Chỉnh sửa Security Group `Enable RDP access from the Internet`: xóa các port không sử dụng (`3391`, `443`), thu hẹp nguồn truy cập RDP và ICMP về `My IP` <br> - **Kết nối tới Remote Desktop Gateway (RDGW):** <br>&emsp; + Tải tệp kết nối RDP, giải mã mật khẩu `StackAdmin` từ khóa `hybrid-DNS.pem` và đăng nhập thành công vào máy chủ Windows RDGW | 01/12/2026 | 01/12/2026 | <https://000010.awsfcaj.com/2-prerequiste/2.2-launchcloudformation/> <br> <https://000010.awsfcaj.com/2-prerequiste/2.3-security/> <br> <https://000010.awsfcaj.com/3-connecttordgw/> |
| 4 | - **Triển khai AWS Managed Microsoft Active Directory (Mô phỏng On-premises DNS):** <br>&emsp; + Truy cập Directory Service Console tại `ap-southeast-1`, chọn **AWS Managed Microsoft AD** (Standard Edition) <br>&emsp; + Cấu hình Directory DNS name `onprem.example.com`, NetBIOS name `onprem` <br>&emsp; + Gắn vào VPC `HybridDNS-VPCStack-` và hai private subnets (`Private subnet 1A`, `Private subnet 2A`) <br>&emsp; + Chờ khoảng 20 phút để AWS cấp phát 2 Domain Controllers; ghi nhận 2 địa chỉ IP DNS (ENI) được tạo ra | 02/12/2026 | 02/12/2026 | <https://000010.awsfcaj.com/4-setupad/> |
| 5 | - **Cấu hình Hybrid DNS với Route 53 Resolver:** <br>&emsp; + Hiểu luồng đi của gói tin DNS giữa EC2 (`VPC+2`), Route 53 Resolver, Outbound/Inbound Endpoints và AWS Managed Microsoft AD <br>&emsp; + Tạo **Outbound Endpoint** `R53-OutboundEndpoint` (IPv4, giao thức `Do53`, gắn SG `d-..._controllers`, đặt ENI tự động tại `Private subnet 1A` và `Private subnet 2A`) <br>&emsp; + Tạo **Route 53 Resolver Rule** `ForwardToOnPremAD` (loại `Forward`) cho domain `onprem.example.com`, liên kết VPC `HybridDNS-VPCStack`, trỏ Target IP tới 2 địa chỉ IP DNS của Microsoft AD <br>&emsp; + Tạo **Inbound Endpoint** `R53-InboundEndpoint` (IPv4, `Do53`, gán 2 ENI trên 2 private subnets) để nhận truy vấn từ on-premises về AWS | 03/12/2026 | 03/12/2026 | <https://000010.awsfcaj.com/5-setuphyriddns/> <br> <https://000010.awsfcaj.com/5-setuphyriddns/5.1-createoe/> <br> <https://000010.awsfcaj.com/5-setuphyriddns/5.2-createroute53/> <br> <https://000010.awsfcaj.com/5-setuphyriddns/5.3-createie/> |
| 6 | - **Kiểm thử phân giải DNS & Dọn dẹp tài nguyên:** <br>&emsp; + Đăng nhập máy chủ RDGW, kiểm tra phân giải tên miền `onprem.example.com` bằng `nslookup onprem.example.com` (CMD) và `Resolve-DnsName onprem.example.com` (PowerShell) <br>&emsp; + **Dọn dẹp tài nguyên đúng thứ tự:** <br>&emsp;&emsp; 1. Xóa Inbound Endpoint `R53-InboundEndpoint` <br>&emsp;&emsp; 2. Disassociate VPC khỏi Resolver Rule `ForwardToOnPremAD`, chờ 1-2 phút rồi xóa Rule <br>&emsp;&emsp; 3. Xóa Outbound Endpoint `R53-OutboundEndpoint` <br>&emsp;&emsp; 4. Xóa thư mục AWS Managed Microsoft AD `onprem.example.com` <br>&emsp;&emsp; 5. Xóa CloudFormation Stack `HybridDNS` (tự động xóa cả 2 nested stacks) <br> - Tổng hợp kiến thức tuần 9 và viết worklog | 04/12/2026 | 04/12/2026 | <https://000010.awsfcaj.com/5-setuphyriddns/5.4-results/> <br> <https://000010.awsfcaj.com/6-cleanup/> |


### Chi tiết nội dung thực hành và tìm hiểu:

#### Lab 10: Thiết lập Hybrid DNS với Route 53 Resolver (Set up Hybrid DNS with Route 53 Resolver)

**1. Tổng quan về Amazon Route 53 và Kiến trúc Hybrid DNS**

* Phần lớn doanh nghiệp khi dịch chuyển lên đám mây đều đang vận hành sẵn một hệ thống DNS nội bộ tại chỗ (on-premises DNS). Để các máy chủ trên AWS có thể phân giải được tên miền nội bộ on-premises (và ngược lại, máy chủ on-premises truy vấn được các Private Hosted Zones trên AWS), ta cần xây dựng mô hình **Hybrid DNS**.
* **Amazon Route 53** cung cấp nhiều tính năng DNS như đăng ký tên miền công cộng, tạo Private Hosted Zones trong VPC, định tuyến lưu lượng và phân giải tên miền qua **Route 53 Resolver** (có khả năng truy vấn đệ quy ra Public DNS).
* **Ba công cụ cốt lõi của Route 53 Resolver cho Hybrid DNS:**
  * **Outbound Endpoints:** Cổng gửi truy vấn DNS từ Route 53 Resolver ra hệ thống DNS on-premises bên ngoài.
  * **Inbound Endpoints:** Điểm đích tiếp nhận các truy vấn DNS gửi từ hệ thống on-premises để phân giải các tên miền được lưu trữ trên AWS (ví dụ Private Hosted Zones).
  * **Route 53 Resolver Rules:** Bộ quy tắc định tuyến truy vấn DNS cho các tên miền cụ thể:
    * *Forward:* Chuyển tiếp truy vấn của tên miền chỉ định (như `onprem.example.com`) qua Outbound Endpoint tới máy chủ DNS đích bên ngoài.
    * *System:* Xử lý truy vấn nội bộ theo cơ chế mặc định của Route 53 (Private DNS zones, VPC DNS và Public DNS).
* **Luồng định tuyến DNS trong VPC:**
  * Các EC2 instances trong VPC luôn gửi truy vấn DNS tới địa chỉ mặc định của Route 53 Resolver tại **VPC+2** (ví dụ: với VPC CIDR `10.0.0.0/16`, địa chỉ DNS Resolver là `10.0.0.2`).
  * Từ đó, Route 53 Resolver dựa vào Resolver Rules để chuyển tiếp truy vấn ra Outbound Endpoint -> đến DNS on-premises (hoặc nhận truy vấn từ on-premises qua Inbound Endpoint để phân giải dịch vụ AWS).

**2. Chuẩn bị hạ tầng mạng và bảo mật**

* **2.1. Tạo Key Pair (`hybrid-DNS`):**
  * Vào **EC2 -> Key Pairs -> Create key pair** tại region Singapore (`ap-southeast-1`), đặt tên `hybrid-DNS`, loại **RSA**, định dạng **`.pem`**.
  * Lưu trữ tệp `hybrid-DNS.pem` an toàn vì bắt buộc phải dùng để giải mã mật khẩu Administrator của máy chủ Windows ở bước sau.
* **2.2. Khởi tạo CloudFormation Stack (`HybridDNS`):**
  * Tận dụng mẫu **AWS Quick Starts** (kiến trúc chuẩn sẵn sàng cao do AWS Solution Architects thiết kế) kết hợp công cụ Infrastructure as Code **AWS CloudFormation**.
  * Clone template từ repository GitHub: `https://github.com/quywork62/000010-HybridDNS-Route53-Template.git`.
  * Vào CloudFormation -> **Create stack**, tải lên tệp template và cấu hình:
    * Stack name: `HybridDNS`.
    * Availability Zones: `ap-southeast-1a` và `ap-southeast-1c`.
    * Allowed Remote Desktop Gateway External Access CIDR: tạm nhập `0.0.0.0/0` khi tạo stack (sẽ siết lại ngay sau khi tạo xong).
    * Key Pair Name: `hybrid-DNS`; RDGW Instance Type: `t3.2xlarge`; Number of RDGW Hosts: `1` (triển khai trong Auto Scaling Group); Admin User Name: `StackAdmin` cùng mật khẩu quản trị.
  * Chờ khoảng 15 phút để stack chính và 2 nested stacks (`HybridDNS-VPCStack-...`) chuyển sang trạng thái `CREATE_COMPLETE`.
* **2.3. Cấu hình lại Security Group:**
  * Vào **EC2 -> Security Groups**, chọn nhóm có mô tả *"Enable RDP access from the Internet"*.
  * Mở **Edit inbound rules**, xóa các cổng không dùng trong bài lab (`3391` và `443`), đồng thời giới hạn Rule **RDP** và **ICMP** về nguồn **My IP** để giảm thiểu bề mặt tấn công.

**3. Kết nối tới Remote Desktop Gateway (RDGW)**

* Vào **EC2 -> Instances**, chọn máy chủ RDGW vừa tạo, nhấn **Connect -> RDP Client**.
* Chọn **Download Remote Desktop File** và nhấn **Get Password**.
* Tải lên khóa riêng `hybrid-DNS.pem` để giải mã (`Decrypt Password`) và lưu lại mật khẩu của `StackAdmin`.
* Mở tệp `.rdp` vừa tải, đăng nhập bằng tài khoản `StackAdmin` và mật khẩu đã giải mã để vào màn hình Windows Server RDGW.

**4. Triển khai AWS Managed Microsoft Active Directory**

* Để mô phỏng hệ thống DNS on-premises trong bài lab, ta sử dụng **AWS Directory Service** triển khai **AWS Managed Microsoft AD** trên hai private subnets.
* Vào **Directory Service Console** (`ap-southeast-1`) -> **Directories -> Set up directory -> AWS Managed Microsoft AD -> Create new AWS managed AD domain**.
* Cấu hình thông tin Domain:
  * Edition: **Standard Edition**.
  * Directory DNS name: `onprem.example.com`.
  * Directory NetBIOS name: `onprem`.
  * Đặt mật khẩu Admin theo yêu cầu độ phức tạp của hệ thống.
* Chọn mạng: VPC `HybridDNS-VPCStack-` cùng 2 private subnets (`Private subnet 1A` và `Private subnet 2A`) ở 2 AZs khác nhau.
* Chờ khoảng 20 phút để AWS khởi tạo và nâng cấp 2 máy chủ Windows thành Active Directory Domain Controllers (trạng thái `Active`).
* Mở chi tiết Directory ID và ghi nhận **2 địa chỉ IP DNS** (chính là IP của 2 ENI gắn vào 2 AZs để giao tiếp với Domain Controllers).

**5. Thiết lập Hybrid DNS với Route 53 Resolver**

* **5.1. Tạo Route 53 Outbound Endpoint (`R53-OutboundEndpoint`):**
  * Vào **Route 53 -> Outbound Endpoints -> Create Outbound Endpoint**.
  * Endpoint name: `R53-OutboundEndpoint`.
  * VPC: `HybridDNS-VPCStack-`; Security group: `d-###....#_controllers` (nhóm bảo mật do CloudFormation/AD tạo để bảo vệ kết nối tới Microsoft AD).
  * Endpoint Type: **IPv4**; Protocols: **Do53** (DNS over UDP/TCP port 53); tắt RNI Enhanced Metrics và Target Name Server Metrics.
  * Cấu hình 2 địa chỉ IP tự động trên 2 AZs: `ap-southeast-1a` (`Private subnet 1A`) và `ap-southeast-1c` (`Private subnet 2A`) — AWS sẽ tự tạo 2 ENI tương ứng. Chờ khoảng 5 phút để hoàn tất.
* **5.2. Tạo Route 53 Resolver Rule (`ForwardToOnPremAD`):**
  * Vào **Route 53 -> Rules -> Create rule**.
  * Name: `ForwardToOnPremAD`; Rule type: **Forward**.
  * Domain name: `onprem.example.com`.
  * VPC that uses this rule: chọn `HybridDNS-VPCStack`.
  * Outbound Endpoint: chọn `R53-OutboundEndpoint`.
  * Target IP addresses: nhập **2 địa chỉ IP DNS của AWS Managed Microsoft AD** đã ghi nhận ở bước 4 (nhấn *Add target* cho IP thứ hai) rồi nhấn **Submit**.
* **5.3. Tạo Route 53 Inbound Endpoint (`R53-InboundEndpoint`):**
  * Vào **Route 53 -> Inbound endpoints -> Create inbound endpoint** để cho phép hệ thống on-premises có thể truy vấn ngược vào các Private Hosted Zones trên Route 53.
  * Endpoint name: `R53-InboundEndpoint`; VPC: `HybridDNS-VPCStack-`; Security group: `d-###....#_controllers`; Endpoint Type: **IPv4**; Protocols: **Do53**.
  * Gán IP tự động tại 2 AZs (`Private subnet 1A` và `Private subnet 2A`). Sau khi tạo xong, ghi nhận 2 địa chỉ IP của Inbound Endpoint ENIs (trong thực tế, quản trị viên sẽ cấu hình DNS forwarding trên máy chủ DNS on-premises trỏ các miền AWS về 2 IP này).
* **5.4. Kiểm thử kết quả phân giải tên miền:**
  * Đăng nhập lại máy chủ Windows RDGW trong VPC.
  * Mở Command Prompt chạy:
    ```cmd
    nslookup onprem.example.com
    ```
  * Mở PowerShell chạy:
    ```powershell
    Resolve-DnsName onprem.example.com
    ```
  * Kết quả trả về chính xác 2 địa chỉ IP của AWS Managed Microsoft AD Domain Controllers (`onprem.example.com`), chứng minh Route 53 Resolver đã nhận truy vấn từ RDGW qua `VPC+2`, khớp rule `ForwardToOnPremAD` và chuyển tiếp thành công qua Outbound Endpoint tới hệ thống DNS mô phỏng on-premises.

**6. Quy trình dọn dẹp tài nguyên (Clean up)**

* Cần xóa theo đúng thứ tự gỡ bỏ các liên kết phụ thuộc để tránh lỗi kẹt tài nguyên VPC/ENI và dừng tính phí (đặc biệt là các Resolver Endpoints, Managed AD và RDGW `t3.2xlarge`):
  1. **Xóa Inbound Endpoint:** Vào Route 53 -> Inbound endpoints -> chọn `R53-InboundEndpoint` -> **Delete** (gõ `delete`).
  2. **Gỡ liên kết và xóa Resolver Rule:** Vào Route 53 -> Rules -> mở `ForwardToOnPremAD`, tại mục VPCs chọn **Disassociate** (gõ `disassociate`), chờ 1–2 phút để ngắt kết nối khỏi VPC, sau đó nhấn **Delete** (gõ `delete`).
  3. **Xóa Outbound Endpoint:** Vào Route 53 -> Outbound Endpoints -> chọn `R53-OutboundEndpoint` -> **Delete** (gõ `delete`).
  4. **Xóa AWS Managed Microsoft AD:** Vào Directory Service -> Directories -> chọn thư mục của lab -> **Actions -> Delete directory** (gõ `confirm`).
  5. **Xóa CloudFormation Stack:** Vào CloudFormation -> Stacks -> chọn `HybridDNS` -> **Delete** (hệ thống tự động xóa sạch cả 2 nested stacks, VPC, Auto Scaling Group, EC2 RDGW và Security Groups).


### Kết quả đạt được tuần 9:

* **Về kiến trúc Hybrid DNS trên AWS:**
  * Hiểu rõ cơ chế vận hành của **Amazon Route 53 Resolver** trong việc nối cầu phân giải tên miền hai chiều giữa môi trường đám mây AWS và hạ tầng on-premises.
  * Phân biệt rạch ròi vai trò của **Outbound Endpoint** (AWS → On-premises), **Inbound Endpoint** (On-premises → AWS) và **Resolver Rules** (`Forward` vs `System`), cũng như cơ chế truy vấn nội bộ qua địa chỉ **VPC+2**.

* **Về kỹ năng triển khai và tích hợp dịch vụ:**
  * Thành thạo việc sử dụng **AWS Quick Starts** và **CloudFormation** (bao gồm nested stacks) để dựng nhanh hạ tầng mạng đa AZ bảo mật và máy chủ Remote Desktop Gateway (RDGW).
  * Biết cách siết chặt Security Group sau khi khởi tạo từ template (xóa port thừa `3391`, `443` và giới hạn RDP/ICMP về `My IP`).
  * Nắm vững quy trình triển khai **AWS Managed Microsoft Active Directory** (`onprem.example.com`) trong private subnets và cấu hình chuyển tiếp DNS thực tế.
  * Kiểm chứng thành công luồng phân giải tên miền từ EC2 tới Domain Controller qua `nslookup` và `Resolve-DnsName`.

* **Về quản trị vòng đời và tối ưu chi phí:**
  * Nắm chắc trình tự xóa tài nguyên có liên kết mạng ENI phức tạp (Endpoints → Disassociate & Delete Rules → Managed AD → CloudFormation Stack) để giải phóng hoàn toàn hạ tầng và tránh phát sinh chi phí cao từ Managed AD, Resolver Endpoints và instance `t3.2xlarge`.
