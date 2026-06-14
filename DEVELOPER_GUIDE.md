# Developer Guide — ASPay Payment Gateway

This guide is for **beginners** (new to Spring Boot, Kafka, Redis) who want to set up the project locally, understand how the code works, and debug common issues.

> ⏩ For the **big picture** (business problem, architecture, flow), see [README.md](./README.md) first.

---

## Table of Contents

1. [Project Setup (Step-by-Step)](#1-project-setup-step-by-step)
2. [Running with Docker Compose](#2-running-with-docker-compose)
3. [Understanding the Code](#3-understanding-the-code)
4. [Common Tasks](#4-common-tasks)
5. [Troubleshooting](#5-troubleshooting)

---

## 1. Project Setup (Step-by-Step)

### Prerequisites

| Tool | Why needed | How to get it |
|------|------------|---------------|
| **Java 21** | All services run on it | Download from [Adoptium](https://adoptium.net/) (Temurin 21 LTS) |
| **Maven** | Build tool | Use the included `./mvnw` (Maven Wrapper) — no install needed |
| **Docker Desktop** | Runs Postgres, Redis, Kafka | Install from [docker.com](https://www.docker.com/products/docker-desktop/) |
| **Git** | Version control | `git clone <repo-url>` |

### Step 1 — Clone & verify

```bash
git clone <repo-url>
cd paymentplatform
java -version   # Should show 21+
```

### Step 2 — Start infrastructure (Postgres, Redis, Kafka, Zookeeper)

```bash
docker-compose up -d postgres redis zookeeper kafka
```

This starts 4 Docker containers. What each one does:

| Container | Port | What it's for |
|-----------|------|---------------|
| **postgres** | 5432 | Database for payments (`payment_db`) and users (`user_db`) |
| **redis** | 6379 | Temporary key storage for idempotency & deduplication |
| **zookeeper** | 2181 | Kafka's coordinator (manages brokers, elects leaders) |
| **kafka** | 9092 | Message broker — TransactionService publishes events here |

> **New to Docker?** `docker-compose up -d` starts containers in background. `docker ps` shows running containers. `docker-compose down` stops them.

### Step 3 — Build the project

```bash
./mvnw -DskipTests clean package
```

- `-DskipTests` skips tests (faster first build)
- `clean package` deletes old builds and creates new JARs
- First build takes 30–60 seconds (downloads dependencies)

### Step 4 — Run the 3 services

Open **3 separate terminals** and run:

```bash
# Terminal 1: TransactionService (payment API) → http://localhost:8080
cd TransactionService && ../mvnw spring-boot:run

# Terminal 2: NotificationService (Kafka consumer) → http://localhost:8081
cd NotificationService && ../mvnw spring-boot:run

# Terminal 3: UserService (user management) → http://localhost:8082
cd UserService && ../mvnw spring-boot:run
```

> **What does `spring-boot:run` do?** Compiles and starts the app in one step. It reads settings from `src/main/resources/application.properties`.

### Step 5 — Test the full flow

Follow the curl commands in **README.md → Quick Start** (steps 4a–4c).

### 🔐 Authentication Note

The TransactionService has **Spring Security** with basic auth enabled.

```bash
curl -u admin:pune123 http://localhost:8080/api/v1/payments \
  -H "Content-Type: application/json" \
  -H "X-Idempotency-Key: test" \
  -H "X-User-Id: some-user" \
  -d '{"amount":10,"currency":"USD","sourceAccount":"A","destinationAccount":"B"}'
```

**Credentials:** Username: `admin`, Password: `pune123` (set in `TransactionService/src/main/resources/application.properties`)

---

## 2. Running with Docker Compose

You can also run TransactionService and UserService **inside Docker containers** instead of via Maven.

### Start everything

```bash
docker-compose up -d
```

This starts: Postgres, Redis, Zookeeper, Kafka, **TransactionService** (container on `:8081`), **UserService** (container on `:8083`).

### ⚠️ Port differences: Local Dev vs Docker Compose

| Service | Local (mvnw) | Docker Compose | Why different? |
|---------|-------------|----------------|----------------|
| TransactionService | `http://localhost:8080` | `http://localhost:8081` | Compose maps `8080→8081` to avoid port conflicts |
| UserService | `http://localhost:8082` | `http://localhost:8083` | Compose maps `8082→8083` to avoid port conflicts |
| NotificationService | `http://localhost:8081` | ❌ Not in Compose | Must run separately via Maven |

> **If using Docker Compose**, use these ports:
> - TransactionService: `http://localhost:8081`
> - UserService: `http://localhost:8083`

### NotificationService in Docker?

The `docker-compose.yml` currently does **not** include NotificationService (no Dockerfile exists yet). Run it locally:

```bash
cd NotificationService && ../mvnw spring-boot:run
```

### Rebuild Docker images after code changes

```bash
docker-compose build transactionservice userservice
docker-compose up -d
```

---

## 3. Understanding the Code

This is a **multi-module Maven project** — 3 independent Spring Boot apps in one repo.

```
paymentplatform/          (root — parent pom.xml manages shared versions)
├── TransactionService/   (port 8080)
├── NotificationService/  (port 8081)
└── UserService/          (port 8082)
```

### 3.1 TransactionService — The Core Payment API

**Purpose:** Accept payment requests, validate users, store payments, publish events.

```
TransactionService/src/main/java/.../
├── controllers/
│   ├── PaymentController.java        ← POST /api/v1/payments (handles idempotency check)
│   └── GlobalExceptionHandler.java   ← Catches errors → clean JSON responses
├── services/
│   ├── PaymentService.java           ← Business logic: saves Payment + Outbox in one DB txn
│   ├── IdempotencyService.java       ← Redis + Lua script (prevents duplicate payments)
│   └── UserValidationService.java    ← Calls UserService REST API to verify user & KYC
├── scheduler/
│   └── OutboxRelay.java              ← Every 5s: polls outbox table → publishes to Kafka
├── client/
│   └── UserServiceClient.java        ← REST client calling UserService (handles 404/5xx)
├── models/
│   ├── PaymentEntity.java            ← JPA entity for "payments" table
│   └── OutboxEntity.java             ← JPA entity for "outbox" table (pending events)
├── config/
│   ├── RedisConfig.java              ← StringRedisTemplate bean
│   ├── SecurityConfig.java           ← Basic auth setup
│   ├── CorrelationIdFilter.java      ← Adds X-Request-Id to logs for tracing
│   └── SchemaUpdater.java            ← Dev helper: adds columns to outbox table if missing
└── dto/
    ├── PaymentRequest.java           ← Input: amount, currency, sourceAccount, destinationAccount
    ├── PaymentResponse.java          ← Output: transactionId, status, message
    └── PaymentEventPayload.java      ← Kafka message payload
```

**Data flow through the code:**

```
POST /api/v1/payments
       │
       ▼
PaymentController.processPayment()
    │  1. Check idempotency (Redis) — is this a duplicate request?
    │  2. If duplicate: return cached response / "in progress" / "failed"
    │  3. If new: call PaymentService
       │
       ▼
PaymentService.process()
    │  1. Validate user via UserValidationService → UserServiceClient (REST)
    │  2. @Transactional: Save PaymentEntity + OutboxEntity together
    │  3. Return PaymentResponse
       │
       ▼  (every 5 seconds later)
OutboxRelay.publishEvents()
    │  polls WHERE processed = false
    │  publishes to Kafka topic "payment-events"
    │  on ACK: marks as processed = true
```

### 3.2 NotificationService — Kafka Consumer

**Purpose:** Listen for payment events and send notifications (email/SMS).

```
NotificationService/src/main/java/.../
├── consumers/
│   └── PaymentConsumer.java   ← @KafkaListener on "payment-events", dedup via Redis
└── dto/
    └── PaymentEvent.java      ← Incoming message from Kafka
```

**What PaymentConsumer does:**
1. Deserializes the Kafka message into `PaymentEvent`
2. Checks Redis — if this `transactionId` was already processed, **skip** (prevents duplicate notifications)
3. Routes by status: `SUCCESS` → send email, `FAILED` → send SMS, `PENDING` → wait
4. If processing fails → retries 3 times (2s, 4s backoff) → moves to **Dead Letter Topic (DLT)**

### 3.3 UserService — User Management

**Purpose:** CRUD for users + KYC (Know Your Customer) status.

```
UserService/src/main/java/.../
├── controllers/
│   └── UserController.java      ← GET/POST/PATCH /api/v1/users
├── services/
│   └── UserService.java         ← Business logic (unique email check, etc.)
├── models/
│   ├── UserEntity.java          ← JPA entity for "users" table
│   └── KycStatus.java           ← Enum: PENDING, VERIFIED, REJECTED
└── dto/
    ├── CreateUserRequest.java
    ├── UpdateUserRequest.java
    └── UserResponse.java
```

### 3.4 Design Patterns Explained (for Beginners)

#### 🧾 Transactional Outbox Pattern

**Problem:** If you save a payment to DB and then send a Kafka message, one might fail (e.g., Kafka is down). Now the DB has a payment but no event was published.

**Solution:** Save the Kafka event as a record (outbox) **in the same DB transaction** as the payment. A separate scheduler (`OutboxRelay`) reads the outbox and publishes to Kafka. If the app crashes before Kafka is called, the outbox row remains `processed=false` and will be picked up on restart.

```
BEGIN TRANSACTION
  INSERT INTO payments (...)       ← business record
  INSERT INTO outbox (...)         ← event intent (payload, processed=false)
COMMIT
          ↓ (later)
OutboxRelay → Kafka → mark outbox as processed
```

#### 🔑 Idempotency (Redis + Lua)

**Problem:** Client sends a payment request, network times out. Client retries with same data. Without protection, the payment is processed twice.

**Solution:** Client sends `X-Idempotency-Key` header. The API checks Redis:
- **Key doesn't exist** → `SETNX` to reserve it as "PROCESSING" → process payment → store final response in Redis
- **Key exists with response** → Return cached response (no duplicate processing)
- **Key exists as "PROCESSING"** → Return `409 CONFLICT` (another request is being processed)
- **Key exists as "FAILED:..."** → Return `500` with the failure reason

The **Lua script** ensures the "check current value → set new value" happens atomically on the Redis server (no race conditions between multiple requests).

#### 🔄 Consumer Deduplication (Redis SETNX)

**Problem:** Kafka may redeliver the same event → 2 notification emails.

**Solution:** Before sending a notification, the consumer checks Redis with `SETNX` (set if not exists). If the key already exists, skip. The key has a 24-hour TTL.

#### 📡 Kafka Basics for Beginners

Kafka is a **message broker** — like a post office for your services:

```
TransactionService ──[writes to]──► Kafka Topic: "payment-events" ──[reads from]──► NotificationService
    (Producer)                                                              (Consumer)
```

- **Topics** are like mailing addresses. Services publish to topics and subscribe to topics.
- **groupId** (`notification-group`): Each message goes to one consumer in a group.
- **Offsets:** Track which messages have been read. If the consumer goes down, it resumes from where it left off.
- **Dead Letter Topic (DLT):** If a message fails 3 times, it goes to a separate topic for manual inspection.
- **auto-offset-reset=earliest:** If no offset saved, start from the oldest available message.

---

## 4. Common Tasks

### Add a new API endpoint

1. Add a method in the Service class
2. Add a method in the Controller class
3. Create Request/Response DTOs if needed
4. Rebuild: `./mvnw -DskipTests clean package`

### Add a new database table

1. Create a JPA Entity class with `@Entity` and `@Table` annotations
2. Spring Boot auto-creates it (because `spring.jpa.hibernate.ddl-auto=update`)
3. Create a Repository interface extending `JpaRepository<Entity, IdType>`

### Run tests

```bash
./mvnw test -pl transactionservice   # Test only TransactionService
./mvnw test                          # Test all modules
```

For TransactionService tests, infrastructure must be running:
```bash
docker-compose up -d postgres redis
```

### Check what's in Redis

```bash
docker exec -it <redis-container-id> redis-cli
> KEYS *                     # List all keys
> GET idempotency:payment:*  # Get a specific key value
> TTL mykey                  # Check remaining TTL
```

### Check the database directly

```bash
docker exec -it payment_db psql -U user -d payment_db
> \dt                        # List tables
> SELECT * FROM payments;    # View payments
> SELECT * FROM outbox;      # View pending events
> SELECT * FROM outbox WHERE processed = false;  # View only pending
```

---

## 5. Troubleshooting

### "Port already in use"
```
Web server failed to start. Port 8080 was already in use.
```
**Solution:** Either stop the process using that port, or change the port in `application.properties`:
```properties
server.port=8090
```

### "Connection refused" for PostgreSQL / Redis / Kafka
```
Caused by: org.postgresql.util.PSQLException: Connection to localhost:5432 refused.
```
**Solution:** Check if Docker containers are running:
```bash
docker ps
```
If missing: `docker-compose up -d postgres redis zookeeper kafka`

### "401 Unauthorized" when calling TransactionService
**Solution:** TransactionService requires basic auth:
```bash
curl -u admin:pune123 http://localhost:8080/api/v1/payments ...
```

### No Kafka messages consumed / outbox not processed
**Solution:** Check in order:
```bash
# 1. Is Kafka running?
docker ps | grep kafka

# 2. Does the outbox have pending rows?
docker exec -it payment_db psql -U user -d payment_db -c "SELECT * FROM outbox WHERE processed = false;"

# 3. Check TransactionService logs (look for OutboxRelay messages)

# 4. Are there errors in the outbox rows?
docker exec -it payment_db psql -U user -d payment_db -c "SELECT id, attempts, last_error FROM outbox WHERE processed = false;"
```

### Column "attempts" does not exist
```
ERROR: column "attempts" does not exist
```
**Solution:** The `SchemaUpdater` should auto-fix this at startup. If not, run manually:
```sql
ALTER TABLE outbox ADD COLUMN IF NOT EXISTS attempts INTEGER DEFAULT 0;
ALTER TABLE outbox ADD COLUMN IF NOT EXISTS last_error TEXT;
ALTER TABLE outbox ADD COLUMN IF NOT EXISTS processed_at TIMESTAMP;
```

### Docker build fails
```
ERROR: failed to solve: failed to compute cache key: failed to calculate checksum...
```
**Solution:** Run `docker-compose build` from the **project root** (where `pom.xml` lives), not from a subfolder.

### Logback error: ClassNotFoundException for LogstashEncoder
```
java.lang.ClassNotFoundException: net.logstash.logback.encoder.LogstashEncoder
```
**Solution:** This happens if you run with `json` profile but don't have the dependency. Either:
- Run without the `json` profile (default is fine), OR
- Add the Logstash dependency to `pom.xml`

### NotificationService not getting messages when using Docker Compose
**Solution:** NotificationService is **not** in `docker-compose.yml`. Run it separately:
```bash
cd NotificationService && ../mvnw spring-boot:run
```

---

## Quick Reference — Useful Commands

| Command | What it does |
|---------|-------------|
| `docker-compose up -d` | Start all Docker containers in background |
| `docker-compose down` | Stop all Docker containers |
| `docker logs <container>` | View logs for a container |
| `docker exec -it <container> bash` | Open a shell inside a container |
| `./mvnw -DskipTests clean package` | Build all modules (skip tests) |
| `cd <module> && ../mvnw spring-boot:run` | Run a single service |
| `docker-compose build transactionservice` | Rebuild TransactionService Docker image |

---

## Next Steps / Good First Contributions

See the [README.md Roadmap](./README.md#roadmap) for planned improvements. Beginner-friendly contributions:
- Add a Dockerfile for NotificationService
- Add Testcontainers integration tests
- Add Flyway/Liquibase schema migrations (remove `SchemaUpdater` hack)
- Add Circuit Breaker pattern (Resilience4j) to `UserServiceClient` for graceful degradation
