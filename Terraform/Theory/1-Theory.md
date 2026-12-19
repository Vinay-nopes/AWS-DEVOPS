# Terraform Basics and Advanced — Theory Documentation

### AWS Cloud Engineering & DevOps | Day 16–17

![Theory](https://img.shields.io/badge/Status-Theory_Only-blue) ![Labs](https://img.shields.io/badge/Labs-Not_Started-yellow)

> **Goal:** Manage AWS infrastructure as versioned code

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Terraform Basics and Advanced |
| Day | 16–17 |
| Priority | MUST STUDY |
| AWS Region | `ap-southeast-2` (Sydney), where applicable |
| Learning mode | Theory only; no infrastructure created |
| Practical work | Deferred until a separate lab phase |

> [!IMPORTANT]
> These are study notes, **not evidence of executed labs**. AWS services/resources may cost money; review current pricing and free-tier eligibility before doing practical work.

<a id="contents"></a>
## 📑 Contents

| # | Theory topic |
|---|---|
| 01 | [Infrastructure as Code](#topic-01) |
| 02 | [HCL and files](#topic-02) |
| 03 | [Providers resources data](#topic-03) |
| 04 | [Variables locals outputs](#topic-04) |
| 05 | [Initialization and validation](#topic-05) |
| 06 | [Plan apply destroy](#topic-06) |
| 07 | [State and drift](#topic-07) |
| 08 | [AWS provider](#topic-08) |
| 09 | [Modules](#topic-09) |
| 10 | [count and for_each](#topic-10) |
| 11 | [Remote state and locks](#topic-11) |
| 12 | [Environments](#topic-12) |
| 13 | [Secrets and gitignore](#topic-13) |
| 14 | [Safe team workflow](#topic-14) |

---

<a id="topic-01"></a>
## 01 — Infrastructure as Code

### 📌 Concept and working
Define desired infrastructure in versioned HCL configuration rather than clicking through console each time.

### 🌍 Example
Describe S3 and EC2 consistently.

> **Remember:** Terraform itself does not remove AWS charges.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — HCL and files

### 📌 Concept and working
`main.tf`, `variables.tf`, `outputs.tf`, `versions.tf` are conventional files loaded together in a module.

### 🌍 Example
Use `versions.tf` for required provider version.

> **Remember:** Names organize humans, not execution order.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Providers resources data

### 📌 Concept and working
Provider communicates with API. `resource` creates/manages infrastructure. `data` reads existing resources.

### 🌍 Example
New S3 resource plus existing VPC data lookup.

> **Remember:** Data source is not managed resource.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Variables locals outputs

### 📌 Concept and working
Inputs customize reusable config; locals share expressions; outputs expose resource attributes. Sensitive outputs still may persist in state.

### 🌍 Example
Choose `var.region` and output bucket name.

> **Remember:** Sensitive flags are not encryption.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — Initialization and validation

### 📌 Concept and working
`terraform init` installs providers/configures backend; `fmt` formats; `validate` checks configuration.

### 🌍 Example
Run init before plan.

> **Remember:** Validate cannot prove IAM permissions.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — Plan apply destroy

### 📌 Concept and working
Plan previews desired changes and may show replacements; apply performs; destroy removes managed objects, subject to AWS protections.

### 🌍 Example
Review plan before changing an EC2 instance.

> **Remember:** Destroy still needs review.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — State and drift

### 📌 Concept and working
State maps resource addresses to real remote objects, including potentially sensitive attributes. Out-of-band changes cause drift.

### 🌍 Example
Console changes a tag then plan detects it.

> **Remember:** Never publish tfstate.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — AWS provider

### 📌 Concept and working
Pin supported provider versions, use configured region `ap-southeast-2`, authenticate through IAM roles/credential chain, tag resources.

### 🌍 Example
Provider uses assumed role from AWS CLI environment.

> **Remember:** Never hardcode access keys.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Modules

### 📌 Concept and working
Child modules package reusable resources; root module supplies input values and consumes outputs.

### 🌍 Example
`modules/vpc` returns subnet IDs.

> **Remember:** Version-pin external modules.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — count and for_each

### 📌 Concept and working
`count` uses positional indices; `for_each` uses stable map/set keys, often safer against ordering changes.

### 🌍 Example
Key subnets by AZ using for_each.

> **Remember:** Address changes can cause replacement.

[↑ Back to contents](#contents)

---

<a id="topic-11"></a>
## 11 — Remote state and locks

### 📌 Concept and working
S3 backend centralizes state with versioning and restricted access. Modern Terraform supports S3 native lockfile with `use_lockfile=true`; DynamoDB locking is legacy.

### 🌍 Example
Teams share versioned state bucket.

> **Remember:** Create backend bucket separately before migration.

[↑ Back to contents](#contents)

---

<a id="topic-12"></a>
## 12 — Environments

### 📌 Concept and working
Workspaces split states using same config; separate env folders/backends usually offer clearer isolation.

### 🌍 Example
`envs/dev` and `envs/prod` with separate state keys.

> **Remember:** Workspace is not a permission boundary.

[↑ Back to contents](#contents)

---

<a id="topic-13"></a>
## 13 — Secrets and gitignore

### 📌 Concept and working
Ignore `.terraform/`, `*.tfstate*`, saved plans and sensitive `.tfvars`. Secrets can still appear in state; manage access carefully.

### 🌍 Example
Commit Terraform source without secrets.

> **Remember:** Avoid committing backend credentials.

[↑ Back to contents](#contents)

---

<a id="topic-14"></a>
## 14 — Safe team workflow

### 📌 Concept and working
Write → fmt → init → validate → plan → review → apply → verify; destroy learning resources and audit leftovers. Investigate locked state and IAM/SCP denies.

### 🌍 Example
An apply AccessDenied may reflect SCP controls.

> **Remember:** Never force-unlock an actively used state.

[↑ Back to contents](#contents)

---

## 🧠 Interview revision

- **Infrastructure as Code:** Terraform itself does not remove AWS charges.
- **HCL and files:** Names organize humans, not execution order.
- **Providers resources data:** Data source is not managed resource.
- **Variables locals outputs:** Sensitive flags are not encryption.
- **Initialization and validation:** Validate cannot prove IAM permissions.

## ✅ Theory checklist

- [ ] Explain every listed concept in my own words.
- [ ] Describe a relevant real-world example and the major trade-offs.
- [ ] Distinguish commonly confused services and security responsibilities.
- [ ] Understand what will be tested in a future practical lab.

> **Status:** Theory documented; practical lab intentionally not created.
