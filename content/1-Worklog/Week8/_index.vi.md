---
title: "Worklog Tuần 8"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---


### Mục tiêu tuần 8:

* Hiểu tổng quan về **Amazon CloudWatch** – dịch vụ giám sát (monitoring) và khả năng quan sát (observability) trung tâm trên AWS, nắm vững 5 thành phần cốt lõi: **Metrics**, **CloudWatch Agent**, **Logs (Logs Insights & Metric Filters)**, **Alarms** và **Dashboards**.
* Thực hành triển khai môi trường phòng lab tự động qua **AWS CloudFormation** (stack `FCJ-CloudWatch-Workshop`), tạo hạ tầng VPC, public subnet, security group không mở inbound rule, IAM Role theo nguyên tắc đặc quyền tối thiểu (`AmazonSSMManagedInstanceCore` và `CloudWatchAgentServerPolicy`) và 3 máy chủ EC2 Amazon Linux 2023 ARM64 (`t4g.micro`).
* Khai thác **CloudWatch Metrics**: xem và so sánh các metric mặc định (`CPUUtilization`, `EBSWriteBytes`) bằng hai trục Y (dual Y-axis); áp dụng **Search Expressions** (`SEARCH(...)`), **Math Expressions** (`SORT(...)`) và **Dynamic Labels** (`${PROP(...)}`) để trực quan hóa dữ liệu động từ nhiều instance và tiến trình `procstat`.
* Quản trị **CloudWatch Logs**: kiểm tra Log Group `/fcj/cloudwatch-workshop/var/log/messages` và các Log Stream theo từng Instance ID; cấu hình **Log Retention** (7 ngày) để tối ưu chi phí lưu trữ dài hạn.
* Kết nối an toàn tới EC2 qua **AWS Systems Manager Session Manager** (không cần mở port SSH hay dùng key pair), chạy ứng dụng mẫu `/opt/fcj/logger.py` ghi log ra syslog, truy vấn và thống kê dữ liệu log bằng ngôn ngữ truy vấn **CloudWatch Logs Insights**.
* Tạo **Metric Filter** (`PythonAppErrors`) để chuyển đổi các dòng log lỗi (`"python-app" "ERROR"`) thành Custom Metric (`PythonAppErrorCount`) trong namespace `FCJ/CloudWatchWorkshop`.
* Thiết lập **CloudWatch Alarm** (`PythonAppErrorAlarm`) kết hợp **Amazon SNS** (`FCJ-CloudWatch-Alarm-Topic`) để gửi cảnh báo qua email khi số lượng lỗi vượt ngưỡng quy định, đồng thời thực hành giả lập sự cố (`logger`) để kiểm chứng chu kỳ chuyển trạng thái `OK -> ALARM -> OK`.
* Xây dựng **CloudWatch Dashboard** (`FCJ-CloudWatch-Workshop`) tập hợp các widget cảnh báo và biểu đồ mức sử dụng bộ nhớ (`mem_used_percent`) trên một màn hình giám sát tập trung.
* Nắm vững thứ tự dọn dẹp tài nguyên (Dashboard → Alarm → SNS Topic & Subscription → CloudFormation Stack) để tránh phát sinh chi phí.


### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Tìm hiểu tổng quan **Amazon CloudWatch (Lab 8):** <br>&emsp; + Vai trò và 5 thành phần chính: Metrics, CloudWatch Agent, Logs, Alarms, Dashboards <br>&emsp; + Kiến trúc bài lab: CloudFormation template sử dụng `t4g.micro` (Amazon Linux 2023 arm64), IAM role đặc quyền tối thiểu, truy cập qua Session Manager (không mở inbound rule) <br> - **Chuẩn bị môi trường bằng CloudFormation:** <br>&emsp; + Tải template `fcj-cloudwatch-workshop.yaml`, tạo stack `FCJ-CloudWatch-Workshop` <br>&emsp; + Kiểm tra các tài nguyên được tạo: VPC `FCJ-CloudWatch-VPC`, SG `FCJ-CloudWatch-Instance-SG`, IAM Role `FCJ-CloudWatch-EC2-Role-<region>`, Log Group `/fcj/cloudwatch-workshop/var/log/messages` và 3 instances `FCJ-CloudWatch-Instance-A, -B, -C` <br>&emsp; + Chờ CloudWatch Agent cài đặt hoàn tất và bắt đầu đẩy dữ liệu (khoảng 10 phút) | 23/11/2026 | 23/11/2026 | <https://000008.awsfcaj.com/> <br> <https://000008.awsfcaj.com/1-introduction/> <br> <https://000008.awsfcaj.com/2-preparatory-steps/> |
| 3 | - **Thực hành CloudWatch Metrics:** <br>&emsp; + **View Metrics:** chọn `EC2 > Per-Instance Metrics`, so sánh `CPUUtilization` giữa Instance A và B; kết hợp `CPUUtilization` và `EBSWriteBytes` của Instance A bằng cách chuyển `EBSWriteBytes` sang trục Y bên phải <br>&emsp; + **Search Expressions:** dùng `Graph search` trên namespace `CWAgent`, viết biểu thức `SEARCH('Namespace="CWAgent" MetricName="disk_used_percent"', 'Average', 300)` và tìm kiếm tự do theo từ khóa `used` <br>&emsp; + **Math Expressions:** dùng `SORT(e1, AVG, DESC, 3)` để lọc và sắp xếp top 3 chuỗi dữ liệu có giá trị trung bình cao nhất <br>&emsp; + **Dynamic Labels:** xem metric tiến trình `procstat` (`memory_rss`), cấu hình nhãn động `${PROP('Dim.process_name')} - ${PROP('Dim.InstanceId')} - ${PROP('MetricName')}` | 24/11/2026 | 24/11/2026 | <https://000008.awsfcaj.com/3-cloud-watch-metric/> <br> <https://000008.awsfcaj.com/3-cloud-watch-metric/3.1-view-metrics/> <br> <https://000008.awsfcaj.com/3-cloud-watch-metric/3.2-search-expression/> <br> <https://000008.awsfcaj.com/3-cloud-watch-metric/3.3-math-expression/> <br> <https://000008.awsfcaj.com/3-cloud-watch-metric/3.4-dynamic-label/> |
| 4 | - **Thực hành CloudWatch Logs & Logs Insights:** <br>&emsp; + **Log groups & Log streams:** mở `/fcj/cloudwatch-workshop/var/log/messages`, kiểm tra log stream theo Instance ID, lọc log hệ thống (`ssm`); cấu hình **Edit retention setting** thành **1 week (7 days)** để tiết kiệm chi phí <br>&emsp; + **Khởi chạy ứng dụng mẫu:** kết nối Instance A qua **SSM Session Manager**, kiểm tra `/opt/fcj/logger.py`, chạy ngầm bằng `nohup` và theo dõi `/var/log/messages` <br>&emsp; + **CloudWatch Logs Insights:** chạy truy vấn lọc 20 dòng `python-app` mới nhất; viết truy vấn `parse` và `stats count(*) as events by level`, hiển thị biểu đồ dạng cột (Bar chart) cho ERROR, WARNING, INFO | 25/11/2026 | 25/11/2026 | <https://000008.awsfcaj.com/4-cloud-watch-logs/> <br> <https://000008.awsfcaj.com/4-cloud-watch-logs/4.1-logs/> <br> <https://000008.awsfcaj.com/4-cloud-watch-logs/4.2-logs-insights/> |
| 5 | - **Thực hành Metric Filters & CloudWatch Alarms:** <br>&emsp; + **Metric Filter:** tạo filter `PythonAppErrors` trên log group với pattern `"python-app" "ERROR"`, kiểm thử trên log stream của Instance A; xuất bản metric `PythonAppErrorCount` (value `1`, default `0`, unit `Count`) vào namespace `FCJ/CloudWatchWorkshop` <br>&emsp; + **CloudWatch Alarm & Amazon SNS:** tạo alarm `PythonAppErrorAlarm` theo dõi `PythonAppErrorCount` (Sum, chu kỳ 1 phút, ngưỡng `> 5`); tạo SNS topic `FCJ-CloudWatch-Alarm-Topic` và xác nhận email subscription <br>&emsp; + **Giả lập sự cố:** dùng lệnh `logger -t python-app` ghi 30 dòng ERROR liên tiếp trên Instance A, quan sát biểu đồ spike, trạng thái chuyển `OK -> ALARM -> OK` và kiểm tra email thông báo từ SNS | 26/11/2026 | 26/11/2026 | <https://000008.awsfcaj.com/4-cloud-watch-logs/4.3-metric-filter/> <br> <https://000008.awsfcaj.com/5-cloud-watch-alarm/> |
| 6 | - **Xây dựng CloudWatch Dashboard:** <br>&emsp; + Tạo dashboard `FCJ-CloudWatch-Workshop` từ alarm `PythonAppErrorAlarm` (Line widget) <br>&emsp; + Thêm widget thứ hai `Memory used (%)` sử dụng Search graph cho `mem_used_percent` của cả 3 instances và nhấn **Save** <br> - **Dọn dẹp tài nguyên đúng thứ tự:** <br>&emsp; + Xóa Dashboard `FCJ-CloudWatch-Workshop` <br>&emsp; + Xóa Alarm `PythonAppErrorAlarm` <br>&emsp; + Xóa SNS Topic `FCJ-CloudWatch-Alarm-Topic` và Email Subscription <br>&emsp; + Xóa CloudFormation Stack `FCJ-CloudWatch-Workshop` (xóa EC2, VPC, IAM Role, Log Group và Metric Filter) <br> - Tổng hợp kiến thức tuần 8 và viết worklog | 27/11/2026 | 27/11/2026 | <https://000008.awsfcaj.com/6-cloud-watch-dashboard/> <br> <https://000008.awsfcaj.com/7-clean-up-resources/> |


