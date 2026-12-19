# CloudTrail and AWS Config — Theory Documentation

### AWS Cloud Engineering & DevOps | Day 15

![Theory](https://img.shields.io/badge/Status-Theory_Only-blue) ![Labs](https://img.shields.io/badge/Labs-Not_Started-yellow)

> **Goal:** Audit activity and evaluate resource configuration

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | CloudTrail and AWS Config |
| Day | 15 |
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
| 01 | [Distinct responsibilities](#topic-01) |
| 02 | [Event History](#topic-02) |
| 03 | [Event categories](#topic-03) |
| 04 | [Trails](#topic-04) |
| 05 | [Reading event records](#topic-05) |
| 06 | [Config recorder](#topic-06) |
| 07 | [Config rules](#topic-07) |
| 08 | [Side-by-side comparison](#topic-08) |
| 09 | [Security](#topic-09) |
| 10 | [Cost and incident workflow](#topic-10) |

---

<a id="topic-01"></a>
## 01 — Distinct responsibilities

### 📌 Concept and working
CloudTrail traces API actions, AWS Config tracks supported resource configurations/compliance, and CloudWatch tracks telemetry.

### 🌍 Example
CPU spike vs security group change vs policy violation.

> **Remember:** Who did it? CloudTrail. What is configured? Config.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Event History

### 📌 Concept and working
CloudTrail provides 90-day management event lookup without a trail in each Region.

### 🌍 Example
Search `DeleteSecurityGroup`.

> **Remember:** Event History is not long-term export.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Event categories

### 📌 Concept and working
Management events cover control-plane operations; data events include high-volume S3 object API calls and Lambda invokes, when configured.

### 🌍 Example
CreateBucket vs GetObject.

> **Remember:** Default Event History does not log every S3 object read.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Trails

### 📌 Concept and working
A trail delivers selected events to S3 for retention and optional analysis integrations. Scope/selection and bucket permissions matter.

### 🌍 Example
Write management events to private audit bucket.

> **Remember:** S3 storage and other integrations may incur costs.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — Reading event records

### 📌 Concept and working
Review eventTime, eventName, userIdentity, sourceIPAddress, requestParameters and errorCode.

### 🌍 Example
Identify which role changed port 22 ingress.

> **Remember:** Assumed-role sessions need identity context.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — Config recorder

### 📌 Concept and working
AWS Config records supported resource configuration state, relationships and changes while recording is enabled.

### 🌍 Example
Trace a bucket policy change over time.

> **Remember:** Configuration recording can be chargeable.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — Config rules

### 📌 Concept and working
Managed or custom rules evaluate resources as COMPLIANT or NON_COMPLIANT according to specified conditions.

### 🌍 Example
Flag publicly readable S3 bucket.

> **Remember:** Noncompliant does not necessarily prove attack.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Side-by-side comparison

### 📌 Concept and working
CloudWatch: server CPU 95%. CloudTrail: role called AuthorizeSecurityGroupIngress. Config: SG now allows 0.0.0.0/0.

### 🌍 Example
Combine all three for incident timeline.

> **Remember:** Complementary services.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Security

### 📌 Concept and working
Limit access to trail bucket, protect logs, consider encryption and retention; cover correct Regions/accounts.

### 🌍 Example
An audit bucket denies unauthorized deletion.

> **Remember:** A trail needs secure delivery configuration.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Cost and incident workflow

### 📌 Concept and working
Start with Event History to learn. For an incident, identify resource → CloudTrail action → Config timeline → CloudWatch impact. Enable short Config evaluations carefully.

### 🌍 Example
Track who changed network exposure.

> **Remember:** Stop Config recording after optional temporary lab.

[↑ Back to contents](#contents)

---

## 🧠 Interview revision

- **Distinct responsibilities:** Who did it? CloudTrail. What is configured? Config.
- **Event History:** Event History is not long-term export.
- **Event categories:** Default Event History does not log every S3 object read.
- **Trails:** S3 storage and other integrations may incur costs.
- **Reading event records:** Assumed-role sessions need identity context.

## ✅ Theory checklist

- [ ] Explain every listed concept in my own words.
- [ ] Describe a relevant real-world example and the major trade-offs.
- [ ] Distinguish commonly confused services and security responsibilities.
- [ ] Understand what will be tested in a future practical lab.

> **Status:** Theory documented; practical lab intentionally not created.
