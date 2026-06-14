# ASPay: Payment Gateway

A compact, event-driven payment platform built with Spring Boot, Kafka, Redis, and PostgreSQL.  
Designed for learning — demonstrates **transactional outbox**, **idempotency**, **consumer deduplication**, and **async notifications** in a realistic microservices setup.

---

## Business Problem Solved

When a client submits a payment, three things must happen reliably:

1. **Record the payment** in the database (durable storage).
2. **Notify the user** via email/SMS (async, non-blocking).
3. **Handle retries safely** — network failures, client retries, or consumer redelivery must never create duplicate payments or duplicate notifications.

This repo solves the **dual-write problem** (DB + message broker) using the **Transactional Outbox Pattern**, and prevents duplicates at both the API layer (idempotency keys via Redis + Lua) and the consumer layer (Redis deduplication with SETNX).

---

## Architecture Overview

```
┌─────────────┐     POST /api/v1/payments      ┌──────────────────────────┐
│   Client    │ ──── (X-Idempotency-Key) ────▶  │  TransactionService     │
│ (Mobile/Web)│     (X-User-Id, X-Request-Id)   │  (Spring Boot :8080)    │
└─────────────┘                                  └──────────┬───────────────┘
                                                            │
                                              ┌─────────────┴──────────────┐
                                              │ 1. Check idempotency      │
                                              │    (Redis SETNX + Lua)    │
                                              │ 2. Validate user via       │
                                              │    UserService (REST)     │
                                              │ 3. Save Payment + Outbox  │
                                              │    in single DB txn       │
                                              └─────────────┬──────────────┘
                                                            │
                              ┌──────────────────────────────┼──────────────────────────────┐
                              │                              │                              │
                     ┌────────▼────────┐           ┌─────────▼─────────┐         ┌─────────▼─────────┐
                     │   PostgreSQL    │           │      Redis        │         │      Kafka        │
                     │  (payment_db)   │           │ (idempotency keys)│         │ (payment-events)  │
                     │  ┌──────────┐   │           │ (notif dedup keys)│         └─────────┬─────────┘
                     │  │ payments │   │           └───────────────────┘                   │
                     │  │  outbox  │   │                                          ┌─────────▼─────────┐
                     │  └──────────┘   │                                          │ NotificationService│
                     └─────────────────┘                                          │  (Spring Boot      │
                                                                                  │   :8081)           │
                              ┌──────────────────────┐                           │  - Dedup via Redis  │
                              │   UserService        │                           │  - Retry 3x → DLT   │
                              │  (Spring Boot :8082) │                           └─────────────────────┘
                              │  ┌──────────────┐    │
                              │  │  user_db     │    │
                              │  │  users       │    │
                              │  └──────────────┘    │
                              └──────────────────────┘
```

### Services

| Service | Port | Responsibility |
|---------|------|----------------|
| **TransactionService** | 8080 | Payment API, idempotency (Redis + Lua), outbox pattern |
| **NotificationService** | 8081 | Kafka consumer, Redis dedup, email/SMS notifications |
| **UserService** | 8082 | User CRUD, KYC validation |

### Infrastructure

| Component | Port | Used By |
|-----------|------|---------|
| PostgreSQL | 5432 | TransactionService (payment_db), UserService (user_db) |
| Redis | 6379 | TransactionService (idempotency), NotificationService (dedup) |
| Kafka | 9092 | Event bus between TransactionService → NotificationService |
| Zookeeper | 2181 | Kafka coordination |

---

## End-to-End Flow

1. **Client** sends `POST /api/v1/payments` with `X-Idempotency-Key`, `X-User-Id`, `X-Request-Id`, and payment body.
2. **TransactionService** checks Redis for duplicate idempotency key — if seen before, returns cached response (or `409 CONFLICT` if still processing, `500` if previously failed).
3. **TransactionService** calls **UserService** via REST to validate user exists and KYC is `VERIFIED`. On failure (404/503), returns appropriate error.
4. **TransactionService** saves `PaymentEntity` + `OutboxEntity` in a **single DB transaction** (`@Transactional`).
5. **OutboxRelay** (scheduled job, runs every 5s) polls unprocessed outbox rows and publishes them to Kafka topic `payment-events`. Waits for ACK before marking as processed.
6. **NotificationService** consumes the event, deduplicates via Redis (`SETNX` with 24h TTL), sends appropriate notification (email on SUCCESS, SMS on FAILED). Failed messages are retried 3× before moving to Dead Letter Topic (DLT).

---

## Project Structure