### Chi tiết nội dung thực hành và tìm hiểu:

#### Lab 8: Amazon CloudWatch Workshop

**1. Tổng quan về Amazon CloudWatch và Kiến trúc Lab**

* **Amazon CloudWatch** là dịch vụ giám sát (monitoring) và khả năng quan sát (observability) cốt lõi của AWS, giúp thu thập dữ liệu vận hành dưới dạng metrics, logs và events, hỗ trợ truy vấn, vẽ biểu đồ và kích hoạt cảnh báo tự động khi hệ thống gặp sự cố.
* **Năm thành phần chính thực hành trong workshop:**
  * **Metrics:** Chuỗi dữ liệu số theo thời gian (time series), ví dụ `CPUUtilization` của EC2. Mỗi metric nằm trong một *namespace* (như `AWS/EC2`) và được định danh bởi các *dimensions* (như `InstanceId`).
  * **CloudWatch Agent:** Phần mềm chạy trên máy chủ giúp thu thập thêm các metric cấp hệ điều hành mà hypervisor không tự thấy được (bộ nhớ RAM `mem_used_percent`, dung lượng đĩa `disk_used_percent`, metric theo từng tiến trình `procstat`) và đẩy tệp tin log về CloudWatch. Metric của agent nằm trong namespace `CWAgent`.
  * **Logs:** Lưu trữ các sự kiện log theo *Log Groups* và *Log Streams*. Hỗ trợ truy vấn mạnh mẽ bằng **Logs Insights** và chuyển đổi dòng log khớp mẫu thành metric bằng **Metric Filters**.
  * **Alarms:** Theo dõi một metric hoặc biểu thức toán học và chuyển đổi giữa 3 trạng thái (`OK`, `ALARM`, `INSUFFICIENT_DATA`) khi vượt ngưỡng, đồng thời gửi thông báo qua **Amazon SNS**.
  * **Dashboards:** Bảng điều khiển tùy chỉnh gộp nhiều biểu đồ và widget cảnh báo trên cùng một trang theo dõi.
