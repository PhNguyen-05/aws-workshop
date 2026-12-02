---
title: "Week 8 Worklog"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---


### Week 8 Objectives:

* Understand the overview of **Amazon CloudWatch** – AWS's centralized monitoring and observability service – and master its five core components: **Metrics**, **CloudWatch Agent**, **Logs (Logs Insights & Metric Filters)**, **Alarms**, and **Dashboards**.
* Practice automated lab provisioning via **AWS CloudFormation** (`FCJ-CloudWatch-Workshop` stack), creating a VPC, public subnet, inbound-restricted security group, least-privilege IAM Role (`AmazonSSMManagedInstanceCore` and `CloudWatchAgentServerPolicy`), and three Amazon Linux 2023 ARM64 (`t4g.micro`) EC2 instances.
* Explore **CloudWatch Metrics**: inspect and correlate default metrics (`CPUUtilization`, `EBSWriteBytes`) using a dual Y-axis; apply **Search Expressions** (`SEARCH(...)`), **Math Expressions** (`SORT(...)`), and **Dynamic Labels** (`${PROP(...)}`) to visualize multi-instance and per-process (`procstat`) metrics dynamically.
* Manage **CloudWatch Logs**: inspect the `/fcj/cloudwatch-workshop/var/log/messages` Log Group and per-instance Log Streams; configure **Log Retention** (7 days) to avoid unnecessary long-term storage costs.
* Connect securely to EC2 instances via **AWS Systems Manager Session Manager** (with zero open inbound ports and no SSH keys), run the sample `/opt/fcj/logger.py` application writing to syslog, and query/aggregate log events using **CloudWatch Logs Insights**.
* Create a **Metric Filter** (`PythonAppErrors`) to convert matching error log lines (`"python-app" "ERROR"`) into a Custom Metric (`PythonAppErrorCount`) under the `FCJ/CloudWatchWorkshop` namespace.
* Configure a **CloudWatch Alarm** (`PythonAppErrorAlarm`) integrated with **Amazon SNS** (`FCJ-CloudWatch-Alarm-Topic`) to send email notifications when application errors exceed a threshold, and simulate an outage (`logger`) to verify the `OK -> ALARM -> OK` state transition.
* Build a unified **CloudWatch Dashboard** (`FCJ-CloudWatch-Workshop`) combining alarm and memory utilization (`mem_used_percent`) widgets on a single monitoring view.
* Master the proper resource clean-up order (Dashboard → Alarm → SNS Topic & Subscription → CloudFormation Stack) to prevent unexpected charges.


### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Learn the overview of **Amazon CloudWatch (Lab 8):** <br>&emsp; + Role and 5 core features: Metrics, CloudWatch Agent, Logs, Alarms, Dashboards <br>&emsp; + Lab architecture: CloudFormation template using `t4g.micro` (Amazon Linux 2023 arm64), least-privilege IAM role, access via Session Manager (no inbound rules) <br> - **Prepare the environment with CloudFormation:** <br>&emsp; + Download `fcj-cloudwatch-workshop.yaml`, create stack `FCJ-CloudWatch-Workshop` <br>&emsp; + Inspect provisioned resources: VPC `FCJ-CloudWatch-VPC`, SG `FCJ-CloudWatch-Instance-SG`, IAM Role `FCJ-CloudWatch-EC2-Role-<region>`, Log Group `/fcj/cloudwatch-workshop/var/log/messages`, and 3 instances `FCJ-CloudWatch-Instance-A, -B, -C` <br>&emsp; + Wait ~10 minutes for the CloudWatch Agent to finish installation and publish initial data points | 23/11/2026 | 23/11/2026 | <https://000008.awsfcaj.com/> <br> <https://000008.awsfcaj.com/1-introduction/> <br> <https://000008.awsfcaj.com/2-preparatory-steps/> |
| 3 | - **Practice CloudWatch Metrics:** <br>&emsp; + **View Metrics:** select `EC2 > Per-Instance Metrics`, compare `CPUUtilization` between Instance A and B; combine `CPUUtilization` and `EBSWriteBytes` for Instance A by moving `EBSWriteBytes` to the right Y-axis <br>&emsp; + **Search Expressions:** use `Graph search` on the `CWAgent` namespace, apply `SEARCH('Namespace="CWAgent" MetricName="disk_used_percent"', 'Average', 300)` and free-text search with `used` <br>&emsp; + **Math Expressions:** apply `SORT(e1, AVG, DESC, 3)` to sort and display the top 3 series with the highest average <br>&emsp; + **Dynamic Labels:** inspect `procstat` per-process metrics (`memory_rss`), configure dynamic label `${PROP('Dim.process_name')} - ${PROP('Dim.InstanceId')} - ${PROP('MetricName')}` | 24/11/2026 | 24/11/2026 | <https://000008.awsfcaj.com/3-cloud-watch-metric/> <br> <https://000008.awsfcaj.com/3-cloud-watch-metric/3.1-view-metrics/> <br> <https://000008.awsfcaj.com/3-cloud-watch-metric/3.2-search-expression/> <br> <https://000008.awsfcaj.com/3-cloud-watch-metric/3.3-math-expression/> <br> <https://000008.awsfcaj.com/3-cloud-watch-metric/3.4-dynamic-label/> |
| 4 | - **Practice CloudWatch Logs & Logs Insights:** <br>&emsp; + **Log groups & Log streams:** open `/fcj/cloudwatch-workshop/var/log/messages`, inspect per-instance log streams, filter system logs (`ssm`); configure **Edit retention setting** to **1 week (7 days)** to optimize costs <br>&emsp; + **Start the sample application:** connect to Instance A via **SSM Session Manager**, inspect `/opt/fcj/logger.py`, run it in the background with `nohup`, and tail `/var/log/messages` <br>&emsp; + **CloudWatch Logs Insights:** query the latest 20 `python-app` lines; run `parse` and `stats count(*) as events by level` query and visualize as a Bar chart for ERROR, WARNING, and INFO counts | 25/11/2026 | 25/11/2026 | <https://000008.awsfcaj.com/4-cloud-watch-logs/> <br> <https://000008.awsfcaj.com/4-cloud-watch-logs/4.1-logs/> <br> <https://000008.awsfcaj.com/4-cloud-watch-logs/4.2-logs-insights/> |
| 5 | - **Practice Metric Filters & CloudWatch Alarms:** <br>&emsp; + **Metric Filter:** create filter `PythonAppErrors` on the log group with pattern `"python-app" "ERROR"`, test against Instance A's log stream; publish metric `PythonAppErrorCount` (value `1`, default `0`, unit `Count`) in namespace `FCJ/CloudWatchWorkshop` <br>&emsp; + **CloudWatch Alarm & Amazon SNS:** create alarm `PythonAppErrorAlarm` monitoring `PythonAppErrorCount` (Sum, 1-minute period, threshold `> 5`); create SNS topic `FCJ-CloudWatch-Alarm-Topic` and confirm the email subscription <br>&emsp; + **Simulate an outage:** use `logger -t python-app` to write 30 consecutive ERROR lines on Instance A, observe the spike and `OK -> ALARM -> OK` transitions, and verify the SNS email alert | 26/11/2026 | 26/11/2026 | <https://000008.awsfcaj.com/4-cloud-watch-logs/4.3-metric-filter/> <br> <https://000008.awsfcaj.com/5-cloud-watch-alarm/> |
| 6 | - **Build a CloudWatch Dashboard:** <br>&emsp; + Create dashboard `FCJ-CloudWatch-Workshop` from `PythonAppErrorAlarm` (Line widget) <br>&emsp; + Add a second Line widget `Memory used (%)` using Graph search for `mem_used_percent` across all 3 instances and click **Save** <br> - **Clean up resources in order:** <br>&emsp; + Delete Dashboard `FCJ-CloudWatch-Workshop` <br>&emsp; + Delete Alarm `PythonAppErrorAlarm` <br>&emsp; + Delete SNS Topic `FCJ-CloudWatch-Alarm-Topic` and Email Subscription <br>&emsp; + Delete CloudFormation Stack `FCJ-CloudWatch-Workshop` (removes EC2, VPC, IAM Role, Log Group, and Metric Filter) <br> - Summarize week 8 knowledge and write the worklog | 27/11/2026 | 27/11/2026 | <https://000008.awsfcaj.com/6-cloud-watch-dashboard/> <br> <https://000008.awsfcaj.com/7-clean-up-resources/> |


