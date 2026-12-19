# AWS KMS and Secrets Manager — Theory Documentation

### AWS Cloud Engineering & DevOps | Day 13

![Theory](https://img.shields.io/badge/Status-Theory_Only-blue) ![Labs](https://img.shields.io/badge/Labs-Not_Started-yellow)

> **Goal:** Manage encryption keys and runtime secrets

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | AWS KMS and Secrets Manager |
| Day | 13 |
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
| 01 | [Encryption layers](#topic-01) |
| 02 | [Key management models](#topic-02) |
| 03 | [Policy and grants](#topic-03) |
| 04 | [Envelope encryption](#topic-04) |
| 05 | [SSE-KMS integration](#topic-05) |
| 06 | [Rotation and deletion](#topic-06) |
| 07 | [Secrets Manager](#topic-07) |
| 08 | [Parameter Store comparison](#topic-08) |
| 09 | [Rotation and IAM](#topic-09) |
| 10 | [Audit and costs](#topic-10) |

---

<a id="topic-01"></a>
## 01 — Encryption layers

### 📌 Concept and working
Encryption at rest protects stored bytes; TLS protects network traffic. KMS controls cryptographic keys for integrated AWS services.

### 🌍 Example
Encrypt S3 objects while HTTPS secures transfer.

> **Remember:** Encryption and authorization are different.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Key management models

### 📌 Concept and working
AWS-owned, AWS-managed and customer-managed keys vary in control. Customer-managed KMS keys can have per-key/use costs.

### 🌍 Example
Customer-managed key for sensitive bucket.

> **Remember:** Choose control level to match requirements.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Policy and grants

### 📌 Concept and working
KMS key policy governs key access; IAM policy can grant use when enabled by the key policy. Grants allow scoped usage by services/principals.

### 🌍 Example
Only app role can decrypt a specific key.

> **Remember:** Never lock out all key administrators.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Envelope encryption

### 📌 Concept and working
Create a data key, encrypt data locally with it, then protect that data key with a KMS key. Keep encrypted data key alongside ciphertext.

### 🌍 Example
Encrypt large report and wrap its AES key.

> **Remember:** KMS usually protects the data key, not every file byte.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — SSE-KMS integration

### 📌 Concept and working
Services like S3 use KMS keys for encryption; service and key permissions can both matter. API calls and customer keys can be billed.

### 🌍 Example
S3 object read can fail for missing KMS decrypt permission.

> **Remember:** S3 allow does not override KMS deny.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — Rotation and deletion

### 📌 Concept and working
Eligible keys can rotate per supported mechanisms. Deletion is scheduled and can render encrypted data unavailable.

### 🌍 Example
Rotate key material without changing key identity.

> **Remember:** Deleting a needed key can make data inaccessible.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — Secrets Manager

### 📌 Concept and working
Store DB passwords and API tokens with encrypted storage and fine-grained IAM. Retrieve secret at runtime through SDK/CLI, not from Git.

### 🌍 Example
Read `aws30/db` by name from app role.

> **Remember:** Never log retrieved plaintext secret.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Parameter Store comparison

### 📌 Concept and working
SSM Parameter Store handles config and secure strings with tier-specific features; Secrets Manager has managed secret lifecycle and rotation integrations.

### 🌍 Example
Environment config in Parameter Store, DB password in Secrets Manager.

> **Remember:** Compare cost and required rotation features.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Rotation and IAM

### 📌 Concept and working
Automatic rotation updates secret plus target credentials via supported integrations/Lambda. Restrict `GetSecretValue` to one secret and applicable KMS access.

### 🌍 Example
App role reads only DB secret ARN.

> **Remember:** Managed rotation not needed as a live lab now.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Audit and costs

### 📌 Concept and working
CloudTrail tracks supported API activity; redact secrets from logs. Key storage/API usage and Secrets Manager storage/access may be billed.

### 🌍 Example
Do not commit a JSON password or plaintext outputs.

> **Remember:** Key/secret cleanup needs deliberate verification.

[↑ Back to contents](#contents)

---

## 🧠 Interview revision

- **Encryption layers:** Encryption and authorization are different.
- **Key management models:** Choose control level to match requirements.
- **Policy and grants:** Never lock out all key administrators.
- **Envelope encryption:** KMS usually protects the data key, not every file byte.
- **SSE-KMS integration:** S3 allow does not override KMS deny.

## ✅ Theory checklist

- [ ] Explain every listed concept in my own words.
- [ ] Describe a relevant real-world example and the major trade-offs.
- [ ] Distinguish commonly confused services and security responsibilities.
- [ ] Understand what will be tested in a future practical lab.

> **Status:** Theory documented; practical lab intentionally not created.