* **Kiến trúc môi trường (Phiên bản cập nhật):**
  * Triển khai hoàn toàn bằng CloudFormation trong cùng một Region (tài liệu minh họa tại `ap-northeast-1` Tokyo).
  * Tạo 1 public subnet (không dùng NAT Gateway để tối ưu chi phí, tổng chi phí lab dưới 1 USD nếu dọn dẹp sớm).
  * Tạo 3 máy chủ EC2 (`FCJ-CloudWatch-Instance-A`, `-B`, `-C`) dùng **Amazon Linux 2023 (ARM64, `t4g.micro`)**.
  * Áp dụng bảo mật chặt chẽ: Security Group `FCJ-CloudWatch-Instance-SG` **không có bất kỳ inbound rule nào**, không dùng SSH key; quản trị hoàn toàn qua **SSM Session Manager** với IAM Role đặc quyền tối thiểu (`AmazonSSMManagedInstanceCore` và `CloudWatchAgentServerPolicy`).
  * Mỗi instance chạy sẵn một workload tạo tải CPU và ghi đĩa theo chu kỳ (Instance A tải cao nhất, Instance C nhẹ nhất) cùng script `/opt/fcj/logger.py` giả lập ứng dụng web ghi log ra syslog.

**2. Chuẩn bị môi trường với AWS CloudFormation**

* Tải tệp template `fcj-cloudwatch-workshop.yaml`.
* Vào AWS CloudFormation Console -> **Create stack** -> **With new resources (standard)** -> tải lên template.
* Nhập thông số:
  * Stack name: `FCJ-CloudWatch-Workshop`.
  * `InstanceType`: giữ mặc định `t4g.micro`; `LatestAmiId`: giữ mặc định (tự phân giải Amazon Linux 2023 arm64 mới nhất).
  * `PermissionsBoundaryArn`: để trống nếu dùng tài khoản cá nhân (hoặc nhập ARN nếu tổ chức yêu cầu, như trong tài khoản chia sẻ FCJ).
* Tick chọn xác nhận CloudFormation có quyền tạo tài nguyên IAM và nhấn **Submit**.
* Chờ khoảng 3 phút để stack đạt trạng thái `CREATE_COMPLETE`, sau đó chờ thêm khoảng 10 phút để các instance cài đặt xong CloudWatch Agent và gửi đủ điểm dữ liệu ban đầu lên hệ thống.

**3. Khai thác CloudWatch Metrics**

* **3.1. View Metrics (Xem và kết hợp chỉ số):**
  * Vào **CloudWatch -> Metrics -> Classic metrics** (khoảng thời gian `1h`).
  * Trong `EC2 > Per-Instance Metrics`, lọc `CPUUtilization` và chọn `FCJ-CloudWatch-Instance-A` cùng `Instance-B`: đồ thị hiển thị hai đường dao động theo chu kỳ với tải của Instance A cao hơn Instance B.
  * Bỏ chọn Instance B, tìm thêm `EBSWriteBytes` của Instance A: hai đường biến thiên đồng bộ vì workload ghi ra đĩa ngay sau pha xử lý CPU cao.
  * Do đơn vị khác nhau (phần trăm vs bytes), đường CPU bị ép dẹt; mở tab **Graphed metrics**, chuyển `EBSWriteBytes` sang **trục Y bên phải** giúp cả hai biểu đồ hiển thị rõ nét, dễ đối chiếu.