### Practice and learning details:

#### Lab 8: Amazon CloudWatch Workshop

**1. Amazon CloudWatch Overview and Lab Architecture**

* **Amazon CloudWatch** is AWS's native monitoring and observability service that collects metrics, logs, and events from AWS resources and applications, enabling querying, graphing, and automated alarming when anomalies occur.
* **Five core components practiced in this workshop:**
  * **Metrics:** Time-series numerical data points, such as `CPUUtilization` for an EC2 instance. Each metric belongs to a *namespace* (e.g., `AWS/EC2`) and is identified by *dimensions* (e.g., `InstanceId`).
  * **CloudWatch Agent:** Software installed on servers to collect OS-level and application metrics not visible to the hypervisor (memory `mem_used_percent`, disk `disk_used_percent`, per-process `procstat` metrics) and ship log files to CloudWatch under the `CWAgent` namespace.
  * **Logs:** Stores log events inside *Log Groups* and *Log Streams*. Supports interactive querying via **Logs Insights** and metric extraction via **Metric Filters**.
  * **Alarms:** Monitors a metric or math expression, transitioning across three states (`OK`, `ALARM`, `INSUFFICIENT_DATA`) when a threshold is breached, and sending notifications via **Amazon SNS**.
  * **Dashboards:** Customizable views combining multiple metric graphs and alarm widgets on a single page.
* **Updated Lab Architecture:**
  * Automated deployment via a single CloudFormation stack within one Region (guide screenshots taken in Asia Pacific Tokyo `ap-northeast-1`).
  * Provisions one public subnet with no NAT Gateways to minimize cost (total lab cost well under $1 USD when cleaned up promptly).
  * Launches three EC2 instances (`FCJ-CloudWatch-Instance-A`, `-B`, `-C`) running **Amazon Linux 2023 (ARM64, `t4g.micro`)**.
  * Security-first design: Security Group `FCJ-CloudWatch-Instance-SG` has **zero inbound rules** and no SSH key pairs; shells are opened exclusively via **SSM Session Manager** using a least-privilege IAM role (`AmazonSSMManagedInstanceCore` and `CloudWatchAgentServerPolicy`).
  * Each instance runs a periodic CPU and disk workload (Instance A busiest, Instance C lightest) plus `/opt/fcj/logger.py`, a sample web app script emitting `INFO`, `WARNING`, and `ERROR` lines to syslog.

**2. Environment Preparation via AWS CloudFormation**

* Downloaded the `fcj-cloudwatch-workshop.yaml` CloudFormation template.
* Opened CloudFormation Console -> **Create stack** -> **With new resources (standard)** -> uploaded the template.
* Configured stack parameters:
  * Stack name: `FCJ-CloudWatch-Workshop`.
  * `InstanceType`: kept default `t4g.micro`; `LatestAmiId`: kept default (resolves latest Amazon Linux 2023 arm64 AMI).
  * `PermissionsBoundaryArn`: left blank for personal accounts (or provided ARN if required by organization/shared account policies).
* Acknowledged IAM resource creation and clicked **Submit**.
* Waited ~3 minutes for `CREATE_COMPLETE`, then allowed ~10 minutes for the CloudWatch Agent on all three instances to initialize and emit initial metric data points.

**3. Exploring CloudWatch Metrics**

* **3.1. View Metrics:**
  * Navigated to **CloudWatch -> Metrics -> Classic metrics** (1h time range).
  * Under `EC2 > Per-Instance Metrics`, filtered for `CPUUtilization` and selected `FCJ-CloudWatch-Instance-A` and `Instance-B`: both lines cycle periodically, with Instance A busier than B.
  * Deselected Instance B, searched for `EBSWriteBytes`, and selected Instance A: both lines move together because the workload writes to disk immediately after its CPU-busy phase.
  * Because the metrics have different units (percent vs bytes), the CPU line appeared flat; in **Graphed metrics**, moved `EBSWriteBytes` to the **right Y-axis** so both metrics became clearly readable.
