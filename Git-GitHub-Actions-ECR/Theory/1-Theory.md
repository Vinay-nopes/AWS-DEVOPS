# Git, GitHub Actions and Amazon ECR — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 20

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Explain secure CI/CD from a Git commit to a scanned container image in ECR.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Git, GitHub Actions and Amazon ECR |
| Day | 20 |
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
| 01 | [Git and source control](#topic-01) |
| 02 | [Branches, PRs, merge and rebase](#topic-02) |
| 03 | [CI versus CD](#topic-03) |
| 04 | [GitHub Actions structure](#topic-04) |
| 05 | [GitHub secrets and secure workflows](#topic-05) |
| 06 | [OIDC federation to AWS](#topic-06) |
| 07 | [ECR repositories and tags](#topic-07) |
| 08 | [Image scanning and lifecycle](#topic-08) |
| 09 | [End-to-end pipeline](#topic-09) |
| 10 | [Cost and troubleshooting](#topic-10) |

---

<a id="topic-01"></a>
## 01 — Git and source control

### 📌 What it is / how it works
Git records snapshots and branches for collaboration. A commit captures source changes; remote GitHub stores shared history.

### 🌍 Example
Feature branches protect stable main branch.

> **Remember:** A commit is version history, not a deployment.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Branches, PRs, merge and rebase

### 📌 What it is / how it works
Branches isolate work, pull requests enable review and checks. **Merge** preserves branch ancestry; **rebase** reapplies commits to a new base, rewriting commit IDs.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 F[Feature branch commits] --> PR[Pull request review]
 PR --> CI[Tests and checks]
 CI --> M[Merge to main]
```

### 🌍 Example
A developer opens a PR before merging application code.

> **Remember:** Avoid rebasing shared history without coordination.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — CI versus CD

### 📌 What it is / how it works
**Continuous integration** validates changes through automated tests/builds. **Continuous delivery/deployment** prepares/releases validated artifacts, with differing approval automation.

### 🌍 Example
A push runs tests and image build, then publishes to registry.

> **Remember:** Green CI does not prove a production rollout succeeded.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — GitHub Actions structure

### 📌 What it is / how it works
A workflow YAML file defines triggers (`on`), jobs, steps and runners. Jobs can depend on other jobs; actions are reusable steps; caches reduce repeated setup time.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 P[Push or PR] --> W[GitHub Actions workflow]
 W --> T[Test job]
 T --> B[Build and scan]
 B --> R[Push image to ECR]
```

### 🌍 Example
Workflow runs test → docker build → push.

> **Remember:** Constrain `permissions` to the minimum needed.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — GitHub secrets and secure workflows

### 📌 What it is / how it works
Repository/environment secrets are encrypted configuration values for actions, but AWS static keys should not be stored if OIDC can be used. Pin or vet actions and restrict write permissions.

### 🌍 Example
Use short-lived credentials rather than `AWS_SECRET_ACCESS_KEY`.

> **Remember:** Workflow and third-party action permissions are part of the supply chain.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — OIDC federation to AWS

### 📌 What it is / how it works
GitHub Actions obtains an OIDC token; AWS IAM trusts the configured GitHub identity provider and evaluates the role trust policy's audience and subject. STS returns temporary credentials to workflow.

### 🏗️ Architecture / workflow

```mermaid
sequenceDiagram
 participant G as GitHub Actions
 participant O as GitHub OIDC
 participant S as AWS STS
 participant E as Amazon ECR
 G->>O: Request OIDC token
 O-->>G: Signed identity token
 G->>S: AssumeRoleWithWebIdentity
 S-->>G: Temporary AWS credentials
 G->>E: Authenticate and push image
```

### 🌍 Example
Only `Vinay-nopes/AWS-DEVOPS` main-branch workflow may assume the ECR role.

> **Remember:** No long-lived AWS keys are necessary.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — ECR repositories and tags

### 📌 What it is / how it works
Amazon ECR stores OCI-compatible container images. Use meaningful tags and ideally immutable digests for traceable deployments; restrict repository access and lifecycle old images.

### 🌍 Example
CI tags image with Git commit SHA.

> **Remember:** Image tag alone can be overwritten unless immutability is configured.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Image scanning and lifecycle

### 📌 What it is / how it works
Scanning detects known package vulnerabilities, subject to scan mode and database coverage. Lifecycle policies clean unused images; scanning does not guarantee a secure app.

### 🌍 Example
Review high-severity image findings before releasing.

> **Remember:** Scan results need triage, not blind trust.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — End-to-end pipeline

### 📌 What it is / how it works
Commit → GitHub Actions tests → Docker build → vulnerability check → AWS OIDC role → ECR login → push image → later deployment tool pulls digest. Keep build and deploy stages distinct.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 G[Git push] --> A[Actions: test/build]
 A --> O[OIDC to AWS STS]
 O --> E[ECR image repository]
 E --> K[Later: Kubernetes deployment]
```

### 🌍 Example
ECR artifact later runs on EKS.

> **Remember:** An image in ECR is not proof it is running.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Cost and troubleshooting

### 📌 What it is / how it works
Check workflow trigger, branch permissions, `id-token: write`, OIDC trust conditions, ECR region, image URI and repository policy. GitHub Actions minutes/storage and ECR storage/scanning may cost money.

### 🌍 Example
OIDC AccessDenied: inspect `sub` and `aud` conditions.

> **Remember:** Choose consistent region for ECR and target workload.

[↑ Back to contents](#contents)

---

## 🧠 Quick interview revision

- **Git and source control:** A commit is version history, not a deployment.
- **Branches, PRs, merge and rebase:** Avoid rebasing shared history without coordination.
- **CI versus CD:** Green CI does not prove a production rollout succeeded.
- **GitHub Actions structure:** Constrain `permissions` to the minimum needed.
- **GitHub secrets and secure workflows:** Workflow and third-party action permissions are part of the supply chain.
- **OIDC federation to AWS:** No long-lived AWS keys are necessary.

## ✅ Theory checklist

- [ ] Explain each topic in simple terms.
- [ ] Draw and describe the key architecture diagrams without looking.
- [ ] Explain the security, reliability, cost and operational trade-offs.
- [ ] Compare similar services and describe one real application.
- [ ] Keep all practical deliverables **pending** until executed and verified.

> **Status:** Theory documented. No practical lab file has been created.
