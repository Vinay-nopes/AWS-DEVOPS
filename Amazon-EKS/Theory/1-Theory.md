# Amazon EKS — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 22

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Explain managed Kubernetes control plane, nodes, add-ons, networking and access.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Amazon EKS |
| Day | 22 |
| AWS Region | `ap-southeast-2` (Sydney), where applicable |
| Priority | MUST STUDY |
| Learning mode | Theory only; architectural diagrams included |
| Practical deliverable | Deferred to separate lab phase |

> [!IMPORTANT]
> **Theory only.** No labs have been performed and no cloud resources created for this module. Architecture diagrams use GitHub-supported Mermaid rendering. Confirm eligibility and charges before any future lab.

<a id="contents"></a>
## 📑 Contents

| # | Topic |
|---|---|
| 01 | [EKS shared responsibility](#topic-01) |
| 02 | [Control plane and API endpoint](#topic-02) |
| 03 | [Managed node groups and Fargate](#topic-03) |
| 04 | [VPC CNI and pod networking](#topic-04) |
| 05 | [CoreDNS and kube-proxy](#topic-05) |
| 06 | [Access entries, IAM and RBAC](#topic-06) |
| 07 | [ECR images in EKS](#topic-07) |
| 08 | [Capacity, scaling and high availability](#topic-08) |
| 09 | [Security, logging and cost](#topic-09) |
| 10 | [Create-cluster conceptual workflow](#topic-10) |

---

<a id="topic-01"></a>
## 01 — EKS shared responsibility

### 📌 What it is / how it works
EKS manages Kubernetes control plane infrastructure and availability; customers manage worker capacity, app manifests, policies and many add-ons depending on setup.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 U[kubectl / IaC] --> CP[EKS managed control plane]
 CP --> NG[Managed node group]
 NG --> N1[EC2 worker node A]
 NG --> N2[EC2 worker node B]
 N1 --> P1[Application pods]
 N2 --> P2[Application pods]
```

### 🌍 Example
A managed cluster runs app pods on EC2 worker nodes.

> **Remember:** Managed control plane does not mean AWS manages your application.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Control plane and API endpoint

### 📌 What it is / how it works
The EKS control plane exposes a Kubernetes API endpoint with public/private accessibility configuration. Access depends on networking and authorization.

### 🌍 Example
An admin updates kubeconfig to reach the cluster API.

> **Remember:** API reachability and Kubernetes authorization are separate.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Managed node groups and Fargate

### 📌 What it is / how it works
Managed node groups automate aspects of EC2 node lifecycle but nodes remain chargeable. EKS Fargate runs eligible pods without managing EC2 nodes, with constraints and a different cost model.

### 🌍 Example
A small managed node group spans two AZs.

> **Remember:** EKS cluster fee is separate from workload compute.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — VPC CNI and pod networking

### 📌 What it is / how it works
The Amazon VPC CNI typically assigns VPC-routable IP addresses to pods on EC2 nodes. ENI/IP limits and subnet sizing constrain pod density; use compatible add-on configuration.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 V[VPC private subnets] --> N[EC2 node ENI]
 N --> C[VPC CNI]
 C --> P1[Pod IP 10.x.x.21]
 C --> P2[Pod IP 10.x.x.22]
```

### 🌍 Example
Small private subnets may exhaust addresses before CPU.

> **Remember:** Pod IP demand must be included in VPC planning.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — CoreDNS and kube-proxy

### 📌 What it is / how it works
CoreDNS resolves cluster service names. kube-proxy implements supported Service data-path rules where used; alternatives may provide equivalent behavior.

### 🌍 Example
An application connects to `db.default.svc.cluster.local`.

> **Remember:** Cluster DNS and Service routing solve different problems.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — Access entries, IAM and RBAC

### 📌 What it is / how it works
EKS **access entries** can map IAM principals to Kubernetes cluster access via supported access policies or Kubernetes groups. Kubernetes RBAC then controls object operations as applicable.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 U[IAM principal] --> E[EKS access entry]
 E --> A[Access policy or Kubernetes group]
 A --> API[Kubernetes API actions]
```

### 🌍 Example
DevOps IAM role can view nodes but a limited user only namespaces.

> **Remember:** IAM identity is not automatically cluster-admin.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — ECR images in EKS

### 📌 What it is / how it works
Nodes/pod runtime pull images from ECR using suitable credentials and connectivity. A Deployment references a full ECR image URI/tag or digest.

### 🌍 Example
App deployed from GitHub Actions-built ECR image.

> **Remember:** ECR push success ≠ image pull success on nodes.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Capacity, scaling and high availability

### 📌 What it is / how it works
Place worker nodes across AZs and plan capacity for control-plane and workload limits. HPA scales pods; node provisioning tools scale compute capacity.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 H[HPA] --> P[More Pod replicas]
 P -->|Unschedulable| C[Node scaler]
 C --> N[Additional EC2 nodes]
```

### 🌍 Example
More pods pending triggers investigation of free node resources.

> **Remember:** Node count and Pod replica count are different.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Security, logging and cost

### 📌 What it is / how it works
Use least-privilege IAM, appropriate endpoint access, network controls and audit/operational logging. EKS control plane, nodes, LBs and data transfers can cost money.

### 🌍 Example
Cluster left running after study causes ongoing fees.

> **Remember:** High-cost EKS labs are optional, not implicitly completed.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Create-cluster conceptual workflow

### 📌 What it is / how it works
IaC VPC/subnets → EKS cluster and access → managed nodes/add-ons → kubeconfig → image Deployment → verify pods/Services → cleanup. Terraform destroy may need workload controllers/LBs removed first.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 V[VPC and subnets] --> E[EKS cluster]
 E --> N[Node group and add-ons]
 N --> K[kubeconfig access]
 K --> D[Deploy ECR image]
 D --> X[Verify and remove resources]
```

### 🌍 Example
Build locally in kind if budget/account prevents EKS.

> **Remember:** Record an unrun EKS lab as pending, never successful.

[↑ Back to contents](#contents)

---

## 🧠 Quick interview revision

- **EKS shared responsibility:** Managed control plane does not mean AWS manages your application.
- **Control plane and API endpoint:** API reachability and Kubernetes authorization are separate.
- **Managed node groups and Fargate:** EKS cluster fee is separate from workload compute.
- **VPC CNI and pod networking:** Pod IP demand must be included in VPC planning.
- **CoreDNS and kube-proxy:** Cluster DNS and Service routing solve different problems.
- **Access entries, IAM and RBAC:** IAM identity is not automatically cluster-admin.

## ✅ Theory checklist

- [ ] Explain each topic in simple terms.
- [ ] Draw and describe the key architecture diagrams without looking.
- [ ] Explain the security, reliability, cost and operational trade-offs.
- [ ] Compare similar services and describe one real application.
- [ ] Keep all practical deliverables **pending** until executed and verified.

> **Status:** Theory documented. No practical lab file has been created.
