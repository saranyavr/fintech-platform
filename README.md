# Fintech Platform: Centralized Authentication & Authorization

A microservices-based fintech platform secured by a **centralized identity layer**. Users log in once through Keycloak (OAuth 2.0 / OpenID Connect), and every service trusts the signed JWT. Security rules, MFA, token revocation and audit logging live in one place instead of being duplicated across services.

> **Status:** Early development. The skeleton is set up first; features are added in phases (see [Roadmap](#roadmap)).

---

## Table of Contents

1. [Problem & Solution](#problem--solution)
2. [Architecture](#architecture)
3. [Tech Stack](#tech-stack)
4. [Services & Ports](#services--ports)
5. [Security Design](#security-design)
6. [Distributed Transactions (Saga)](#distributed-transactions-saga)
7. [Observability](#observability)
8. [Resilience](#resilience)
9. [Getting Started](#getting-started)
10. [Project Structure](#project-structure)
11. [Team Workflow](#team-workflow)
12. [Roadmap](#roadmap)

---

## Problem & Solution

**Problem:** Each microservice had its own login code, which led to inconsistent security, duplicated fixes, no single sign-on and scattered audit logs. In fintech this is a compliance and fraud risk.

**Solution:** One standards-based identity provider (Keycloak) issues tokens. The API Gateway acts as the BFF and validates them, and every service re-validates the JWT (zero trust).

**Users:** customers, support agents, admins, auditors, and internal microservices.

---

## Architecture

```
                         +-------------------+
 Angular  --cookie-->    |  API Gateway/BFF  |  --Bearer JWT-->  Account Service
 (browser)               |  (Spring Cloud)   |  --Bearer JWT-->  Transaction Service
                         +---------+---------+  --Bearer JWT-->  Audit Service
                                   |
              +--------------------+---------------------+
              |                    |                     |
           Keycloak            Redis (session,       Eureka (discovery)
        (OAuth2 / OIDC)        rate limit,           Config Server
              |                revocation)
          PostgreSQL

 Services --events--> Kafka --> Audit Service --> PostgreSQL (insert-only)
 Services --logs----> Promtail --> Loki --> Grafana
```

**Key flows**

- **User login:** Authorization Code + PKCE. The Gateway is a confidential client, so tokens stay server-side and the browser only gets an `HttpOnly; Secure; SameSite` session cookie.
- **Service-to-service:** Client Credentials flow.
- **Token validation:** Gateway checks signature (JWKS), `exp`, `iss`, `aud`. Each service validates again.
- **Revocation:** Redis stores revoked `jti` (TTL = remaining token life) and a per-user `revoked-after` timestamp.

---

## Tech Stack

| Area | Technology |
|---|---|
| Language / Framework | Java 21, Spring Boot |
| Identity Provider | Keycloak (OAuth 2.0, OIDC, MFA) |
| API Gateway / BFF | Spring Cloud Gateway, Spring Security OAuth2 Client |
| Service Discovery | Eureka |
| Central Config | Spring Cloud Config Server (Git-backed `config-repo`) |
| Database | PostgreSQL |
| Cache / Session / Revocation / Rate limit | Redis |
| Messaging | Apache Kafka |
| Resilience | Resilience4j (Circuit Breaker, Retry, Timeout, Bulkhead) |
| Distributed transactions | Saga pattern (orchestration), Outbox pattern |
| Logging | Loki + Promtail + Grafana |
| Metrics / Tracing | Spring Boot Actuator, Micrometer, Grafana (tracing backend TBD) |
| API Docs | springdoc-openapi (Swagger UI, disabled in prod) |
| Frontend | Angular (`angular-oauth2-oidc` or BFF cookie flow) |
| Containers | Docker, Docker Compose (Kubernetes later) |
| Build / VCS | Maven, Git (mono-repo), GitHub |

---

## Services & Ports

| Service | Port | Responsibility |
|---|---|---|
| Keycloak | 8080 | Identity provider, users, roles, MFA, SSO |
| Config Server | 8888 | Centralized configuration |
| Eureka Server | 8761 | Service registry |
| API Gateway | 9000 | BFF, JWT validation, CORS, rate limiting, logging, correlation ID |
| Account Service | 8081 | Customer accounts and balances |
| Audit Service | 8082 | Kafka consumer, immutable audit trail |
| Transaction Service | 8083 | Transfers and payments, Saga orchestrator |

Planned: `kyc-service`, `notification-service` (OTP / alerts).

---

## Security Design

| Concern | Approach |
|---|---|
| Authentication | Keycloak, Authorization Code + PKCE |
| MFA | Keycloak TOTP/OTP |
| Step-up auth | Sensitive actions (fund transfer) require a fresh OTP, checked via `acr`/`amr` claims |
| Authorization | RBAC: `CUSTOMER`, `SUPPORT_AGENT`, `ADMIN`, `AUDITOR`, plus `MAKER` / `CHECKER` for approvals |
| Fine-grained access | Scopes such as `transfer:write`, enforced with `@PreAuthorize` |
| Token lifetime | Short-lived access tokens (5 to 15 min), refresh token rotation with reuse detection |
| Signing | RS256, keys published via JWKS |
| Revocation | Redis `jti` blacklist and per-user `revoked-after`; refresh tokens deleted on logout, password change or fraud block |
| Token storage | BFF pattern: no tokens in browser storage |
| Rate limiting | Gateway `RequestRateLimiter` backed by Redis |
| Brute force | Keycloak brute-force detection plus account lock |
| Idempotency | `Idempotency-Key` header on transfer APIs |
| Audit | Login, logout, role change, transfers go to Kafka and then an insert-only audit table |
| Data protection | HTTPS, mask or encrypt sensitive fields, never log passwords or tokens |
| Secrets | Environment variables, never committed to Git |

Compliance considerations (RBI, PCI DSS, data privacy) should be verified against official sources before any production claim.

---

## Distributed Transactions (Saga)

A money transfer touches multiple services, so a single ACID transaction is not possible once accounts and transactions have separate databases. We use the **Saga pattern (orchestration)**, with `transaction-service` as the orchestrator.

**Transfer saga (happy path)**

1. Create transaction record (`PENDING`)
2. Debit source account
3. Credit destination account
4. Mark transaction `COMPLETED`, publish `TRANSFER_COMPLETED`

**Failure handling (compensation)**

- Credit fails, so reverse the debit (compensating transaction) and mark `FAILED`
- Each step is **idempotent**, so retries never double-debit
- Saga state is persisted, so the flow can resume after a crash

**Supporting patterns**

- **Outbox pattern:** the event is written to the DB in the same transaction as the state change, then published to Kafka, so no event is lost if Kafka is down
- **Idempotent consumers:** Kafka is at-least-once, so duplicates are handled safely
- Retries are applied **only** to idempotent calls

> Phase 1 starts simple (accounts and transactions in one database with ACID). Saga is introduced when services get separate databases.

---

## Observability

- **Logs:** services write structured logs (JSON), Promtail ships them to **Loki**, and **Grafana** is used to search and dashboard them
- **Correlation ID:** generated at the Gateway (`X-Correlation-Id`), propagated to all services and added to logs via MDC. Searching one ID in Grafana (Loki) shows the full request journey
- **Metrics:** Actuator and Micrometer, visualized in Grafana
- **Never log:** passwords, full tokens, card numbers, PII

---

## Resilience

- **Circuit Breaker** on Gateway routes and inter-service calls (fallbacks defined)
- **Timeouts** on all outbound calls
- **Retry** with backoff, for idempotent operations only
- **Bulkhead** to isolate slow dependencies
- Redis down policy: **fail-closed** for login/revocation checks, **fail-open** for general rate limiting (to be confirmed)

---

## Getting Started

### Prerequisites

- JDK 21
- Maven 3.9+
- Git
- Keycloak (ZIP distribution or Docker)
- Postman (for token testing)
- Docker Desktop (for PostgreSQL, Redis, Kafka, Loki/Grafana in later phases)

### Run order

1. Keycloak
2. Config Server
3. Eureka Server
4. API Gateway
5. Account, Transaction and Audit services

```bash
# Keycloak (ZIP)
cd keycloak/bin
kc.bat start-dev

# Any service
cd account-service
mvn clean package
mvn spring-boot:run
```

Eureka dashboard: <http://localhost:8761>

### Keycloak setup (summary)

1. Create realm `fintech` (do not use `master`)
2. Roles: `CUSTOMER`, `SUPPORT_AGENT`, `ADMIN`, `AUDITOR`, `MAKER`, `CHECKER`
3. Create a test user, set a password and assign a role
4. Client `gateway` (confidential, Standard flow, PKCE `S256`)
5. Client `transaction-service` (confidential, Service accounts ON)
6. Verify the token in Postman and decode at jwt.io

OIDC discovery: `http://localhost:8080/realms/fintech/.well-known/openid-configuration`

### Environment variables

Secrets are never committed. Create a local `.env` (ignored by Git):

```
KEYCLOAK_CLIENT_SECRET=
DB_USERNAME=
DB_PASSWORD=
```

### Skeleton phase note

Until Redis, Kafka and PostgreSQL are running, the matching auto-configurations are excluded in each service's `application.yml`. Remove the excludes as each component comes online.

---

## Project Structure

```
fintech-platform/
├── config-server/
├── eureka-server/
├── api-gateway/
├── account-service/
├── transaction-service/
├── audit-service/
├── config-repo/            # YAML files served by Config Server
├── docker/                 # Compose files (Postgres, Redis, Kafka, Loki, Grafana)
├── docs/                   # Architecture diagrams, notes
├── .github/CODEOWNERS
├── .gitignore
└── README.md
```

Package convention inside each service:

```
com.saranya.fintech.<service>/
├── config/  controller/  service/  repository/
├── entity/  dto/  exception/  security/  event/
```

---

## Team Workflow

- Mono-repo, 2 contributors
- Branches: `main` (stable), `develop` (integration), `feature/<task>` (daily work)
- **No direct pushes** to `main` or `develop`. Changes go through a Pull Request with a Code Owner approval
- Commit style: `feat:`, `fix:`, `docs:`, `chore:`

```bash
git checkout develop
git pull origin develop
git checkout -b feature/account-security-config
# work, then
git add . && git commit -m "feat: add account security config"
git push -u origin feature/account-security-config
# open a PR: feature/... -> develop
```

- Always `git pull` before pushing
- Never commit secrets

---

## Roadmap

- [ ] **Phase 0: Skeleton:** all services created, run locally, pushed to GitHub, branch rules set
- [ ] **Phase 1: Core auth:** Keycloak realm, roles, Gateway JWT validation, role-based endpoints in Account Service
- [ ] **Phase 2: BFF:** Gateway login via Authorization Code + PKCE, session cookie, token relay
- [ ] **Phase 3: Data layer:** PostgreSQL schemas, Config Server wiring, Eureka discovery
- [ ] **Phase 4: Redis:** rate limiting, BFF session, `jti` / `revoked-after` revocation
- [ ] **Phase 5: Kafka and Audit:** events, insert-only audit trail, outbox pattern
- [ ] **Phase 6: Transactions:** transfer API, idempotency key, step-up auth, Saga with compensation
- [ ] **Phase 7: Resilience:** Resilience4j policies and fallbacks
- [ ] **Phase 8: Observability:** Loki, Promtail and Grafana dashboards, correlation ID, metrics
- [ ] **Phase 9: Docker and Kubernetes:** full Compose setup, then K8s manifests

---

## Authors

- Saranya K
- Teammate:Keerthanadevi R
