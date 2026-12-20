---
title: "Blog 2"
date: 2026-11-17
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# AUTOMATING EC2 LICENSE MIGRATION FROM AWS MARKETPLACE TO BYOL

> **Analytical Note:** This article focuses on theoretical analysis, AWS architecture, and a source code review of the sample utility `sample-ami-to-byol`. It is not a hands-on implementation guide, does not represent an empirical production deployment, and does not guarantee applicability to all EC2 instance types.  
> **Scope of Analysis:** The migration workflow for Linux EC2 instances from the **License Included (LI)** model to **Bring Your Own License (BYOL)**, based on the AWS Architecture Blog and AWS Samples Python code.  
> **Primary References:**
> * [AWS Architecture Blog – Automating EC2 License Migration from AWS Marketplace to BYOL](https://aws.amazon.com/blogs/migration-and-modernization/automating-ec2-license-migration-from-aws-marketplace-to-byol/)
> * [AWS Samples – sample-ami-to-byol](https://github.com/aws-samples/sample-ami-to-byol)

---

## 1. Theoretical Overview

### 1.1. The Economics of Cloud Licensing Models
When an Amazon EC2 instance is launched from a **License Included (LI)** Amazon Machine Image (AMI) on AWS Marketplace, the software licensing cost is bundled into the hourly instance usage rate. This model enables enterprises to deploy operating systems and software without separately managing procurement, registration, and license activation workflows.

However, for enterprises that already hold long-term software licensing agreements—such as Red Hat Enterprise Linux (RHEL), SUSE Linux Enterprise Server (SLES), or Fortinet products—continuing to use a license-included AMI can result in **double-charging**. The enterprise pays the vendor under its existing contract while simultaneously paying the bundled license surcharge embedded in EC2 hourly pricing.

In such cases, the **Bring Your Own License (BYOL)** model is a compelling cost-optimization option. The enterprise applies licenses it already owns or purchases directly from the vendor, while AWS provides the underlying compute and storage infrastructure.

Architecturally, two migration approaches should be distinguished:
* **License Type Conversion:** AWS License Manager supports converting the license type for certain eligible operating systems and subscriptions without redeploying the workload.
* **Instance Migration:** Replacing the existing EC2 instance with a new instance while preserving its EBS volumes, ENIs, and required configurations.

This article focuses on the second approach, implemented in the `sample-ami-to-byol` sample tool. It is an **instance replacement** approach, rather than an in-place modification of the license attribute on a running virtual machine.

Note that AWS License Manager currently supports several conversion scenarios such as Ubuntu LTS, RHEL, and RHEL for SAP. Availability depends on OS version, subscription, license type, and eligibility requirements. Therefore, one should not assume that every Marketplace AMI requires or must be migrated via instance replacement.

```text
License Included (LI) Cost Model:
  Hourly Cost = [EC2 Resource Usage Fee] + [Bundled AWS Marketplace License Fee]

Bring Your Own License (BYOL) Cost Model:
  Hourly Cost = [EC2 Resource Usage Fee] + [External Vendor License Cost]
```

Migration yields economic benefits only when total post-migration cost is lower than the current model and the enterprise meets all software licensing terms.

### 1.2. Objectives and Scope of Analysis
* **Objectives:**
  1. Analyze the differences between License Included and Bring Your Own License models on AWS.
  2. Decompose EC2 instance architecture to identify resource components that must be preserved during instance replacement.
  3. Analyze the Finite-State Machine model, execution ordering, and EC2 APIs used in `sample-ami-to-byol`.
  4. Evaluate risks related to data, networking, IAM, service downtime, and recovery capabilities.
  5. Formulate an economic evaluation framework based on Total Cost of Ownership (TCO).
* **Scope:**
  * Focuses on Linux EC2 instances launched from License Included AMIs on AWS Marketplace.
  * Operating systems discussed include RHEL, SLES, Fortinet, and other compatible Linux distributions.
  * Architectural and source-code analysis of the Python sample tool `sample-ami-to-byol`.
  * Windows migration workflows are out of scope.
  * No live deployment or empirical benchmarking is performed in an actual AWS environment.
  * Cost savings of **15–40%** and migration durations of **15–20 minutes** cited in AWS documentation are reference benchmarks published by AWS, not performance guarantees for every environment.

---

## 2. Architectural Foundations

### 2.1. Technical Nature of an AMI
An Amazon Machine Image (AMI) is a system template used to launch EC2 instances. An AMI contains the configuration metadata required to provision a new execution environment, including:
* **Operating System:** The OS, kernel, and system components packaged within EBS snapshots.
* **Block Device Mapping:** Storage device mappings defining which EBS volumes are created or attached at launch.
* **Architecture:** Supported processor architecture, such as `x86_64` or `ARM64`.
* **Boot Mode:** OS boot mode, such as Legacy BIOS or UEFI.
* **Virtualization Type:** Virtualization type supported by the AMI.
* **Billing Products / Product Codes:** Product metadata tied to billing and licensing models, particularly for AMIs distributed via AWS Marketplace.

It is important to distinguish **AMI metadata** from **EBS snapshots**. The AMI stores image definitions and device mappings, while snapshots hold the actual data of the EBS volumes.

During instance replacement, the target AMI and the preserved root volume must be compatible in terms of OS, architecture, and boot configuration. Key factors to verify include:
* **CPU Architecture:** `x86_64` and `ARM64` cannot be treated as directly interchangeable platforms.
* **Boot Mode:** Ensure the OS can boot under the corresponding BIOS or UEFI mode.
* **Root Device Mapping:** Preserve the root device mapping and partition attributes.
* **Storage Drivers:** The OS must include storage drivers compatible with the target EC2 platform.
* **Network Drivers:** Verify network drivers and ENI recognition on the new instance type.
* **Virtualization Compatibility:** Check kernel and driver compatibility when moving between legacy Xen and Nitro infrastructure generations.

Thus, two AMIs sharing the same Linux distribution name are not guaranteed to be fully compatible. Boot and runtime behavior depend on the combination of AMI, OS, kernel, drivers, and EC2 instance type.

### 2.2. Comparison: License Included vs. BYOL

| Criteria | License Included (LI) | Bring Your Own License (BYOL) |
| :--- | :--- | :--- |
| **License Source** | License bundled in the AWS Marketplace product | License owned or purchased separately by the enterprise from the Vendor |
| **Billing Mechanism** | License fee included in hourly usage rate or product terms | Billed per Vendor contract, subscription, or licensing model |
| **License Management** | Coordinated by AWS Marketplace and Vendor per product model | Enterprise is responsible for subscription management and compliance |
| **License Activation** | Depends on Marketplace product integration | May require subscription registration, activation, or connection to Vendor license servers |
| **Legal Conditions** | Subject to AWS Marketplace product terms | Requires valid cloud deployment rights under Vendor contracts |
| **Compliance Liability** | Governed by AWS Marketplace and Vendor product terms | Enterprise must track usage scope, license counts, and contractual terms |

> **Core Principle:** Using an AMI labeled BYOL or carrying no AWS license surcharge does not automatically grant the legal right to run the software. Usage rights must be established through valid contracts and licensing terms with the software vendor.

---

## 3. Decoupled Resource Architecture of an EC2 Instance

In AWS cloud architecture, an EC2 instance is not a monolithic virtual machine, but a composite of independently manageable resources.

The general architectural model can be expressed as:

```text
EC2 Instance = Compute ⊕ EBS Storage ⊕ ENI Network ⊕ IAM Identity
```

![Figure 1: Decoupled resource architecture of an EC2 Instance](/images/blog2/architecture.png)
*Figure 1: Decoupled resource architecture of an EC2 Instance.*

### 3.1. Resource Layers

* **Compute Layer:**
  Includes CPU, RAM, and instance attributes such as Instance Type, Availability Zone, Placement Group, and Metadata Options. This layer is directly bound to the EC2 instance lifecycle. When the instance is terminated, compute resources are released and a replacement instance receives a new `Instance ID`.

* **Storage Layer (EBS Volumes):**
  Amazon Elastic Block Store provides persistent block storage housing the OS, configuration, and application data:
  * **Root volume:** holds the operating system and boot configuration.
  * **Data volumes:** hold application data, databases, or business files.

  Each volume carries attributes such as Volume ID, size, volume type, Availability Zone, attachment state, and `DeleteOnTermination`.

* **Network Layer (ENI Network):**
  Elastic Network Interfaces (ENIs) provide network connectivity for an EC2 instance. An ENI can hold:
  * Primary Private IPv4 Address.
  * Secondary Private IPv4 Addresses.
  * Elastic IP Association.
  * MAC Address.
  * Security Groups.
  * Subnet and VPC.
  * Device Index defining its attachment slot on the instance.

  It is critical to distinguish **Primary ENI** from **Secondary ENIs**. AWS does not allow detaching the Primary ENI from an instance in the normal way, whereas Secondary ENIs can be detached and reattached to another compatible instance.

* **Identity Layer (IAM Instance Profile):**
  An IAM Instance Profile binds an IAM Role to an EC2 instance, allowing applications on the VM to access AWS services via granted permissions. During replacement, the exact IAM Instance Profile must be recorded and reattached to maintain application access.

### 3.2. Role of Each Component During Migration

| Component | Role in Migration | Governance Checkpoints |
| :--- | :--- | :--- |
| **Source Instance** | VM running the paid Marketplace AMI | Validate Instance ID, state, instance type, and eligibility |
| **AMI Backup** | Recovery fallback baseline | Must reach `available` state; verify associated snapshots succeed |
| **Root EBS Volume** | Stores OS and boot configuration | Record Volume ID, device name, and original attributes |
| **Data EBS Volumes** | Stores application data and databases | Preserve data, device mapping, and attachment order |
| **Primary ENI** | Maintains primary network identity | Preserve `DeleteOnTermination` setting and reuse after source termination |
| **Secondary ENIs** | Provides additional network interfaces | Record `Device Index`, IPs, Security Groups, and detach before termination |
| **IAM Profile** | Maintains AWS access permissions | Record exact IAM Instance Profile ARN |
| **Replacement Launch AMI** | Creates the new EC2 environment to receive preserved resources | Must be compatible with architecture, instance config, and root volume swap |

---

## 4. Technical Prerequisites

Before executing migration, the system must satisfy preconditions to minimize failures during resource detachment and reattachment.

### 4.1. Source Instance State
For the workflow analyzed from the AWS Blog and `src/script.py`, the source instance must be in the stopped state:

```text
State = stopped
```

This is a workflow/target-configuration check before detaching volumes, not a general limitation of the `CreateImage` API (note that some variants or updates of `sample-ami-to-byol` may check for `running` initially and stop the instance during execution).

Per EC2 documentation, `CreateImage` supports creating an AMI from either a `running` or `stopped` instance. When `running`, EC2 may reboot the instance before taking snapshots to flush cached writes to disk. With `NoReboot=true`, snapshots only guarantee *crash consistency* and may miss unflushed data. Thus, the tool's operational requirement should be distinguished from the underlying AWS API capability.

### 4.2. Not Directly Applicable to Spot Instances
The sample tool rejects Spot Instances. Spot Instances are subject to AWS capacity reclamation, which increases interruption risk and is unsuitable for a replacement workflow requiring strict resource lifecycle control.

### 4.3. AMI and OS Compatibility Conditions
The replacement instance must be compatible with the OS and preserved resources. Key parameters to verify:
* **CPU Architecture:** `x86_64` or `ARM64`.
* **Boot Mode:** BIOS or UEFI.
* **Instance Type** and ENI support.
* **Kernel** and storage drivers.
* **Network configuration** and block devices.
* **Compatibility** between the original OS and the new EC2 environment.

Specifically, because the sample tool uses a root-volume swap approach, the initial launch AMI only serves to provision the replacement instance. Its temporary root volume is then replaced by the original root volume. Therefore, compatibility of the original OS with the new instance remains decisive.

### 4.4. IAM Execution Permissions
The orchestration tool requires access across EC2, EBS, ENI, and IAM resources. Key permission groups include:

| Permission Group | Representative AWS API / IAM Actions | Purpose |
| :--- | :--- | :--- |
| **Read EC2 Info** | `DescribeInstances`, `DescribeInstanceAttribute` | Retrieve source instance configuration |
| **Read EBS Info** | `DescribeVolumes`, `DescribeSnapshots` | Inspect volumes and snapshots |
| **Read ENI Info** | `DescribeNetworkInterfaces` | Collect network interface metadata |
| **Create Backup** | `CreateImage` | Create fallback AMI |
| **Protect EBS** | `ModifyInstanceAttribute`, `DetachVolume` | Update `DeleteOnTermination` and detach volumes |
| **Protect ENI** | `ModifyNetworkInterfaceAttribute`, `DetachNetworkInterface` | Update attributes and detach Secondary ENIs |
| **Replace Instance** | `TerminateInstances`, `RunInstances` | Terminate source instance and launch replacement |
| **Restore EBS** | `AttachVolume`, `DeleteVolume` | Attach original volumes and delete temporary volume |
| **Restore ENI** | `AttachNetworkInterface` | Reattach Secondary ENIs |
| **Restore IAM** | `AssociateIamInstanceProfile`, `DisassociateIamInstanceProfile` | Detach and reattach Instance Profile |
| **Pass IAM Role** | `iam:PassRole` | Allow EC2 to assume the specified IAM Role |
| **Control Instance State** | `StartInstances`, `StopInstances` | Manage replacement instance state |
| **Query AMI** | `ssm:GetParameter` | Retrieve Amazon Linux AMI ID from SSM Parameter Store |

The actual permission set must be cross-checked against the source code version and IAM policy provided in the repository. Deployment should follow **Least Privilege**, scoping permissions by Region and required resources rather than granting broad administrative access.

---

## 5. State Machine Model and Orchestration Flow

### 5.1. Migration Workflow State Model
From a software architecture perspective, `sample-ami-to-byol` operates as a Finite-State Machine (FSM), where each stage corresponds to a set of operations on AWS resources.

The workflow includes a critical destructive milestone: **terminating the source instance**. Once executed, the original instance cannot be restarted under its original `Instance ID`; recovery must rely on the backup AMI and preserved resources.

![Figure 2: Automation tool migration flow diagram](/images/blog2/migration-flow-en.png)
*Figure 2: Automation tool migration flow diagram.*

The overall workflow can be divided into eight main stages:
1. Validate input preconditions.
2. Create backup AMI.
3. Protect EBS and ENI resources.
4. Detach EBS volumes and Secondary ENIs.
5. Terminate the source instance.
6. Launch the replacement instance.
7. Swap the root volume and reattach volumes, networking, and IAM.
8. Start, verify, and generate a report.

This is a high-level architectural model. In the actual source code, several stages are broken into smaller checkpoints to track progress and support resumption if interrupted.

### 5.2. Orchestration Phases and Associated AWS EC2 APIs

| Phase | Technical Operations | Associated APIs | Objective |
| :--- | :--- | :--- | :--- |
| **1. Validation** | Read metadata, verify Marketplace AMI, state, Spot status, and eligibility | `DescribeInstances`, `DescribeImages`, `DescribeVolumes`, `DescribeNetworkInterfaces` | Prevent execution on ineligible instances |
| **2. Backup** | Create AMI of source instance and wait for snapshots | `CreateImage`, `DescribeImages` | Establish recovery baseline before modifying resources |
| **3. Resource Protection** | Disable `DeleteOnTermination` for ENI and EBS; handle termination protection | `ModifyInstanceAttribute`, `ModifyNetworkInterfaceAttribute` | Prevent resources from being deleted with source instance |
| **4. Detach Resources** | Detach all EBS volumes and only Secondary ENIs | `DetachVolume`, `DetachNetworkInterface` | Isolate resources for reuse |
| **5. Terminate Source** | Terminate source instance to release Primary ENI | `TerminateInstances` | Decommission legacy compute resource |
| **6. Launch New Instance** | Launch instance using standard Amazon Linux 2 AMI with preserved network config (including Primary ENI) and placement | `RunInstances`, `DescribeInstances` | Provision replacement environment |
| **7. Swap & Reattach** | Stop new instance, detach & delete temporary root volume, attach original root & data volumes, reattach Secondary ENIs, restore IAM | `StopInstances`, `DetachVolume`, `DeleteVolume`, `AttachVolume`, `AttachNetworkInterface`, `AssociateIamInstanceProfile` | Restore storage, additional networking, and permissions |
| **8. Finalize & Audit** | Restore `DeleteOnTermination`, start instance, and compare configurations | `ModifyInstanceAttribute`, `ModifyNetworkInterfaceAttribute`, `StartInstances`, `DescribeInstances` | Verify post-migration state |

**Key implementation detail in the tool:**
The tool does not simply launch an instance from a BYOL AMI and attach data volumes. Instead, it implements a **root volume replacement** mechanism:
1. Launch a new instance from a standard Amazon Linux 2 AMI (attaching the original Primary ENI).
2. Stop the new instance once it reaches running state.
3. Detach the temporary root EBS volume created by the Amazon Linux 2 AMI.
4. Delete the temporary volume.
5. Attach the original root volume from the Marketplace instance.
6. Reattach data volumes and Secondary ENIs according to the original mapping.
7. Restore the IAM Instance Profile.
8. Start the new instance with the original root volume.

This mechanism allows the tool to reuse the source OS environment and data inside a new instance with different launch metadata.

> **Important Architectural Note:** Removing AMI lineage when launching the new instance does not automatically activate or grant BYOL entitlement for the OS; the enterprise must still register/activate licenses per Vendor requirements. Additionally, if the original EBS root volume still carries an **AWS Marketplace Product Code**, product code inheritance or `AttachVolume` eligibility depends on the specific Marketplace product—which is why this workflow is not universally guaranteed for every Marketplace AMI.

---

## 6. Critical Ordering Constraints

The migration workflow has tightly coupled dependencies. Executing steps out of order can cause data loss or prevent restoring the original configuration.

### 6.1. EBS `DeleteOnTermination` Constraint
The `DeleteOnTermination` attribute determines whether an EBS volume is deleted when its EC2 instance is terminated. For root EBS volumes, the default is typically:

```text
DeleteOnTermination = true
```

If the instance is terminated while this flag remains enabled, the root volume is deleted along with the instance, destroying the OS, configuration, and data.

Therefore, the tool must:
1. Query the full Block Device Mapping.
2. Record each volume's `DeleteOnTermination` attribute.
3. Set `DeleteOnTermination` to `false` before terminating the source instance.
4. Detach and preserve the volumes.
5. Reattach the volumes to the replacement instance.
6. Restore each volume's `DeleteOnTermination` setting to its original value.

Note that data volume defaults do not always match the root volume; actual values depend on how and when volumes were attached. Reading the initial configuration is essential rather than assuming uniform settings.

### 6.2. Primary ENI vs. Secondary ENI Constraint
This is one of the most critical constraints in the migration workflow.

AWS **does not allow detaching a Primary ENI** from an instance in the normal manner (`DetachNetworkInterface` fails for `device-index: 0`). In contrast, Secondary ENIs can be detached and reattached to another compatible instance.

Accordingly, network preservation must follow these rules:
* **For the Primary ENI:**
  1. Record the Network Interface ID.
  2. Preserve it by setting `DeleteOnTermination` to `false` via `ModifyNetworkInterfaceAttribute`.
  3. Do not attempt to detach it directly while the source instance exists.
  4. Terminate the source instance to release the Primary ENI.
  5. Reuse the Primary ENI on the new instance directly during `RunInstances` at `DeviceIndex = 0`.
* **For Secondary ENIs:**
  1. Record all Network Interface metadata.
  2. Record `DeviceIndex`, Private IP, Elastic IP, and Security Groups.
  3. Detach before terminating the source instance.
  4. Reattach to the new instance in the exact device order and index.

Thus, ENI detachment cannot be applied uniformly to Primary and Secondary ENIs.

### 6.3. Availability Zone (AZ) Constraint
EBS volumes and ENIs are scoped to a single Availability Zone:
* An EBS volume can only attach to an EC2 instance in the same AZ.
* An ENI belongs to a specific subnet and can only attach to an instance in the same AZ.

Therefore, the replacement instance must be launched in the exact same AZ as the preserved resources, within a compatible VPC, and on an instance type supporting the required number of network interfaces. Otherwise, `AttachVolume` and `AttachNetworkInterface` will fail.

### 6.4. Instance ID Immutability Constraint
After terminating the source instance and launching a replacement, the system receives a completely new `Instance ID`. External constructs referencing the old `Instance ID` include:
* CloudWatch Alarms.
* AWS Systems Manager Associations.
* Load Balancer Target Groups and integrations.
* AWS Backup Plans or explicit resource selections.
* Automation scripts and internal monitoring tools.

Even though EBS volumes, ENIs, and configurations are preserved, teams must audit and update external services referencing the old `Instance ID`.

### 6.5. Root Volume Swap Ordering Constraint
The root volume created by the Amazon Linux 2 AMI is purely temporary for bootstrapping the new instance. Before attaching the original root volume, the tool must stop the replacement instance so detach/attach operations occur in a valid state.

```text
RunInstances (with Primary ENI at DeviceIndex = 0)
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

Executing these steps out of order can cause root device attachment failures, device mapping conflicts, or boot failures.

---

## 7. Post-Migration Verification Framework (7 Tiers of Verification)

Post-migration verification should not stop at confirming EC2 state is `running`. An instance can boot successfully while applications fail due to OS, networking, IAM, or subscription issues. This article proposes a seven-tier architectural verification model:

```text
[Tier 1: EC2 Platform]        └── Instance State, Status Checks, Instance Type
[Tier 2: Operating System]    └── Boot Mode, Kernel Version, Root Filesystem
[Tier 3: EBS Storage]         └── Volume ID, Block Device Mapping, UUID, Mount Point
[Tier 4: Network & Security]  └── ENI, Device Index, Private IP, Elastic IP, Security Groups
[Tier 5: IAM Identity]        └── IAM Instance Profile, IAM Role, AWS API Permissions
[Tier 6: Application Layer]   └── Application Daemons, Network Sockets, Database Consistency
[Tier 7: Licensing]           └── Subscription Status, License Activation, Vendor Compliance
```

### 7.1. EC2 Platform Tier
* New `Instance ID` is created successfully.
* Instance state is `running`.
* EC2 System Status Check and Instance Status Check pass (`2/2`).
* Instance Type matches original configuration.
* Placement and Metadata Options are preserved as required.

### 7.2. Operating System Tier
* OS boots cleanly.
* Kernel Version is appropriate.
* Root Filesystem mounts properly.
* No bootloader or driver errors occur.
* Core OS services operate normally.

### 7.3. EBS Storage Tier
* Original root volume is attached to the new instance.
* Data volumes are attached at the correct device names.
* Volume sizes and types match expectations.
* UUIDs and filesystems are recognized accurately.
* Mount points are restored.
* `DeleteOnTermination` matches the original configuration.

### 7.4. Network & Security Tier
* Primary ENI is reused.
* Secondary ENIs are reattached at the exact `DeviceIndex`.
* Private IPs and Elastic IPs are preserved per design.
* Security Groups are maintained.
* Route Tables, Subnets, and VPC are correct.
* Internal and external network connectivity functions normally.

### 7.5. IAM Identity Tier
* IAM Instance Profile is reattached.
* IAM Role matches original configuration.
* Instance can access authorized AWS services.
* No `AccessDenied` errors due to missing or misconfigured permissions.

### 7.6. Application Layer Tier
* Daemons and application services are running.
* Required service ports are listening.
* Database and external integrations succeed.
* Application data is consistent.
* Core business functions operate normally.

### 7.7. Licensing Tier
This tier is especially critical for LI-to-BYOL migrations:
* OS recognizes the valid subscription.
* License activation succeeds.
* Vendor license management systems validate the entitlement.
* Core/socket counts or usage scope stay within licensed limits.
* No unexpected Marketplace license surcharges appear.
* Software usage terms in AWS are satisfied.

> **Note:** The 7-tier model is a proposed architectural verification framework in this article, not a set of checks automatically executed by the sample tool.

---

## 8. Risk Management and Cost Analysis (TCO)

### 8.1. Service Downtime Model (Downtime Equation)
During migration, the source instance must be stopped and terminated before the replacement instance can assume the preserved resources. Thus, preserving ENIs, IPs, and EBS volumes does not mean zero application downtime.

Theoretical downtime can be modeled as:

```text
T_downtime = T_backup + T_orchestration + T_boot + T_activation + T_verification
```

Where:
* `T_backup`: Time to create the AMI and complete required snapshots.
* `T_orchestration`: Time to orchestrate, detach, and reattach resources.
* `T_boot`: Time to launch and boot the replacement instance.
* `T_activation`: Time to register and activate the BYOL license.
* `T_verification`: Time to verify OS, networking, and application health.

Actual duration depends on volume count, data size, snapshot speed, instance type, network setup, and subscription activation requirements. Per the AWS Blog, migration typically takes around **15–20 minutes** depending on attached volume count and size. This is a reference figure, not an SLA or downtime guarantee.

Two concepts must be distinguished:
* **Network Identity Preservation:** Preserving network identity, such as Primary ENI and Private IP.
* **Application Availability:** Ensuring the application continues serving users.

Preserving network identity does not automatically ensure service continuity. Workloads requiring near-zero downtime need redundancy, Load Balancers, replication, or parallel deployment architectures.

### 8.2. Risk Analysis and Mitigation Controls

| Risk Category | Root Cause | Mitigation Control |
| :--- | :--- | :--- |
| **EBS Data Loss** | Terminating instance while `DeleteOnTermination` is still enabled | Create backup AMI, record mappings, and verify attributes before termination |
| **Network Loss** | Failing to preserve Primary ENI or misattaching Secondary ENIs | Record ENIs, `DeviceIndex`, and protect attributes before termination |
| **Boot Failure** | Incompatible boot mode, kernel, or drivers | Verify AMI, OS, CPU architecture, and driver compatibility |
| **Volume Attach Failure** | New instance in wrong AZ or invalid mapping | Ensure identical AZ and validate Block Device Mapping |
| **Lost AWS Access** | Failing to restore IAM Instance Profile | Record ARN and verify permissions pre- and post-migration |
| **License Activation Failure** | Invalid BYOL subscription or Vendor misconfiguration | Verify license entitlement and prepare activation workflow |
| **Broken Monitoring Links** | `Instance ID` changes | Update CloudWatch, monitoring, backup plans, and automation |
| **Interrupted Migration** | API errors, network loss, or mid-checkpoint failure | Use checkpoints, logging, and AMI backup |

### 8.3. Recovery Capabilities and Rollback Strategy
The sample tool creates an AMI backup prior to making changes. Additionally, the code uses checkpoints to persist migration progress, instance metadata, volumes, and configurations for resumption after interruption. Checkpoints support resuming the workflow, **not automatic rollback** in every scenario.

Three concepts should be distinguished:

| Component | Role |
| :--- | :--- |
| **AMI Backup** | Fallback baseline to recreate the instance from its pre-migration state |
| **Checkpoint** | Tracks workflow state and supports resuming execution |
| **Rollback** | Restores the workload to its pre-migration operational state |

If the replacement instance fails to operate, recovery steps may include:
1. Identify the migration stage where failure occurred.
2. Inspect the current state of EBS volumes and ENIs.
3. Determine which resources were detached or reattached.
4. Use the AMI backup to launch a recovery instance if needed.
5. Restore network, IAM, and dependent resource configurations.
6. Verify data integrity and application availability.

AWS also notes that resuming after interruption is supported but not guaranteed in all situations. For critical workloads, enterprises should not rely solely on the tool's AMI backup, but maintain independent backups and a tested recovery plan.

### 8.4. Cloud Economics Model
The economic viability of migrating from LI to BYOL should be evaluated via the net difference in Total Cost of Ownership (TCO) over an evaluation period:

```text
Δ_TCO = (C_EC2_LI - C_EC2_BYOL) - (C_Vendor_License + C_Storage_Backup + C_Migration + C_Downtime_Impact)
```

Where:
* `C_EC2_LI`: Total EC2 cost under the License Included model over the period.
* `C_EC2_BYOL`: Total EC2 cost after migrating to BYOL over the period.
* `C_Vendor_License`: Cost to purchase, renew, and maintain Vendor licenses over the period.
* `C_Storage_Backup`: Incremental snapshot and backup storage costs.
* `C_Migration`: Engineering, tooling, and operational migration costs.
* `C_Downtime_Impact`: Opportunity cost or business impact from service downtime.

* If `Δ_TCO > 0`, the BYOL option is cost-advantageous over the evaluated period.
* Conversely, if `Δ_TCO <= 0`, migration may not deliver the expected financial return.

Note that this is a generalized TCO model. In practice, enterprises must also factor in Vendor technical support, Dedicated Host requirements, core/socket licensing rules, audit costs, and license administration overhead.

AWS notes that EC2 savings of **15–40%** can be achieved in certain BYOL migration scenarios. However, actual savings depend on instance configuration, Marketplace product pricing, and each enterprise's specific vendor licensing terms.

---

## 9. Conclusion

Migrating EC2 instances from AWS Marketplace License Included AMIs to BYOL is a cost-optimization challenge combined with cloud resource reconfiguration. Fundamentally, migration is not merely swapping an AMI—it requires precise coordination across independent resource layers: **Compute**, **EBS Storage**, **ENI Network**, and **IAM Identity**.

From analyzing the architecture and source code of `sample-ami-to-byol`, five factors determine solution correctness:
1. **Understand licensing models:** Distinguish License Included, BYOL, and AWS License Manager's License Type Conversion to choose the right method.
2. **Preserve resources:** Record and protect EBS volumes, Primary ENI, Secondary ENIs, IP addresses, and IAM Instance Profile before terminating the source instance.
3. **Follow orchestration order:** Pay close attention to `DeleteOnTermination`, Availability Zone affinity, detach/attach ordering, and the root volume replacement sequence.
4. **Verify post-migration:** Validate thoroughly across EC2 status, OS, storage, networking, IAM, applications, and licensing.
5. **Manage risk and economics:** Maintain independent backups, establish a recovery plan, and evaluate TCO before deciding to migrate.

Automation reduces manual effort and orchestration errors. However, tooling does not replace an enterprise's responsibility to verify license entitlements, assess compatibility, and ensure workload resilience. An LI-to-BYOL migration is truly effective only when it satisfies three requirements simultaneously: **technical correctness**, **licensing validity**, and **long-term economic efficiency**.

---

## 10. References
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
* **AWS Study Group Post:** [Link](https://www.facebook.com/share/p/18piVmomzH/)
