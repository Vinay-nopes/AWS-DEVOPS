# Amazon SQS and SNS — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 18

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Explain decoupled messaging, reliable retries, fan-out and idempotency.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Amazon SQS and SNS |
| Day | 18 |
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
| 01 | [Messaging and decoupling](#topic-01) |
| 02 | [SQS Standard vs FIFO](#topic-02) |
| 03 | [Queue visibility timeout](#topic-03) |
| 04 | [Long polling and retention](#topic-04) |
| 05 | [Dead-letter queues](#topic-05) |
| 06 | [SNS topics and subscriptions](#topic-06) |
| 07 | [SNS to SQS fan-out](#topic-07) |
| 08 | [At-least-once delivery and idempotency](#topic-08) |
| 09 | [Permissions, security and cost](#topic-09) |
| 10 | [Revision and failure diagnosis](#topic-10) |

---

<a id="topic-01"></a>
## 01 — Messaging and decoupling

### 📌 What it is / how it works
**Decoupling** separates a producer from consumers: the producer sends a message without waiting for downstream processing. This smooths spikes and allows services to fail independently.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 A[Checkout API] --> B[SQS queue]
 B --> C[Worker]
 C --> D[Email service]
```

### 🌍 Example
An online shop accepts an order and queues a background email job.

> **Remember:** Queues buffer work; producers and consumers scale independently.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — SQS Standard vs FIFO

### 📌 What it is / how it works
**Standard** queues offer high throughput, at-least-once delivery and best-effort ordering. **FIFO** queues support ordered processing within a message group and deduplication mechanisms; their throughput characteristics differ.

### 🏗️ Architecture / workflow

```mermaid
flowchart TB
 P[Producer] --> ST[Standard queue]
 P --> FI[FIFO queue]
 ST --> W1[Workers: possible reordering and duplicates]
 FI --> W2[Group-ordered consumption]
```

### 🌍 Example
Financial events for one customer may use a FIFO message group keyed by customer ID.

> **Remember:** Standard prioritizes scale; FIFO supports ordering and deduplication, not unlimited exactly-once side effects.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Queue visibility timeout

### 📌 What it is / how it works
Receiving a message makes it temporarily **invisible** to other consumers; it is not deleted. A worker should delete it only after successful processing. If visibility expires first, it can be delivered again.

### 🏗️ Architecture / workflow

```mermaid
sequenceDiagram
 participant W as Worker
 participant Q as SQS
 W->>Q: ReceiveMessage
 Q-->>W: Message + receipt handle
 Note over Q: Temporarily invisible
 W->>Q: DeleteMessage after success
```

### 🌍 Example
A worker crashes halfway through processing and another worker retries.

> **Remember:** Visibility timeout is a retry window, not message retention.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Long polling and retention

### 📌 What it is / how it works
**Long polling** waits briefly for messages instead of returning immediately, reducing empty polls. Retention controls how long unprocessed messages remain; it differs from visibility timeout.

### 🌍 Example
An idle worker uses ReceiveMessage with a 10-second wait.

> **Remember:** Long polling saves empty calls; retention controls expiry.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — Dead-letter queues

### 📌 What it is / how it works
A **DLQ** holds messages that repeatedly fail processing, commonly after a configured `maxReceiveCount` on the source queue's redrive policy. Review and replay only after fixing the cause.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 Q[Main SQS queue] --> W[Consumer]
 W -->|Failure, visibility expires| Q
 Q -->|Receive count exceeds threshold| DLQ[Dead-letter queue]
 DLQ --> R[Investigate and redrive]
```

### 🌍 Example
An invalid order event fails three times and reaches a DLQ.

> **Remember:** DLQ captures poison messages; it does not fix them.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — SNS topics and subscriptions

### 📌 What it is / how it works
**SNS** uses publish-subscribe: producers publish to a topic, and SNS delivers notifications to eligible subscriptions such as SQS queues, Lambda functions or HTTPS endpoints, depending on configuration.

### 🌍 Example
One payment event notifies billing, shipping and analytics.

> **Remember:** SNS pushes notifications; SQS queues store work for polling consumers.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — SNS to SQS fan-out

### 📌 What it is / how it works
A topic can deliver one event to multiple independent SQS queues. Each queue buffers work for its own consumer, provided topic and queue policies permit delivery.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 P[Orders API] --> S[SNS topic: order-created]
 S --> Q1[SQS inventory queue]
 S --> Q2[SQS email queue]
 Q1 --> I[Inventory worker]
 Q2 --> E[Email worker]
```

### 🌍 Example
A new order reaches inventory and email services separately.

> **Remember:** SNS fan-out avoids coupling every consumer to the publisher.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — At-least-once delivery and idempotency

### 📌 What it is / how it works
A consumer may receive a duplicate message or retry after a timeout. **Idempotent** handlers safely process the same business event more than once, often using an event ID and a deduplication store.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 M[Message arrives] --> C{Event ID processed?}
 C -->|Yes| D[Skip side effect]
 C -->|No| E[Process and record result]
 E --> A[Acknowledge message]
```

### 🌍 Example
Payment handler checks transaction ID before creating a charge.

> **Remember:** Never assume one SQS delivery means exactly one business side effect.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Permissions, security and cost

### 📌 What it is / how it works
Grant producers send/publish and consumers receive/delete on exact queues/topics. Encrypt where required, restrict queue policies and monitor DLQ depth and age. SQS and SNS requests/deliveries may incur charges.

### 🌍 Example
Allow only an SNS topic ARN to deliver to its subscribed SQS queue.

> **Remember:** Access policies and retry behavior both matter.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Revision and failure diagnosis

### 📌 What it is / how it works
Check consumer errors, visibility, retention, redrive, queue policy and subscription status when messages are missing. Compare queue depth and oldest-message age in monitoring.

### 🌍 Example
Message stuck: consumer may not delete it or permissions may fail.

> **Remember:** SQS pull + SNS push; DLQ is failure isolation, not guaranteed delivery to business logic.

[↑ Back to contents](#contents)

---

## 🧠 Quick interview revision

- **Messaging and decoupling:** Queues buffer work; producers and consumers scale independently.
- **SQS Standard vs FIFO:** Standard prioritizes scale; FIFO supports ordering and deduplication, not unlimited exactly-once side effects.
- **Queue visibility timeout:** Visibility timeout is a retry window, not message retention.
- **Long polling and retention:** Long polling saves empty calls; retention controls expiry.
- **Dead-letter queues:** DLQ captures poison messages; it does not fix them.
- **SNS topics and subscriptions:** SNS pushes notifications; SQS queues store work for polling consumers.

## ✅ Theory checklist

- [ ] Explain each topic in simple terms.
- [ ] Draw and describe the key architecture diagrams without looking.
- [ ] Explain the security, reliability, cost and operational trade-offs.
- [ ] Compare similar services and describe one real application.
- [ ] Keep all practical deliverables **pending** until executed and verified.

> **Status:** Theory documented. No practical lab file has been created.
