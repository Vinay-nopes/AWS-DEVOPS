# Amazon Kinesis — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 26

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Understand streaming records, shards, partitions and delivery patterns.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Amazon Kinesis |
| Day | 26 |
| AWS Region | `ap-southeast-2` (Sydney), where applicable |
| Priority | BASIC KNOWLEDGE + SMALL/LATER LAB |
| Learning mode | Theory only; architectural diagrams included |
| Practical deliverable | Deferred to separate lab phase |

> [!IMPORTANT]
> **Theory only.** No labs have been performed and no cloud resources created for this module. Architecture diagrams use GitHub-supported Mermaid rendering. Confirm eligibility and charges before any future lab.

<a id="contents"></a>
## 📑 Contents

| # | Topic |
|---|---|
| 01 | [Streaming versus queues](#topic-01) |
| 02 | [Producers and consumers](#topic-02) |
| 03 | [Shards and capacity modes](#topic-03) |
| 04 | [Partition keys and ordering](#topic-04) |
| 05 | [Retention and replay](#topic-05) |
| 06 | [Lambda event source integration](#topic-06) |
| 07 | [Amazon Data Firehose concept](#topic-07) |
| 08 | [Kinesis vs SQS vs Kafka](#topic-08) |
| 09 | [Reliability and security](#topic-09) |
| 10 | [Cost and lab scope](#topic-10) |

---

<a id="topic-01"></a>
## 01 — Streaming versus queues

### 📌 What it is / how it works
Streaming processes continuous ordered-by-partition event flows where multiple consumers can replay retained records. SQS is primarily a work queue where messages are deleted after processing.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 A[Click events] --> K[Kinesis Data Stream]
 K --> C1[Analytics consumer]
 K --> C2[Lambda consumer]
```

### 🌍 Example
Clickstream events power dashboards and analytics.

> **Remember:** Streams retain records for replay; SQS workers acknowledge and delete work.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Producers and consumers

### 📌 What it is / how it works
Producers write records via SDK/API; consumers read records using polling or enhanced fan-out, typically tracking sequence positions/checkpoints.

### 🌍 Example
Python emits click JSON records continuously.

> **Remember:** Consumer position and throughput affect lag.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Shards and capacity modes

### 📌 What it is / how it works
A **shard** is a capacity/ordering unit in provisioned Kinesis Data Streams. On-demand mode automates capacity management within service conditions; provisioned mode requires shard planning.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 P[Producer records] --> S[Kinesis stream]
 S --> S1[Shard A]
 S --> S2[Shard B]
 S1 --> C[Consumers]
 S2 --> C
```

### 🌍 Example
Events distributed across shards by partition key.

> **Remember:** Too few hot partitions can bottleneck even if other capacity remains.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Partition keys and ordering

### 📌 What it is / how it works
Partition keys determine record distribution; records with the same key generally map to an ordered shard sequence under stream mechanics. Choose keys with balanced cardinality.

### 🌍 Example
Partition by customer ID to preserve per-customer ordering where feasible.

> **Remember:** Kinesis does not offer one global ordering over all shards.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — Retention and replay

### 📌 What it is / how it works
Kinesis stores records for a configured retention period. Consumers can read again from retained positions until records expire.

### 🌍 Example
Reprocess yesterday's telemetry after bug fix.

> **Remember:** Retention is bounded and affects cost.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — Lambda event source integration

### 📌 What it is / how it works
Lambda can poll Kinesis records in batches and invoke functions. Batch errors/retries and checkpoint progress need careful handling for processing reliability.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 P[Producer] --> K[Kinesis stream]
 K --> E[Lambda event source mapping]
 E --> L[Lambda]
 L --> CW[CloudWatch logs]
```

### 🌍 Example
A Lambda transforms click records into counters.

> **Remember:** At-least-once processing requires idempotent consumers.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — Amazon Data Firehose concept

### 📌 What it is / how it works
Amazon Data Firehose (formerly Kinesis Data Firehose) is a managed delivery service that buffers, optionally transforms and delivers streaming data to destinations such as S3.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 S[Records] --> F[Amazon Data Firehose]
 F --> B[Buffer / transform]
 B --> S3[S3 destination]
```

### 🌍 Example
Application telemetry delivered to S3 for later analysis.

> **Remember:** Full Firehose delivery pipeline is deferred.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Kinesis vs SQS vs Kafka

### 📌 What it is / how it works
Kinesis Data Streams is AWS-native streaming with shards and retention. SQS is queued task dispatch. Kafka offers topics/partitions and consumer offsets, managed on AWS by MSK.

### 🌍 Example
For replayable real-time analytics use stream; asynchronous email jobs use queue.

> **Remember:** Choose by replay, ordering, throughput and operational needs.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Reliability and security

### 📌 What it is / how it works
Use IAM-scoped producers/consumers, stream encryption as needed, monitor throughput exceptions and consumer lag, and handle duplicate processing.

### 🌍 Example
Hot partition causes WriteProvisionedThroughputExceeded.

> **Remember:** Partition key design is a scaling decision.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Cost and lab scope

### 📌 What it is / how it works
Streams, enhanced fan-out, retention and data delivery can incur costs. This day covers concepts and a future small producer→stream→Lambda lab; full Firehose lab stays skipped.

### 🌍 Example
Prefer a short controlled streaming trial when approved.

> **Remember:** Do not provision a stream simply to study diagrams.

[↑ Back to contents](#contents)

---

## 🧠 Quick interview revision

- **Streaming versus queues:** Streams retain records for replay; SQS workers acknowledge and delete work.
- **Producers and consumers:** Consumer position and throughput affect lag.
- **Shards and capacity modes:** Too few hot partitions can bottleneck even if other capacity remains.
- **Partition keys and ordering:** Kinesis does not offer one global ordering over all shards.
- **Retention and replay:** Retention is bounded and affects cost.
- **Lambda event source integration:** At-least-once processing requires idempotent consumers.

## ✅ Theory checklist

- [ ] Explain each topic in simple terms.
- [ ] Draw and describe the key architecture diagrams without looking.
- [ ] Explain the security, reliability, cost and operational trade-offs.
- [ ] Compare similar services and describe one real application.
- [ ] Keep all practical deliverables **pending** until executed and verified.

> **Status:** Theory documented. No practical lab file has been created.
