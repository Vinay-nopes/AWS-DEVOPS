# 🪣 Amazon S3 — Complete Theory Documentation

### AWS Cloud Engineering & DevOps | Day 08

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![S3](https://img.shields.io/badge/S3-Object_Storage-FF9900?style=for-the-badge) ![Theory](https://img.shields.io/badge/Theory-Documented-success) ![Labs](https://img.shields.io/badge/Practicals-Pending-yellow)

> **Goal:** Understand S3 storage, protect a private bucket, restore deleted files, automate lifecycle management and share files temporarily without making them public.

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Amazon Simple Storage Service (S3) |
| Day | 08 — Storage, Security and Static Sites |
| AWS Region | `ap-southeast-2` (Sydney) |
| Priority | MUST STUDY |
| Core deliverable | Private, versioned bucket + deletion recovery |
| Optional | Public website endpoints (defer private S3 + CloudFront to Day 11) |
| Cost | S3 storage, requests, transfers and some features may be charged; Free Tier eligibility varies |

> [!IMPORTANT]
> **Theory prepared, labs not yet executed.** Commands, expected observations and cleanup are in [2-Practical.md](2-Practical.md). A private bucket is the default for this module.

<a id="contents"></a>
## 📑 Contents

| # | Topic | # | Topic |
|---|---|---|---|
| 01 | [What is S3?](#topic-01) | 09 | [SSE-S3 vs SSE-KMS](#topic-09) |
| 02 | [Buckets, objects and prefixes](#topic-02) | 10 | [Presigned URLs](#topic-10) |
| 03 | [Storage classes](#topic-03) | 11 | [S3 event notifications](#topic-11) |
| 04 | [S3 versioning and recovery](#topic-04) | 12 | [Static website hosting](#topic-12) |
| 05 | [Lifecycle rules](#topic-05) | 13 | [Replication: concept](#topic-13) |
| 06 | [IAM vs bucket policy vs ACL](#topic-06) | 14 | [Best practices and cost](#topic-14) |
| 07 | [Block Public Access](#topic-07) | 15 | [Interview revision and checklist](#topic-15) |
| 08 | [HTTPS-only bucket policy](#topic-08) | | |

---

<a id="topic-01"></a>
## 01 — Introduction to Amazon S3

### 📌 What is S3?
**Amazon Simple Storage Service (S3)** is AWS's scalable **object storage** service. It stores files as objects, not as a traditional disk attached to an EC2 instance.

### 📌 Why use S3?
Store backups, photos, videos, application logs, static website assets and datasets. Applications upload/download files using HTTPS APIs and AWS CLI/SDKs.

```mermaid
flowchart LR
 A[Application / AWS CLI] -->|HTTPS API| B[S3 bucket]
 B --> C[reports/report.pdf]
 B --> D[images/logo.png]
 B --> E[backups/data.zip]
```

### 🌍 Example
An e-commerce app stores product images in S3, while its web backend runs on EC2.

> **Remember:** S3 is regional object storage. It is **not** a mounted operating-system disk (that is closer to EBS).

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Buckets, Objects and Prefixes

| Term | Meaning | Example |
|---|---|---|
| Bucket | Container for objects; name must be globally unique within the S3 naming namespace | `aws30-vinay-s3-unique` |
| Object | File content + metadata + object key | `index.html` |
| Key | Full name identifying an object within bucket | `reports/2026/sales.csv` |
| Prefix | Beginning of a key, used to organize/filter objects | `reports/` |
| Region | Location chosen for bucket | `ap-southeast-2` |

### 📌 How folder-like paths work
S3 is a flat object-key namespace. `reports/2026/` is normally a **prefix**, not a physical folder hierarchy.

**Example:** `s3://my-bucket/reports/2026/sales.csv`

- `my-bucket`: bucket
- `reports/2026/sales.csv`: object key
- `reports/`: prefix

**Useful CLI:** `aws s3 ls s3://my-bucket/ --recursive`

> **Remember:** Bucket names cannot be duplicated across accounts in the same applicable global naming namespace.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — S3 Storage Classes

Storage classes help trade storage price against access frequency, retrieval fees, availability and retrieval delay.

| Class | Best for | Key point |
|---|---|---|
| S3 Standard | Frequently accessed files | Immediate access; general-purpose |
| S3 Standard-IA | Infrequently accessed but immediately needed | Lower storage price, retrieval charge and minimum size/duration |
| S3 One Zone-IA | Re-creatable, infrequently accessed data | Stored in one AZ |
| S3 Intelligent-Tiering | Unpredictable access | Automatic tiers; monitoring fee may apply |
| S3 Glacier Instant Retrieval | Archive accessed rarely but needs fast retrieval | Archive pricing with immediate retrieval |
| S3 Glacier Flexible Retrieval | Archives that can wait | Retrieval may take minutes to hours |
| S3 Glacier Deep Archive | Very rarely accessed long-term data | Retrieval can take many hours |

### 🌍 Example
Daily app images → Standard; monthly reports → Standard-IA; years-old compliance archives → Glacier Deep Archive.

> **Remember:** Standard-IA has a **30-day minimum storage duration** and **128 KB minimum billable object size**. Lifecycle transitions have restrictions and can add transition request fees.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Versioning and Recovery

### 📌 What is versioning?
S3 Versioning saves multiple versions of an object under the **same key**. Each version gets a **version ID**.

```mermaid
flowchart TD
 A[Upload report.txt V1] --> B[Overwrite report.txt V2]
 B --> C[Delete without version ID]
 C --> D[Delete marker becomes current]
 D --> E[Remove delete marker OR copy older version]
 E --> F[Object readable again]
```

| Operation | Versioning-enabled result |
|---|---|
| Upload new file | Creates a new current version |
| Overwrite same key | Creates another version; old version retained |
| Delete without version ID | Adds a **delete marker**, does not erase prior versions |
| Delete specifying version ID | Permanently deletes **that version** |
| Recover | Remove the current delete marker or copy a past version as current |

### 🌍 Example
You overwrite a report with incorrect data. Retrieve the older version and restore it. If you accidentally delete the object, remove the delete marker.

> **Remember:** Versioning is recovery protection, **not a free backup**. Old versions consume storage and can be permanently deleted by authorized requests.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — S3 Lifecycle Rules

### 📌 What is a lifecycle rule?
It automates object transitions to cheaper storage classes or expiration when objects age.

**Our practice plan:** Under prefix `archive/`, move eligible current objects to **Standard-IA after 30 days**, then **expire current objects after 90 days**.

```mermaid
flowchart LR
 A[Day 0: S3 Standard] --> B[Day 30: Standard-IA]
 B --> C[Day 90: Current-version expiration]
 C --> D[In versioned bucket: delete marker]
```

**Critical detail:** On a versioned bucket, `Expiration: Days=90` generally inserts a **delete marker**, leaving noncurrent versions stored and billable. Managing noncurrent versions requires separate lifecycle actions. The lab does **not** enable permanent noncurrent-version expiration, so the recovery exercise stays safe.

**Small files:** By default, lifecycle transitions of objects **smaller than 128 KB** are blocked. Our tiny `index.html` may not move to IA; use a larger object when checking actual transitions.

### 🌍 Example
Log archives are heavily used during the first month, then rarely read. Lifecycle rules save manual effort.

> **Remember:** Lifecycle rules execute asynchronously, not at an exact hour. Transitions and premature IA deletion may cost money.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — IAM Policy vs Bucket Policy vs ACL

| Control | Attached to | Typical use |
|---|---|---|
| IAM identity policy | IAM user / role | What this principal can do with S3 |
| S3 bucket policy | S3 bucket | Which principals may access a bucket/objects under stated conditions |
| Object / bucket ACL | Objects / buckets | Legacy grant mechanism; avoid unless specifically required |

### 📌 How permissions combine
An **explicit deny wins**. Permissions must also survive SCPs, permission boundaries and other applicable controls. For cross-account access, the identity and resource-side permissions commonly both matter.

**Example:** IAM allows `s3:GetObject`, but a bucket policy explicitly denies HTTP requests. HTTP access is denied.

**Preferred configuration:** S3 Object Ownership **Bucket owner enforced** (ACLs disabled), IAM roles and bucket policies.

> **Remember:** Bucket-level operations use `arn:aws:s3:::bucket-name`; object-level operations use `arn:aws:s3:::bucket-name/*`.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — S3 Block Public Access (BPA)

### 📌 What is BPA?
A set of protections designed to prevent public bucket/object exposure. Keep all four protections enabled for ordinary private application storage.

| Setting | Purpose |
|---|---|
| BlockPublicAcls | Reject newly public ACLs |
| IgnorePublicAcls | Ignore public ACL grants |
| BlockPublicPolicy | Reject bucket policies judged public |
| RestrictPublicBuckets | Restrict access where a public bucket policy exists |

### 🌍 Example
A developer accidentally writes a bucket policy with `Principal: "*"` and `Allow GetObject`. Block Public Access can prevent a public exposure.

**Private doesn't mean inaccessible:** An authorized IAM role can still read objects even when BPA is on. A presigned URL can provide controlled temporary access too.

> **Remember:** Public S3 website tutorials often ask you to disable BPA. **Do not do that for this lab.**

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Deny Unencrypted HTTP Requests (HTTPS Only)

### 📌 Why?
S3 server-side encryption protects data **at rest**. HTTPS/TLS protects data **in transit** between client and S3.

A bucket policy can reject requests when `aws:SecureTransport` is `false`.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyInsecureTransport",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": [
      "arn:aws:s3:::YOUR_BUCKET",
      "arn:aws:s3:::YOUR_BUCKET/*"
    ],
    "Condition": {
      "Bool": {"aws:SecureTransport": "false"},
      "BoolIfExists": {"aws:PrincipalIsAWSService": "false"}
    }
  }]
}
```

In the practical, replace the placeholder using PowerShell and apply this as a resource-based policy. The service-principal exception avoids interfering with supported AWS service-to-service requests.

> **Remember:** **HTTPS in transit** and **SSE encryption at rest** solve different problems.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — S3 Encryption: SSE-S3 vs SSE-KMS

| Feature | SSE-S3 | SSE-KMS |
|---|---|---|
| Encryption key management | S3 manages keys | AWS KMS manages keys |
| Default encryption | New S3 uploads encrypted by default | Configure explicitly |
| Control / audit | Simpler | KMS permissions, key controls, audit detail |
| Cost | No additional SSE-S3 key charge | KMS usage/key costs may apply |
| Typical lab choice | ✅ SSE-S3 | Optional concept |

### 📌 How it works
Upload → S3 encrypts before writing data → S3 decrypts for an authorized read. With SSE-KMS, permissions on both S3 and the applicable KMS key can be required.

### 🌍 Example
Public marketing assets can use SSE-S3; sensitive financial records may use a customer-managed KMS key with stricter controls.

> **Remember:** Encryption does **not** give a user permission to access a file. IAM/resource policies still decide access.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Presigned URLs

### 📌 What is a presigned URL?
A **time-limited signed request** for a specific S3 object/action, generated using authorized credentials. The recipient does not need their own AWS identity for that request.

```mermaid
flowchart LR
 A[Authorized user / app] -->|signs GET| B[Presigned URL: 300 seconds]
 B --> C[Recipient browser]
 C -->|HTTPS GET| D[Private S3 object]
```

**Example:** `aws s3 presign s3://BUCKET/index.html --expires-in 300 --region ap-southeast-2`

### 📌 Key limitations
- URL normally permits **one particular action/object**, not the whole bucket.
- It grants access according to the signer's effective permissions.
- It can expire **before 300 seconds** when underlying temporary STS credentials expire.
- Anyone who obtains the URL can use it while valid, subject to policy conditions.
- No need to turn the bucket public.

> **Remember:** Presigned URLs are temporary **bearer credentials**. Do not paste them into public GitHub files or log them unnecessarily.

[↑ Back to contents](#contents)

---

<a id="topic-11"></a>
## 11 — S3 Event Notifications

### 📌 What are event notifications?
S3 can send event information when selected actions occur, such as an object being created or removed.

```mermaid
flowchart LR
 A[Upload image to S3] --> B[S3 event notification]
 B --> C[Lambda / SQS / SNS]
 C --> D[Process image or alert]
```

| Destination | Use case |
|---|---|
| AWS Lambda | Run processing code |
| Amazon SQS | Queue background processing |
| Amazon SNS | Publish notifications |

### 🌍 Example
Upload a profile photo → notification → Lambda resizes it automatically.

**Practical consideration:** Notifications are generally **at least once** and can be duplicated/out of order. Consumers should be idempotent; service invocation and messaging can cost money.

> **Remember:** Event notifications are **not** a replacement for continuously listing every object or a guaranteed exactly-once event stream.

[↑ Back to contents](#contents)

---

<a id="topic-12"></a>
## 12 — Static Website Hosting: S3 vs CloudFront

### 📌 What is a static site?
A website built from files such as `index.html`, CSS, JavaScript and images; no server-side runtime required for the static files.

| S3 website endpoint | Private S3 + CloudFront |
|---|---|
| S3 website endpoint uses HTTP | CloudFront supports HTTPS to viewers |
| Often requires public-read content | Keep S3 bucket private with CloudFront Origin Access Control (OAC) |
| Simple learning demo | Better default for a public production frontend |
| Not used in this lab | Planned for Day 11 |

```mermaid
flowchart LR
 A[Browser HTTPS] --> B[CloudFront distribution]
 B -->|OAC signed requests| C[Private S3 bucket]
```

> **Remember:** **Private S3 + CloudFront OAC** is the preferred architecture for our website. We will not weaken S3 bucket security for Day 08.

[↑ Back to contents](#contents)

---

<a id="topic-13"></a>
## 13 — S3 Replication (Concept Only)

### 📌 What is replication?
S3 replication copies eligible objects automatically between buckets, within a Region (SRR) or between Regions (CRR).

**Typical requirements:** Versioning enabled on source and destination; replication configuration and permissions.

### 🌍 Example
A company keeps a second copy of business records in a different AWS Region for compliance or disaster-recovery objectives.

**Do not confuse:** Replication copies objects; versioning keeps multiple versions in a bucket. Replication may copy unwanted changes depending on configuration and is **not automatically a complete backup strategy**.

> **Remember:** Cross-Region replication can incur storage, request and transfer costs. No live replication lab on Day 08.

[↑ Back to contents](#contents)

---

<a id="topic-14"></a>
## 14 — Security, Cost and Cleanup

### ✅ Best practices
1. Keep **all Block Public Access settings ON**, and ACLs disabled.
2. Use IAM roles/least privilege; enforce HTTPS.
3. Enable versioning for data where accidental deletion matters.
4. Use lifecycle rules deliberately; review retained **noncurrent versions**.
5. Use SSE-S3 unless KMS-level controls are required.
6. Use short-lived presigned links; avoid publishing them.
7. Keep objects out of public repositories; verify bucket region and permissions.

### 💰 Cost reminders
- S3 charges can include storage, requests, transfer, lifecycle transitions and retrieval.
- Versioning multiplies stored versions; deletion markers do not immediately remove underlying data.
- Standard-IA minimum billable object size and duration matter.
- SSE-KMS, replication and event destinations can add charges.
- Check actual AWS account eligibility and billing; **'Cost: Free' in the roadmap means low-cost intent, not a universal price guarantee**.

**After the lab:** Remove test object versions and delete markers, optional policies/lifecycle config as appropriate, and then the bucket. See [practical cleanup](2-Practical.md#cleanup).

[↑ Back to contents](#contents)

---

<a id="topic-15"></a>
## 15 — Interview Quick Revision and Lab Mapping

| Interview question | One-line answer |
|---|---|
| What is S3? | Regional AWS object storage for files stored as key-based objects. |
| Bucket vs object? | Bucket contains objects; each object has a key and data. |
| Are S3 folders real? | Usually no; they are key prefixes. |
| What does versioning do? | Retains overwritten and deleted-object versions for recovery. |
| What is a delete marker? | A special current version that hides older object versions. |
| Standard vs Standard-IA? | Frequent access vs infrequent access with retrieval/minimum-duration costs. |
| IAM vs bucket policy? | Identity-based vs resource-based authorization. |
| Why BPA? | Prevent accidental public bucket/object access. |
| SSE-S3 vs SSE-KMS? | S3-managed encryption vs KMS-managed key controls. |
| What is a presigned URL? | A temporary signed request for an object operation. |
| What does lifecycle do? | Automatically transitions/expires eligible objects. |
| How to serve static sites privately? | CloudFront OAC with private S3 REST origin. |

### 🧪 Planned practicals (not yet completed)
| # | Practical | Status |
|---|---|---|
| 1 | Create private bucket with Block Public Access | ⏳ Pending |
| 2 | Enable versioning, upload and overwrite | ⏳ Pending |
| 3 | Delete and recover prior content | ⏳ Pending |
| 4 | Configure IA transition / 90-day current expiration | ⏳ Pending |
| 5 | Apply HTTPS-only policy | ⏳ Pending |
| 6 | Generate a 5-minute presigned URL and test privately | ⏳ Pending |
| 7 | Verify encryption, then clean resources | ⏳ Pending |

**Practical commands:** [2-Practical.md](2-Practical.md)

### 📚 Official AWS documentation
- [S3 overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Versioning and recovery](https://docs.aws.amazon.com/AmazonS3/latest/userguide/versioning-workflows.html)
- [Lifecycle configuration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html)

[↑ Back to contents](#contents)