* **3.2. Search Expressions (Biểu thức tìm kiếm động):**
  * Việc chọn thủ công từng instance không thể mở rộng khi số lượng máy chủ thay đổi.
  * Dùng **Graph search** trong namespace `CWAgent` theo chiều `(ImageId, InstanceId, InstanceType)` để tự động vẽ biểu đồ `mem_used_percent` cho cả 3 instances.
  * Chỉnh sửa biểu thức để lọc mức dùng ổ đĩa gốc:
    ```text
    SEARCH('Namespace="CWAgent" MetricName="disk_used_percent"', 'Average', 300)
    ```
  * Dùng tìm kiếm tự do với từ khóa `used`:
    ```text
    SEARCH('Namespace="CWAgent" used', 'Average', 300)
    ```
    Biểu thức tự động gom và vẽ cả `mem_used_percent` lẫn `disk_used_percent` của toàn bộ máy chủ hiện có và cả những máy chủ mới thêm sau này.
* **3.3. Math Expressions (Biểu thức toán học):**
  * Từ biểu thức `e1` ở bước trên, chọn **Add math -> Filter -> Top 10 by sum**, hệ thống sinh biểu thức `e2`.
  * Chỉnh sửa `e2` thành:
    ```text
    SORT(e1, AVG, DESC, 3)
    ```
  * Bỏ tick hiển thị `e1` để chỉ vẽ kết quả của `e2`: biểu đồ chỉ giữ lại 3 chuỗi có giá trị trung bình cao nhất và đánh số thứ tự từ cao xuống thấp.
* **3.4. Dynamic Labels (Nhãn động cho chuỗi dữ liệu):**
  * Vào namespace `CWAgent` theo chiều `(ImageId, InstanceId, InstanceType, exe, process_name)`, tìm metric `memory_rss` (bộ nhớ của tiến trình agent) và nhấn **Graph search**.
  * Chọn **Add dynamic label -> Properties -> Dim.DimName - dimension value**, sau đó sửa cột **Label** thành:
    ```text
    ${PROP('Dim.process_name')} - ${PROP('Dim.InstanceId')} - ${PROP('MetricName')}
    ```
  * Chú giải (legend) lập tức hiển thị ngắn gọn, rõ ràng theo tên tiến trình, ID máy chủ và tên chỉ số.

**4. Quản lý và Truy vấn CloudWatch Logs**

* **4.1. Log groups, Log streams và Log Retention:**
  * Mở **Logs -> Log Management**, lọc và chọn Log Group `/fcj/cloudwatch-workshop/var/log/messages`.
  * Trong tab **Log streams**, mỗi EC2 instance tương ứng với một stream mang tên Instance ID, lưu trữ log hệ thống (`systemd`, `amazon-ssm-agent`, v.v.) và có thể lọc trực tiếp bằng từ khóa như `ssm`.
  * *Lưu ý chi phí:* Mặc định CloudWatch giữ log vĩnh viễn (`Never expire`), gây tốn chi phí theo thời gian. Chọn **Actions -> Edit retention setting** và đặt thời gian lưu trữ **1 week (7 days)**.
* **4.2. Khởi chạy ứng dụng mẫu và truy vấn bằng CloudWatch Logs Insights:**
  * Từ EC2 Console, kết nối tới `FCJ-CloudWatch-Instance-A` bằng **SSM Session Manager**.
  * Kiểm tra mã nguồn `/opt/fcj/logger.py` và chạy ngầm liên tục:
    ```bash
    cat /opt/fcj/logger.py
    nohup python3 /opt/fcj/logger.py > /dev/null 2>&1 &
    ps aux | grep [l]ogger.py
    sudo tail -f /var/log/messages
    ```
    Script ghi log mỗi 1–4 giây vào syslog với phần lớn là `INFO`, một số `WARNING` và khoảng 15% `ERROR`.
  * Vào **Logs -> Logs Insights**, chọn log group `/fcj/cloudwatch-workshop/var/log/messages`.
  * Truy vấn 20 dòng log mới nhất của `python-app`:
    ```sql
    fields @timestamp, @logStream, @message
    | filter @message like /python-app/
    | sort @timestamp desc
    | limit 20
    ```
  * Truy vấn bóc tách mức độ log (`parse`) và thống kê tổng số lượng theo từng mức (`stats`):
    ```sql
    filter @message like /python-app/
    | parse @message "python-app[*]: * " as pid, level
    | stats count(*) as events by level
    ```
    Chuyển sang tab **Visualization -> Bar** để trực quan hóa số lượng `ERROR`, `WARNING`, `INFO`.
