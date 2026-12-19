# Karpenter Node Autoscaling — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 24

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Explain just-in-time node provisioning without live installation.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Karpenter Node Autoscaling |
| Day | 24 |
| AWS Region | `ap-southeast-2` (Sydney), where applicable |
| Priority | BASIC KNOWLEDGE ONLY |
| Learning mode | Theory only; architectural diagrams included |
| Practical deliverable | Deferred to separate lab phase |

> [!IMPORTANT]
> **Theory only.** No labs have been performed and no cloud resources created for this module. Architecture diagrams use GitHub-supported Mermaid rendering. Confirm eligibility and charges before any future lab.

<a id="contents"></a>
## 📑 Contents

| # | Topic |
|---|---|
| 01 | [What Karpenter solves](#topic-01) |
| 02 | [Provisioning control flow](#topic-02) |
| 03 | [NodePool](#topic-03) |
| 04 | [EC2NodeClass and NodeClaim](#topic-04) |
| 05 | [Spot vs On-Demand](#topic-05) |
| 06 | [Consolidation and disruption](#topic-06) |
| 07 | [Karpenter vs Cluster Autoscaler](#topic-07) |
| 08 | [IAM and interruptions](#topic-08) |
| 09 | [Budget and safety](#topic-09) |
| 10 | [Revision and troubleshooting concept](#topic-10) |

---

<a id="topic-01"></a>
## 01 — What Karpenter solves

### 📌 What it is / how it works
Karpenter watches unschedulable pods and provisions suitable compute capacity in supported Kubernetes environments such as EKS. It picks instance attributes according to configured constraints.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 H[HPA or deployment update] --> P[Pending Pods]
 P --> K[Karpenter controller]
 K --> E[New EC2 capacity]
 E --> R[Running Pods]
```

### 🌍 Example
A burst creates unschedulable worker pods.

> **Remember:** Karpenter scales nodes; HPA scales pod replicas.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Provisioning control flow

### 📌 What it is / how it works
Pending pods with resource requests inform scheduling requirements. Karpenter considers NodePools, cloud node classes, capacity options and constraints, then creates NodeClaims to launch nodes.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 P[Unschedulable Pods] --> K[Karpenter]
 NP[NodePool constraints] --> K
 NC[EC2NodeClass network/AMI settings] --> K
 K --> CL[NodeClaim]
 CL --> EC[EC2 instance]
 EC --> NODE[Kubernetes Node]
```

### 🌍 Example
Workloads needing Arm64 get compatible nodes.

> **Remember:** Accurate pod requests are essential for capacity decisions.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — NodePool

### 📌 What it is / how it works
A **NodePool** defines scheduling and disruption constraints such as instance families, architecture, capacity type and resource limits. It is a policy, not an EC2 instance.

### 🌍 Example
NodePool limits overall CPU capacity.

> **Remember:** NodePool controls allowed choices; NodeClaim is concrete request.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — EC2NodeClass and NodeClaim

### 📌 What it is / how it works
**EC2NodeClass** selects AWS-specific node configuration such as subnet/SG selection and node IAM role. **NodeClaim** expresses a particular node provisioning request and lifecycle.

### 🌍 Example
NodeClaim chooses one compatible instance.

> **Remember:** Do not confuse abstract NodePool with actual node.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — Spot vs On-Demand

### 📌 What it is / how it works
Spot may be much cheaper but can be interrupted. Capacity type selection balances price and reliability, with suitable workload tolerance.

### 🌍 Example
Retryable batch pods may use Spot.

> **Remember:** Critical workloads need a deliberate interruption strategy.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — Consolidation and disruption

### 📌 What it is / how it works
Karpenter can consolidate or replace underutilized nodes subject to disruption budgets, termination handling and workload constraints. This saves capacity cost but must respect availability.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 L[Pods complete] --> U[Node underutilized]
 U --> K[Karpenter disruption decision]
 K --> D[Drain and terminate node]
```

### 🌍 Example
After jobs finish, spare node can be removed.

> **Remember:** Disruption policies protect workloads from aggressive node removal.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — Karpenter vs Cluster Autoscaler

### 📌 What it is / how it works
Cluster Autoscaler commonly scales configured node groups; Karpenter can provision instances directly based on pod constraints through NodePool/NodeClaim model. Both differ from HPA.

### 🌍 Example
Flexible instance selection versus resizing a fixed managed node group.

> **Remember:** HPA = pods; Karpenter/CA = compute nodes.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — IAM and interruptions

### 📌 What it is / how it works
Controller needs AWS API permissions; node role grants node infrastructure access; an interruption notification path commonly uses EventBridge/SQS to inform handling of lifecycle events.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 E[EC2 interruption event] --> EB[EventBridge]
 EB --> Q[SQS queue]
 Q --> K[Karpenter controller]
 K --> N[Drain / replace node]
```

### 🌍 Example
Spot interruption reaches controller through queue.

> **Remember:** Never over-grant node provisioning roles.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Budget and safety

### 📌 What it is / how it works
Karpenter-driven nodes can increase EC2 cost quickly. Set NodePool limits, alerts and workload resource requests before experimenting; this course intentionally skips live setup.

### 🌍 Example
A 10-replica burst could create multiple nodes.

> **Remember:** Live Karpenter labs deferred entirely.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Revision and troubleshooting concept

### 📌 What it is / how it works
Pending pods may be due to NodePool requirements, IP scarcity, quotas, IAM, unavailable instance offerings or scheduling constraints. Study controller logs conceptually.

### 🌍 Example
No compatible instance matches resource requests.

> **Remember:** Learn architecture and demo; no hands-on completion claim.

[↑ Back to contents](#contents)

---

## 🧠 Quick interview revision

- **What Karpenter solves:** Karpenter scales nodes; HPA scales pod replicas.
- **Provisioning control flow:** Accurate pod requests are essential for capacity decisions.
- **NodePool:** NodePool controls allowed choices; NodeClaim is concrete request.
- **EC2NodeClass and NodeClaim:** Do not confuse abstract NodePool with actual node.
- **Spot vs On-Demand:** Critical workloads need a deliberate interruption strategy.
- **Consolidation and disruption:** Disruption policies protect workloads from aggressive node removal.

## ✅ Theory checklist

- [ ] Explain each topic in simple terms.
- [ ] Draw and describe the key architecture diagrams without looking.
- [ ] Explain the security, reliability, cost and operational trade-offs.
- [ ] Compare similar services and describe one real application.
- [ ] Keep all practical deliverables **pending** until executed and verified.

> **Status:** Theory documented. No practical lab file has been created.
