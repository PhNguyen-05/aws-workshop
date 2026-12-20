---
title: "Blog 2"
date: 2026-11-17
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# CHUYỂN ĐỔI EC2 TỪ AMI MARKETPLACE SANG BYOL BẰNG CÔNG CỤ TỰ ĐỘNG HÓA

> **Ghi chú phân tích:** Bài viết tập trung vào phân tích lý thuyết, kiến trúc AWS và đánh giá mã nguồn công cụ mẫu `sample-ami-to-byol`. Nội dung không phải tài liệu hướng dẫn thực hành, không đại diện cho một thử nghiệm triển khai thực tế và không bảo đảm khả năng áp dụng cho mọi loại EC2 instance.  
> **Phạm vi phân tích:** Quy trình migration EC2 Linux từ mô hình **License Included (LI)** sang **Bring Your Own License (BYOL)**, dựa trên AWS Architecture Blog và mã nguồn Python mẫu của AWS Samples.  
> **Nguồn tham khảo chính:**
> * [AWS Architecture Blog – Automating EC2 License Migration from AWS Marketplace to BYOL](https://aws.amazon.com/blogs/migration-and-modernization/automating-ec2-license-migration-from-aws-marketplace-to-byol/)
> * [AWS Samples – sample-ami-to-byol](https://github.com/aws-samples/sample-ami-to-byol)

---

## 1. Tổng quan lý thuyết

### 1.1. Bản chất bài toán chi phí từ mô hình cấp phép
Khi một Amazon EC2 instance được khởi tạo từ Amazon Machine Image (AMI) dạng **License Included (LI)** trên AWS Marketplace, chi phí bản quyền phần mềm được tích hợp vào giá sử dụng instance theo giờ. Mô hình này giúp doanh nghiệp triển khai hệ điều hành và phần mềm mà không cần tự quản lý toàn bộ quy trình mua, đăng ký và kích hoạt license riêng biệt.

Tuy nhiên, đối với những doanh nghiệp đã sở hữu hợp đồng bản quyền phần mềm dài hạn, chẳng hạn Red Hat Enterprise Linux (RHEL), SUSE Linux Enterprise Server (SLES) hoặc các sản phẩm Fortinet, việc tiếp tục sử dụng AMI có license tích hợp có thể dẫn đến **chi phí bản quyền bị tính trùng lặp (double-charging)**. Doanh nghiệp vừa duy trì hợp đồng license với nhà cung cấp, vừa phải thanh toán phần chi phí bản quyền đã được tích hợp trong giá EC2.

Trong trường hợp này, mô hình **Bring Your Own License (BYOL)** là một phương án tối ưu hóa chi phí đáng xem xét. Doanh nghiệp sử dụng quyền bản quyền đã sở hữu hoặc mua riêng từ nhà cung cấp, trong khi AWS cung cấp tài nguyên hạ tầng điện toán và lưu trữ.

Về mặt kiến trúc, cần phân biệt hai phương pháp chuyển đổi:
* **License Type Conversion:** AWS License Manager hỗ trợ chuyển đổi loại license đối với một số hệ điều hành và subscription đủ điều kiện mà không cần triển khai lại workload.
* **Instance Migration:** Thay thế EC2 instance hiện tại bằng một instance mới, đồng thời bảo toàn các tài nguyên EBS, ENI và cấu hình cần thiết.

Bài viết này tập trung phân tích phương pháp thứ hai, được triển khai trong công cụ mẫu `sample-ami-to-byol`. Đây là phương pháp **thay thế instance**, không phải thao tác chỉnh sửa trực tiếp thuộc tính license của máy ảo đang chạy.

Cần lưu ý rằng AWS License Manager hiện hỗ trợ một số trường hợp chuyển đổi như Ubuntu LTS, RHEL và RHEL for SAP. Khả năng sử dụng phụ thuộc phiên bản hệ điều hành, subscription, loại license và các điều kiện tương ứng. Vì vậy, không thể mặc định mọi AMI Marketplace đều cần hoặc đều phải thực hiện migration bằng cách thay thế instance.

```text
Mô hình chi phí License Included (LI):
  Chi phí mỗi giờ = [Phí sử dụng tài nguyên EC2] + [Chi phí license tích hợp từ AWS Marketplace]

Mô hình chi phí Bring Your Own License (BYOL):
  Chi phí mỗi giờ = [Phí sử dụng tài nguyên EC2] + [Chi phí license riêng thanh toán cho Vendor]
```

Việc chuyển đổi chỉ mang lại lợi ích kinh tế khi tổng chi phí sau chuyển đổi thấp hơn mô hình hiện tại và doanh nghiệp đáp ứng đầy đủ điều kiện sử dụng license.

### 1.2. Mục tiêu và phạm vi phân tích
* **Mục tiêu:**
  1. Phân tích sự khác biệt giữa hai mô hình cấp phép License Included và Bring Your Own License trên nền tảng AWS.
  2. Phân rã kiến trúc EC2 instance để xác định các thành phần tài nguyên cần bảo toàn khi thay thế máy ảo.
  3. Phân tích mô hình máy trạng thái (State Machine), thứ tự thực thi và các EC2 API được sử dụng trong công cụ `sample-ami-to-byol`.
  4. Đánh giá các rủi ro liên quan đến dữ liệu, mạng, IAM, thời gian gián đoạn và khả năng phục hồi.
  5. Xây dựng khung đánh giá hiệu quả kinh tế dựa trên Tổng chi phí sở hữu (Total Cost of Ownership – TCO).
* **Phạm vi:**
  * Tập trung vào EC2 instance chạy hệ điều hành Linux được khởi tạo từ AMI License Included trên AWS Marketplace.
  * Các hệ điều hành được đề cập trong phạm vi bài toán bao gồm RHEL, SLES, Fortinet và những hệ điều hành Linux tương thích khác.
  * Phân tích kiến trúc và mã nguồn công cụ mẫu Python `sample-ami-to-byol`.
  * Không đi sâu vào quy trình chuyển đổi Windows.
  * Không thực hiện triển khai hoặc đo lường thực nghiệm trên môi trường AWS thực tế.
  * Các con số tiết kiệm chi phí **15–40%** và thời gian migration khoảng **15–20 phút** được đề cập trong bài viết AWS là các giá trị tham khảo do AWS công bố, không phải cam kết hiệu năng cho mọi môi trường.

---

## 2. Nền tảng kiến trúc

### 2.1. Bản chất kỹ thuật của AMI
Amazon Machine Image (AMI) là một mẫu hệ thống được sử dụng để khởi tạo EC2 instance. Một AMI chứa các thông tin cấu hình cần thiết để tạo ra môi trường thực thi mới, bao gồm:
* **Operating System:** Hệ điều hành, kernel và các thành phần hệ thống được đóng gói trong các EBS snapshot.
* **Block Device Mapping:** Thông tin ánh xạ các thiết bị lưu trữ khối, xác định những EBS volume sẽ được tạo hoặc gắn khi khởi chạy instance.
* **Architecture:** Kiến trúc bộ xử lý được hỗ trợ, chẳng hạn `x86_64` hoặc `ARM64`.
* **Boot Mode:** Chế độ khởi động của hệ điều hành, chẳng hạn Legacy BIOS hoặc UEFI.
* **Virtualization Type:** Kiểu ảo hóa được AMI hỗ trợ.
* **Billing Products / Product Codes:** Thông tin sản phẩm liên quan đến mô hình thanh toán và license, đặc biệt đối với AMI được phân phối qua AWS Marketplace.

Cần phân biệt **AMI metadata** với **EBS snapshot**. AMI chứa thông tin định nghĩa hình ảnh và các ánh xạ thiết bị; snapshot mới là thành phần lưu trữ dữ liệu của EBS volume.

Trong quá trình thay thế instance, AMI đích và root volume được sử dụng phải tương thích về mặt hệ điều hành, kiến trúc và cấu hình khởi động. Một số yếu tố cần kiểm tra gồm:
* **Kiến trúc CPU:** `x86_64` và `ARM64` không thể được xem là hai nền tảng có thể thay thế trực tiếp cho nhau.
* **Boot Mode:** Phải bảo đảm hệ điều hành có thể khởi động trên chế độ BIOS hoặc UEFI tương ứng.
* **Root Device Mapping:** Cần bảo toàn ánh xạ thiết bị gốc và các thuộc tính phân vùng.
* **Storage Drivers:** Hệ điều hành phải hỗ trợ driver lưu trữ phù hợp với nền tảng EC2 đích.
* **Network Drivers:** Cần kiểm tra driver mạng và khả năng nhận diện ENI trên loại instance mới.
* **Virtualization Compatibility:** Phải xem xét khả năng tương thích của kernel và driver khi chuyển đổi giữa các thế hệ hạ tầng Xen và Nitro.

Như vậy, hai AMI có cùng tên bản phân phối Linux chưa chắc đã tương thích hoàn toàn với nhau. Khả năng khởi động và vận hành phụ thuộc vào sự kết hợp giữa AMI, hệ điều hành, kernel, driver và loại EC2 instance.

### 2.2. So sánh mô hình License Included và BYOL

| Tiêu chí | License Included (LI) | Bring Your Own License (BYOL) |
| :--- | :--- | :--- |
| **Nguồn license** | License được tích hợp trong sản phẩm cung cấp trên AWS Marketplace | License do doanh nghiệp sở hữu hoặc mua riêng từ Vendor |
| **Cơ chế thanh toán** | Chi phí license được tính trong giá sử dụng theo giờ hoặc điều khoản của sản phẩm | Thanh toán theo hợp đồng, subscription hoặc mô hình cấp phép của Vendor |
| **Quản lý license** | AWS Marketplace và nhà cung cấp phối hợp theo mô hình sản phẩm | Doanh nghiệp chịu trách nhiệm quản lý subscription và tuân thủ license |
| **Kích hoạt bản quyền** | Phụ thuộc cơ chế tích hợp của sản phẩm Marketplace | Có thể cần đăng ký subscription, kích hoạt hoặc kết nối hệ thống quản lý license của Vendor |
| **Điều kiện pháp lý** | Tuân thủ điều khoản sản phẩm Marketplace | Phải có quyền sử dụng license hợp lệ trong môi trường cloud |
| **Trách nhiệm tuân thủ** | Thực hiện theo điều khoản cung cấp của AWS Marketplace và Vendor | Doanh nghiệp phải theo dõi phạm vi sử dụng, số lượng license và điều khoản hợp đồng |

> **Nguyên lý quan trọng:** Việc sử dụng một AMI được mô tả là BYOL hoặc không có phụ phí license từ AWS không đồng nghĩa với việc doanh nghiệp tự động có quyền sử dụng phần mềm. Quyền sử dụng phải được xác định dựa trên hợp đồng và điều khoản cấp phép hợp lệ của nhà cung cấp.

---

## 3. Kiến trúc phân rã tài nguyên của EC2 Instance

Trong kiến trúc điện toán đám mây AWS, một EC2 instance không chỉ là một máy ảo độc lập mà còn là sự kết hợp của nhiều tài nguyên có khả năng quản lý riêng biệt.

Có thể biểu diễn mô hình kiến trúc tổng quát như sau:

```text
EC2 Instance = Compute ⊕ EBS Storage ⊕ ENI Network ⊕ IAM Identity
```

![Hình 1: Mô hình phân rã các thành phần tài nguyên cấu thành EC2 Instance](/images/blog2/architecture.png)
*Hình 1: Mô hình phân rã các thành phần tài nguyên cấu thành EC2 Instance.*

### 3.1. Các lớp tài nguyên cấu thành

* **Lớp tính toán (Compute):**
  Bao gồm tài nguyên CPU, RAM và các thuộc tính của instance như Instance Type, Availability Zone, Placement Group và Metadata Options. Đây là thành phần gắn trực tiếp với vòng đời của EC2 instance. Khi instance bị terminate, tài nguyên tính toán được giải phóng và instance mới sẽ nhận một `Instance ID` khác.

* **Lớp lưu trữ (EBS Volumes):**
  Amazon Elastic Block Store cung cấp khả năng lưu trữ khối bền vững, chứa hệ điều hành, cấu hình và dữ liệu ứng dụng. Các volume có thể bao gồm:
  * **Root volume:** chứa hệ điều hành và cấu hình khởi động.
  * **Data volume:** chứa dữ liệu ứng dụng, cơ sở dữ liệu hoặc các tệp nghiệp vụ.

  Mỗi volume có các thuộc tính như Volume ID, kích thước, loại ổ đĩa, Availability Zone, trạng thái attachment và `DeleteOnTermination`.

* **Lớp mạng (ENI Network):**
  Elastic Network Interface (ENI) cung cấp khả năng kết nối mạng cho EC2 instance. Một ENI có thể chứa:
  * Primary Private IPv4 Address.
  * Secondary Private IPv4 Addresses.
  * Elastic IP Association.
  * MAC Address.
  * Security Groups.
  * Subnet và VPC.
  * Device Index xác định vị trí gắn vào instance.

  Cần phân biệt **Primary ENI** và **Secondary ENI**. AWS không cho phép detach Primary ENI khỏi instance theo cách thông thường, trong khi Secondary ENI có thể được detach và gắn sang instance khác nếu đáp ứng điều kiện tương thích.

* **Lớp định danh (IAM Instance Profile):**
  IAM Instance Profile là cơ chế liên kết IAM Role với EC2 instance, cho phép ứng dụng trên máy ảo truy cập các dịch vụ AWS thông qua quyền hạn được cấp. Khi thay thế instance, cần ghi nhận và gắn lại IAM Instance Profile phù hợp để duy trì khả năng truy cập tài nguyên của ứng dụng.

### 3.2. Vai trò của từng thành phần trong migration

| Thành phần | Vai trò trong quá trình chuyển đổi | Điểm kiểm soát |
| :--- | :--- | :--- |
| **Instance nguồn** | Máy ảo đang chạy AMI Marketplace trả phí | Xác thực Instance ID, trạng thái, loại instance và điều kiện hỗ trợ |
| **AMI Backup** | Điểm dự phòng để phục hồi hệ thống | Phải đạt trạng thái `available`; bảo đảm snapshot liên quan được tạo thành công |
| **Root EBS Volume** | Chứa hệ điều hành và cấu hình khởi động | Ghi nhận Volume ID, device name và thuộc tính gốc |
| **Data EBS Volumes** | Chứa dữ liệu ứng dụng và cơ sở dữ liệu | Bảo toàn dữ liệu, mapping và thứ tự gắn |
| **Primary ENI** | Duy trì định danh mạng chính | Bảo toàn thuộc tính `DeleteOnTermination` và tái sử dụng sau khi terminate instance nguồn |
| **Secondary ENIs** | Cung cấp các kết nối mạng bổ sung | Ghi nhận `Device Index`, IP, Security Groups và detach trước khi terminate |
| **IAM Profile** | Duy trì quyền truy cập AWS của ứng dụng | Ghi nhận chính xác IAM Instance Profile ARN |
| **AMI khởi chạy thay thế** | Tạo môi trường EC2 mới để tiếp nhận tài nguyên cũ | Phải tương thích với kiến trúc, cấu hình instance và quy trình root volume swap |

---

## 4. Điều kiện tiên quyết trên phương diện kỹ thuật

Trước khi thực hiện migration, hệ thống phải đáp ứng các điều kiện đầu vào nhằm hạn chế lỗi trong quá trình tách và tái liên kết tài nguyên.

### 4.1. Trạng thái máy nguồn
Đối với quy trình được phân tích từ tài liệu AWS Blog và công cụ `src/script.py`, instance nguồn cần ở trạng thái dừng:

```text
State = stopped
```

Đây là điều kiện kiểm tra của quy trình/cấu hình mục tiêu trước khi tách volume, không phải giới hạn chung của API `CreateImage` (lưu ý một số biến thể hoặc bản cập nhật của `sample-ami-to-byol` có thể kiểm tra trạng thái `running` ở bước đầu và tự dừng tài nguyên trong quá trình thực thi).

Theo tài liệu EC2, API `CreateImage` hỗ trợ tạo AMI từ instance đang `running` hoặc `stopped`. Khi instance đang chạy, EC2 có thể thực hiện reboot trước khi tạo snapshot để bảo đảm các dữ liệu đã được ghi từ bộ nhớ đệm xuống volume. Nếu sử dụng `NoReboot=true`, snapshot chỉ bảo đảm *crash consistency* và có thể thiếu dữ liệu chưa được ghi xuống ổ đĩa. Do đó, cần phân biệt điều kiện vận hành của công cụ migration với khả năng kỹ thuật của AWS API.

### 4.2. Không áp dụng trực tiếp cho Spot Instance
Công cụ mẫu từ chối migration đối với Spot Instance. Spot Instance có đặc tính thu hồi tài nguyên theo cơ chế của AWS. Điều này làm tăng rủi ro gián đoạn và không phù hợp với quy trình thay thế instance yêu cầu kiểm soát chặt chẽ vòng đời tài nguyên.

### 4.3. Điều kiện tương thích của AMI và hệ điều hành
Instance thay thế phải có cấu hình tương thích với hệ điều hành và các tài nguyên được chuyển sang. Những thông số quan trọng cần kiểm tra:
* **CPU Architecture:** `x86_64` hoặc `ARM64`.
* **Boot Mode:** BIOS hoặc UEFI.
* **Instance Type** và khả năng hỗ trợ ENI.
* **Kernel** và các driver lưu trữ.
* **Cấu hình mạng** và thiết bị khối.
* **Khả năng tương thích** giữa hệ điều hành gốc và môi trường EC2 mới.

Đặc biệt, đối với công cụ mẫu sử dụng phương pháp thay root volume, AMI khởi chạy ban đầu chỉ đóng vai trò tạo instance thay thế. Sau đó, root volume tạm sẽ được thay bằng root volume gốc. Vì vậy, tính tương thích của hệ điều hành gốc với instance mới vẫn là điều kiện quyết định.

### 4.4. Phân quyền thực thi IAM
Công cụ điều phối cần có quyền truy cập và thao tác trên nhiều tài nguyên EC2, EBS, ENI và IAM. Các nhóm quyền quan trọng bao gồm:

| Nhóm quyền | AWS API / IAM Action tiêu biểu | Mục đích |
| :--- | :--- | :--- |
| **Đọc thông tin EC2** | `DescribeInstances`, `DescribeInstanceAttribute` | Truy xuất cấu hình instance nguồn |
| **Đọc thông tin EBS** | `DescribeVolumes`, `DescribeSnapshots` | Kiểm tra volume và snapshot |
| **Đọc thông tin ENI** | `DescribeNetworkInterfaces` | Thu thập thông tin giao diện mạng |
| **Tạo backup** | `CreateImage` | Tạo AMI dự phòng |
| **Bảo vệ EBS** | `ModifyInstanceAttribute`, `DetachVolume` | Điều chỉnh `DeleteOnTermination` và tách volume |
| **Bảo vệ ENI** | `ModifyNetworkInterfaceAttribute`, `DetachNetworkInterface` | Điều chỉnh thuộc tính và tách Secondary ENI |
| **Thay thế instance** | `TerminateInstances`, `RunInstances` | Hủy instance nguồn và tạo instance mới |
| **Khôi phục EBS** | `AttachVolume`, `DeleteVolume` | Gắn volume gốc và xóa volume tạm |
| **Khôi phục ENI** | `AttachNetworkInterface` | Gắn lại các Secondary ENI cần thiết |
| **Khôi phục IAM** | `AssociateIamInstanceProfile`, `DisassociateIamInstanceProfile` | Gỡ và gắn lại Instance Profile |
| **Truyền IAM Role** | `iam:PassRole` | Cho phép EC2 sử dụng IAM Role được chỉ định |
| **Khởi động instance** | `StartInstances`, `StopInstances` | Điều khiển trạng thái instance mới |
| **Tra cứu AMI** | `ssm:GetParameter` | Truy xuất thông tin Amazon Linux AMI từ SSM Parameter Store |

Danh sách quyền thực tế cần được đối chiếu với phiên bản mã nguồn và policy IAM được cung cấp trong repository. Nguyên tắc triển khai là sử dụng **Least Privilege**, giới hạn quyền theo Region và tài nguyên cần thiết, đồng thời tránh cấp quyền quản trị AWS không cần thiết.

---

## 5. Phân tích mô hình máy trạng thái và luồng điều phối

### 5.1. Mô hình trạng thái của quy trình migration
Về mặt kiến trúc phần mềm, công cụ `sample-ami-to-byol` hoạt động như một máy trạng thái hữu hạn (Finite State Machine), trong đó mỗi giai đoạn tương ứng với một tập hợp thao tác trên tài nguyên AWS.

Quy trình có một bước phá hủy quan trọng là **terminate instance nguồn**. Sau khi bước này được thực hiện, instance cũ không thể khởi động lại bằng `Instance ID` ban đầu. Việc phục hồi phải dựa vào AMI backup và các tài nguyên đã được bảo toàn.

![Hình 2: Sơ đồ luồng migration của công cụ tự động hóa](/images/blog2/migration-flow-vi.png)
*Hình 2: Sơ đồ luồng migration của công cụ tự động hóa.*

Quy trình tổng quát có thể được phân thành tám giai đoạn chính:
1. Kiểm tra điều kiện đầu vào.
2. Tạo AMI backup.
3. Bảo vệ các tài nguyên EBS và ENI.
4. Detach EBS volume và Secondary ENI.
5. Terminate instance nguồn.
6. Khởi tạo instance thay thế.
7. Thay thế root volume và tái liên kết volume, mạng, IAM.
8. Khởi động, kiểm chứng và xuất báo cáo.

Đây là mô hình khái quát ở cấp độ kiến trúc. Trong mã nguồn thực tế, một số giai đoạn được chia thành nhiều checkpoint nhỏ để có thể theo dõi tiến trình và hỗ trợ tiếp tục khi quy trình bị gián đoạn.

### 5.2. Các giai đoạn điều phối và AWS EC2 API tương ứng

| Giai đoạn | Thao tác kỹ thuật | API liên quan | Mục tiêu |
| :--- | :--- | :--- | :--- |
| **1. Kiểm tra** | Đọc metadata, xác thực Marketplace AMI, trạng thái, Spot và điều kiện hỗ trợ | `DescribeInstances`, `DescribeImages`, `DescribeVolumes`, `DescribeNetworkInterfaces` | Ngăn chặn thực thi trên đối tượng không đủ điều kiện |
| **2. Tạo Backup** | Tạo AMI của instance nguồn và chờ hoàn tất snapshot | `CreateImage`, `DescribeImages` | Tạo điểm dự phòng trước khi thay đổi tài nguyên |
| **3. Bảo vệ tài nguyên** | Vô hiệu hóa `DeleteOnTermination` cho ENI và EBS; xử lý termination protection | `ModifyInstanceAttribute`, `ModifyNetworkInterfaceAttribute` | Tránh tài nguyên bị xóa cùng instance nguồn |
| **4. Detach tài nguyên** | Detach toàn bộ EBS volume và chỉ detach các Secondary ENI | `DetachVolume`, `DetachNetworkInterface` | Tách tài nguyên để tái sử dụng |
| **5. Hủy instance nguồn** | Terminate instance để giải phóng Primary ENI | `TerminateInstances` | Giải phóng tài nguyên tính toán cũ |
| **6. Khởi tạo instance mới** | Tạo instance bằng Amazon Linux 2 AMI tiêu chuẩn, sử dụng cấu hình mạng (gồm Primary ENI) và placement phù hợp | `RunInstances`, `DescribeInstances` | Tạo môi trường thay thế |
| **7. Thay thế và tái liên kết** | Dừng instance mới, detach root volume tạm, xóa volume tạm, gắn lại root volume gốc và các data volume; gắn lại Secondary ENI; khôi phục IAM | `StopInstances`, `DetachVolume`, `DeleteVolume`, `AttachVolume`, `AttachNetworkInterface`, `AssociateIamInstanceProfile` | Khôi phục hệ thống lưu trữ, mạng bổ sung và quyền truy cập |
| **8. Hoàn tất và đối chiếu** | Khôi phục `DeleteOnTermination`, khởi động instance và so sánh cấu hình | `ModifyInstanceAttribute`, `ModifyNetworkInterfaceAttribute`, `StartInstances`, `DescribeInstances` | Kiểm chứng trạng thái sau migration |

**Điểm đặc thù trong mã nguồn công cụ:**
Công cụ không đơn giản tạo một instance từ AMI BYOL rồi gắn lại các volume. Thay vào đó, quy trình triển khai một cơ chế **thay thế root volume**:
1. Khởi chạy instance mới từ Amazon Linux 2 AMI tiêu chuẩn (kèm Primary ENI cũ).
2. Dừng instance mới sau khi khởi chạy thành công.
3. Detach root EBS volume tạm được tạo từ AMI Amazon Linux 2.
4. Xóa volume tạm.
5. Gắn lại root volume gốc của instance Marketplace.
6. Gắn lại các data volume và Secondary ENI theo mapping ban đầu.
7. Khôi phục IAM Instance Profile.
8. Khởi động instance mới với root volume gốc.

Cơ chế này giúp công cụ tái sử dụng môi trường hệ điều hành và dữ liệu của máy nguồn trong một instance mới có thông tin khởi chạy khác.

> **Lưu ý kiến trúc quan trọng:** Việc loại bỏ AMI lineage ở bước khởi chạy instance mới không tự động kích hoạt hay cấp quyền BYOL cho hệ điều hành, và doanh nghiệp vẫn phải đăng ký/kích hoạt license theo yêu cầu của Vendor. Ngoài ra, nếu EBS root volume gốc vẫn mang theo **AWS Marketplace Product Code**, hành vi kế thừa product code hoặc điều kiện cho phép `AttachVolume` phụ thuộc vào từng loại sản phẩm Marketplace — đó là lý do quy trình này không bảo đảm áp dụng phổ quát cho mọi AMI Marketplace.

---

## 6. Phân tích các ràng buộc thứ tự quan trọng (Ordering Constraints)

Quy trình migration có nhiều thao tác phụ thuộc lẫn nhau. Nếu thứ tự thực hiện không chính xác, hệ thống có thể mất dữ liệu hoặc không thể khôi phục cấu hình ban đầu.

### 6.1. Ràng buộc thuộc tính DeleteOnTermination trên EBS
Thuộc tính `DeleteOnTermination` xác định liệu EBS volume có bị xóa khi EC2 instance bị terminate hay không. Đối với root EBS volume, giá trị mặc định thường là:

```text
DeleteOnTermination = true
```

Nếu terminate instance khi thuộc tính này vẫn được bật, root volume sẽ bị xóa theo vòng đời của instance. Hệ quả là hệ điều hành, cấu hình và dữ liệu trên volume bị mất, khiến quá trình migration không thể tiếp tục theo kế hoạch.

Do đó, công cụ phải:
1. Truy vấn toàn bộ Block Device Mapping.
2. Ghi nhận thuộc tính `DeleteOnTermination` của từng volume.
3. Thiết lập giá trị `false` trước khi terminate instance nguồn.
4. Detach và bảo toàn volume.
5. Gắn lại volume cho instance mới.
6. Khôi phục thuộc tính `DeleteOnTermination` theo cấu hình ban đầu.

Cần lưu ý rằng mặc định của data volume không phải lúc nào cũng giống root volume. Giá trị thực tế phụ thuộc cách thức và thời điểm gắn volume. Vì vậy, việc đọc cấu hình ban đầu là cần thiết thay vì giả định tất cả volume đều có cùng thuộc tính.

### 6.2. Ràng buộc về Primary ENI và Secondary ENI
Đây là một trong những ràng buộc quan trọng nhất của quy trình migration.

AWS **không cho phép detach Primary ENI** khỏi instance theo cách thông thường (`DetachNetworkInterface` sẽ báo lỗi với `device-index: 0`). Trong khi đó, Secondary ENI có thể được detach và gắn sang instance khác nếu đáp ứng các điều kiện tương thích.

Do đó, quy trình bảo toàn mạng phải được thực hiện theo nguyên tắc:
* **Đối với Primary ENI:**
  1. Ghi nhận Network Interface ID.
  2. Bảo toàn thuộc tính `DeleteOnTermination` bằng cách đặt giá trị `false` qua `ModifyNetworkInterfaceAttribute`.
  3. Không thực hiện detach trực tiếp khi instance nguồn còn tồn tại.
  4. Terminate instance nguồn để giải phóng Primary ENI.
  5. Tái sử dụng Primary ENI cho instance mới ngay khi `RunInstances` với `DeviceIndex = 0`.
* **Đối với Secondary ENI:**
  1. Ghi nhận toàn bộ thông tin Network Interface.
  2. Ghi nhận `DeviceIndex`, Private IP, Elastic IP và Security Groups.
  3. Detach trước khi terminate instance nguồn.
  4. Gắn lại vào instance mới theo đúng thứ tự và vị trí thiết bị.

Như vậy, thao tác detach ENI không được áp dụng giống nhau cho cả Primary và Secondary ENI.

### 6.3. Ràng buộc về Availability Zone (AZ)
EBS volume và ENI đều có phạm vi gắn kết theo Availability Zone:
* EBS volume chỉ có thể được gắn vào EC2 instance trong cùng AZ.
* ENI thuộc một subnet cụ thể và chỉ có thể gắn vào instance trong cùng AZ.

Vì vậy, instance thay thế cần được khởi tạo trong cùng AZ với tài nguyên được bảo toàn. Ngoài ra, phải bảo đảm instance mới thuộc VPC tương thích và đáp ứng các giới hạn về số lượng network interface được hỗ trợ. Nếu instance mới được tạo sai AZ hoặc sai cấu hình mạng, các thao tác `AttachVolume` và `AttachNetworkInterface` sẽ thất bại.

### 6.4. Ràng buộc về tính bất biến của Instance ID
Sau khi terminate instance nguồn và khởi tạo instance mới, hệ thống sẽ có một `Instance ID` hoàn toàn khác. Các thành phần có thể phụ thuộc vào `Instance ID` cũ bao gồm:
* CloudWatch Alarms.
* AWS Systems Manager Associations.
* Target Group và các cấu hình tích hợp với Load Balancer.
* AWS Backup Plans hoặc các lựa chọn tài nguyên được chỉ định cụ thể.
* Các script tự động hóa và hệ thống monitoring nội bộ.

Do đó, dù EBS volume, ENI và một số cấu hình được bảo toàn, doanh nghiệp vẫn cần kiểm tra và cập nhật các dịch vụ bên ngoài có tham chiếu đến `Instance ID` cũ.

### 6.5. Ràng buộc về thứ tự thay thế root volume
Root volume mới được tạo từ Amazon Linux 2 AMI chỉ là volume tạm thời phục vụ quá trình khởi tạo instance. Trước khi gắn root volume gốc, công cụ phải dừng instance thay thế để bảo đảm thao tác detach và attach volume được thực hiện trong trạng thái phù hợp.

```text
RunInstances (với Primary ENI ở DeviceIndex = 0)
  │
  ▼
Wait for running
  │
  ▼
StopInstances
  │
  ▼
Detach temporary root volume
  │
  ▼
Delete temporary root volume
  │
  ▼
Attach original root volume
  │
  ▼
Attach original data volumes
  │
  ▼
Attach secondary ENIs
  │
  ▼
Restore IAM Instance Profile
  │
  ▼
StartInstances
```

Việc thực hiện sai thứ tự có thể gây lỗi khi gắn thiết bị gốc, xung đột device mapping hoặc làm instance không thể khởi động.

---

## 7. Khung lý thuyết kiểm chứng sau di chuyển (7 Tiers of Verification)

Sau khi hoàn tất migration, việc kiểm chứng không nên chỉ dừng ở trạng thái EC2 là `running`. Một instance có thể khởi động thành công nhưng ứng dụng vẫn không hoạt động do lỗi cấu hình hệ điều hành, mạng, quyền IAM hoặc subscription. Vì vậy, bài viết đề xuất mô hình kiểm chứng theo bảy lớp kiến trúc:

```text
[Lớp 1: Nền tảng EC2]     └── Instance State, Status Checks, Instance Type
[Lớp 2: Hệ điều hành]      └── Boot Mode, Kernel Version, Root Filesystem
[Lớp 3: Lưu trữ EBS]       └── Volume ID, Block Device Mapping, UUID, Mount Point
[Lớp 4: Mạng và bảo mật]   └── ENI, Device Index, Private IP, Elastic IP, Security Groups
[Lớp 5: Định danh IAM]     └── IAM Instance Profile, IAM Role, AWS API Permissions
[Lớp 6: Dịch vụ ứng dụng]  └── Application Daemons, Network Sockets, Database Consistency
[Lớp 7: Bản quyền]         └── Subscription Status, License Activation, Vendor Compliance
```

### 7.1. Lớp nền tảng EC2
* `Instance ID` mới được tạo thành công.
* Instance ở trạng thái `running`.
* EC2 System Status Check và Instance Status Check đạt yêu cầu (`2/2`).
* Instance Type tương ứng với cấu hình ban đầu.
* Placement và Metadata Options được duy trì theo yêu cầu.

### 7.2. Lớp hệ điều hành
* Hệ điều hành khởi động thành công.
* Kernel Version phù hợp.
* Root Filesystem được mount đúng.
* Không xuất hiện lỗi liên quan đến bootloader hoặc driver.
* Các dịch vụ nền tảng của hệ điều hành hoạt động bình thường.

### 7.3. Lớp lưu trữ EBS
* Root volume gốc được gắn vào instance mới.
* Các data volume được gắn đúng device name.
* Dung lượng và loại volume không thay đổi ngoài dự kiến.
* UUID và filesystem được nhận diện chính xác.
* Các mount point được khôi phục.
* Thuộc tính `DeleteOnTermination` phù hợp với cấu hình ban đầu.

### 7.4. Lớp mạng và bảo mật
* Primary ENI được tái sử dụng.
* Secondary ENI được gắn lại đúng `DeviceIndex`.
* Private IP và Elastic IP được bảo toàn theo thiết kế.
* Security Groups được duy trì.
* Route Table, Subnet và VPC phù hợp.
* Các kết nối mạng nội bộ và bên ngoài hoạt động bình thường.

### 7.5. Lớp định danh IAM
* IAM Instance Profile được gắn lại.
* IAM Role tương ứng với cấu hình cũ.
* Instance có thể truy cập những dịch vụ AWS được cấp quyền.
* Không phát sinh lỗi `AccessDenied` do thiếu hoặc sai quyền.

### 7.6. Lớp dịch vụ ứng dụng
* Các daemon và application service hoạt động.
* Các port dịch vụ được mở đúng.
* Kết nối đến database và hệ thống bên ngoài thành công.
* Dữ liệu ứng dụng nhất quán.
* Các chức năng nghiệp vụ chính có thể thực hiện bình thường.

### 7.7. Lớp bản quyền
Đây là lớp kiểm chứng đặc biệt quan trọng trong bài toán chuyển đổi LI sang BYOL:
* Hệ điều hành nhận diện đúng subscription.
* License được kích hoạt thành công.
* Hệ thống quản lý license của Vendor có thể xác thực.
* Số lượng core/socket hoặc phạm vi sử dụng không vượt quá quyền được cấp.
* Không còn phát sinh phụ phí license Marketplace ngoài dự kiến.
* Các điều khoản sử dụng phần mềm trong môi trường AWS được đáp ứng.

> **Lưu ý:** Mô hình 7 tầng là khung kiểm chứng kiến trúc được đề xuất trong bài viết, không phải toàn bộ các bước kiểm tra được tự động thực hiện bởi công cụ mẫu.

---

## 8. Quản trị rủi ro và phân tích chi phí (TCO)

### 8.1. Mô hình gián đoạn dịch vụ (Downtime Equation)
Trong quy trình migration, instance nguồn phải dừng hoạt động và bị terminate trước khi instance mới có thể tiếp nhận các tài nguyên được bảo toàn. Do đó, việc giữ nguyên ENI, IP và EBS volume không đồng nghĩa với việc ứng dụng không bị gián đoạn.

Thời gian gián đoạn lý thuyết có thể biểu diễn như sau:

```text
T_downtime = T_backup + T_orchestration + T_boot + T_activation + T_verification
```

Trong đó:
* `T_backup`: Thời gian tạo AMI và hoàn tất các snapshot cần thiết.
* `T_orchestration`: Thời gian điều phối, detach và tái liên kết tài nguyên.
* `T_boot`: Thời gian khởi tạo và khởi động instance thay thế.
* `T_activation`: Thời gian đăng ký và kích hoạt license BYOL.
* `T_verification`: Thời gian kiểm tra hệ điều hành, mạng và ứng dụng.

Thời gian thực tế phụ thuộc vào số lượng volume, dung lượng dữ liệu, tốc độ xử lý snapshot, loại instance, cấu hình mạng và yêu cầu kích hoạt subscription. Theo AWS Blog, quy trình migration thường mất khoảng **15–20 phút** tùy số lượng và kích thước các volume được gắn vào instance. Đây là giá trị tham khảo, không phải SLA hay cam kết về thời gian downtime.

Cần phân biệt hai khái niệm:
* **Network Identity Preservation:** Bảo toàn định danh mạng, chẳng hạn Primary ENI và Private IP.
* **Application Availability:** Bảo đảm ứng dụng tiếp tục phục vụ người dùng.

Việc duy trì định danh mạng không tự động bảo đảm tính liên tục của dịch vụ. Nếu workload yêu cầu downtime gần bằng 0, cần thiết kế thêm cơ chế dự phòng, Load Balancer, replication hoặc kiến trúc triển khai song song phù hợp.

### 8.2. Phân tích rủi ro và phương án kiểm soát

| Nhóm rủi ro | Nguyên nhân | Biện pháp kiểm soát |
| :--- | :--- | :--- |
| **Mất dữ liệu EBS** | Terminate instance khi `DeleteOnTermination` chưa được vô hiệu hóa | Tạo AMI backup, ghi nhận mapping và kiểm tra thuộc tính trước khi terminate |
| **Mất kết nối mạng** | Không bảo toàn Primary ENI hoặc gắn sai Secondary ENI | Ghi nhận ENI, `DeviceIndex` và bảo toàn thuộc tính trước khi terminate |
| **Instance không khởi động** | Không tương thích boot mode, kernel hoặc driver | Kiểm tra AMI, OS, kiến trúc CPU và khả năng tương thích |
| **Không thể gắn volume** | Instance mới sai AZ hoặc mapping không hợp lệ | Bảo đảm cùng AZ và xác thực Block Device Mapping |
| **Mất quyền truy cập AWS** | Không khôi phục IAM Instance Profile | Ghi nhận ARN và kiểm tra quyền trước/sau migration |
| **Lỗi kích hoạt license** | Không có subscription BYOL hợp lệ hoặc cấu hình Vendor chưa đúng | Xác minh license và chuẩn bị quy trình kích hoạt |
| **Mất liên kết giám sát** | `Instance ID` thay đổi | Cập nhật CloudWatch, monitoring, backup và automation |
| **Migration bị gián đoạn** | Lỗi API, mất kết nối hoặc quy trình dừng giữa các checkpoint | Sử dụng checkpoint, logging và AMI backup |

### 8.3. Khả năng phục hồi và chiến lược Rollback
Công cụ mẫu có cơ chế tạo AMI backup trước khi thực hiện thay đổi. Ngoài ra, mã nguồn sử dụng checkpoint để lưu lại tiến trình migration, thông tin instance, volume và cấu hình cần thiết cho việc tiếp tục xử lý khi bị gián đoạn. Checkpoint hỗ trợ tiếp tục quy trình nhưng **không đồng nghĩa với rollback tự động** trong mọi tình huống.

Cần phân biệt ba khái niệm:

| Thành phần | Vai trò |
| :--- | :--- |
| **AMI Backup** | Điểm dự phòng để tái tạo instance từ trạng thái trước migration |
| **Checkpoint** | Ghi nhận trạng thái quy trình và hỗ trợ tiếp tục thực thi |
| **Rollback** | Khôi phục workload về trạng thái hoạt động trước migration |

Nếu instance mới không thể hoạt động, phương án phục hồi có thể bao gồm:
1. Xác định giai đoạn migration xảy ra lỗi.
2. Kiểm tra trạng thái hiện tại của EBS volume và ENI.
3. Xác định các tài nguyên đã được detach hoặc gắn lại.
4. Sử dụng AMI backup để tạo instance phục hồi khi cần thiết.
5. Khôi phục cấu hình mạng, IAM và các tài nguyên phụ thuộc.
6. Kiểm tra tính toàn vẹn dữ liệu và khả năng phục vụ của ứng dụng.

AWS cũng lưu ý rằng việc tiếp tục quy trình sau khi bị gián đoạn được hỗ trợ nhưng không được bảo đảm trong mọi tình huống. Vì vậy, đối với workload quan trọng, doanh nghiệp không nên phụ thuộc duy nhất vào AMI backup của công cụ mà cần duy trì chiến lược backup độc lập và có phương án phục hồi được kiểm chứng.

### 8.4. Mô hình kinh tế điện toán đám mây
Hiệu quả kinh tế của việc chuyển đổi LI sang BYOL cần được đánh giá dựa trên chênh lệch Tổng chi phí sở hữu (Total Cost of Ownership – TCO). Có thể xây dựng công thức khái quát trong một kỳ đánh giá:

```text
Δ_TCO = (C_EC2_LI - C_EC2_BYOL) - (C_Vendor_License + C_Storage_Backup + C_Migration + C_Downtime_Impact)
```

Trong đó:
* `C_EC2_LI`: Tổng chi phí EC2 theo mô hình License Included trong kỳ đánh giá.
* `C_EC2_BYOL`: Tổng chi phí EC2 sau khi chuyển sang BYOL trong kỳ đánh giá.
* `C_Vendor_License`: Chi phí mua, gia hạn và duy trì license từ nhà cung cấp trong kỳ đánh giá.
* `C_Storage_Backup`: Chi phí snapshot và lưu trữ backup phát sinh.
* `C_Migration`: Chi phí nhân lực, công cụ và vận hành migration.
* `C_Downtime_Impact`: Chi phí cơ hội hoặc tổn thất do gián đoạn dịch vụ.

* Nếu `Δ_TCO > 0` thì phương án BYOL có lợi thế về tổng chi phí trong khoảng thời gian được đánh giá.
* Ngược lại, nếu `Δ_TCO <= 0` thì việc chuyển đổi có thể không mang lại hiệu quả kinh tế như kỳ vọng.

Cần lưu ý rằng đây là mô hình TCO khái quát. Khi triển khai thực tế, doanh nghiệp cần tính thêm các yếu tố như hỗ trợ kỹ thuật của Vendor, yêu cầu Dedicated Host, điều kiện cấp phép theo core/socket, chi phí kiểm toán và chi phí quản trị license.

AWS đề cập mức tiết kiệm EC2 có thể đạt khoảng **15–40%** trong một số trường hợp chuyển đổi sang BYOL. Tuy nhiên, tỷ lệ này phụ thuộc vào cấu hình instance, sản phẩm Marketplace và chi phí license riêng của từng doanh nghiệp.

---

## 9. Kết luận

Chuyển đổi EC2 từ AMI Marketplace License Included sang BYOL là một bài toán tối ưu hóa chi phí kết hợp với tái cấu trúc tài nguyên trong kiến trúc điện toán đám mây AWS. Về bản chất, quá trình migration không chỉ đơn thuần thay đổi AMI mà còn đòi hỏi sự phối hợp chính xác giữa nhiều lớp tài nguyên độc lập, bao gồm **Compute**, **EBS Storage**, **ENI Network** và **IAM Identity**.

Qua phân tích kiến trúc và mã nguồn công cụ `sample-ami-to-byol`, có thể rút ra năm yếu tố quyết định tính đúng đắn của giải pháp:
1. **Hiểu rõ mô hình cấp phép:** Phân biệt License Included, BYOL và khả năng License Type Conversion của AWS License Manager để lựa chọn phương pháp phù hợp.
2. **Bảo toàn tài nguyên:** Ghi nhận và bảo vệ EBS volume, Primary ENI, Secondary ENI, địa chỉ IP và IAM Instance Profile trước khi terminate instance nguồn.
3. **Tuân thủ thứ tự điều phối:** Đặc biệt chú ý đến `DeleteOnTermination`, Availability Zone, thứ tự detach/attach và quy trình thay thế root volume.
4. **Kiểm chứng sau migration:** Đánh giá toàn diện từ trạng thái EC2, hệ điều hành, lưu trữ, mạng, IAM đến ứng dụng và bản quyền.
5. **Quản trị rủi ro và hiệu quả kinh tế:** Duy trì backup độc lập, xây dựng phương án phục hồi và đánh giá TCO trước khi quyết định chuyển đổi.

Công cụ tự động hóa giúp giảm thao tác thủ công và hạn chế sai sót trong quá trình điều phối tài nguyên. Tuy nhiên, công cụ không thay thế trách nhiệm của doanh nghiệp trong việc xác minh quyền sử dụng license, đánh giá tính tương thích và bảo đảm khả năng phục hồi của workload. Do đó, chuyển đổi LI sang BYOL chỉ thực sự hiệu quả khi giải pháp đáp ứng đồng thời ba yêu cầu: **tính đúng đắn về kỹ thuật**, **tính hợp lệ về bản quyền** và **hiệu quả kinh tế trong dài hạn**.

---

## 10. Tài liệu tham khảo
* **AWS Architecture Blog:** *Automating EC2 License Migration from AWS Marketplace to BYOL* – [Link](https://aws.amazon.com/blogs/migration-and-modernization/automating-ec2-license-migration-from-aws-marketplace-to-byol/)
* **AWS Samples – GitHub Repository:** *sample-ami-to-byol* – [Link](https://github.com/aws-samples/sample-ami-to-byol)
* **AWS License Manager Documentation:** *License Type Conversions* – [Link](https://docs.aws.amazon.com/license-manager/latest/userguide/license-conversion.html)
* **AWS License Manager Documentation:** *Eligible Subscription Types for Linux* – [Link](https://docs.aws.amazon.com/license-manager/latest/userguide/conversion-types-linux.html)
* **Amazon EC2 User Guide:** *Network Interface Attachments* – [Link](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/network-interface-attachments.html)
* **Amazon EC2 User Guide:** *Keep an Amazon EBS Root Volume After an Instance Terminates* – [Link](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configure-root-volume-delete-on-termination.html)
* **Amazon EC2 API Reference:** *CreateImage* – [Link](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateImage.html)
* **Amazon EC2 User Guide:** *Amazon EBS Volumes* – [Link](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volumes.html)
* **Amazon EC2 User Guide:** *Boot Modes* – [Link](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-boot-mode.html)
* **Amazon EC2 User Guide:** *IAM Roles for Amazon EC2* – [Link](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html)
* **Bài đăng trên nhóm AWS Study Group:** [Link](https://www.facebook.com/share/p/18piVmomzH/)