* **4.3. Metric Filters (Biến Log thành Metric):**
  * Mở log group `/fcj/cloudwatch-workshop/var/log/messages` -> **Actions -> Create metric filter**.
  * Nhập Filter pattern:
    ```text
    "python-app" "ERROR"
    ```
  * Kiểm thử mẫu (**Test pattern**) trên log stream của Instance A để đảm bảo chỉ khớp các dòng `ERROR` của `python-app`.
  * Cấu hình xuất bản metric:
    * Filter name: `PythonAppErrors`.
    * Metric namespace: `FCJ/CloudWatchWorkshop`, Metric name: `PythonAppErrorCount`.
    * Metric value: `1`, Default value: `0` (tránh bị khuyết dữ liệu khi không có lỗi), Unit: `Count`, Dimensions để trống.
  * *Lưu ý:* Metric filter chỉ xử lý các sự kiện log mới phát sinh sau thời điểm tạo filter, không đếm hồi tố log cũ.

**5. Thiết lập CloudWatch Alarms và Cảnh báo qua Amazon SNS**

* Vào **Alarms -> All alarms -> Create alarm** -> chọn metric `PythonAppErrorCount` trong namespace `FCJ/CloudWatchWorkshop` (Metrics with no dimensions).
* Cấu hình điều kiện kích hoạt:
  * Statistic: **Sum**, Period: **1 minute**.
  * Condition: **Static**, **Greater**, Threshold: **5** (cảnh báo khi có hơn 5 lỗi trong 1 phút).
* Cấu hình thông báo:
  * Khi trạng thái là **In alarm**, chọn **Create new topic** đặt tên `FCJ-CloudWatch-Alarm-Topic`, nhập địa chỉ email cá nhân.
  * Mở hộp thư đến, nhấn **Confirm subscription** cho email từ `no-reply@sns.amazonaws.com` (SNS chỉ gửi cảnh báo tới các subscription đã được xác nhận).
* Đặt tên alarm `PythonAppErrorAlarm` và hoàn tất tạo. Ban đầu alarm ở trạng thái `Insufficient data`, sau đó ổn định ở `OK` vì `logger.py` bình thường chỉ sinh 2–5 lỗi/phút.
* **Giả lập sự cố (Simulate outage):**
  * Mở Session Manager trên Instance A và bắn liên tiếp 30 dòng lỗi giả lập vào syslog:
    ```bash
    for i in $(seq 1 30); do logger -t python-app "ERROR GET /api/orders failed: simulated outage $i"; done; echo done
    ```
  * Chờ 1–3 phút: đồ thị vượt ngưỡng đỏ, trạng thái chuyển `OK -> ALARM` và nhận email cảnh báo chi tiết từ Amazon SNS (`ALARM: "PythonAppErrorAlarm"`). Phút tiếp theo khi lỗi giảm xuống dưới ngưỡng, alarm tự phục hồi về `OK`.

**6. Xây dựng CloudWatch Dashboard**

* Từ mục **Alarms**, chọn `PythonAppErrorAlarm` -> **Actions -> Add to dashboard**.
* Tạo mới dashboard tên `FCJ-CloudWatch-Workshop`, chọn kiểu **Line** widget và thêm vào dashboard.
* Nhấn **+ (Add widget)** để thêm biểu đồ thứ hai: chọn **Line**, đổi tên thành `Memory used (%)`, tìm kiếm `mem_used_percent` và chọn **Graph search -> Create widget**.
* Kết quả thu được một bảng điều khiển trực quan hiển thị đồng thời trạng thái cảnh báo lỗi ứng dụng (chuyển đỏ khi `In alarm`) và mức tiêu thụ RAM của cả 3 máy chủ EC2.
* Nhấn **Save** để lưu cấu hình (Dashboard không tự động lưu các thay đổi).