* **3.2. Search Expressions:**
  * Selecting metrics manually does not scale as instances grow. Used **Graph search** in `CWAgent` (`ImageId, InstanceId, InstanceType`) to graph `mem_used_percent` across all three instances.
  * Updated the search expression to monitor root disk usage:
    ```text
    SEARCH('Namespace="CWAgent" MetricName="disk_used_percent"', 'Average', 300)
    ```
  * Tested free-text search using the keyword `used`:
    ```text
    SEARCH('Namespace="CWAgent" used', 'Average', 300)
    ```
    This dynamically graphs both `mem_used_percent` and `disk_used_percent`, automatically including any newly launched matching instances.
* **3.3. Math Expressions:**
  * Kept expression `e1` from section 3.2, selected **Add math -> Filter -> Top 10 by sum**, generating expression `e2`.
  * Edited `e2` to sort by average value descending and keep the top 3:
    ```text
    SORT(e1, AVG, DESC, 3)
    ```
  * Unchecked `e1` so only `e2` is graphed, displaying the top 3 highest-average series numbered in order.
* **3.4. Dynamic Labels:**
  * Browsed `CWAgent` (`ImageId, InstanceId, InstanceType, exe, process_name`) for `memory_rss` (`procstat` per-process metrics of the CloudWatch agent) and selected **Graph search**.
  * Selected **Add dynamic label -> Properties -> Dim.DimName - dimension value** and updated the Label expression to:
    ```text
    ${PROP('Dim.process_name')} - ${PROP('Dim.InstanceId')} - ${PROP('MetricName')}
    ```
  * Each series in the legend dynamically displayed a concise, human-readable label.

**4. Managing and Querying CloudWatch Logs**

* **4.1. Log Groups, Log Streams, and Retention:**
  * Opened **Logs -> Log Management** and selected `/fcj/cloudwatch-workshop/var/log/messages`.
  * Under **Log streams**, verified one stream per instance named by Instance ID, containing system logs (`systemd`, `amazon-ssm-agent`, etc.) searchable via the filter box (e.g., `ssm`).
  * *Cost optimization:* By default, CloudWatch logs never expire. Opened **Actions -> Edit retention setting** and set retention to **1 week (7 days)**.
* **4.2. Sample Application & CloudWatch Logs Insights:**
  * Connected to `FCJ-CloudWatch-Instance-A` using **SSM Session Manager**.
  * Inspected `/opt/fcj/logger.py`, started it in the background, and verified log output in `/var/log/messages`:
    ```bash
    cat /opt/fcj/logger.py
    nohup python3 /opt/fcj/logger.py > /dev/null 2>&1 &
    ps aux | grep [l]ogger.py
    sudo tail -f /var/log/messages
    ```
    The script emits a syslog entry every 1–4 seconds: mostly `INFO`, some `WARNING`, and roughly 15% `ERROR`.
  * In **Logs -> Logs Insights**, selected `/fcj/cloudwatch-workshop/var/log/messages` and ran a query for the latest 20 `python-app` entries:
    ```sql
    fields @timestamp, @logStream, @message
    | filter @message like /python-app/
    | sort @timestamp desc
    | limit 20
    ```
  * Ran a parsing and aggregation query to count log lines by severity level:
    ```sql
    filter @message like /python-app/
    | parse @message "python-app[*]: * " as pid, level
    | stats count(*) as events by level
    ```
    Switched to the **Visualization** tab and chose **Bar** chart to compare `ERROR`, `WARNING`, and `INFO` counts.
* **4.3. Metric Filters:**
  * On `/fcj/cloudwatch-workshop/var/log/messages`, selected **Actions -> Create metric filter**.
  * Specified the filter pattern:
    ```text
    "python-app" "ERROR"
    ```
  * Tested the pattern against Instance A's log stream to confirm only `python-app` `ERROR` lines matched.
  * Configured metric publication:
    * Filter name: `PythonAppErrors`.
    * Metric namespace: `FCJ/CloudWatchWorkshop`, Metric name: `PythonAppErrorCount`.
    * Metric value: `1`, Default value: `0` (prevents missing data gaps when zero errors occur), Unit: `Count`, Dimensions left empty.
  * *Note:* Metric filters only evaluate log events ingested after creation, not historical logs.

**5. Configuring CloudWatch Alarms and Amazon SNS Notifications**

