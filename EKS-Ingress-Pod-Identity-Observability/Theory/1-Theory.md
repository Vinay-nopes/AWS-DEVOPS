# EKS Ingress, Pod Identity and Observability — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 23

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Understand ALB ingress, workload-specific IAM and pod monitoring.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | EKS Ingress, Pod Identity and Observability |
| Day | 23 |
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
| 01 | [Ingress traffic architecture](#topic-01) |
| 02 | [AWS Load Balancer Controller](#topic-02) |
| 03 | [Ingress routing and health checks](#topic-03) |
| 04 | [Node role versus Pod role](#topic-04) |
| 05 | [IRSA architecture](#topic-05) |
| 06 | [EKS Pod Identity](#topic-06) |
| 07 | [Container Insights](#topic-07) |
| 08 | [Prometheus and Grafana concepts](#topic-08) |
| 09 | [Network policies](#topic-09) |
| 10 | [Common failures and cleanup](#topic-10) |

---

<a id="topic-01"></a>
## 01 — Ingress traffic architecture

### 📌 What it is / how it works
An Ingress resource defines HTTP routing rules; the AWS Load Balancer Controller can reconcile qualifying Ingress objects into an AWS ALB and associated target groups.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 U[User HTTPS] --> A[Application Load Balancer]
 A --> T[Target group]
 T --> S[Kubernetes Service]
 S --> P1[Pod A]
 S --> P2[Pod B]
 C[AWS Load Balancer Controller] -->|Reconciles Ingress| A
```

### 🌍 Example
`/api` routes to backend Service.

> **Remember:** Ingress alone does not create a reachable ALB without controller and AWS permissions.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — AWS Load Balancer Controller

### 📌 What it is / how it works
Runs in cluster and watches supported Ingress/Service resources, requesting ALB/NLB-related AWS resources using an IAM role. Subnet tagging, security groups and controller permissions matter.

### 🌍 Example
Controller discovers the public subnets intended for ALB.

> **Remember:** Controller-managed AWS LBs can remain billable if cleanup fails.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Ingress routing and health checks

### 📌 What it is / how it works
An Ingress can map hosts/paths to services; target group health and security rules must align. TLS certificate association may use ACM, with region-specific constraints for regional ALB.

### 🌍 Example
`shop.example.com/api` reaches API pods.

> **Remember:** Investigate ALB 503 through target health and rules.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Node role versus Pod role

### 📌 What it is / how it works
The node IAM role supports node infrastructure tasks. Applications should receive only workload-specific AWS permissions via **EKS Pod Identity** or **IRSA**, not broad node role credentials.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 N[EC2 worker node role] --> INF[Node infrastructure permissions]
 P1[Reporting Pod] --> ID[Pod Identity or IRSA]
 ID --> R[Restricted IAM role]
 R --> S3[Allowed S3 prefix]
 P2[Other Pod] --> DENY[No S3 permission]
```

### 🌍 Example
One pod reads S3 while another must be denied.

> **Remember:** Least-privilege pod credentials avoid shared node-level access.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — IRSA architecture

### 📌 What it is / how it works
IAM Roles for Service Accounts uses an OIDC issuer associated with EKS and a trust policy constrained to Kubernetes service-account identity. A projected token enables web identity role assumption.

### 🏗️ Architecture / workflow

```mermaid
sequenceDiagram
 participant P as Pod with ServiceAccount
 participant O as EKS OIDC issuer
 participant S as AWS STS
 participant A as Amazon S3
 O-->>P: Signed service-account token
 P->>S: AssumeRoleWithWebIdentity
 S-->>P: Temporary role credentials
 P->>A: Authorized GetObject
```

### 🌍 Example
`reports-reader` service account is mapped to a narrow IAM role.

> **Remember:** IRSA needs correct trust conditions and OIDC provider.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — EKS Pod Identity

### 📌 What it is / how it works
Pod Identity associates a service account with an IAM role and uses the Pod Identity Agent and service-side association to supply short-lived credentials. It avoids some per-cluster OIDC provider setup, subject to support and node prerequisites.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 P[Pod service account] --> A[Pod Identity Agent]
 A --> S[EKS Auth / IAM role]
 S --> C[Temporary credentials]
 C --> AWS[AWS service]
```

### 🌍 Example
Bind app service account to S3-reader IAM role.

> **Remember:** Choose Pod Identity or IRSA based on environment and feature compatibility.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — Container Insights

### 📌 What it is / how it works
CloudWatch Container Insights collects selected cluster, node, pod and container metrics/logs when configured. Logs and detailed telemetry can cost money.

### 🌍 Example
Track pod CPU and memory and find a noisy deployment.

> **Remember:** Metrics require a working collection agent and permissions.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Prometheus and Grafana concepts

### 📌 What it is / how it works
Prometheus scrapes configured metrics endpoints and stores time-series data; Grafana visualizes metrics and dashboards. Alerting and persistence require more setup.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 A[App /metrics] --> P[Prometheus scrape]
 P --> G[Grafana dashboard]
```

### 🌍 Example
Dashboard HTTP request rate and p95 latency.

> **Remember:** Deep Prometheus/Grafana installation deferred.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Network policies

### 📌 What it is / how it works
NetworkPolicy declares allowed traffic between selected pods/namespaces and endpoints when a compatible network implementation enforces it. It is not the same as an EC2 security group.

### 🌍 Example
Only API pods may contact DB pods.

> **Remember:** A NetworkPolicy without supporting enforcement may not work.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Common failures and cleanup

### 📌 What it is / how it works
For unhealthy Ingress, inspect controller logs, Service endpoints, ALB target health, subnet discovery, IAM and SG rules. Remove Kubernetes ingress/controllers as needed, then verify ALBs and nodes are gone after Terraform destroy.

### 🌍 Example
ALB persists after cluster deletion because controller cleanup failed.

> **Remember:** Always audit chargeable load balancers and node resources.

[↑ Back to contents](#contents)

---

## 🧠 Quick interview revision

- **Ingress traffic architecture:** Ingress alone does not create a reachable ALB without controller and AWS permissions.
- **AWS Load Balancer Controller:** Controller-managed AWS LBs can remain billable if cleanup fails.
- **Ingress routing and health checks:** Investigate ALB 503 through target health and rules.
- **Node role versus Pod role:** Least-privilege pod credentials avoid shared node-level access.
- **IRSA architecture:** IRSA needs correct trust conditions and OIDC provider.
- **EKS Pod Identity:** Choose Pod Identity or IRSA based on environment and feature compatibility.

## ✅ Theory checklist

- [ ] Explain each topic in simple terms.
- [ ] Draw and describe the key architecture diagrams without looking.
- [ ] Explain the security, reliability, cost and operational trade-offs.
- [ ] Compare similar services and describe one real application.
- [ ] Keep all practical deliverables **pending** until executed and verified.

> **Status:** Theory documented. No practical lab file has been created.
