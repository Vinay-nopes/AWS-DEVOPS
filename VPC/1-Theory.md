# 🌐 AWS VPC — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 04 & Day 05

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![VPC](https://img.shields.io/badge/VPC-Networking-FF9900?style=for-the-badge) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Design a secure two-Availability-Zone VPC, understand each network route, and know how private workloads reach AWS services.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Amazon Virtual Private Cloud (VPC) |
| Days | 04 — Subnets, routing, gateways; 05 — NAT, endpoints, Flow Logs |
| AWS Region | `ap-southeast-2` (Sydney) |
| Architecture | One custom VPC, two public and two private subnets across two AZs |
| Priority | MUST STUDY |
| Cost rule | Basic VPC/subnets/routes/IGW are free; running resources, public IPv4, NAT, interface endpoints and logs may cost money |

> [!CAUTION]
> **Do not deploy NAT Gateway, EC2, interface endpoints or CloudWatch log ingestion just to read these notes.** They can incur charges. Lab steps will be recorded in `VPC/2-Practical.md` after execution. No VPC labs are claimed complete here.

<a id="contents"></a>
## 📑 Contents

| # | Topic | # | Topic |
|---|---|---|---|
| 01 | [Introduction to VPC](#topic-01) | 11 | [Security Groups](#topic-11) |
| 02 | [Region, AZ and VPC design](#topic-02) | 12 | [Network ACLs](#topic-12) |
| 03 | [IPv4, CIDR and subnet sizing](#topic-03) | 13 | [Packet flow and troubleshooting](#topic-13) |
| 04 | [Public vs private subnets](#topic-04) | 14 | [NAT Gateway](#topic-14) |
| 05 | [Route tables](#topic-05) | 15 | [VPC endpoints](#topic-15) |
| 06 | [Internet Gateway](#topic-06) | 16 | [VPC Flow Logs](#topic-16) |
| 07 | [Default vs custom VPC](#topic-07) | 17 | [Bastion host vs Session Manager](#topic-17) |
| 08 | [Our two-AZ architecture](#topic-08) | 18 | [Security group referencing](#topic-18) |
| 09 | [DNS and IP addressing](#topic-09) | 19 | [Cost, cleanup and best practices](#topic-19) |
| 10 | [Elastic Network Interface](#topic-10) | 20 | [Revision and lab mapping](#topic-20) |

---
# 📗 Day 04 — VPC Fundamentals, Subnets and Routing

<a id="topic-01"></a>
## 01 — Introduction to Amazon VPC

### 📌 What is a VPC?
Amazon Virtual Private Cloud (VPC) is a **logically isolated virtual network** inside AWS. You choose its IP address range, subnets, routes and network security controls. AWS resources such as EC2 instances can run inside it.

### 📌 Why use a VPC?
An application needs controlled communication between internet-facing servers, private application servers and databases. A VPC lets us separate these workloads and decide which traffic is allowed.

```mermaid
flowchart TD
 A[AWS Region] --> B[Our VPC]
 B --> C[Public subnet: web tier]
 B --> D[Private subnet: app/database tier]
```

### 🌍 Real-world use case
An online shopping application exposes its web server to customers but keeps its database unreachable directly from the public internet.

### 💡 Analogy
A VPC is like a private company campus; subnets are departments, routes are roads, and security rules control access.

> **Remember:** A VPC spans a **single AWS Region**, and can contain subnets across multiple Availability Zones.

[↑ Back to contents](#contents)

---
<a id="topic-02"></a>
## 02 — Region, Availability Zone and VPC

| Term | Meaning | Example |
|---|---|---|
| Region | Geographic AWS area | `ap-southeast-2` (Sydney) |
| Availability Zone (AZ) | Separate location within a Region, designed for fault isolation | `ap-southeast-2a` |
| VPC | Regional virtual network | `aws30-vpc` |
| Subnet | IP address range inside one AZ | `10.0.1.0/24` |

### 📌 Why use two AZs?
If one AZ experiences a problem, workloads in another AZ may continue running. For real high availability, applications and data must actually be deployed redundantly.

```mermaid
flowchart TD
 R[Region: Sydney] --> V[VPC: 10.0.0.0/16]
 V --> A[AZ A: public + private subnet]
 V --> B[AZ B: public + private subnet]
```

> **Remember:** A **subnet belongs to exactly one AZ**; a VPC can cover many AZs. AZ letter mappings can differ between AWS accounts.

[↑ Back to contents](#contents)

---
<a id="topic-03"></a>
## 03 — IPv4, CIDR and Subnet Sizing

### 📌 What is CIDR?
Classless Inter-Domain Routing (CIDR) describes an IP address range. In `10.0.1.0/24`, `/24` means the first 24 bits represent the network; the remaining 8 bits identify addresses within it.

**Formula:** Total IPv4 addresses = `2^(32 - prefix)`.

| CIDR | Total IPv4 addresses | AWS usable addresses (typical subnet) |
|---|---:|---:|
| `/16` | 65,536 | A VPC range, not one subnet |
| `/24` | 256 | 251 |
| `/26` | 64 | 59 |
| `/28` | 16 | 11 |

### 🧮 Example: `10.0.1.0/24`
`32 - 24 = 8` host bits → `2^8 = 256` total addresses → `256 - 5 = 251` usable by customer resources in an AWS IPv4 subnet.

**Five AWS-reserved IPs:** `10.0.1.0` (network), `.1` (VPC router), `.2` (DNS), `.3` (future use), `.255` (last address).

### 📌 Split our VPC
`10.0.0.0/16` can contain many `/24` subnets. We use `10.0.1.0/24`, `10.0.2.0/24`, `10.0.11.0/24` and `10.0.12.0/24` with no overlap.

### 💡 Analogy
CIDR is like defining the size of a housing colony; each subnet is a street with a limited number of available house numbers.

> **Remember:** Smaller prefix number = larger address range. In AWS, IPv4 subnet sizes generally range from `/16` to `/28`.

[↑ Back to contents](#contents)

---
<a id="topic-04"></a>
## 04 — Public vs Private Subnets

| Feature | Public subnet | Private subnet |
|---|---|---|
| Default IPv4 route | `0.0.0.0/0 → IGW` | No direct route to IGW |
| Typical workloads | Public load balancer, web server | App server, database |
| Outbound internet | Possible with public IPv4 and permitted traffic | Via NAT or another configured egress path |
| Direct inbound internet | Possible with public IPv4 and permitted traffic | Not directly through IGW |

### 📌 What actually makes a subnet public?
For IPv4, a subnet is **public** when its associated route table has a default route (`0.0.0.0/0`) to an **Internet Gateway**. Naming it `public-subnet` does nothing by itself.

**Important:** An EC2 instance in a public subnet still normally needs a public IPv4 address/EIP plus permissive SG and NACL rules to communicate with the public internet over IPv4.

### 💡 Analogy
A public subnet has a road to the city gate; a private subnet has internal roads only, unless an approved outbound exit is added.

[↑ Back to contents](#contents)

---
<a id="topic-05"></a>
## 05 — Route Tables

### 📌 What is a route table?
A route table contains rules telling the VPC where network traffic should go. Each rule has a **destination CIDR/prefix** and a **target**.

| Destination | Target | Meaning |
|---|---|---|
| `10.0.0.0/16` | `local` | Communicate within VPC |
| `0.0.0.0/0` | `igw-...` | Default IPv4 route to internet gateway |
| `0.0.0.0/0` | `nat-...` | Default IPv4 outbound route via NAT |
| S3 managed prefix list | `vpce-...` | Route S3 traffic via gateway endpoint |

### 📌 How AWS selects a route
Routing normally uses **longest prefix match**: the most specific matching destination wins. For example an S3 prefix-list route can be used instead of the wider `0.0.0.0/0` route.

Each subnet uses exactly one effective route table: one explicitly associated or the VPC's **main route table**. A new VPC has a local route by default.

### 🌍 Example
An instance sends a packet to `10.0.11.20`: local route. To `8.8.8.8`: default route, if configured.

> **Remember:** Routes select a path; **SGs/NACLs** can still block traffic. A route is not permission.

[↑ Back to contents](#contents)

---
<a id="topic-06"></a>
## 06 — Internet Gateway (IGW)

### 📌 What is an IGW?
An Internet Gateway connects a VPC to the public internet for permitted traffic. It is attached to a VPC and is the target of public-subnet internet routes.

```mermaid
flowchart LR
 I[Internet] <--> G[Internet Gateway]
 G <--> R[Public route table]
 R <--> E[EC2 with public IPv4]
```

### 📌 Conditions for EC2 internet access (IPv4)
1. IGW is attached to the VPC.
2. Subnet route table includes `0.0.0.0/0 → IGW`.
3. EC2 has a public IPv4 address or Elastic IP.
4. Security group and NACL permit the required traffic.

### 💡 Analogy
An IGW is the campus main entrance; simply having a gate does not give every building internet access.

> **Remember:** Attaching an IGW alone does **not** make all subnets public.

[↑ Back to contents](#contents)

---
<a id="topic-07"></a>
## 07 — Default VPC vs Custom VPC

| Default VPC | Custom VPC |
|---|---|
| Usually created automatically in a Region | Created by you |
| Includes default subnets with IGW routes | You define subnets and routes |
| Fast for basic experiments | Better for understanding, isolation and planned architecture |
| Less deliberate network design | Complete control over design |

### 📌 Why create a custom VPC?
We explicitly choose `10.0.0.0/16`, create four subnets, assign route tables and decide which parts can access the internet. This teaches the underlying networking behavior.

> **Remember:** A custom VPC initially has a main route table with a local route. Public internet routing must be configured.

[↑ Back to contents](#contents)

---
<a id="topic-08"></a>
## 08 — Our Two-AZ Custom VPC Architecture

### 📌 Planned layout

| Subnet | CIDR | AZ | Route-table intent |
|---|---|---|---|
| `aws30-public-a` | `10.0.1.0/24` | AZ A | IGW route |
| `aws30-public-b` | `10.0.2.0/24` | AZ B | IGW route |
| `aws30-private-a` | `10.0.11.0/24` | AZ A | Local only initially |
| `aws30-private-b` | `10.0.12.0/24` | AZ B | Local only initially |

```mermaid
flowchart TB
 NET[Internet] <--> IGW[Internet Gateway]
 subgraph VPC[aws30-vpc / 10.0.0.0/16]
   subgraph A[AZ A]
     PA[Public A / 10.0.1.0/24]
     QA[Private A / 10.0.11.0/24]
   end
   subgraph B[AZ B]
     PB[Public B / 10.0.2.0/24]
     QB[Private B / 10.0.12.0/24]
   end
   PUB[Public route table] --> PA
   PUB --> PB
   PRI[Private route table - local only] --> QA
   PRI --> QB
 end
 IGW <--> PUB
```

### 📌 What we will prove in the lab
Public subnet routing reaches an IGW; private subnets have no default internet route; addresses do not overlap; AZ distribution is correct.

> **Cost note:** Creating VPC, subnets, route tables and IGW is generally free. Do not launch billable instances or allocate public IPv4 addresses unless needed for a controlled test.

[↑ Back to contents](#contents)

---
<a id="topic-09"></a>
## 09 — DNS and IP Addressing in a VPC

### 📌 Private IP vs Public IP
- **Private IPv4:** Used to communicate inside VPC/private networks; not directly reachable from the public internet.
- **Public IPv4:** Internet-routable address; AWS may charge for its use.
- **Elastic IP:** A static public IPv4 address allocated to your AWS account.

### 📌 DNS settings
`enableDnsSupport` enables AWS-provided DNS resolution in the VPC; `enableDnsHostnames` allows eligible instances to receive DNS hostnames. Both matter for certain AWS service configurations.

### 🌍 Example
An EC2 private IP might be `10.0.1.50`. A public IPv4 address is separate; AWS maps it for internet communication.

> **Remember:** IP addressing identifies endpoints; **DNS translates names** into addresses.

[↑ Back to contents](#contents)

---
<a id="topic-10"></a>
## 10 — Elastic Network Interface (ENI)

### 📌 What is an ENI?
An ENI is a virtual network interface in a VPC. It contains a private IPv4 address, a MAC address and associated security groups (depending on the service).

An EC2 instance attaches to an ENI to send and receive network traffic. Interface VPC endpoints also create ENIs in selected subnets.

### 💡 Analogy
An ENI is the network card of a virtual server.

[↑ Back to contents](#contents)

---
<a id="topic-11"></a>
## 11 — Security Groups (SG)

### 📌 What is a security group?
A security group is a **stateful virtual firewall** attached to a resource's network interface. It controls permitted inbound and outbound traffic.

- Rules are **allow only**; there are no explicit deny rules.
- Stateful means permitted request traffic can receive return traffic automatically.
- A newly created SG normally has no inbound allow rules and allows outbound traffic by default (you can change this).

| Rule example | Meaning |
|---|---|
| Inbound TCP 443 from `0.0.0.0/0` | Allow HTTPS from anywhere (IPv4) |
| Inbound TCP 3306 from app SG | Allow database access only from app-tier resources |
| Outbound TCP 443 | Permit HTTPS outbound to selected destinations |

### 🌍 Example
A web server allows TCP 443 from visitors. A database allows TCP 3306 only from the application security group.

> **Remember:** A security group is **stateful** and is attached at the resource/ENI level, not directly to an entire subnet.

[↑ Back to contents](#contents)

---
<a id="topic-12"></a>
## 12 — Network ACLs (NACLs)

### 📌 What is a NACL?
A network access control list is a **stateless subnet-level firewall**. It evaluates inbound and outbound rules separately.

- Supports both **ALLOW** and **DENY**.
- Rules are evaluated by **ascending rule number**, first matching rule wins.
- Return traffic needs its own matching allowed rule because NACLs are stateless.
- Each subnet is associated with one NACL.

| Security group | Network ACL |
|---|---|
| Resource/ENI level | Subnet level |
| Stateful | Stateless |
| Allow rules only | Allow and deny |
| All relevant rules considered | Lowest matching rule number wins |
| Return traffic automatically allowed for permitted flow | Return path must also be permitted |

### 🌍 Example
An SG allows an HTTPS connection to a server. If a custom NACL blocks inbound 443 or the response's outbound ephemeral port, the connection still fails.

### 💡 Analogy
The NACL is the gate guard for the entire department; the security group is the door lock on an individual room.

> **Remember:** A default NACL permits traffic by default; a newly created custom NACL denies traffic until rules are added.

[↑ Back to contents](#contents)

---
<a id="topic-13"></a>
## 13 — Packet Flow and Troubleshooting

### 📌 Path of an HTTPS request

```mermaid
flowchart LR
 A[Browser] --> B[IGW]
 B --> C[Public route table]
 C --> D[Subnet NACL]
 D --> E[EC2 security group]
 E --> F[Web application :443]
```

**Simplified checks when traffic fails:** Is destination IP correct? Does the subnet route table have the right path? Is an IGW/NAT/endpoint configured? Do SG inbound/outbound rules allow the flow? Does NACL allow both directions? Is the application listening on the right port?

### 📌 Important distinction
An IAM policy controls **AWS API authorization** (for example, who can create an EC2 instance). VPC network controls decide **packet connectivity** (for example, whether TCP 443 reaches it).

[↑ Back to contents](#contents)

---
# 📘 Day 05 — NAT, Endpoints and Network Observability

<a id="topic-14"></a>
## 14 — NAT Gateway

### 📌 What is a NAT Gateway?
A public NAT Gateway lets instances in private subnets **initiate outbound IPv4 internet connections** while preventing unsolicited inbound internet connections through the NAT.

### 📌 How it works

```mermaid
flowchart LR
 A[Private EC2] --> B[Private route table]
 B --> C[NAT Gateway in public subnet]
 C --> D[Internet Gateway]
 D --> E[Internet]
```

**Required setup for a public NAT Gateway:** Create NAT in a public subnet, assign an Elastic IP (for the standard public NAT configuration), route private subnet `0.0.0.0/0` to NAT, and ensure the NAT's public subnet routes to the IGW.

### 🌍 Real-world example
A private application server downloads operating-system updates without accepting direct connections from outside.

| IGW | NAT Gateway |
|---|---|
| Internet connectivity for appropriately addressed/routed resources | Outbound IPv4 internet access for private instances |
| Attached to VPC | Created in a subnet |
| No additional gateway hourly fee | Hourly and data-processing charges apply |

> [!WARNING]
> **Cost trap:** NAT Gateways are billable even when idle. Delete test NAT Gateways and release unused EIPs after lab work. Cross-AZ routing through a NAT can add data-transfer costs. In production, consider one per AZ for resilience.

[↑ Back to contents](#contents)

---
<a id="topic-15"></a>
## 15 — VPC Endpoints

### 📌 What is a VPC endpoint?
A VPC endpoint connects resources in a VPC to supported AWS services **without requiring ordinary public-internet routing**.

| Type | Used for | Implementation | Typical charge |
|---|---|---|---|
| Gateway endpoint | Amazon S3, DynamoDB | Route-table destination to endpoint | No additional endpoint charge |
| Interface endpoint | Many services, including SSM and others | Private ENIs/IPs via AWS PrivateLink | Hourly + data-processing fees |

### 📌 S3 gateway endpoint example

```mermaid
flowchart LR
 A[Private EC2] --> B[Private route table]
 B --> C[S3 gateway endpoint]
 C --> D[Amazon S3]
```

The route table gets a service prefix-list route pointing to the gateway endpoint. The instance can reach S3 without NAT/IGW, provided DNS, permissions, endpoint policy and network controls allow it.

### 📌 When to use which?
Choose an **S3 gateway endpoint** for private S3 traffic from your VPC. Use an **interface endpoint** for supported services that require AWS PrivateLink access, if the cost and functionality make sense.

> **Remember:** A gateway endpoint provides a network path, **not automatic S3 permission**. IAM and S3 bucket policies still matter.

[↑ Back to contents](#contents)

---
<a id="topic-16"></a>
## 16 — VPC Flow Logs

### 📌 What are Flow Logs?
VPC Flow Logs record **metadata about network traffic** for VPCs, subnets or network interfaces. Records can be delivered to CloudWatch Logs, S3 or other supported destinations.

| Field | Meaning |
|---|---|
| `srcaddr`, `dstaddr` | Source and destination IPs |
| `srcport`, `dstport` | Source and destination ports |
| `protocol` | Protocol number (TCP = 6) |
| `action` | `ACCEPT` or `REJECT` |
| `packets`, `bytes` | Traffic volume |

### 🌍 Example
`10.0.1.50 → 10.0.11.25 : 3306 REJECT` means traffic toward the private database port was rejected by a network security control. Examine SG/NACL rules and other path details to determine why.

### 📌 Limits
Flow Logs are **not packet captures** and do not show request bodies or full application messages. ACCEPT/REJECT alone does not diagnose every routing or application failure.

> [!WARNING]
> Flow Log capture can be configured without a separate VPC Flow Logs feature charge, but **CloudWatch Logs/S3 storage, ingestion, analysis and delivery may cost money**.

[↑ Back to contents](#contents)

---
<a id="topic-17"></a>
## 17 — Bastion Host vs AWS Systems Manager Session Manager

### 📌 The problem
Private EC2 instances cannot be contacted directly from the internet using the normal IGW route. Administrators still need a safe way to manage them.

| Bastion host | Session Manager |
|---|---|
| Public jump server used to reach private EC2 | Managed remote session through AWS Systems Manager |
| Needs careful SSH/key and network hardening | Can work without exposing inbound SSH port |
| Adds server maintenance and possible EC2 cost | Requires SSM agent, IAM role and network access to SSM endpoints |

### 🌍 Example
For a Linux server in a private subnet, Session Manager can provide shell access through an appropriately configured NAT or interface endpoints, without opening port 22 to the internet.

> **Remember:** Prefer minimizing public administrative access; Session Manager requires correct permissions and connectivity.

[↑ Back to contents](#contents)

---
<a id="topic-18"></a>
## 18 — Security Group Referencing (Chaining)

### 📌 What is SG referencing?
Instead of listing individual IP addresses, one security group rule can use another security group as its **traffic source**.

```mermaid
flowchart LR
 A[Web SG :443 from internet] --> B[App SG :8080 from Web SG]
 B --> C[DB SG :3306 from App SG]
```

### 🌍 Example
Database SG inbound rule: TCP 3306, **source = application SG**. This allows database requests originating from eligible application ENIs rather than anyone on the internet.

> **Remember:** Referencing an SG is not automatically a route or authorization to an AWS API. The actual network path and other rules must still permit communication.

[↑ Back to contents](#contents)

---
<a id="topic-19"></a>
## 19 — Cost Safety, Cleanup and Best Practices

### 📌 Cost awareness

| Item | Cost reminder |
|---|---|
| VPC, subnets, route tables, IGW | No additional direct charge for these components |
| NAT Gateway | Hourly + per-GB processing; other data charges possible |
| Public IPv4 / EIP | Public IPv4 usage may be billed |
| Gateway endpoint (S3/DynamoDB) | No additional endpoint charge |
| Interface endpoint | Hourly + data processing |
| EC2 instances and EBS | Compute/storage charges may apply |
| Flow Log destination | CloudWatch/S3 charges may apply |

### ✅ Safe lab approach
1. Build the VPC, four subnets, IGW and route tables first.
2. Verify routes using CLI descriptions; **no EC2 required** for this part.
3. Later test S3 gateway endpoint with an eligible private instance when EC2 labs begin.
4. Treat NAT, public IPv4, interface endpoints and logging as **optional billable experiments**.
5. After testing, check for remaining NAT Gateways, EIPs, instances, endpoints and log groups.

### 📌 Design best practices
Use non-overlapping CIDRs; keep databases private; use multiple AZs for production resilience; allow minimum SG ports; use endpoint policies and IAM together; label all resources; prefer observable, cost-conscious network paths.

[↑ Back to contents](#contents)

---
<a id="topic-20"></a>
## 20 — Quick Revision, Interview Questions and Lab Mapping

### 🧠 Ten must-remember answers

| Question | Short answer |
|---|---|
| What is a VPC? | Isolated virtual AWS network in one Region. |
| Why subnets? | Divide VPC IP space and place workloads within AZs. |
| What is `/24`? | 256 IPv4 addresses, 251 usable in AWS subnet. |
| What makes a subnet public? | Its route table has an IGW route for internet-bound IPv4 traffic. |
| What is `0.0.0.0/0`? | Default route covering all IPv4 destinations. |
| IGW vs NAT? | IGW offers a route to internet; public NAT provides private workloads outbound IPv4 access. |
| SG vs NACL? | Stateful resource firewall vs stateless subnet firewall. |
| Does NAT allow inbound internet requests? | Not unsolicited inbound internet connections. |
| Why S3 gateway endpoint? | Private S3 path without NAT; no additional endpoint charge. |
| What do Flow Logs show? | Network-flow metadata such as IPs, ports and ACCEPT/REJECT. |

### 🧪 Planned practicals — not completed yet

| Practical | Goal | Status |
|---|---|---|
| 01 | Create VPC `10.0.0.0/16` and inspect it | ⏳ Pending |
| 02 | Create two public and two private subnets in two AZs | ⏳ Pending |
| 03 | Attach IGW, build public/private routes, verify associations | ⏳ Pending |
| 04 | Inspect SGs, NACLs and CIDR planning | ⏳ Pending |
| 05 | Create S3 gateway endpoint and inspect route table | ⏳ Pending |
| 06 | Optional EC2-based connectivity, Flow Logs and NAT tests | ⏳ Pending / cost-controlled |
| 07 | Audit and clean up everything created | ⏳ Pending |

**CLI preview (PowerShell-friendly):**

```powershell
aws ec2 describe-vpcs --region ap-southeast-2
aws ec2 describe-subnets --region ap-southeast-2
aws ec2 describe-route-tables --region ap-southeast-2
aws ec2 describe-internet-gateways --region ap-southeast-2
```

> [!NOTE]
> These are read-only commands. The executable lab instructions, outputs, break/fix tests and cleanup verification will go in `VPC/2-Practical.md` after we actually perform them.

### 📚 Official AWS references
- [What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Subnet CIDR blocks](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)
- [Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/route-tables.html)
- [Internet Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
- [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)

---
**Module state:** 📘 Theory ready · 🧪 Practicals pending · 💸 Billable resources not created by this documentation.
