<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img width="100%" alt="Nguyễn Quang Vinh — Java backend developer focused on distributed systems. A request flows through a gateway, service, event and data pipeline." src="./assets/hero-light.svg">
</picture>

<div align="center">

<h1>Nguyễn Quang Vinh</h1>

### Java backend developer focused on distributed systems

I learn backend engineering by building complete systems: clear boundaries,
reliable events, explicit failure handling, and tests against real infrastructure.

`Java` · `Spring Boot` · `Kafka` · `PostgreSQL` · `Redis` · `Docker`

[Explore my work](#03--selected-systems) · [See what I am building](#02--active-system) · [Connect](#06--connect)

</div>

---

## 01 / System profile

```text
$ whoami
  Nguyễn Quang Vinh — Java Backend Developer in Progress

$ mission
  Turn backend concepts into systems I can run, test, break, and improve.

$ current_focus
  Microservices · Event-driven architecture · Security · System reliability

$ operating_principle
  Learn → Build → Break → Debug → Understand → Improve
```

I am studying at **PTIT × Rikkei Education** and building my foundation in Java
backend engineering. I care about more than making the happy path work: service
ownership, idempotency, degraded dependencies, traceable failures, and honest
documentation are part of the product too.

<details>
<summary><b>Đọc phần giới thiệu ngắn bằng tiếng Việt</b></summary>
<br>

Mình là **Nguyễn Quang Vinh**, đang theo đuổi hướng **Java Backend**. Mình học bằng
cách xây dựng hệ thống hoàn chỉnh, chạy với hạ tầng thật, chủ động kiểm thử các
tình huống lỗi và ghi rõ phần nào đã — hoặc chưa — được triển khai.

Hiện tại mình tập trung vào Spring Boot, microservices, Kafka, bảo mật và thiết kế
hệ thống phân tán có khả năng phục hồi.

</details>

---

## 02 / Active system

### [SpeakMate AI](https://github.com/QuangVinh1605/VinhNguyen_SpeakMAteAI) — an AI-assisted English speaking platform

A Spring Boot microservice monorepo where language-learning workflows meet
distributed-systems engineering.

<p align="center">
  <img width="100%" alt="SpeakMate AI architecture. Requests pass through an API Gateway to six domain services. Kafka carries events to an analytics read model, while PostgreSQL, Redis and MinIO provide owned data, cache and private audio storage." src="./assets/speakmate-architecture.svg">
</p>

**What is inside**

- API Gateway and six bounded services: User, Speaking, Vocabulary, Evaluation,
  Learning, and Analytics.
- Database-per-service ownership with independent Flyway migrations.
- At-least-once Kafka delivery, transactional outbox/inbox foundations,
  idempotency, retry, and dead-letter handling.
- RSA-signed JWTs, rotating refresh sessions, auth throttling, and audit records.
- Private MinIO audio, asynchronous speech-to-text jobs, and a Kafka-fed analytics
  read model.
- Integration and smoke tests that exercise real PostgreSQL, Kafka, Redis, and
  MinIO infrastructure.

[Open the repository →](https://github.com/QuangVinh1605/VinhNguyen_SpeakMAteAI)

<details>
<summary><b>Architecture in plain text</b></summary>
<br>

1. The API Gateway routes requests and propagates correlation IDs.
2. Each domain service owns its data and migrations; no service reaches into
   another service's database.
3. Durable domain facts travel through Kafka. Consumers are designed for
   duplicate delivery rather than assuming exactly-once behavior.
4. Analytics builds query-friendly projections without becoming a command
   authority.
5. Redis supports bounded cache and throttling; MinIO keeps audio objects private.

</details>

---

## 03 / Selected systems

| System | What I explored | Core stack |
| --- | --- | --- |
| **[SpeakMate AI](https://github.com/QuangVinh1605/VinhNguyen_SpeakMAteAI)** | Domain boundaries, async AI/STT workflows, reliable events, security, analytics projections | Java · Spring Boot · Kafka · PostgreSQL · Redis · MinIO |
| **[RikkeiBank API](https://github.com/QuangVinh1605/IT214-SS18-CAU5)** | Banking microservices, centralized configuration, discovery, gateway routing, role-aware APIs, transfer Saga | Spring Cloud · Eureka · JWT · Gradle · Docker |
| **[StoreX Smart Notification](https://github.com/QuangVinh1605/IT214-SS11-CAU5)** | Resilient inter-service calls and event delivery under timeout, retry, fallback, idempotency, and DLQ scenarios | Spring Boot · WebFlux · Kafka |
| **[Kafka Order Tracking](https://github.com/QuangVinh1605/IT214-SS10-CAU5)** | Key-based partitioning, strict per-order event ordering, and infrastructure-backed integration tests | Java · Spring Boot · Kafka |

---

## 04 / Engineering fingerprints

| I care about | How it appears in my work |
| --- | --- |
| **Clear ownership** | Each service owns its domain, database, migrations, and contracts. |
| **Reliable events** | Outbox/inbox, idempotent consumers, retry policies, and dead-letter paths. |
| **Explicit failure** | Timeouts, fallback behavior, health checks, and errors that do not pretend success. |
| **Security by design** | Short-lived JWTs, refresh rotation, password hashing, throttling, and least exposure. |
| **Evidence over claims** | Integration tests, smoke scripts, implementation status, and reproducible local setup. |

---

## 05 / Working set

```text
BUILD        Java 17+ · Spring Boot · Spring Security · JPA/Hibernate · Gradle
CONNECT      REST · Kafka · Spring Cloud Gateway · OpenFeign
STORE        PostgreSQL · MySQL · Redis · MinIO
OPERATE      Docker · Docker Compose · Linux · Git · GitHub
FRONTEND     TypeScript · React · Vite · HTML/CSS
LEARNING     AWS · Observability · Distributed transactions · System design
```

### Build path

`2024` C/C++ foundations
→ `2025` Web and TypeScript
→ `2026` Java, Spring, and distributed systems
→ `NEXT` Cloud architecture

### Now → next → later

`NOW` complete real backend workflows and their failure paths
→ `NEXT` add production-grade observability and containerized services
→ `LATER` deploy, measure, and harden them in the cloud

<details>
<summary><b>Human languages</b></summary>
<br>

- Vietnamese — native
- English — IELTS 6.5
- Chinese — HSK 4
- French — exploring

</details>

---

## 06 / Connect

The best way to reach me right now is through GitHub:

- **Profile:** [github.com/QuangVinh1605](https://github.com/QuangVinh1605)
- **Current build:** [SpeakMate AI](https://github.com/QuangVinh1605/VinhNguyen_SpeakMAteAI)

If one of my projects is useful, open an issue, start a discussion, or leave a
star — I would be happy to hear what you think.

---

<div align="center">

<sub><code>request → boundary → event → outcome</code></sub>

**Building backend systems one honest failure at a time.**

</div>