* Opened **Alarms -> All alarms -> Create alarm** and selected `PythonAppErrorCount` under `FCJ/CloudWatchWorkshop`.
* Configured threshold conditions:
  * Statistic: **Sum**, Period: **1 minute**.
  * Condition: **Static**, **Greater**, Threshold: **5** (triggers when more than 5 errors occur in a single minute).
* Configured notification:
  * On **In alarm**, created SNS topic `FCJ-CloudWatch-Alarm-Topic` with a personal email endpoint.
  * Confirmed the subscription via the `AWS Notification - Subscription Confirmation` email from `no-reply@sns.amazonaws.com` (SNS only delivers alerts to confirmed endpoints).
* Named the alarm `PythonAppErrorAlarm`. After initial `Insufficient data`, it remained `OK` as normal background traffic only generates 2–5 errors/minute.
* **Outage Simulation:**
  * Used SSM Session Manager on Instance A to inject 30 consecutive `ERROR` events:
    ```bash
    for i in $(seq 1 30); do logger -t python-app "ERROR GET /api/orders failed: simulated outage $i"; done; echo done
    ```
  * Within 1–3 minutes, the graph spiked above the threshold, the alarm transitioned `OK -> ALARM`, and Amazon SNS delivered the alert email (`ALARM: "PythonAppErrorAlarm"`). Once error rates dropped back to normal in the next minute, the alarm automatically recovered to `OK`.

**6. Building a CloudWatch Dashboard**

* Selected `PythonAppErrorAlarm` -> **Actions -> Add to dashboard**.
* Created a new dashboard named `FCJ-CloudWatch-Workshop` with a **Line** widget displaying the alarm and threshold.
* Added a second **Line** widget titled `Memory used (%)` using Graph search for `mem_used_percent` across all three EC2 instances.
* Clicked **Save** to persist the dashboard layout (CloudWatch dashboards do not auto-save changes).

**7. Resource Clean-up Order**

* Because the Dashboard, Alarm, and SNS Topic were created manually in the console, deleting the CloudFormation stack alone will not remove them. Cleaned up in order:
  1. **CloudWatch Dashboard:** Deleted `FCJ-CloudWatch-Workshop` under Dashboards.
  2. **CloudWatch Alarm:** Deleted `PythonAppErrorAlarm` under Alarms.
  3. **Amazon SNS:** Deleted topic `FCJ-CloudWatch-Alarm-Topic` (confirmed with `delete me`) and removed any remaining email subscription under Subscriptions.
  4. **CloudFormation Stack:** Deleted stack `FCJ-CloudWatch-Workshop` (~3 minutes), automatically removing the 3 EC2 instances, VPC, Security Group, IAM Role, Log Group, and Metric Filter.
  5. *Metrics note:* Custom metrics (`PythonAppErrorCount`, `CWAgent`) cannot be manually deleted; once data ingestion stops, they expire automatically without incurring charges.


### Week 8 Achievements:

* **Regarding Amazon CloudWatch Architecture:**
  * Mastered how CloudWatch's five pillars—Metrics, CloudWatch Agent, Logs, Alarms, and Dashboards—work together to provide end-to-end observability.
  * Understood how the CloudWatch Agent (`CWAgent`) collects OS-level and per-process telemetry (RAM, Disk, `procstat`) along with system logs that EC2 hypervisors cannot observe by default.

* **Regarding Metrics & Logs Analytics:**
  * Learned how to correlate metrics with different units using a dual Y-axis, and how to use **Search Expressions**, **Math Expressions** (`SORT`), and **Dynamic Labels** for scalable monitoring.
  * Practiced log lifecycle management by configuring a 7-day **Log Retention** policy to control storage expenses.
  * Wrote **CloudWatch Logs Insights** queries (`filter`, `parse`, `stats count`) to extract structured statistics and bar visualizations from unstructured syslog data.

* **Regarding Automated Alerting & Operational Security:**
  * Converted application error logs into real-time metrics via **Metric Filters**, and integrated **CloudWatch Alarms** with **Amazon SNS** to deliver actionable email alerts during simulated outages.
  * Reinforced secure operational practices using **CloudFormation** with least-privilege IAM roles and **SSM Session Manager** access without opening inbound ports or managing SSH keys.
  * Mastered the full cleanup workflow covering both CloudFormation-managed infrastructure and manually created console resources (Dashboard, Alarm, SNS).