```
├── TransactionService/        # Core payment API + outbox
│   ├── controllers/           # PaymentController, GlobalExceptionHandler
│   ├── services/              # PaymentService, IdempotencyService, UserValidationService
│   ├── scheduler/             # OutboxRelay (polls & publishes to Kafka)
│   ├── client/                # UserServiceClient (REST client with error handling)
│   ├── models/                # PaymentEntity, OutboxEntity
│   ├── config/                # RedisConfig, SecurityConfig, CorrelationIdFilter, SchemaUpdater
│   └── dto/                   # PaymentRequest, PaymentResponse, PaymentEventPayload
├── NotificationService/       # Kafka consumer + notification logic
│   ├── consumers/             # PaymentConsumer (with retry + DLT)
│   └── dto/                   # PaymentEvent
├── UserService/               # User management + KYC
│   ├── controllers/           # UserController, GlobalExceptionHandler
│   ├── services/              # UserService
│   ├── models/                # UserEntity, KycStatus
│   └── dto/                   # CreateUserRequest, UpdateUserRequest, UserResponse
├── docker-compose.yml         # Infrastructure + TransactionService & UserService containers
└── docker/postgres/init/      # DB init scripts (creates user_db)
```

---

## Key Design Decisions

| Pattern | Where | Why |
|---------|-------|-----|
| **Transactional Outbox** | `PaymentService` + `OutboxRelay` | Prevents dual-write problem — event is saved in same DB txn as payment |
| **Idempotency Keys** | `IdempotencyService` (Redis + Lua) | Client retries don't create duplicate payments. Lua ensures atomic compare-and-set |
| **Consumer Dedup** | `PaymentConsumer` (Redis SETNX) | Kafka redelivery doesn't send duplicate notifications |
| **User Validation** | `UserValidationService` + `UserServiceClient` | Only VERIFIED users can make payments. On UserService failure → 503 |
| **Correlation IDs** | `CorrelationIdFilter` | Trace requests across logs and services via `X-Request-Id` header |
| **Retry + DLT** | `@RetryableTopic` + `@DltHandler` | Failed Kafka messages retried 3× (2s, 4s backoff), then moved to dead-letter topic |
| **REST Error Handling** | `UserServiceClient` try/catch | Maps 404 → UserNotFoundException, 5xx → ServiceUnavailable, network errors → 503 |
| **JSON Logging** | `logback-spring.xml` with `json` profile | Human-readable console logs by default; enable `SPRING_PROFILES_ACTIVE=json` for structured JSON file logs |

---

## Quick Start

**Prerequisites:** Java 21+, Docker

### 1. Start infrastructure (Postgres, Redis, Kafka, Zookeeper)
```bash
docker-compose up -d postgres redis zookeeper kafka
```

### 2. Build all services
```bash
./mvnw -DskipTests clean package
```

### 3. Run services (each in its own terminal)
```bash
# Terminal 1 - TransactionService (port 8080)
cd TransactionService  && ../mvnw spring-boot:run

# Terminal 2 - NotificationService (port 8081)
cd NotificationService && ../mvnw spring-boot:run

# Terminal 3 - UserService (port 8082)
cd UserService         && ../mvnw spring-boot:run
```

### 4. Test the full flow
```bash
# 4a. Create a user (KYC will be PENDING by default)
curl -X POST http://localhost:8082/api/v1/users \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","name":"Test User"}'

# 4b. Update KYC to VERIFIED (note the userId from step 4a)
curl -X PATCH http://localhost:8082/api/v1/users/<userId> \
  -H "Content-Type: application/json" \
  -d '{"kycStatus":"VERIFIED"}'

# 4c. Submit a payment
curl -u admin:pune123 http://localhost:8080/api/v1/payments \
  -H "Content-Type: application/json" \
  -H "X-Idempotency-Key: my-unique-key-123" \
  -H "X-User-Id: <userId>" \
  -H "X-Request-Id: my-correlation-id" \
  -d '{"amount":100.00,"currency":"USD","sourceAccount":"A","destinationAccount":"B"}'
```

> **Running with Docker Compose instead?** See [DEVELOPER_GUIDE.md](./DEVELOPER_GUIDE.md) — ports differ (TransactionService on `:8081`, UserService on `:8083`).

> **Note:** TransactionService has Spring Security enabled. Use `-u admin:pune123` for curl commands (or credentials set in `application.properties`).

---

## Tech Stack

- **Java 21** + **Spring Boot 3.3.5**
- **PostgreSQL** (JPA/Hibernate)
- **Redis** (idempotency, deduplication)
- **Kafka** (async event bus)
- **Maven** (multi-module build)
- **Docker Compose** (local dev environment)

---

## Roadmap

- [ ] API Gateway (auth, rate-limiting, CORS)
- [ ] Schema migrations (Flyway/Liquibase)
- [ ] Distributed tracing (OpenTelemetry)
- [ ] Testcontainers integration tests
- [ ] Schema Registry for Kafka events
- [ ] Micrometer metrics + Prometheus dashboards
- [ ] Circuit Breaker (Resilience4j) for UserServiceClient

---

## Documentation

- **[DEVELOPER_GUIDE.md](./DEVELOPER_GUIDE.md)** — Setup guide, Docker Compose differences, code walkthrough, troubleshooting
