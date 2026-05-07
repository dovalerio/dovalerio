# Danilo Oliveira

**Backend Engineer** focused on distributed systems, cloud infrastructure, and event-driven architectures.

I work primarily with Java and Kotlin, building APIs, microservices, and serverless systems on AWS. I also maintain side projects focused on accessibility and assistive technology.

---

## Tech Stack

**Languages:** Java · Kotlin · Python  
**Frameworks:** Spring Boot · Spring WebFlux · Spring Authorization Server  
**Messaging:** Apache Kafka · AWS SQS  
**Cloud & Infra:** AWS (Lambda · API Gateway · S3 · IAM) · Terraform  
**Databases:** PostgreSQL · Redis  
**Practices:** Hexagonal Architecture · Event-Driven · TDD · CI/CD · IaC

---

## Featured Projects

### [finance-control-api](https://github.com/dovalerio/finance-control-api)
Personal finance REST API built with Hexagonal Architecture (Ports & Adapters).
Enforces 90% test coverage via JaCoCo, uses Testcontainers for integration tests
and Flyway for schema migrations.

`Kotlin` `Spring Boot 3.5` `PostgreSQL` `Testcontainers` `JaCoCo`

---

### [foxbit-trade-bot](https://github.com/dovalerio/foxbit-trade-bot)
Automated trading bot for the Foxbit exchange. Reactive pipeline with WebFlux,
domain-driven design with explicit strategy and risk manager ports.
Runs in paper trade mode — no real orders are sent.

`Kotlin` `Spring Boot 4` `WebFlux` `HMAC-SHA256` `Domain-Driven Design`

---

### [the-wire-http](https://github.com/dovalerio/the-wire-http)
Lightweight middleware-driven HTTP client library for Kotlin.
Exposes a DSL for composing logging, retry, and auth middlewares as a pipeline.
Built as a publishable library with `explicitApi()` and Maven Central configuration.

`Kotlin` `Coroutines` `SDK Design` `Chain of Responsibility` `maven-publish`

---

### [multi-exchange-quote-engine](https://github.com/dovalerio/multi-exchange-quote-engine)
Cryptocurrency price aggregator running on Java 25 with Virtual Threads (Project Loom).
Publishes spread events to Kafka with idempotent producer configuration.
Includes a hand-rolled Circuit Breaker with CLOSED / OPEN / HALF_OPEN states.

`Kotlin` `Java 25` `Virtual Threads` `Apache Kafka` `Circuit Breaker`

---

### [trello-queue-infra](https://github.com/dovalerio/trello-queue-infra)
Terraform infrastructure for an event-driven Trello webhook processor.
Multi-environment (dev / homolog / prod) with reusable modules, S3 remote state,
DynamoDB locking, Dead-Letter Queue, and GitHub Actions OIDC authentication.

`Terraform` `AWS Lambda` `SQS` `API Gateway HTTP v2` `OIDC` `IaC`

---

### [trello-queue-publisher](https://github.com/dovalerio/trello-queue-publisher)
AWS Lambda function that receives Trello webhooks and publishes events to SQS
for asynchronous downstream processing. Deployed via GitHub Actions with no
static AWS credentials.

`Python` `AWS Lambda` `SQS` `API Gateway` `GitHub Actions`

---

### [credit-authorizer](https://github.com/dovalerio/credit-authorizer)
Credit card transaction authorizer with MCC-based balance routing.
Implements fallthrough logic: insufficient category balance is supplemented
from the cash balance before rejecting. Fintech domain, Kotlin.

`Kotlin` `Spring Boot` `Fintech` `MCC Routing` `Balance Fallthrough`

---

## Current Focus

- Terraform multi-environment patterns and remote state management
- Kafka producer reliability: idempotence, delivery semantics, and `acks=all`
- Spring Authorization Server — OAuth2 / OIDC authorization code flow
- Expanding test coverage with MockK, StepVerifier, and Testcontainers

---

## Accessibility & Inclusive Tech

I build tools for blind and visually impaired users outside of my main engineering work.
Projects like [`blind-blog`](https://github.com/dovalerio/blind-blog) and
[`casa-acessivel`](https://github.com/dovalerio/casa-acessivel) explore accessible
interfaces and screen-reader-first design. I apply the same principles to all public
projects: semantic markup, descriptive links, and no content conveyed solely through
color or images.

---

## Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=dovalerio&show_icons=true&hide_border=true&count_private=true&hide=stars&theme=default&include_all_commits=true)

---

## Contact

[github.com/dovalerio](https://github.com/dovalerio)
