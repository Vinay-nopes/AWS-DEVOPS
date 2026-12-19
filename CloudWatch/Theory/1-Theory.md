# Amazon CloudWatch — Theory Documentation

### AWS Cloud Engineering & DevOps | Day 14

![Theory](https://img.shields.io/badge/Status-Theory_Only-blue) ![Labs](https://img.shields.io/badge/Labs-Not_Started-yellow)

> **Goal:** Understand metrics logs and alarms

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Amazon CloudWatch |
| Day | 14 |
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
| 01 | [Observability](#topic-01) |
| 02 | [Metrics and dimensions](#topic-02) |
| 03 | [Periods and statistics](#topic-03) |
| 04 | [Logs and retention](#topic-04) |
| 05 | [CloudWatch agent](#topic-05) |
| 06 | [Logs Insights](#topic-06) |
| 07 | [Metric filters](#topic-07) |
| 08 | [Alarms and SNS](#topic-08) |
| 09 | [Dashboards](#topic-09) |
| 10 | [Costs and troubleshooting](#topic-10) |

---

<a id="topic-01"></a>
## 01 — Observability

### 📌 Concept and working
CloudWatch collects metrics, logs and alarms to show system health and failures.

### 🌍 Example
Investigate a slow API.

> **Remember:** Operational signal ≠ audit trail.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Metrics and dimensions

### 📌 Concept and working
A namespace groups metrics; metric name plus dimensions identifies the time series. `AWS/EC2` and `InstanceId` are examples.

### 🌍 Example
CPUUtilization for one instance.

> **Remember:** Dimensions must match queried metric.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Periods and statistics

### 📌 Concept and working
Period sets time buckets; Average, Sum, Min and Max summarize values. Use Sum for event counts and suitable averages for utilization.

### 🌍 Example
5-minute average CPU vs total 5xx errors.

> **Remember:** Wrong statistic can mislead.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Logs and retention

### 📌 Concept and working
Log groups contain streams of timestamped events. Retention controls storage lifetime and charge exposure.

### 🌍 Example
Nginx log group with streams per host.

> **Remember:** Application logs require ingestion configuration.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — CloudWatch agent

### 📌 Concept and working
Agent ships configured files and guest metrics such as memory/disk used; basic EC2 metrics alone lack many OS-level measures.

### 🌍 Example
Memory usage of an EC2 server.

> **Remember:** Agent needs IAM permissions and connectivity.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — Logs Insights

### 📌 Concept and working
Query log groups with filter and aggregation. Example: `fields @timestamp, @message | filter @message like /ERROR/ | stats count() by bin(1m)`.

### 🌍 Example
Find ERROR frequency per minute.

> **Remember:** Query scanning can incur costs.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — Metric filters

### 📌 Concept and working
Filter pattern matches new log events and emits a custom metric; use it to alert on a known message pattern.

### 🌍 Example
Count new log lines containing ERROR.

> **Remember:** Filter patterns must fit actual log format.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Alarms and SNS

### 📌 Concept and working
Alarms compare metrics over evaluation periods and enter OK, ALARM or INSUFFICIENT_DATA; SNS can email confirmed subscribers.

### 🌍 Example
CPU threshold alert sent to email.

> **Remember:** Subscribe and confirm SNS email for delivery.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Dashboards

### 📌 Concept and working
Dashboards consolidate charts; composite alarms combine states of other alarms to reduce noise.

### 🌍 Example
CPU/request/error overview.

> **Remember:** Complex composite alarms deferred.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Costs and troubleshooting

### 📌 Concept and working
Logs ingestion, retention, custom metrics, queries and alarms can cost money. Check agent, permissions, region and missing metrics when graph empty.

### 🌍 Example
An empty memory graph may mean agent never sent data.

> **Remember:** Choose retention explicitly.

[↑ Back to contents](#contents)

---

## 🧠 Interview revision

- **Observability:** Operational signal ≠ audit trail.
- **Metrics and dimensions:** Dimensions must match queried metric.
- **Periods and statistics:** Wrong statistic can mislead.
- **Logs and retention:** Application logs require ingestion configuration.
- **CloudWatch agent:** Agent needs IAM permissions and connectivity.

## ✅ Theory checklist

- [ ] Explain every listed concept in my own words.
- [ ] Describe a relevant real-world example and the major trade-offs.
- [ ] Distinguish commonly confused services and security responsibilities.
- [ ] Understand what will be tested in a future practical lab.

> **Status:** Theory documented; practical lab intentionally not created.
