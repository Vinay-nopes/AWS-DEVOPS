# Helm and Argo CD GitOps — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 25

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Explain Helm packages and GitOps reconciliation with Argo CD.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Helm and Argo CD GitOps |
| Day | 25 |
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
| 01 | [Why Helm?](#topic-01) |
| 02 | [Chart structure](#topic-02) |
| 03 | [Values and templates](#topic-03) |
| 04 | [Releases and revisions](#topic-04) |
| 05 | [GitOps principles](#topic-05) |
| 06 | [Argo CD applications](#topic-06) |
| 07 | [Manual vs automated sync](#topic-07) |
| 08 | [Helm with Argo CD](#topic-08) |
| 09 | [Security and secret handling](#topic-09) |
| 10 | [Operational troubleshooting](#topic-10) |

---

<a id="topic-01"></a>
## 01 — Why Helm?

### 📌 What it is / how it works
Helm manages packaged Kubernetes resources called **charts**, supports parameterized releases and tracks revision history for upgrades and rollbacks.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 C[Helm chart] --> V[Values]
 V --> T[Rendered Kubernetes manifests]
 T --> K[Kubernetes API]
```

### 🌍 Example
Install a web service and config with one chart.

> **Remember:** Helm templates resources; Kubernetes runs them.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Chart structure

### 📌 What it is / how it works
A chart commonly contains `Chart.yaml` metadata, `values.yaml` defaults, `templates/` manifests and optional dependencies. Templates insert values into YAML.

### 🌍 Example
Replica count and image tag come from values.

> **Remember:** Use `helm template` or lint to inspect generated manifests.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Values and templates

### 📌 What it is / how it works
Override chart defaults with values files or `--set`, using safe naming and consistent resource selectors. Chart templates use Go templating constructs.

### 🌍 Example
`replicaCount: 3` generates Deployment spec.

> **Remember:** Templating does not validate runtime health.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Releases and revisions

### 📌 What it is / how it works
A Helm **release** is an installed chart instance with revision history. Install, upgrade and rollback change Kubernetes objects via rendered manifests.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 V1[Release revision 1] --> V2[Upgrade revision 2]
 V2 -->|Failure| R[Rollback to earlier revision]
```

### 🌍 Example
Upgrade image v1 to v2; rollback if errors.

> **Remember:** A rollback returns manifests, but may not reverse external data changes.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — GitOps principles

### 📌 What it is / how it works
GitOps stores desired deployment state in version control; a controller compares desired manifests with live cluster resources and reconciles differences.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 D[Developer PR and merge] --> G[Git desired state]
 G --> A[Argo CD controller]
 A --> K[Kubernetes live state]
 K -->|Observed state| A
```

### 🌍 Example
Changing Git deployment image tag drives a cluster update.

> **Remember:** Git commit is desired state, controller applies it.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — Argo CD applications

### 📌 What it is / how it works
An Argo CD **Application** defines source repo/path/revision and destination cluster/namespace, plus sync policies. Health and sync status are separate signals.

### 🌍 Example
An app tracks `apps/store/overlays/dev`.

> **Remember:** Synced means manifests agree; Healthy means health checks pass.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — Manual vs automated sync

### 📌 What it is / how it works
Manual sync needs action; automated sync can apply changes when Git diverges. Prune and self-heal options determine removal and correction of drift.

### 🌍 Example
Git changes image tag, Argo CD updates Deployment.

> **Remember:** Automatic pruning can delete resources; review policies.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Helm with Argo CD

### 📌 What it is / how it works
Argo CD can render Helm charts from Git or a chart repository and manage the resulting Kubernetes objects declaratively. Avoid conflicting direct Helm upgrades on the same resources.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 G[Git Helm chart + values] --> A[Argo CD]
 A --> H[Render manifests]
 H --> K[Kubernetes deployment]
```

### 🌍 Example
Argo app points at a Helm chart with environment values.

> **Remember:** One controller should own release state.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Security and secret handling

### 📌 What it is / how it works
Protect Git branch reviews, restrict Argo CD credentials and namespaces, do not store plaintext secrets in values files, and use suitable secret integration/rotation.

### 🌍 Example
External Secrets or sealed secret workflows keep secrets out of plain Git.

> **Remember:** GitOps does not make plaintext YAML secrets safe.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Operational troubleshooting

### 📌 What it is / how it works
Check `OutOfSync`, `Missing`, `Degraded`, invalid templates, RBAC and image pull errors. Argo CD/Helm can run locally on kind, avoiding cloud cluster charges.

### 🌍 Example
Application shows Degraded after bad readiness probe.

> **Remember:** Versioned desired state aids audit and rollback.

[↑ Back to contents](#contents)

---

## 🧠 Quick interview revision

- **Why Helm?:** Helm templates resources; Kubernetes runs them.
- **Chart structure:** Use `helm template` or lint to inspect generated manifests.
- **Values and templates:** Templating does not validate runtime health.
- **Releases and revisions:** A rollback returns manifests, but may not reverse external data changes.
- **GitOps principles:** Git commit is desired state, controller applies it.
- **Argo CD applications:** Synced means manifests agree; Healthy means health checks pass.

## ✅ Theory checklist

- [ ] Explain each topic in simple terms.
- [ ] Draw and describe the key architecture diagrams without looking.
- [ ] Explain the security, reliability, cost and operational trade-offs.
- [ ] Compare similar services and describe one real application.
- [ ] Keep all practical deliverables **pending** until executed and verified.

> **Status:** Theory documented. No practical lab file has been created.