**7. Quy trình dọn dẹp tài nguyên (Clean up)**

* Vì Dashboard, Alarm và SNS Topic được tạo thủ công trên Console nên CloudFormation Stack sẽ không tự xóa các thành phần này; cần xóa theo đúng thứ tự:
  1. **CloudWatch Dashboard:** Vào Dashboards, chọn `FCJ-CloudWatch-Workshop` -> **Delete**.
  2. **CloudWatch Alarm:** Vào Alarms, chọn `PythonAppErrorAlarm` -> **Actions -> Delete**.
  3. **Amazon SNS:** Vào SNS Console -> Topics -> chọn `FCJ-CloudWatch-Alarm-Topic` -> **Delete** (nhập `delete me`); sau đó kiểm tra và xóa Email Subscription nếu còn tồn tại trong mục Subscriptions.
  4. **CloudFormation Stack:** Vào CloudFormation Console -> chọn `FCJ-CloudWatch-Workshop` -> **Delete stack** (chờ khoảng 3 phút để xóa sạch 3 EC2 instances, VPC, Security Group, IAM Role, Log Group và Metric Filter).
  5. *Ghi chú về Metrics:* Các Custom Metric (`PythonAppErrorCount`, `CWAgent`) không xóa thủ công được nhưng sẽ ngừng nhận dữ liệu, tự động hết hạn và không phát sinh chi phí khi không còn dữ liệu mới gửi lên.


### Kết quả đạt được tuần 8:

* **Về hệ thống giám sát Amazon CloudWatch:**
  * Nắm vững vai trò và cách liên kết giữa 5 trụ cột của CloudWatch: Metrics, CloudWatch Agent, Logs, Alarms và Dashboards.
  * Hiểu cách sử dụng CloudWatch Agent (`CWAgent`) để thu thập các chỉ số cấp hệ điều hành (RAM, Disk, Process) và log ứng dụng mà mặc định EC2 hypervisor không tự thu thập.

* **Về phân tích Metrics và Logs chuyên sâu:**
  * Biết cách kết hợp nhiều metric khác đơn vị trên cùng biểu đồ bằng trục Y kép (dual Y-axis), sử dụng **Search Expressions**, **Math Expressions** (`SORT`) và **Dynamic Labels** để theo dõi tự động khi hạ tầng mở rộng.
  * Thành thạo quản lý Log Group, thiết lập chính sách lưu giữ log (**Retention**) 7 ngày để tối ưu chi phí.
  * Biết cách viết truy vấn **CloudWatch Logs Insights** (`filter`, `parse`, `stats count`) để phân tích và thống kê lỗi trực tiếp từ dữ liệu log phi cấu trúc.

* **Về tự động hóa cảnh báo và bảo mật vận hành:**
  * Biết cách chuyển đổi log lỗi thành Custom Metric bằng **Metric Filter**, kết nối với **CloudWatch Alarm** và **Amazon SNS** để gửi cảnh báo tức thời qua email khi có sự cố thực tế.
  * Nắm vững mô hình triển khai hạ tầng an toàn bằng **CloudFormation** với IAM Role đặc quyền tối thiểu và truy cập hoàn toàn qua **SSM Session Manager** không cần mở cổng SSH hay lưu trữ key pair.
  * Hiểu rõ quy trình dọn dẹp đầy đủ cả tài nguyên tạo qua CloudFormation lẫn tài nguyên tạo thủ công trên Console (Dashboard, Alarm, SNS) để đảm bảo không phát sinh chi phí ngoài dự kiến.
