# Route 53 and CloudFront — Theory Documentation

### AWS Cloud Engineering & DevOps | Day 11

![Theory](https://img.shields.io/badge/Status-Theory_Only-blue) ![Labs](https://img.shields.io/badge/Labs-Not_Started-yellow)

> **Goal:** Explain DNS, CDNs and secure private origins

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Route 53 and CloudFront |
| Day | 11 |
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
| 01 | [DNS basics](#topic-01) |
| 02 | [Hosted zones](#topic-02) |
| 03 | [Record types](#topic-03) |
| 04 | [TTL](#topic-04) |
| 05 | [Routing policies](#topic-05) |
| 06 | [CDN operation](#topic-06) |
| 07 | [Origins and behaviors](#topic-07) |
| 08 | [OAC](#topic-08) |
| 09 | [HTTPS and ACM](#topic-09) |
| 10 | [Invalidation and cost](#topic-10) |

---

<a id="topic-01"></a>
## 01 — DNS basics

### 📌 Concept and working
DNS resolves names to resource records. Route 53 offers managed authoritative DNS and domain management.

### 🌍 Example
A browser resolves `www.example.com` before connecting.

> **Remember:** DNS does not serve HTML itself.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Hosted zones

### 📌 Concept and working
Public zones publish internet-facing records. Private zones resolve in associated VPC contexts. Buying a domain and creating a hosted zone are separate operations.

### 🌍 Example
Private `db.example.internal` for VPC services.

> **Remember:** Hosted zones may incur charges.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Record types

### 📌 Concept and working
A maps IPv4, AAAA maps IPv6, CNAME maps one name to another. Route 53 alias targets supported resources such as CloudFront and can be used at zone apex.

### 🌍 Example
Alias `example.com` to CloudFront.

> **Remember:** CNAME is generally not allowed at DNS zone apex.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — TTL

### 📌 Concept and working
Time-to-live tells resolvers how long an answer may be cached; changes may take time to propagate through caches.

### 🌍 Example
TTL 300 permits up to roughly five minutes caching by compliant resolvers.

> **Remember:** Lower TTL does not guarantee immediate switch.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — Routing policies

### 📌 Concept and working
Simple is ordinary, weighted splits DNS responses, latency chooses based on AWS latency routing, failover uses health checks/primary-secondary.

### 🌍 Example
A/B shift using weighted records.

> **Remember:** Weighted DNS is not exact per-request balancing.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — CDN operation

### 📌 Concept and working
CloudFront caches edge copies of origin content to reduce latency and origin requests. A distribution defines origin and behavior.

### 🌍 Example
Deliver an image to users via nearby edge locations.

> **Remember:** Cache hit avoids fetching the origin.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — Origins and behaviors

### 📌 Concept and working
Origins can be S3 REST endpoints or HTTP servers. Behaviors choose paths, caching rules, HTTP methods and viewer protocol behavior.

### 🌍 Example
Cache `/assets/*` longer than API responses.

> **Remember:** Do not cache private personalized responses incorrectly.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — OAC

### 📌 Concept and working
Origin Access Control signs CloudFront requests to a private S3 REST origin. Bucket policy allows only intended distribution; Block Public Access stays enabled.

### 🌍 Example
Viewer → CloudFront → private S3 object.

> **Remember:** OAC does not use S3 website endpoints.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — HTTPS and ACM

### 📌 Concept and working
CloudFront supports HTTPS. A custom hostname typically needs an ACM certificate in **us-east-1**, an alternate domain configured on the distribution and DNS records.

### 🌍 Example
Secure `https://www.example.com`.

> **Remember:** CloudFront certificate region is us-east-1.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Invalidation and cost

### 📌 Concept and working
Invalidate paths after changes when cached objects must refresh; versioned asset names are often preferable. Data transfer, requests, hosted zones and invalidations may be billed.

### 🌍 Example
Invalidate `/index.html` after deployment.

> **Remember:** Keep private S3 origin, HTTPS and cost controls.

[↑ Back to contents](#contents)

---

## 🧠 Interview revision

- **DNS basics:** DNS does not serve HTML itself.
- **Hosted zones:** Hosted zones may incur charges.
- **Record types:** CNAME is generally not allowed at DNS zone apex.
- **TTL:** Lower TTL does not guarantee immediate switch.
- **Routing policies:** Weighted DNS is not exact per-request balancing.

## ✅ Theory checklist

- [ ] Explain every listed concept in my own words.
- [ ] Describe a relevant real-world example and the major trade-offs.
- [ ] Distinguish commonly confused services and security responsibilities.
- [ ] Understand what will be tested in a future practical lab.

> **Status:** Theory documented; practical lab intentionally not created.
