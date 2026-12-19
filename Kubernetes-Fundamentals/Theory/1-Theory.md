# Kubernetes Fundamentals — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 21

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Understand local clusters, core objects, networking, probes, rollouts and HPA.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Kubernetes Fundamentals |
| Day | 21 |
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
| 01 | [Why Kubernetes?](#topic-01) |
| 02 | [Control plane architecture](#topic-02) |
| 03 | [Worker nodes and kubelet](#topic-03) |
| 04 | [Pods, ReplicaSets and Deployments](#topic-04) |
| 05 | [Service types and Ingress](#topic-05) |
| 06 | [ConfigMaps and Secrets](#topic-06) |
| 07 | [Requests, limits and scheduling](#topic-07) |
| 08 | [Readiness, liveness and startup probes](#topic-08) |
| 09 | [Rollouts and rollback](#topic-09) |
| 10 | [HPA, namespaces and RBAC](#topic-10) |
| 11 | [Local kind and troubleshooting](#topic-11) |

---

<a id="topic-01"></a>
## 01 — Why Kubernetes?

### 📌 What it is / how it works
Kubernetes orchestrates containers across nodes, reconciling declared workloads to desired state. It schedules pods, enables service discovery, updates and self-healing.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 U[User deployment YAML] --> API[Kubernetes API server]
 API --> K[Controllers and scheduler]
 K --> N[Worker nodes and Pods]
```

### 🌍 Example
Three API replicas continue to run after one pod fails.

> **Remember:** Docker builds/runs containers; Kubernetes manages desired container workloads.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Control plane architecture

### 📌 What it is / how it works
**API server** handles requests, **etcd** stores cluster state, **scheduler** chooses nodes, **controller manager** reconciles objects. A cloud controller manager may integrate with a provider.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 C[kubectl] --> A[API server]
 A <--> E[(etcd)]
 A --> S[Scheduler]
 A --> CM[Controller manager]
 S --> N[Node assignment]
 CM --> A
```

### 🌍 Example
A new pending Pod receives node placement via scheduler.

> **Remember:** Control plane decides; nodes execute.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Worker nodes and kubelet

### 📌 What it is / how it works
The **kubelet** ensures assigned pods run, a container runtime launches containers, and kube-proxy or equivalent networking implementations support service traffic.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 A[API server] --> K[kubelet on worker node]
 K --> R[Container runtime]
 R --> P1[Pod A]
 R --> P2[Pod B]
```

### 🌍 Example
A node runs two application pods and reports status.

> **Remember:** Kubelet lives on a node; scheduler is control-plane component.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Pods, ReplicaSets and Deployments

### 📌 What it is / how it works
**Pod** is smallest deployable unit of one or more closely coupled containers. **ReplicaSet** maintains replica count; **Deployment** manages ReplicaSets for declarative updates and rollback.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 D[Deployment] --> R[ReplicaSet]
 R --> P1[Pod 1]
 R --> P2[Pod 2]
 R --> P3[Pod 3]
```

### 🌍 Example
Deployment replicas=3 maintains three web pods.

> **Remember:** Edit Deployment, not individual managed pods.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — Service types and Ingress

### 📌 What it is / how it works
**ClusterIP** exposes inside cluster; **NodePort** opens a port on node IPs; **LoadBalancer** requests an external LB when integrated; **Ingress** declares HTTP routing handled by an installed controller.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 B[Browser] --> IC[Ingress controller]
 IC --> S[ClusterIP Service]
 S --> P1[Pod A]
 S --> P2[Pod B]
```

### 🌍 Example
Ingress routes `/api` to ClusterIP service.

> **Remember:** Ingress resource requires a controller; LoadBalancer depends on integration.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — ConfigMaps and Secrets

### 📌 What it is / how it works
ConfigMaps store non-sensitive configuration; Kubernetes Secrets hold sensitive values but require RBAC, encryption-at-rest considerations and safe delivery. Both can be mounted or exposed through environment configuration.

### 🌍 Example
Separate app config from credentials.

> **Remember:** Base64 encoding of Secret manifests is not encryption.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — Requests, limits and scheduling

### 📌 What it is / how it works
Requests guide scheduling and reserved resource accounting; limits constrain consumption. Memory-limit excess can cause OOMKilled; insufficient request capacity leaves pods Pending.

### 🌍 Example
App requests 100m CPU and 128Mi memory.

> **Remember:** A resource limit is not the same as a request.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Readiness, liveness and startup probes

### 📌 What it is / how it works
**Readiness** determines if Pod should receive Service traffic; **liveness** restarts unresponsive containers; **startup** gives slow processes time to initialize before other probes.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 P[Pod starts] --> S[Startup probe if configured]
 S --> R[Readiness probe]
 R -->|Ready| T[Service traffic]
 R -->|Not ready| N[Removed from ready endpoints]
 P --> L[Liveness probe]
 L -->|Failure threshold| X[Container restart]
```

### 🌍 Example
Readiness fails during DB migration but Pod is not restarted unnecessarily.

> **Remember:** Liveness is restart behavior; readiness is traffic eligibility.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Rollouts and rollback

### 📌 What it is / how it works
A Deployment rolling update replaces pods gradually under its strategy; rollout status tracks progress; rollback switches to a previous revision when recorded.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 D1[Deployment v1] --> U[Rolling update]
 U --> V2[Pods v2]
 V2 -->|Failure| RB[Rollback to prior revision]
```

### 🌍 Example
Bad v2 image leads to rollout undo.

> **Remember:** Update strategy depends on available healthy capacity.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — HPA, namespaces and RBAC

### 📌 What it is / how it works
**HPA** scales Pod replicas using metrics and needs working metrics APIs. Namespaces separate logical resource groups; Kubernetes RBAC grants actions through Roles/RoleBindings and ClusterRoles/ClusterRoleBindings.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 M[Metrics server] --> H[Horizontal Pod Autoscaler]
 H --> D[Deployment replicas]
 D --> P[Pods]
```

### 🌍 Example
HPA scales web pods 2→5 while CPU rises.

> **Remember:** HPA scales pods, not underlying EC2 nodes.

[↑ Back to contents](#contents)

---

<a id="topic-11"></a>
## 11 — Local kind and troubleshooting

### 📌 What it is / how it works
kind runs Kubernetes nodes in local Docker containers, avoiding EKS cost. Diagnose Pending, CrashLoopBackOff, ImagePullBackOff and OOMKilled using `kubectl get`, `describe`, events and logs.

### 🌍 Example
Run a kind cluster on a laptop.

> **Remember:** Local Kubernetes is ideal for fundamentals and repeated failures.

[↑ Back to contents](#contents)

---

## 🧠 Quick interview revision

- **Why Kubernetes?:** Docker builds/runs containers; Kubernetes manages desired container workloads.
- **Control plane architecture:** Control plane decides; nodes execute.
- **Worker nodes and kubelet:** Kubelet lives on a node; scheduler is control-plane component.
- **Pods, ReplicaSets and Deployments:** Edit Deployment, not individual managed pods.
- **Service types and Ingress:** Ingress resource requires a controller; LoadBalancer depends on integration.
- **ConfigMaps and Secrets:** Base64 encoding of Secret manifests is not encryption.

## ✅ Theory checklist

- [ ] Explain each topic in simple terms.
- [ ] Draw and describe the key architecture diagrams without looking.
- [ ] Explain the security, reliability, cost and operational trade-offs.
- [ ] Compare similar services and describe one real application.
- [ ] Keep all practical deliverables **pending** until executed and verified.

> **Status:** Theory documented. No practical lab file has been created.
