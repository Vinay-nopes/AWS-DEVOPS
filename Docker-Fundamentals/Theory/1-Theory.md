# Docker Fundamentals — Theory Documentation

### AWS Cloud Engineering & DevOps | Day 09

![Theory](https://img.shields.io/badge/Status-Theory_Only-blue) ![Labs](https://img.shields.io/badge/Labs-Not_Started-yellow)

> **Goal:** Containerize applications consistently

## 🎯 Module overview

| Attribute | Details |
|---|---|
| Module | Docker Fundamentals |
| Day | 09 |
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
| 01 | [Images and containers](#topic-01) |
| 02 | [Engine and registries](#topic-02) |
| 03 | [Dockerfile essentials](#topic-03) |
| 04 | [Cache and .dockerignore](#topic-04) |
| 05 | [Multi-stage builds](#topic-05) |
| 06 | [Ports and networking](#topic-06) |
| 07 | [Persistent storage](#topic-07) |
| 08 | [Environment and non-root](#topic-08) |
| 09 | [Docker Compose](#topic-09) |
| 10 | [Troubleshooting commands](#topic-10) |

---

<a id="topic-01"></a>
## 01 — Images and containers

### 📌 Concept and working
**Image:** immutable, layered application template. **Container:** an instance of an image with an isolated process and writable layer. They use the host OS kernel, unlike a full VM.

### 🌍 Example
Run two identical API containers from one image.

> **Remember:** Images package; containers execute.

[↑ Back to contents](#contents)

---

<a id="topic-02"></a>
## 02 — Engine and registries

### 📌 Concept and working
Docker CLI talks to Docker Engine. A registry such as Docker Hub or Amazon ECR stores tagged images. `docker pull` downloads and `docker push` uploads.

### 🌍 Example
CI builds an image and sends it to ECR before deployment.

> **Remember:** Image digests identify exact content; tags can move.

[↑ Back to contents](#contents)

---

<a id="topic-03"></a>
## 03 — Dockerfile essentials

### 📌 Concept and working
`FROM` selects base; `WORKDIR` sets path; `COPY` copies content; `RUN` builds a layer; `ENV` sets defaults; `USER` changes identity; `EXPOSE` documents a port; `CMD`/`ENTRYPOINT` configure startup.

### 🌍 Example
A Python API image installs dependencies and starts its server.

> **Remember:** `RUN` is build time; `CMD` is start time.

[↑ Back to contents](#contents)

---

<a id="topic-04"></a>
## 04 — Cache and .dockerignore

### 📌 Concept and working
Build steps are cached when inputs match. Copy dependency manifests before frequently changing application code. Exclude `.git`, local secrets and unnecessary folders from context.

### 🌍 Example
Installing `requirements.txt` does not repeat on every source-only edit.

> **Remember:** Never put secrets in build layers.

[↑ Back to contents](#contents)

---

<a id="topic-05"></a>
## 05 — Multi-stage builds

### 📌 Concept and working
Use a builder stage with compilers/tooling and copy only the finished artifacts into a smaller runtime stage. Compare image sizes rather than assuming a benefit.

### 🌍 Example
Build React assets with Node, serve them from a smaller runtime image.

> **Remember:** Reduces dependencies in final image.

[↑ Back to contents](#contents)

---

<a id="topic-06"></a>
## 06 — Ports and networking

### 📌 Concept and working
`-p 8080:8080` maps host to container port. Services sharing a Docker network can reach peers by service name. `localhost` inside one container is not another service.

### 🌍 Example
An API connects to Postgres on `db:5432`.

> **Remember:** `EXPOSE` does not publish a host port.

[↑ Back to contents](#contents)

---

<a id="topic-07"></a>
## 07 — Persistent storage

### 📌 Concept and working
Container writable layers disappear when removed. Named volumes keep DB data independently; bind mounts attach a host directory.

### 🌍 Example
Postgres data remains across container recreation.

> **Remember:** Do not use disposable writable layers for durable DB files.

[↑ Back to contents](#contents)

---

<a id="topic-08"></a>
## 08 — Environment and non-root

### 📌 Concept and working
Use environment variables for ordinary configuration; use suitable secret storage for credentials. Add a non-root `USER` and narrow file permissions where possible.

### 🌍 Example
Run a web process without root privileges.

> **Remember:** Environment variables alone are not a secure secret manager.

[↑ Back to contents](#contents)

---

<a id="topic-09"></a>
## 09 — Docker Compose

### 📌 Concept and working
Compose YAML defines multiple services, networks and volumes. `docker compose up -d` starts a stack; `down` removes it. Startup order is not proof of readiness; health checks help.

### 🌍 Example
API plus database plus named Postgres volume.

> **Remember:** Compose is useful for local stacks; not a full orchestrator.

[↑ Back to contents](#contents)

---

<a id="topic-10"></a>
## 10 — Troubleshooting commands

### 📌 Concept and working
`docker ps -a`, `docker logs`, `docker inspect`, `docker exec`, `docker stats` and `docker compose ps` show state and diagnostics. Inspect exit codes, ports, network names and health.

### 🌍 Example
A container exits immediately: inspect its log and startup command.

> **Remember:** Check logs before rebuilding blindly.

[↑ Back to contents](#contents)

---

## 🧠 Interview revision

- **Images and containers:** Images package; containers execute.
- **Engine and registries:** Image digests identify exact content; tags can move.
- **Dockerfile essentials:** `RUN` is build time; `CMD` is start time.
- **Cache and .dockerignore:** Never put secrets in build layers.
- **Multi-stage builds:** Reduces dependencies in final image.

## ✅ Theory checklist

- [ ] Explain every listed concept in my own words.
- [ ] Describe a relevant real-world example and the major trade-offs.
- [ ] Distinguish commonly confused services and security responsibilities.
- [ ] Understand what will be tested in a future practical lab.

> **Status:** Theory documented; practical lab intentionally not created.
