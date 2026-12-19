# Amazon RDS — Theory Documentation

### AWS Cloud Engineering & DevOps | Day 12

![Theory](https://img.shields.io/badge/Status-Theory_Only-blue) ![Labs](https://img.shields.io/badge/Labs-Not_Started-yellow)

> **Goal:** Understand secure managed relational databases

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Amazon RDS |
| Day | 12 |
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
| 01 | [RDS overview](#topic-01) |
| 02 | [Engines and sizing](#topic-02) |
| 03 | [Private networking](#topic-03) |
| 04 | [Security groups](#topic-04) |
| 05 | [Multi-AZ](#topic-05) |
| 06 | [Read replicas](#topic-06) |
| 07 | [Backups and recovery](#topic-07) |
| 08 | [Parameter groups](#topic-08) |
| 09 | [Encryption and passwords](#topic-09) |
| 10 | [Costs and cleanup](#topic-10) |

---

<a id="topic-01"></a>
## 01 — RDS overview

### 📌 Concept and working
Amazon RDS manages provisioning and many administrative tasks for supported relational databases; users still manage data, schema, queries, authentication and access.

### 🌍 Example
Application stores order records in PostgreSQL.

> **Remember:** RDS is managed SQL, not object storage.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Engines and sizing

### 📌 Concept and working
Engines include PostgreSQL, MySQL, MariaDB, SQL Server and Oracle; choose compatible instance class and storage for workload.

### 🌍 Example
Postgres on appropriately sized RDS instance.

> **Remember:** Classes and pricing vary by region.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Private networking

### 📌 Concept and working
Use DB subnet groups in a VPC, usually across at least two AZs, with public accessibility disabled for private workloads.

### 🌍 Example
App reaches private RDS endpoint inside VPC.

> **Remember:** Subnet group and SG perform different functions.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Security groups

### 📌 Concept and working
Allow DB TCP 5432 from application security group, not the internet. Database login credentials are distinct from IAM management access.

### 🌍 Example
EC2 `sg-app` → RDS `sg-db` on 5432.

> **Remember:** Network allow does not replace DB authentication.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — Multi-AZ

### 📌 Concept and working
Traditional Multi-AZ instance deployment has a standby in another AZ for high availability and failover, not ordinary read scaling. Multi-AZ DB clusters support other read capabilities.

### 🌍 Example
Standby becomes primary after failure.

> **Remember:** HA ≠ read scaling.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — Read replicas

### 📌 Concept and working
Replicas offload eligible read workloads and can lag behind primary; not equivalent to a standby in traditional Multi-AZ.

### 🌍 Example
Analytics read from replica.

> **Remember:** Replication lag affects freshness.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — Backups and recovery

### 📌 Concept and working
Automated backups support point-in-time recovery within retention; manual snapshots persist until deletion. Restore generally creates a new DB and endpoint.

### 🌍 Example
Restore after accidental deletion.

> **Remember:** A snapshot is not a live standby.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Parameter groups

### 📌 Concept and working
Groups tune engine settings; some changes need reboot. Monitoring connections, storage and CPU helps diagnose issues.

### 🌍 Example
High connections can cause API timeouts.

> **Remember:** Parameter group ≠ subnet group.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Encryption and passwords

### 📌 Concept and working
Encrypt at rest, use TLS for traffic where configured, and store credentials in Secrets Manager instead of source.

### 🌍 Example
EC2 reads secret at runtime.

> **Remember:** At-rest encryption does not automatically imply TLS.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Costs and cleanup

### 📌 Concept and working
DB instance, storage, backups and replicas can accrue charges. Retained snapshots and backups may remain after instance deletion.

### 🌍 Example
Check snapshots after deleting lab DB.

> **Remember:** A stopped RDS instance is not automatically cost-free.

[↑ Back to contents](#contents)

---

## 🧠 Interview revision

- **RDS overview:** RDS is managed SQL, not object storage.
- **Engines and sizing:** Classes and pricing vary by region.
- **Private networking:** Subnet group and SG perform different functions.
- **Security groups:** Network allow does not replace DB authentication.
- **Multi-AZ:** HA ≠ read scaling.

## ✅ Theory checklist

- [ ] Explain every listed concept in my own words.
- [ ] Describe a relevant real-world example and the major trade-offs.
- [ ] Distinguish commonly confused services and security responsibilities.
- [ ] Understand what will be tested in a future practical lab.

> **Status:** Theory documented; practical lab intentionally not created.
