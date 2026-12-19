# AWS Lambda and API Gateway — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 19

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Understand serverless functions, event triggers, IAM and HTTP APIs.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | AWS Lambda and API Gateway |
| Day | 19 |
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
| 01 | [Serverless architecture](#topic-01) |
| 02 | [Handler, event and context](#topic-02) |
| 03 | [Execution role versus invoke permission](#topic-03) |
| 04 | [Memory, timeout and environment](#topic-04) |
| 05 | [Cold starts and concurrency](#topic-05) |
| 06 | [Event sources: S3 and SQS](#topic-06) |
| 07 | [EventBridge schedules](#topic-07) |
| 08 | [API Gateway HTTP vs REST API](#topic-08) |
| 09 | [Logging, monitoring and error handling](#topic-09) |
| 10 | [Costs and limits](#topic-10) |

---

<a id="topic-01"></a>
## 01 — Serverless architecture

### 📌 What it is / how it works
**Lambda** runs handler code in response to events without you provisioning a traditional server. AWS manages the execution infrastructure; you still manage code, security, limits and cost.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 S[S3 upload] --> L[Lambda function]
 L --> Q[SQS queue]
 L --> C[CloudWatch logs]
```

### 🌍 Example
A file upload starts an image processing task.

> **Remember:** Serverless removes server management, not operational responsibility.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Handler, event and context

### 📌 What it is / how it works
The **handler** is an entrypoint such as `handler(event, context)`. `event` contains trigger details; `context` offers invocation metadata. Parse event shape according to the configured source.

### 🌍 Example
An S3 event record contains bucket and object key information.

> **Remember:** Never assume all event sources have the same payload shape.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Execution role versus invoke permission

### 📌 What it is / how it works
The **execution role** is assumed by Lambda to call permitted AWS services. A **resource-based function policy** may grant a triggering service permission to invoke it. These are separate permission directions.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 A[API Gateway] -->|Invoke permission| L[Lambda]
 L -->|Execution role| S[SQS or S3]
 L --> C[CloudWatch Logs]
```

### 🌍 Example
API Gateway can invoke Lambda, while Lambda's role can write to DynamoDB.

> **Remember:** Who may invoke ≠ what the function may access.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Memory, timeout and environment

### 📌 What it is / how it works
Memory affects allocated compute capacity; timeout limits one invocation's duration. Environment variables configure execution but should not hold long-lived plaintext secrets. Layers package shared dependencies where appropriate.

### 🌍 Example
A CPU-heavy function may run faster with a higher memory setting.

> **Remember:** Tune memory and timeout for workload and cost.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — Cold starts and concurrency

### 📌 What it is / how it works
A **cold start** initializes a new execution environment. Concurrency is simultaneous in-flight executions; account/function settings, event-source behavior and throttling influence bursts.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 R1[First invocation] --> I[Initialize environment]
 I --> E[Execute handler]
 R2[Later invocation] --> W[Reuse warm environment when available]
 W --> E
```

### 🌍 Example
First request after idle time may have higher latency.

> **Remember:** Warm execution is not guaranteed forever.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — Event sources: S3 and SQS

### 📌 What it is / how it works
S3 object events can invoke Lambda asynchronously. For SQS, a Lambda event source mapping polls messages in batches and manages retries; visibility timeout, partial batch failure behavior and DLQs need design.

### 🏗️ Architecture / workflow

```mermaid
flowchart TD
 S3[S3 upload] --> L1[Lambda processor]
 L1 --> Q[SQS queue]
 Q --> ESM[Lambda event source mapping]
 ESM --> L2[Lambda worker]
```

### 🌍 Example
Object creation triggers Lambda; a separate worker consumes SQS.

> **Remember:** SQS-driven invocation uses polling, not direct SQS push into handler.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — EventBridge schedules

### 📌 What it is / how it works
Amazon EventBridge Scheduler can invoke supported targets on a time-based schedule. Use least-privilege execution permissions and account for retries and schedule cleanup.

### 🌍 Example
Run a daily reporting function.

> **Remember:** A schedule is a trigger, not a long-running server.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — API Gateway HTTP vs REST API

### 📌 What it is / how it works
**HTTP APIs** offer simpler lower-feature and often lower-cost HTTP routing. **REST APIs** provide additional mature API-management features such as usage plans/API keys (where applicable). Choose based on authentication, transformations and requirements.

### 🏗️ Architecture / workflow

```mermaid
flowchart LR
 B[Client HTTPS] --> API[API Gateway HTTP API]
 API --> L[Lambda handler]
 L --> API
 API --> B
```

### 🌍 Example
Public JSON endpoint uses HTTP API with Lambda integration.

> **Remember:** API Gateway receives and routes HTTP; Lambda executes code.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Logging, monitoring and error handling

### 📌 What it is / how it works
Log structured events without secrets, inspect CloudWatch duration/errors/throttles and handle duplicate or failed invocations. API integrations need correct status code and response payload structure.

### 🌍 Example
A 502 requires checking integration response and Lambda logs.

> **Remember:** Monitor errors and latency separately from IAM denial.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Costs and limits

### 📌 What it is / how it works
Invocation counts, execution duration, memory, API requests and logs can be billed; free-tier eligibility varies. Avoid accidental recursive triggers such as Lambda writing back to its triggering S3 prefix.

### 🌍 Example
A looped S3 upload trigger can generate excessive invocations.

> **Remember:** Prefer bounded retries and carefully filtered triggers.

[↑ Back to contents](#contents)

---

## 🧠 Quick interview revision

- **Serverless architecture:** Serverless removes server management, not operational responsibility.
- **Handler, event and context:** Never assume all event sources have the same payload shape.
- **Execution role versus invoke permission:** Who may invoke ≠ what the function may access.
- **Memory, timeout and environment:** Tune memory and timeout for workload and cost.
- **Cold starts and concurrency:** Warm execution is not guaranteed forever.
- **Event sources: S3 and SQS:** SQS-driven invocation uses polling, not direct SQS push into handler.

## ✅ Theory checklist

- [ ] Explain each topic in simple terms.
- [ ] Draw and describe the key architecture diagrams without looking.
- [ ] Explain the security, reliability, cost and operational trade-offs.
- [ ] Compare similar services and describe one real application.
- [ ] Keep all practical deliverables **pending** until executed and verified.

> **Status:** Theory documented. No practical lab file has been created.
