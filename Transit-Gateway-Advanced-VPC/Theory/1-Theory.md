# Transit Gateway and Advanced VPC Routing — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 28

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Explain peering, hub-and-spoke routing, endpoints and private connectivity.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Transit Gateway and Advanced VPC Routing |
| Day | 28 |
| AWS Region | `ap-southeast-2` (Sydney), where applicable |
| Priority | BASIC KNOWLEDGE + LOCAL/LATER LAB |
| Learning mode | Theory only; architectural diagrams included |
| Practical deliverable | Deferred to separate lab phase |

> [!IMPORTANT]
> **Theory only.** No labs have been performed and no cloud resources created for this module. Architecture diagrams use GitHub-supported Mermaid rendering. Confirm eligibility and charges before any future lab.

<a id="contents"></a>
## 📑 Contents

| # | Topic |
|---|---|
| 01 | [Why multi-VPC networking?](#topic-01) |
| 02 | [VPC peering](#topic-02) |
| 03 | [Non-transitive routing example](#topic-03) |
| 04 | [Transit Gateway architecture](#topic-04) |
| 05 | [TGW attachments and subnet routing](#topic-05) |
| 06 | [Association and propagation](#topic-06) |
| 07 | [PrivateLink and interface endpoints](#topic-07) |
| 08 | [VPN and Direct Connect](#topic-08) |
| 09 | [Centralized egress and inspection](#topic-09) |
| 10 | [Limits, cost and learning scope](#topic-10) |

---

<a id="topic-01"></a>
## 01 — Why multi-VPC networking?

### 📌 What it is / how it works
Organizations separate applications, accounts and environments into VPCs. Communication needs explicit routed paths, network permissions and CIDR planning.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 A[VPC Dev] --> H[Connectivity hub]
 B[VPC Prod] --> H
 C[VPC Shared Services] --> H
```

### 🌍 Example
Development, production and shared services use separate VPCs.

> **Remember:** Different VPCs are isolated by default without connectivity mechanisms.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — VPC peering

### 📌 What it is / how it works
A peering connection links two VPCs with non-overlapping IPv4 CIDRs as applicable, plus route tables, SG/NACL permissions. Peering is not transitive.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 A[VPC A] <-->|Peering| B[VPC B]
 B <-->|Peering| C[VPC C]
 A -.-x C
```

### 🌍 Example
VPC-A peers with VPC-B for internal API access.

> **Remember:** A↔B and B↔C does not imply A↔C.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Non-transitive routing example

### 📌 What it is / how it works
Even if A peers to B and B peers to C, VPC-A cannot route to VPC-C via B using native peering. To connect A and C, add direct peering or an appropriate routing hub.

### 🌍 Example
10.1/16 A → 10.2/16 B → 10.3/16 C fails as transit route.

> **Remember:** Peering cannot act as a transit router.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Transit Gateway architecture

### 📌 What it is / how it works
**Transit Gateway (TGW)** is a regional routing hub that connects multiple VPC attachments and supported hybrid links. A hub-and-spoke design reduces the growth of pairwise peering connections.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 T[Transit Gateway]
 A[VPC A 10.1.0.0/16] <--> T
 B[VPC B 10.2.0.0/16] <--> T
 C[VPC C 10.3.0.0/16] <--> T
```

### 🌍 Example
Three VPCs attach to a shared TGW.

> **Remember:** TGW routing needs attachments plus route-table configuration.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — TGW attachments and subnet routing

### 📌 What it is / how it works
A VPC attachment selects subnets/AZs for TGW connectivity; the VPC subnet route tables need destination CIDRs routed to TGW and compatible return routing.

### 🌍 Example
A private subnet routes 10.2.0.0/16 to TGW attachment.

> **Remember:** A TGW attachment alone does not forward all traffic automatically.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — Association and propagation

### 📌 What it is / how it works
A TGW attachment associates with one TGW route table for traffic arriving from it. Route propagation can advertise attachment CIDRs into selected TGW tables; static routes are also possible.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 A[VPC-A attachment] --> RT1[TGW route table]
 B[VPC-B attachment] --> RT1
 RT1 -->|Route: 10.2/16| B
 RT1 -->|Route: 10.1/16| A
```

### 🌍 Example
A spoke route table learns shared-services network via propagation.

> **Remember:** Association chooses lookup table; propagation adds reachable routes.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — PrivateLink and interface endpoints

### 📌 What it is / how it works
AWS PrivateLink permits private access to supported services through interface VPC endpoints backed by private IPs and DNS; this is service-level connectivity, not arbitrary VPC-to-VPC full routing.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 EC[Private subnet EC2] --> ENI[Interface VPC endpoint ENI]
 ENI --> S[AWS/private endpoint service]
```

### 🌍 Example
Private EC2 accesses a supported AWS API without NAT/public internet.

> **Remember:** Interface endpoint ≠ VPC peering.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — VPN and Direct Connect

### 📌 What it is / how it works
Site-to-Site VPN provides encrypted connectivity over internet paths; Direct Connect is dedicated network connectivity to AWS, with encryption design considered separately. TGW can be involved in hybrid architectures.

### 🌍 Example
Company data center connects to VPC over VPN.

> **Remember:** Dedicated link and encrypted tunnel are not synonyms.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Centralized egress and inspection

### 📌 What it is / how it works
A hub architecture can centralize outbound internet access and traffic inspection through network/firewall and routing components. It requires carefully designed symmetric paths and firewall controls.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 A[VPC-A] --> T[TGW]
 B[VPC-B] --> T
 T --> I[Inspection / egress VPC]
 I --> FW[Firewall / NAT]
 FW --> NET[Internet]
```

### 🌍 Example
Multiple spoke VPCs send egress through inspection VPC.

> **Remember:** Central routing can reduce duplication but increases shared dependency.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Limits, cost and learning scope

### 📌 What it is / how it works
TGW attachment-hours and data processing, endpoint hours and egress resources can cost money. Use three-VPC diagram and peering concepts first; live TGW deployment explicitly skipped.

### 🌍 Example
Draw expected routes for 10.1/16, 10.2/16, 10.3/16.

> **Remember:** Advanced routing is a theory topic, not an active cloud lab.

[↑ Back to contents](#contents)

---

## 🧠 Quick interview revision

- **Why multi-VPC networking?:** Different VPCs are isolated by default without connectivity mechanisms.
- **VPC peering:** A↔B and B↔C does not imply A↔C.
- **Non-transitive routing example:** Peering cannot act as a transit router.
- **Transit Gateway architecture:** TGW routing needs attachments plus route-table configuration.
- **TGW attachments and subnet routing:** A TGW attachment alone does not forward all traffic automatically.
- **Association and propagation:** Association chooses lookup table; propagation adds reachable routes.

## ✅ Theory checklist

- [ ] Explain each topic in simple terms.
- [ ] Draw and describe the key architecture diagrams without looking.
- [ ] Explain the security, reliability, cost and operational trade-offs.
- [ ] Compare similar services and describe one real application.
- [ ] Keep all practical deliverables **pending** until executed and verified.

> **Status:** Theory documented. No practical lab file has been created.
