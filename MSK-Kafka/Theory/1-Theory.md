# Amazon MSK and Apache Kafka — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 27

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Explain Kafka architecture and AWS managed Kafka without deploying costly MSK.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Amazon MSK and Apache Kafka |
| Day | 27 |
| AWS Region | `ap-southeast-2` (Sydney), where applicable |
| Priority | BASIC KNOWLEDGE + LOCAL/LATER LAB |
| Learning mode | Theory only; architectural diagrams included |
| Practical deliverable | Deferred to separate lab phase |

> [!IMPORTANT]
> **Theory only.** No labs have been performed and no cloud resources created for this module. Architecture diagrams use GitHub-supported Mermaid rendering. Confirm eligibility and charges before any future lab.

<a id="contents"></a>
## 📑 Contents

| # | Topic |
|---|---|
| 01 | [Kafka basics](#topic-01) |
| 02 | [Topics and partitions](#topic-02) |
| 03 | [Offsets and retention](#topic-03) |
| 04 | [Consumer groups](#topic-04) |
| 05 | [Rebalancing](#topic-05) |
| 06 | [Replication factor and brokers](#topic-06) |
| 07 | [Amazon MSK architecture](#topic-07) |
| 08 | [Authentication and encryption](#topic-08) |
| 09 | [Kafka vs Kinesis](#topic-09) |
| 10 | [Local-only practical scope](#topic-10) |

---

<a id="topic-01"></a>
## 01 — Kafka basics

### 📌 What it is / how it works
Apache Kafka is a distributed event log built around **topics**, partitions, brokers and consumers. Producers append records; consumers read by offsets.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 P[Order producer] --> T[Kafka topic: orders]
 T --> A[Partition 0]
 T --> B[Partition 1]
 T --> C[Partition 2]
 A --> G[Consumer group]
```

### 🌍 Example
Orders service emits order-created events for multiple services.

> **Remember:** Kafka is a persistent partitioned log, not a single in-memory queue.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Topics and partitions

### 📌 What it is / how it works
A topic is a named stream; partitions distribute records and determine ordering scope. Records with a stable key normally target a consistent partition under a partitioner.

### 🌍 Example
Key order events by customer ID.

> **Remember:** Ordering is within one partition, not the whole topic.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Offsets and retention

### 📌 What it is / how it works
Each record has an offset within its partition. Consumer groups track progress; records may remain after consumption according to retention and compaction policies.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 P[Partition offsets 0 1 2 3 4] --> C[Consumer reads from committed offset]
 C --> O[Commit next offset]
```

### 🌍 Example
A consumer restarts from its committed offset.

> **Remember:** Consuming does not automatically delete Kafka records.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Consumer groups

### 📌 What it is / how it works
Consumers with the same group ID divide a topic's partitions among members. In a typical group each partition is processed by one consumer at a time; extra consumers beyond partition count may be idle.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 T[Topic with 3 partitions] --> P0[P0]
 T --> P1[P1]
 T --> P2[P2]
 P0 --> C1[Consumer 1 in group A]
 P1 --> C2[Consumer 2 in group A]
 P2 --> C2
```

### 🌍 Example
Three partitions support up to three active members for that topic in one group.

> **Remember:** Different groups independently read the same records.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — Rebalancing

### 📌 What it is / how it works
Membership or partition changes can cause assignment changes, called rebalancing. Consumers must coordinate offsets and idempotency to avoid lost/duplicate side effects.

### 🌍 Example
Stop consumer 1 and consumer 2 acquires its partition.

> **Remember:** Rebalance affects processing, not stored event order.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — Replication factor and brokers

### 📌 What it is / how it works
Kafka brokers store partitions. Replication factor controls copies across brokers, and leader/followers improve resilience subject to ISR and producer acknowledgment settings.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 P[Producer] --> L[Leader partition broker A]
 L --> F1[Follower broker B]
 L --> F2[Follower broker C]
```

### 🌍 Example
RF=3 spreads copies across brokers.

> **Remember:** Replication cannot compensate for unsafe client acknowledgment settings.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — Amazon MSK architecture

### 📌 What it is / how it works
Amazon Managed Streaming for Apache Kafka (MSK) provisions managed Kafka broker infrastructure, typically across AZs with VPC networking; you still configure clients, topic strategy and some cluster settings.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 V[VPC] --> A[Broker AZ-A]
 V --> B[Broker AZ-B]
 V --> C[Broker AZ-C]
 A <--> B
 B <--> C
 P[Producer] --> A
 C --> R[Consumers]
```

### 🌍 Example
Kafka topics run on AWS-managed broker nodes.

> **Remember:** Managed service does not remove hourly broker/storage/network cost.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Authentication and encryption

### 📌 What it is / how it works
MSK supports supported combinations of TLS, SASL/SCRAM and IAM authentication depending on configuration. Network SGs and client configuration must match cluster mode.

### 🌍 Example
IAM-authorized client connects privately to MSK.

> **Remember:** Encryption and authentication are separate controls.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Kafka vs Kinesis

### 📌 What it is / how it works
Kafka exposes topics, partitions and consumer-managed offsets and supports broad ecosystem. Kinesis is AWS-native shard-based streaming with AWS service integrations; compare management, retention, scaling and cost.

### 🌍 Example
Existing Kafka ecosystem may favor MSK.

> **Remember:** Similar event-stream patterns but different interfaces and operations.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Local-only practical scope

### 📌 What it is / how it works
A Docker Compose Kafka setup can demonstrate topics, partitions, group assignments and rebalance without cloud cost. Live MSK cluster creation is explicitly deferred.

### 🌍 Example
Use local CLI producer and two consumers.

> **Remember:** Do not treat a local Kafka exercise as a completed MSK lab.

[↑ Back to contents](#contents)

---

## 🧠 Quick interview revision

- **Kafka basics:** Kafka is a persistent partitioned log, not a single in-memory queue.
- **Topics and partitions:** Ordering is within one partition, not the whole topic.
- **Offsets and retention:** Consuming does not automatically delete Kafka records.
- **Consumer groups:** Different groups independently read the same records.
- **Rebalancing:** Rebalance affects processing, not stored event order.
- **Replication factor and brokers:** Replication cannot compensate for unsafe client acknowledgment settings.

## ✅ Theory checklist

- [ ] Explain each topic in simple terms.
- [ ] Draw and describe the key architecture diagrams without looking.
- [ ] Explain the security, reliability, cost and operational trade-offs.
- [ ] Compare similar services and describe one real application.
- [ ] Keep all practical deliverables **pending** until executed and verified.

> **Status:** Theory documented. No practical lab file has been created.
