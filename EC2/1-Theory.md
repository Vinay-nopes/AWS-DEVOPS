# 🖥️ Amazon EC2 — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 06 & Day 07

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![EC2](https://img.shields.io/badge/EC2-Compute-FF9900?style=for-the-badge) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Launch and secure EC2 instances, deploy a small Nginx website with IAM role credentials, understand EBS backups and AMIs, and manage instances securely with Session Manager.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Amazon Elastic Compute Cloud (EC2) |
| Days | 06 — Launching, bootstrapping and connectivity; 07 — Storage, snapshots and secure administration |
| AWS Region | `ap-southeast-2` (Sydney) |
| Architecture | EC2 web server in our custom VPC public subnet; EBS recovery and SSM administration |
| Priority | MUST STUDY |
| Core deliverables | Nginx website with instance role; snapshot restore; AMI; SSM access without inbound SSH |
| Cost rule | Compute, EBS, snapshots, AMI storage, public IPv4 and some management/network resources can be charged |

> [!CAUTION]
> **Theory only.** Do not launch instances, allocate IP addresses, create volumes or snapshots just to read this file. Execution evidence and cleanup belong in `EC2/2-Practical.md` after labs are actually performed. Verify current AWS Free Tier eligibility and billing rather than assuming `t3.micro` or `t2.micro` is free.

<a id="contents"></a>
## 📑 Contents

| # | Day 06 | # | Day 07 |
|---|---|---|---|
| 01 | [What is EC2?](#topic-01) | 12 | [EBS and instance store](#topic-12) |
| 02 | [Instance families and sizes](#topic-02) | 13 | [EBS volume types](#topic-13) |
| 03 | [EC2 purchase options](#topic-03) | 14 | [Volumes, partitions and mounting](#topic-14) |
| 04 | [AMI and launch configuration](#topic-04) | 15 | [EBS encryption](#topic-15) |
| 05 | [EC2 in a VPC and security groups](#topic-05) | 16 | [Snapshots and recovery](#topic-16) |
| 06 | [Key pairs and SSH](#topic-06) | 17 | [AMI vs snapshot](#topic-17) |
| 07 | [User data and bootstrapping](#topic-07) | 18 | [Session Manager (SSM)](#topic-18) |
| 08 | [IAM roles and instance profiles](#topic-08) | 19 | [Elastic IP vs public IP](#topic-19) |
| 09 | [IMDSv2 metadata](#topic-09) | 20 | [Cost, lifecycle and cleanup](#topic-20) |
| 10 | [Instance states and billing](#topic-10) | 21 | [Best practices and troubleshooting](#topic-21) |
| 11 | [Nginx website architecture](#topic-11) | 22 | [Revision and lab mapping](#topic-22) |

---

# 📗 Day 06 — EC2 Part 1: Launching and Connecting

<a id="topic-01"></a>
## 01 — Introduction to Amazon EC2

### 📌 What is EC2?
Amazon Elastic Compute Cloud (EC2) provides **virtual servers (instances)** in AWS. We choose their operating system, CPU/memory configuration, network, storage and access permissions.

### 📌 Why use EC2?
EC2 is useful when an application needs control over the server environment: install packages, run Nginx, deploy APIs or execute scheduled workloads.

```mermaid
flowchart TD
 A[User browser] --> B[Internet Gateway]
 B --> C[EC2 web server in public subnet]
 C --> D[Nginx serves HTML]
 C -. IAM role credentials .-> E[Amazon S3]
```

### 🌍 Real-world use case
A small company hosts its website on a Linux EC2 instance and stores reports in S3 using a role instead of embedded AWS access keys.

### 💡 Analogy
EC2 is a rented computer in an AWS data center: AWS manages the underlying infrastructure; you manage the guest operating system and application.

> **Remember:** EC2 is **Infrastructure as a Service (IaaS)**. You are responsible for your OS configuration, patches and applications.

[↑ Back to contents](#contents)

---
<a id="topic-02"></a>
## 02 — EC2 Instance Families and Sizes

### 📌 What is an instance type?
An instance type determines **CPU, RAM, networking and hardware capabilities**. Example: `t3.micro` → family `t3`, size `micro`.

| Family | Optimized for | Example workload |
|---|---|---|
| `t3` / `t4g` | Burstable general-purpose CPU | Small websites and development |
| `m5` / `m6i` | Balanced CPU and memory | Application servers |
| `c5` / `c6i` | Compute intensive | Video processing and batch compute |
| `r5` / `r6i` | Memory intensive | In-memory data processing |
| Graviton variants (`t4g`, `m7g`, `c7g`) | AWS Arm-based processors | Arm-compatible applications |

### 📌 Burstable vs steady CPU
T-family instances generally use **CPU credits** to handle occasional bursts; sustained high CPU may use credits or produce additional charges in unlimited mode. M/C/R families fit more predictable compute or memory needs.

### 📌 Graviton vs x86
Graviton processors use **Arm architecture**. Check that the AMI, packages and container images support Arm64. `t3.micro` is x86-based; `t4g.micro` is Arm-based.

> **Remember:** Bigger sizes provide more resources but usually cost more. Confirm region availability and the compatible AMI architecture before launch.

[↑ Back to contents](#contents)

---
<a id="topic-03"></a>
## 03 — EC2 Purchasing Options

| Option | Meaning | Best fit |
|---|---|---|
| On-Demand | Pay for use without long-term compute commitment | Learning, unpredictable workloads |
| Spot | Uses spare EC2 capacity at a discount; can be interrupted | Fault-tolerant batch tasks |
| Savings Plans | Commit to a consistent amount of eligible compute spend per hour for 1 or 3 years | Predictable long-term usage |
| Reserved Instances | Term-based pricing benefit for matching eligible EC2 usage; some types offer capacity reservation | Established instance needs |
| Dedicated Hosts / Instances | Dedicated underlying host or hardware isolation options | Compliance or special licensing |

### 🌍 Example
Run a lab web server On-Demand for an hour and terminate it afterwards. A nightly, retryable processing job might use Spot instead.

> **Remember:** Spot can be interrupted; Savings Plans are **billing commitments**, not a new virtual-server type. Detailed purchase optimization is deferred.

[↑ Back to contents](#contents)

---
<a id="topic-04"></a>
## 04 — Amazon Machine Image (AMI) and Launch Settings

### 📌 What is an AMI?
An **Amazon Machine Image** is a template containing OS and software configuration plus mappings for the instance's launch-time block devices.

### 📌 Main items chosen at launch
1. **AMI:** Amazon Linux 2023, Ubuntu, or another compatible image.
2. **Instance type:** CPU/memory and architecture.
3. **Key pair:** Optional for SSH; can omit if Session Manager is ready.
4. **VPC/subnet:** Determines private addressing and placement in an AZ.
5. **Security group:** Network traffic rules.
6. **Storage:** Usually an EBS root volume.
7. **IAM instance profile:** Workload's AWS permissions.
8. **User data:** First-boot initialization script.
9. **Metadata options:** Prefer IMDSv2 required.

### 🌍 Example
Our lab intends to launch Amazon Linux 2023, choose an eligible small x86 instance such as `t3.micro`, and place it inside `aws30-public-a`.

> **Remember:** An AMI is a **launch template**, not a running machine. AMI and instance architecture must match.

[↑ Back to contents](#contents)

---
<a id="topic-05"></a>
## 05 — EC2 Networking and Security Groups

### 📌 Public EC2 prerequisites
For an IPv4 website to be reachable on the internet:
- The instance must be in a subnet whose route table points `0.0.0.0/0` to an attached **Internet Gateway**.
- It needs a **public IPv4 address** or Elastic IP.
- The instance's **security group** and subnet NACL must permit the traffic.
- Nginx must actually be running and listening on TCP port **80**.

| SG rule | Lab setting | Reason |
|---|---|---|
| Inbound TCP 80 | `0.0.0.0/0` only during HTTP demo | Browser access |
| Inbound TCP 22 | **Your trusted IP/32 only**, if using SSH | Limit admin access |
| Outbound traffic | Necessary update/S3/SSM paths | Application and AWS service access |

### 📌 Security group vs IAM role
A **security group** controls network traffic to/from the instance ENI; an **IAM role** controls permissions for AWS API operations from the instance.

### 💡 Analogy
Security group = which doors visitors may enter. IAM role = what the employee may do once inside.

> **Remember:** Public subnet alone does not make an EC2 instance internet-accessible; routing, addressing, firewalls and the application must all work.

[↑ Back to contents](#contents)

---
<a id="topic-06"></a>
## 06 — EC2 Key Pairs and SSH Access

### 📌 What is a key pair?
An EC2 key pair consists of a **public key** associated with the instance and a matching **private key** kept securely by the administrator. SSH uses it to authenticate a login.

```mermaid
flowchart LR
 A[Administrator: private key] --> B[SSH over TCP 22]
 B --> C[EC2: authorized public key]
 C --> D[Linux shell]
```

### 📌 Important facts
- A downloaded `.pem` file is a **secret**; never commit it to GitHub.
- Amazon Linux typically uses the `ec2-user` SSH username; Ubuntu typically uses `ubuntu`.
- SSH requires both network reachability and a permitted inbound TCP 22 rule.
- Limit SSH source to your own IP, not `0.0.0.0/0`.
- Session Manager can remove the need for an SSH key and inbound port 22.

> **Remember:** SSH key ≠ AWS access key. SSH authenticates Linux access; IAM roles authorize AWS API calls.

[↑ Back to contents](#contents)

---
<a id="topic-07"></a>
## 07 — EC2 User Data and Bootstrapping

### 📌 What is user data?
**User data** is startup configuration passed during instance launch. On Amazon Linux, cloud-init commonly processes a shell script during **initial boot** to install software or write application files.

### 📌 Why use it?
It makes launches **repeatable**. Instead of manually installing Nginx every time, bootstrap steps configure the instance automatically.

### 🌍 Example: website bootstrap (Amazon Linux 2023)
```bash
#!/bin/bash
dnf install -y nginx
systemctl enable --now nginx
echo "Hello from $(hostname)" > /usr/share/nginx/html/index.html
```

```mermaid
flowchart LR
 A[Launch instance] --> B[cloud-init processes user data]
 B --> C[Install Nginx]
 C --> D[Start + enable service]
 D --> E[Write index.html]
 E --> F[HTTP website]
```

### 📌 Common mistakes
User data normally runs at **first boot** by default, not every restart. It can fail if internet/package repositories are unreachable. Avoid placing passwords and secrets in user data.

> **Remember:** `enable` configures startup on reboot; `--now` starts the service immediately.

[↑ Back to contents](#contents)

---
<a id="topic-08"></a>
## 08 — IAM Role and EC2 Instance Profile

### 📌 Why attach a role?
An EC2 application may need to call AWS APIs, such as reading S3 objects. Use an **IAM role** so the SDK/CLI receives automatically rotated temporary credentials without hardcoding access keys.

### 📌 Trust policy vs permission policy
- **Trust policy:** Allows the `ec2.amazonaws.com` service principal to assume the role.
- **Permission policy:** Specifies permitted S3 or other AWS actions and resources.
- **Instance profile:** Container that makes a role available to an EC2 instance; the EC2 launch interface often handles this automatically.

```mermaid
flowchart TD
 A[EC2 instance] --> B[Attached instance profile]
 B --> C[IAM role]
 C --> D[Temporary credentials via IMDS]
 D --> E[AWS CLI / SDK signs request]
 E --> F[S3 policy + other authorization checks]
```

### 🌍 Example
A restricted role from our IAM module can be reused **only if** it has an EC2-compatible trust policy, is available through an instance profile, and has appropriate S3 permissions. The `aws s3 ls` command **without a bucket name** requires permission to list buckets (`s3:ListAllMyBuckets`); a narrowly scoped S3 role may instead successfully list a **permitted bucket/prefix** and deny account-wide listing.

### 📌 Security notes
Do not put static keys in `~/.aws/credentials`. Verify instance identity with `aws sts get-caller-identity` and avoid accidentally inheriting personal CLI credentials or environment keys.

> **Remember:** The role grants **AWS API permissions**; it does not grant Linux root access or open network ports. SCPs and explicit denies can still restrict access.

[↑ Back to contents](#contents)

---
<a id="topic-09"></a>
## 09 — EC2 Instance Metadata Service (IMDSv2)

### 📌 What is instance metadata?
The Instance Metadata Service (IMDS) is a link-local HTTP endpoint at `169.254.169.254` available **from within the EC2 instance**, giving instance details such as its ID, region-related metadata and role credentials.

### 📌 Why IMDSv2?
IMDSv2 requires a **session token**: first request a token using `PUT`, then include it in metadata `GET` requests. This adds protection compared with unauthenticated IMDSv1 requests.

```mermaid
sequenceDiagram
 participant EC2 as EC2 process
 participant IMDS as 169.254.169.254
 EC2->>IMDS: PUT /latest/api/token + TTL header
 IMDS-->>EC2: Session token
 EC2->>IMDS: GET /latest/meta-data/instance-id + token
 IMDS-->>EC2: Instance ID
```

### 🌍 Example (run **inside EC2**)
```bash
TOKEN=$(curl -sS -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -sS -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id
```

### 📌 Safety
Set **IMDSv2 required** where possible. Do not disclose retrieved role credentials; applications should use AWS SDK/CLI credential providers instead of manually printing secret tokens.

> **Remember:** IMDS is available from the instance, not as a normal public website; token TTL here is 21,600 seconds (6 hours).

[↑ Back to contents](#contents)

---
<a id="topic-10"></a>
## 10 — Instance Lifecycle: Stop vs Terminate

| State/action | What happens | Billing idea |
|---|---|---|
| Pending → Running | Instance launches and operates | Compute usage billed as applicable |
| Reboot | OS restarts on same instance | Compute billing continues |
| Stop (EBS-backed) | Compute stops; attached EBS persists | Instance compute stops, but EBS and allocated public IPv4/EIP may still cost |
| Start | Previously stopped instance boots | Compute resumes; auto-assigned public IPv4 generally changes |
| Terminate | Instance is deleted | Compute billing ends; retained volumes/snapshots/IP resources may still cost |

### 📌 Important distinctions
- EBS-backed instances can usually be stopped; **instance-store-backed** root instances generally cannot be stopped like EBS-backed instances.
- **Stop is not delete.** EBS volume charges continue, including the root volume.
- A terminated EBS root volume is typically deleted when `DeleteOnTermination=true`; separately attached data volumes depend on their own setting.
- Data stored only on **instance store** is temporary and does not survive stopping or termination.

> **Remember:** Check the instance, EBS volumes, snapshots, AMIs and public IPv4 allocations separately during cleanup.

[↑ Back to contents](#contents)

---
<a id="topic-11"></a>
## 11 — Day 06 Architecture: Nginx Website + S3 Role

### 📌 Planned request and permission flows
```mermaid
flowchart TB
 U[Browser] -->|HTTP 80| IGW[Internet Gateway]
 subgraph V[VPC: aws30-vpc]
  IGW --> RT[Public subnet route]
  RT --> SG[EC2 security group]
  SG --> WEB[Amazon Linux EC2 + Nginx]
 end
 WEB -->|AWS CLI using temporary role credentials| S3[Permitted S3 bucket / prefix]
```

**Web traffic path:** Browser → public IPv4/IGW → subnet controls → security group → running Nginx.

**S3 API path:** EC2 application → instance role temporary credentials → S3 endpoint over the configured network path → IAM/S3 authorization.

### 🌍 Example
A successful HTTP page proves connectivity and the web service work. A successful **authorized** S3 list/read, with no static access keys, proves the instance role works. They are separate tests.

> **Remember:** Day 06 practical evidence is not yet documented; add screenshots, commands, outputs and cleanup to `EC2/2-Practical.md` only after executing.

[↑ Back to contents](#contents)

---

# 📘 Day 07 — EC2 Part 2: Storage, Snapshots and Session Manager

<a id="topic-12"></a>
## 12 — Amazon EBS vs Instance Store

### 📌 What is Amazon EBS?
**Elastic Block Store (EBS)** provides persistent block storage volumes for EC2 instances. A volume behaves like a disk and can store a filesystem, OS or application data.

| Feature | EBS | Instance store |
|---|---|---|
| Data persistence | Persists independently of instance stop | Temporary, tied to host lifecycle |
| Snapshot support | EBS snapshots | Not through EBS snapshots |
| Attachment | Same-AZ EC2 volume attachment, subject to compatibility | Physically associated with instance host |
| Use case | OS disk, databases, durable files | Cache, scratch or temporary processing |

### 📌 Storage architecture
```mermaid
flowchart LR
 A[EC2 instance] --> B[EBS root volume]
 A --> C[EBS data volume]
 A -. Optional .-> D[Instance store temporary disk]
 C --> E[EBS snapshot in AWS-managed storage]
```

### 💡 Analogy
EBS is a detachable hard drive with cloud backup capability. Instance store is fast temporary workspace that you must be prepared to lose.

> **Remember:** EBS volumes and EC2 instances must be in the **same Availability Zone** for attachment; snapshots can be used to build a replacement volume in another AZ of the same Region.

[↑ Back to contents](#contents)

---
<a id="topic-13"></a>
## 13 — EBS Volume Types: gp3 and io2

| Type | Description | Common use |
|---|---|---|
| `gp3` | General Purpose SSD; baseline performance with separately configurable IOPS/throughput | Most application and system disks |
| `io2` | Provisioned IOPS SSD for demanding latency-sensitive workloads | High-performance databases |

### 📌 Key performance terms
- **IOPS:** Number of input/output operations per second.
- **Throughput:** Amount of data transferred per second (MiB/s).
- **Latency:** Delay for an I/O request to complete.
- **Capacity:** How much data the disk stores (GiB).

### 🌍 Example
A small Nginx lab normally needs a modest `gp3` EBS root/data volume, not premium `io2`. Provisioning unnecessary capacity or performance increases cost.

> **Remember:** `gp3` is a good default for typical labs; `io2` is specialized. Detailed benchmarking is deferred.

[↑ Back to contents](#contents)

---
<a id="topic-14"></a>
## 14 — EBS Volume Attachment, Filesystems and Mounting

### 📌 How Linux uses a new EBS volume
**Create volume → attach to EC2 → identify device → create filesystem (only if blank) → mount → write files.**

```mermaid
flowchart LR
 A[New EBS volume] --> B[Attach within AZ]
 B --> C[Identify with lsblk]
 C --> D[Format new blank disk]
 D --> E[Mount at /data]
 E --> F[Read and write files]
```

### 📌 Main commands and purpose
| Command | Meaning |
|---|---|
| `lsblk` | List disks and partitions |
| `sudo mkfs -t xfs /dev/nvme1n1` | Create XFS filesystem on a **new blank** disk |
| `sudo mkdir -p /data` | Create the mount directory |
| `sudo mount /dev/nvme1n1 /data` | Make filesystem available at `/data` |
| `df -hT` | Verify mount, space and filesystem type |
| `blkid` | Inspect device UUID and filesystem |

### 📌 Critical warnings
- **Never format a recovery volume**: `mkfs` overwrites filesystem structures and can destroy the data you intend to restore.
- Nitro instances may expose an EBS volume as `/dev/nvme...n1`; do not assume your data disk is always `nvme1n1`. Identify its ID, size and filesystem first.
- For a persistent mount after reboot, configure `/etc/fstab` with the **filesystem UUID** and test it carefully.

> **Remember:** **Attach** links a disk to EC2; **mount** makes its existing filesystem accessible in Linux.

[↑ Back to contents](#contents)

---
<a id="topic-15"></a>
## 15 — EBS Encryption

### 📌 What is EBS encryption?
EBS encryption uses AWS KMS keys to protect EBS data at rest, including supported volume snapshots, and encryption/decryption is handled transparently for normal I/O.

### 📌 Why use it?
If disks or snapshots contain application or customer data, encryption reduces the risk of unauthorized access to the stored bytes.

### 📌 Important concepts
- **KMS key:** Controls encryption-key usage permissions.
- **Encryption by default:** Can be enabled for new EBS volumes/snapshots in each Region.
- **Encrypted snapshot:** A snapshot of an encrypted volume remains encrypted.
- **IAM and encryption are separate:** KMS permission does not replace EC2 or S3 authorizations.

> **Remember:** Encryption protects stored data, but does **not** replace backups, access control or OS security.

[↑ Back to contents](#contents)

---
<a id="topic-16"></a>
## 16 — EBS Snapshots and File Recovery

### 📌 What is a snapshot?
An **EBS snapshot** is a point-in-time backup of a volume. Initial snapshots contain the blocks needed for the backup; later snapshots are generally incremental. AWS manages snapshot storage separately from the live EBS volume.

### 📌 Planned recovery flow
```mermaid
flowchart TD
 A[Write sample file to /data] --> B[Create EBS snapshot]
 B --> C[Snapshot reaches completed state]
 C --> D[Delete sample file from original disk]
 D --> E[Create NEW EBS volume from snapshot]
 E --> F[Attach volume to EC2 in same AZ]
 F --> G[Identify filesystem and mount WITHOUT formatting]
 G --> H[Recover original file]
```

### 📌 Important recovery details
- A snapshot captures data at a point in time; for active applications, **quiesce writes** or use appropriate application-consistent backup steps.
- Wait for the snapshot to complete before depending on it for recovery.
- Restore by making a **new volume from the snapshot**. Simply deleting a file does not cause the original disk to revert automatically.
- You pay for snapshot storage even after terminating the original instance.
- Snapshots depend on underlying snapshot data; AWS handles the incremental relationships.

### 🌍 Example
Save `/data/important.txt`, snapshot its volume, remove the file on the live disk, then create and mount a replacement disk from that snapshot. The old file should be present on the restored disk.

> **Remember:** Snapshot = backup point; volume created from snapshot = usable recovery disk.

[↑ Back to contents](#contents)

---
<a id="topic-17"></a>
## 17 — AMI vs EBS Snapshot

| AMI | Snapshot |
|---|---|
| Template for launching EC2 instances | Backup of an individual EBS volume |
| Includes boot/launch metadata and block-device mapping | Stores volume block data |
| Can refer to one or more EBS snapshots | Can restore an EBS volume |
| Used to create a configured replacement EC2 | Used to recover data or clone a disk |

### 📌 Golden image
A **golden AMI** is an approved, preconfigured image containing the OS and standard software. It provides repeatable server launches.

### 🌍 Example
After installing Nginx, create an AMI and launch another compatible instance from it. The new instance inherits the image's captured disk contents, but must still have its own appropriate subnet, SG, IAM role, and other launch settings. Do not assume a new instance will inherit the original instance's role.

### 📌 Cleanup detail
Terminating the second instance does not automatically deregister the AMI or delete the EBS snapshots backing the AMI. Deregister the unused AMI and clean up unneeded backing snapshots.

> **Remember:** **AMI launches servers; snapshot restores disks.** An AMI for an EBS-backed instance normally uses EBS snapshots underneath.

[↑ Back to contents](#contents)

---
<a id="topic-18"></a>
## 18 — AWS Systems Manager (SSM) Session Manager

### 📌 What is Session Manager?
Session Manager provides a managed **interactive shell** to supported EC2 instances without exposing SSH port 22 or distributing SSH key pairs.

### 📌 Requirements
1. The EC2 instance runs a supported **SSM Agent**.
2. Its instance role has the needed permissions, often using `AmazonSSMManagedInstanceCore`.
3. The instance can reach required **Systems Manager endpoints** via internet/NAT or private interface VPC endpoints.
4. The administrator has IAM permission to start sessions, and the instance appears as a managed node.

```mermaid
flowchart TD
 A[Engineer with IAM permissions] --> B[Systems Manager Session Manager]
 B --> C[SSM service channels]
 C <-->|Outbound HTTPS from SSM Agent| D[EC2 instance]
 D --> E[Linux shell without inbound SSH rule]
```

### 📌 Why is it safer?
- No need for inbound TCP 22 access to the instance.
- Access can be authorized with IAM and audited through AWS mechanisms.
- Can work for private-subnet instances when the required service endpoints are reachable.

### 📌 Cost and networking
Session Manager itself can be used without a separate session fee for standard EC2 management, but **EC2, logs, NAT and interface VPC endpoints may cost money**. Private endpoints are not automatically free. A private instance without NAT/IGW or endpoints will not magically reach SSM.

> **Remember:** SSM **agent + instance role + outbound connectivity + operator IAM permission** must all work. Close SSH port 22 only after confirming your alternate access works.

[↑ Back to contents](#contents)

---
<a id="topic-19"></a>
## 19 — Elastic IP vs Auto-assigned Public IPv4

| Feature | Auto-assigned public IPv4 | Elastic IP (EIP) |
|---|---|---|
| Assignment | Can be automatically assigned to an instance ENI | Allocated explicitly to your account |
| Stability | Usually changes after stop/start | Remains allocated until released |
| Reassociation | Not designed as a reusable static address | Can be associated with supported resources |
| Cost | Public IPv4 charges may apply | Public IPv4 charges may apply, even when idle |

### 📌 When is a static IP useful?
An EIP can provide a stable address for a particular operational requirement. For production web services, DNS in front of a load balancer is often preferable to depending directly on one instance IP.

> **Remember:** **Stop/start may change the normal public IP**; an EIP stays allocated until you release it. Neither is automatically free.

[↑ Back to contents](#contents)

---
<a id="topic-20"></a>
## 20 — EC2 Cost, Lifecycle and Cleanup

### 📌 What may cost money?

| Resource | Cost reminder |
|---|---|
| Running EC2 instance | Compute charges depending on pricing and free-tier eligibility |
| Stopped EC2 | Usually no instance compute charge, but storage/IP costs continue |
| EBS volume | Provisioned storage (and extra provisioned performance, where applicable) |
| EBS snapshot | Stored snapshot data |
| AMI | AMI metadata itself is not the main cost; backing snapshots may be billed |
| Public IPv4 / EIP | Hourly public address charges may apply |
| SSM interface endpoints, NAT, logs | Hourly, data processing or storage charges can apply |

### ✅ End-of-lab cleanup checklist
- [ ] Terminate all temporary EC2 instances (including the **AMI test instance**).
- [ ] Verify data/root volumes are deleted when no longer needed; delete leftover EBS volumes explicitly.
- [ ] Deregister temporary AMIs and delete their unnecessary backing snapshots.
- [ ] Delete standalone lab snapshots after confirming there is nothing to recover.
- [ ] Release unused Elastic IPs and inspect public IPv4 allocations.
- [ ] Remove temporary SG rules allowing port 80/22 and unnecessary SSM interface endpoints/logs, if created.
- [ ] Check billing and resources in the **actual lab Region** (`ap-southeast-2`).

> [!WARNING]
> **Terminating EC2 does not necessarily remove EBS snapshots, custom AMIs, detached data volumes or Elastic IPs.** Track each separately; avoid leaving resources running during travel or study breaks.

[↑ Back to contents](#contents)

---
<a id="topic-21"></a>
## 21 — Troubleshooting and Best Practices

| Symptom | Likely checks |
|---|---|
| Website times out | Instance running? Public IP? IGW route? SG port 80? NACL? |
| Browser connects but page is wrong | Nginx service state, document root and user-data logs |
| SSH timeout | TCP 22 source rule, IP/route, subnet/NACL and instance reachability |
| SSH permission denied | Correct private key, SSH username and key permissions |
| `aws s3 ls` fails | Check role/profile, CLI credential source, S3 IAM permissions, SCP, endpoint/network and exact list operation |
| IMDSv2 query fails | Run within instance, token/header correct, metadata endpoint enabled and IMDS settings |
| EBS disk missing | Same AZ, volume attachment state, `lsblk` and NVMe device naming |
| Restored file missing | Correct snapshot, correct volume, mount point and **avoid formatting** restored disk |
| SSM target unavailable | Agent running, instance role, SSM endpoints/outbound HTTPS, operator permissions |

### 📌 Recommended operational habits
Use a restricted IAM role, require IMDSv2, expose only necessary ports, patch the OS, take backups, tag resources and review costs. Prefer Session Manager over wide-open SSH; keep applications reproducible using user data or controlled images.

> **Remember:** Troubleshoot in layers: **instance state → IP/routes → SG/NACL → service → IAM/role → logs**.

[↑ Back to contents](#contents)

---
<a id="topic-22"></a>
## 22 — Quick Revision, Interview Questions and Lab Mapping

### 🧠 Must-remember interview answers

| Question | Short answer |
|---|---|
| What is EC2? | AWS virtual machine service for configurable compute. |
| `t3` vs `c5` vs `r5`? | Burstable general, compute-optimized, memory-optimized. |
| What is an AMI? | OS/software launch image for EC2. |
| What is user data? | Startup/bootstrap configuration usually processed on first launch. |
| Why attach an IAM role? | Temporary AWS API credentials without static keys. |
| What is an instance profile? | The mechanism that provides an IAM role to EC2. |
| What is IMDSv2? | Token-based instance metadata access. |
| Stop vs terminate? | Stop preserves instance and attached persistent storage; terminate deletes instance. |
| What is EBS? | Persistent block storage for EC2. |
| What is a snapshot? | Point-in-time EBS volume backup. |
| AMI vs snapshot? | AMI launches an instance; snapshot restores a volume. |
| What is Session Manager? | IAM-controlled EC2 shell access without inbound SSH. |
| Why doesn't `aws s3 ls` work? | Role may lack list-all-buckets permissions, or credentials/network are wrong. |
| Why doesn't the website load? | Check address, route, SG/NACL, instance and Nginx. |
| Does stopping EC2 stop all billing? | No; EBS, snapshots and public IPv4 can still cost. |

### 🧪 Planned practical mapping (not yet executed)

| Day | Verification target | Proof to record later |
|---|---|---|
| 06 | Launch EC2 in our public subnet | Instance ID, subnet, AMI, instance type |
| 06 | Nginx bootstrapped via user data | HTTP page and service status |
| 06 | Restricted role can access allowed S3 resources | Caller identity and authorized S3 CLI output; no static keys |
| 06 | IMDSv2 works | Token-based instance ID response |
| 07 | Attach/mount new EBS volume | `lsblk`, `df -hT`, sample file |
| 07 | Snapshot and restore lost file | Snapshot ID, restored disk and file contents |
| 07 | Launch new instance from AMI | AMI ID and second instance |
| 07 | Access instance with SSM and no inbound TCP 22 | Session shell and security group proof |
| 07 | Cleanup all billable lab resources | Empty relevant resource lists and billing check |

### ✅ Completion criteria
- [ ] EC2 website loads from its intended public endpoint.
- [ ] EC2 accesses permitted S3 resources using an IAM role and **no local access keys**.
- [ ] IMDSv2 token workflow returns the instance ID.
- [ ] File is successfully restored from an EBS snapshot.
- [ ] Session Manager connects with **no inbound SSH rule**.
- [ ] All temporary resources have been inventoried and cleaned up.

### 🔗 Official AWS documentation
- [EC2 concepts](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [EC2 instance types](https://aws.amazon.com/ec2/instance-types/)
- [EC2 user data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- [IAM roles for EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html)
- [IMDSv2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [AWS EC2 pricing](https://aws.amazon.com/ec2/pricing/)

---

**Documentation status:** ✅ Theory documented for Day 06 and Day 07 · ⏳ Practical execution pending.

**Next file:** `EC2/2-Practical.md` — actual commands, screenshots/outputs, observations and resource cleanup after hands-on work.
