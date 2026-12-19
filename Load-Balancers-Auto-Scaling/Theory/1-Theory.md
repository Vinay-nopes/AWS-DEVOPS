# Load Balancers and Auto Scaling — Theory Documentation

### AWS Cloud Engineering & DevOps | Day 10

![Theory](https://img.shields.io/badge/Status-Theory_Only-blue) ![Labs](https://img.shields.io/badge/Labs-Not_Started-yellow)

> **Goal:** Design highly available scalable applications

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Load Balancers and Auto Scaling |
| Day | 10 |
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
| 01 | [Purpose](#topic-01) |
| 02 | [ALB versus NLB](#topic-02) |
| 03 | [Listeners and target groups](#topic-03) |
| 04 | [Health checks](#topic-04) |
| 05 | [Launch templates](#topic-05) |
| 06 | [ASG capacity settings](#topic-06) |
| 07 | [Scaling](#topic-07) |
| 08 | [Multi-AZ](#topic-08) |
| 09 | [Lifecycle hooks](#topic-09) |
| 10 | [Security and cost](#topic-10) |

---

<a id="topic-01"></a>
## 01 — Purpose

### 📌 Concept and working
A load balancer spreads client traffic among registered healthy servers; an Auto Scaling Group (ASG) maintains and adjusts EC2 instance count.

### 🌍 Example
A shopping site scales during peak traffic.

> **Remember:** Balancing distributes load; scaling changes capacity.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — ALB versus NLB

### 📌 Concept and working
**ALB** is Layer 7, understands HTTP/HTTPS and host/path routing. **NLB** is Layer 4 for TCP/UDP/TLS and suitable low-latency connection routing.

### 🌍 Example
ALB routes `/api` to API instances.

> **Remember:** HTTP routing uses ALB; raw TCP often uses NLB.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Listeners and target groups

### 📌 Concept and working
A listener accepts traffic on a protocol/port; listener rules forward to target groups containing backend targets and health-check settings.

### 🌍 Example
HTTPS 443 listener forwards to port 80 web targets.

> **Remember:** The listener and target group have different roles.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Health checks

### 📌 Concept and working
A target group probes health endpoints and avoids routing new traffic to unhealthy targets when healthy alternatives exist. ASG may replace failed instances using configured health checks.

### 🌍 Example
An app process crashes while EC2 remains running.

> **Remember:** Running instance ≠ healthy application.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — Launch templates

### 📌 Concept and working
Template stores AMI, instance type, user data, SG and instance profile used for repeatable ASG launches.

### 🌍 Example
New Nginx instances start with the same bootstrap script.

> **Remember:** ASG launches from selected template versions.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — ASG capacity settings

### 📌 Concept and working
**Min** floor, **desired** target and **max** ceiling. ASG aims to maintain healthy desired instance capacity and replaces failures.

### 🌍 Example
Min 2, desired 2, max 4.

> **Remember:** Desired must be between min and max.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — Scaling

### 📌 Concept and working
Target tracking tries to keep a metric near a target, such as average CPU 50%. Warmup lets new instances initialize before normal scaling decisions; cooldown-related controls differ by policy.

### 🌍 Example
CPU increases; group adds capacity if allowed.

> **Remember:** Scaling is not instantaneous.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Multi-AZ

### 📌 Concept and working
Put an internet-facing ALB in suitable public subnets and EC2 targets across two AZs. Route tables, SGs and private instance outbound connectivity still matter.

### 🌍 Example
AZ failure leaves capacity in the second AZ.

> **Remember:** Multi-AZ reduces single-AZ risk.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Lifecycle hooks

### 📌 Concept and working
Hooks can pause transitions for startup setup or graceful shutdown. Instance refresh gradually adopts newer launch configuration.

### 🌍 Example
Drain active jobs before termination.

> **Remember:** Hooks are concept-only in this study day.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Security and cost

### 📌 Concept and working
ALB hours/usage, EC2, IPv4 and transfer can cost money. Keep SG rules narrow and remove ALB/ASG after future labs.

### 🌍 Example
A 503 error can mean no healthy registered targets.

> **Remember:** ALB itself is not a free resource by default.

[↑ Back to contents](#contents)

---

## 🧠 Interview revision

- **Purpose:** Balancing distributes load; scaling changes capacity.
- **ALB versus NLB:** HTTP routing uses ALB; raw TCP often uses NLB.
- **Listeners and target groups:** The listener and target group have different roles.
- **Health checks:** Running instance ≠ healthy application.
- **Launch templates:** ASG launches from selected template versions.

## ✅ Theory checklist

- [ ] Explain every listed concept in my own words.
- [ ] Describe a relevant real-world example and the major trade-offs.
- [ ] Distinguish commonly confused services and security responsibilities.
- [ ] Understand what will be tested in a future practical lab.

> **Status:** Theory documented; practical lab intentionally not created.
