# Home Insurance System (Assurance Habitation)

A modern, multi-module Spring Boot application for Home Insurance management, featuring asynchronous event-driven messaging with Apache ActiveMQ Artemis, multi-schema PostgreSQL persistence, and enterprise design patterns.

---

## 📋 Table of Contents

1. [Business Problem & Feature Directory](#-business-problem--feature-directory)
2. [Architecture & Component Diagram](#-architecture--component-diagram)
3. [Spring Layers & Component Roles](#-spring-layers--component-roles)
4. [User Management & JMS Consistency](#-user-management--jms-consistency)
5. [Design Patterns Implemented](#-design-patterns-implemented)
6. [End-to-End Flow Scenario](#-end-to-end-flow-scenario)
7. [Getting Started](#-getting-started)
8. [Shutting Down & Cleanup](#-shutting-down--cleanup)
9. [Endpoints, Swagger UI & Postman](#-endpoints-swagger-ui--postman)

---

## 🏢 Business Problem & Feature Directory

### Business Problem
Managing home insurance policies requires coordinating policyholders, insured housing properties, coverage options, multi-guarantee contracts, and claims while guaranteeing complete regulatory traceability of every major lifecycle action. Coupling audit logging directly to business transactions slows down user-facing APIs and introduces a single point of failure.

This system solves that problem by separating:
- **`assurance-api` (Port 8080 — Core Business Producer)**: Handles synchronous CRUD operations and business validation against the PostgreSQL `assurance` schema, and emits structured domain events (`USER_CREATED`, `CONTRACT_CREATED`, `CLAIM_CREATED`) to Apache ActiveMQ Artemis queues.
- **`audit-consumer` (Port 8081 — Asynchronous Audit Consumer)**: Operates autonomously as an event-driven consumer listening to Artemis queues, storing immutable audit records in the PostgreSQL `messaging` schema and exposing a read-only audit API.

### Business Feature Directory

| Domain Module | Entity / Schema | Endpoints | Business Capabilities |
|---|---|---|---|
| **Policyholders** | `User` (`assurance."user"`) | `POST /users`, `GET /users`, `GET /users/{id}`, `PUT /users/{id}`, `DELETE /users/{id}` | Register policyholders with unique emails, update contact information, inspect/delete accounts, and publish `USER_CREATED` asynchronously. |
| **Accommodations** | `Accommodation` + `@Embedded Address` (`assurance.accommodation`) | `POST /accommodations`, `GET /accommodations`, `GET /accommodations/{id}`, `GET /accommodations/user/{userId}`, `PUT /accommodations/{id}`, `DELETE /accommodations/{id}` | Register insured housing (`appartment` or `house`) with surface area, room count, embedded postal address, and policyholder ownership lookup. |
| **Coverages** | `Coverage` (`assurance.coverage`) | `POST /coverages`, `GET /coverages`, `GET /coverages/{id}`, `PUT /coverages/{id}`, `DELETE /coverages/{id}` | Manage the insurance guarantee catalog (`RC`, `FIRE`, `WATER`, `THEFT`, `GLASS`, `NAT_CAT`) with code, description, and base price. |
| **Contracts** | `Contract` (`assurance.contract`, `assurance.contract_coverage`) | `POST /contracts`, `GET /contracts`, `GET /contracts/{id}`, `PUT /contracts/{id}`, `DELETE /contracts/{id}` | Underwrite home insurance contracts linking an accommodation and selected coverages under a formula (`basic`, `standard`, `premium`) and validity period; emits `CONTRACT_CREATED`. |
| **Claims** | `Claim` (`assurance.claim`) | `POST /claims`, `GET /claims`, `GET /claims/{id}`, `PUT /claims/{id}`, `DELETE /claims/{id}` | File and update incident claims tying a policyholder, contract, and specific coverage with incident date and description; emits `CLAIM_CREATED`. |
| **Audit Trail** | `Event` (`messaging.event`) | `GET /events`, `GET /events/{id}` | Automatically persist asynchronous JMS events with original `eventTime` and `consumerReceivedAt`, and expose chronological audit inspection endpoints. |

---

## 🏛️ Architecture & Component Diagram

The project is structured as a decoupled multi-module Maven architecture (`assurance-api` + `audit-consumer`) communicating exclusively through Apache ActiveMQ Artemis queues and isolated by distinct PostgreSQL schemas:

```mermaid
flowchart TB
    Client["REST Client / Swagger UI / Postman"]

    subgraph MS1["1. assurance-api (Port 8080 - Business API & JMS Producer)"]
        direction TB
        subgraph L1["Controller Layer (@RestController + @RestControllerAdvice GlobalExceptionHandler)"]
            UC["UserController (/users)"]
            AC["AccommodationController (/accommodations)"]
            CoC["CoverageController (/coverages)"]
            CtC["ContractController (/contracts)"]
            ClC["ClaimController (/claims)"]
        end

        subgraph L2["Service Layer (@Service + @Transactional)"]
            US["UserService"]
            AS["AccommodationService"]
            CoS["CoverageService"]
            CtS["ContractService"]
            ClS["ClaimService"]
        end

        subgraph L3["Messaging Producer (@Component)"]
            JP["JmsEventProducer (Pattern: Event Message + Message Translator)"]
        end

        subgraph L4["Repository Layer (Spring Data JPA)"]
            UR["UserRepository"]
            AR["AccommodationRepository"]
            CoR["CoverageRepository"]
            CtR["ContractRepository"]
            ClR["ClaimRepository"]
        end

        subgraph L5["JPA Entities (Pattern: Lazy Load + Embedded Value on Address)"]
            EU["User (1) -- (N) Accommodation [Address @Embedded]"]
            ECt["Accommodation (1) -- (N) Contract (N) -- (M) Coverage"]
            ECl["Claim -- User / Contract / Coverage"]
        end

        UC --> US
        AC --> AS
        CoC --> CoS
        CtC --> CtS
        ClC --> ClS

        US --> UR
        AS --> AR
        AS --> UR
        CoS --> CoR
        CtS --> CtR
        CtS --> AR
        CtS --> CoR
        ClS --> ClR
        ClS --> UR
        ClS --> CtR
        ClS --> CoR

        US -->|"USER_CREATED"| JP
        CtS -->|"CONTRACT_CREATED"| JP
        ClS -->|"CLAIM_CREATED"| JP

        UR --> EU
        AR --> EU
        CoR --> ECt
        CtR --> ECt
        ClR --> ECl
    end

    DB1[("PostgreSQL : schema 'assurance'")]
    Broker[("Apache ActiveMQ Artemis Broker (61616) - Queues: user.created.queue, contract.created.queue, claim.created.queue")]

    subgraph MS2["2. audit-consumer (Port 8081 - Async JMS Consumer & Audit API)"]
        direction TB
        JC["JmsEventConsumer (@JmsListener) (Pattern: Event-driven Consumer)"]
        ER["EventRepository (Spring Data JPA)"]
        EE["Entity: Event"]
        ES["EventService (@Service)"]
        EC["EventController (/events)"]

        JC --> ER
        EC --> ES
        ES --> ER
        ER --> EE
    end

    DB2[("PostgreSQL : schema 'messaging'")]

    Client -->|"HTTP / JSON"| L1
    Client -->|"HTTP / JSON"| EC
    L5 -->|"JDBC / Hibernate"| DB1
    JP -->|"JmsTemplate TextMessage JSON"| Broker
    Broker -->|"Async Queue Delivery"| JC
    EE -->|"JDBC / Hibernate"| DB2
```

### Entity-Relationship Summary (`assurance` schema)
- **`User` 1 ── N `Accommodation`**: One policyholder can insure multiple properties.
- **`Accommodation` ── `@Embedded Address`**: Address columns (`street`, `city`, `country`, `postal_code`) live directly inside `assurance.accommodation`.
- **`Accommodation` 1 ── N `Contract`**: Each housing unit can have insurance contracts (`basic`, `standard`, `premium`).
- **`Contract` N ── M `Coverage`**: Many-to-many association table `assurance.contract_coverage`.
- **`Claim` N ── 1 `User` / `Contract` / `Coverage`**: Each claim links the declaring policyholder, covered contract, and triggered guarantee.

---

## 🧩 Spring Layers & Component Roles

Both services follow a strict layered architecture wired via **Spring IoC / Constructor Dependency Injection**:

| Layer / Component | Package | Responsibility |
|---|---|---|
| **Controllers** (`@RestController`) | `*.controller` | Expose HTTP endpoints, validate incoming Java Record DTOs via `@Valid`, map HTTP verbs/status codes (`200`, `201`, `204`), and delegate to services. |
| **Exception Handling** (`@RestControllerAdvice`) | `*.exception` | `GlobalExceptionHandler` maps `ResourceNotFoundException` (`404`), `MethodArgumentNotValidException` (`400`), `DataIntegrityViolationException` (`409`), and unexpected errors (`500`) to `ErrorResponse`. |
| **Services** (`@Service`) | `*.service` | Implement business rules, manage `@Transactional` boundaries, map between Entities and DTOs, and invoke `JmsEventProducer` on domain creation. |
| **Repositories** (`JpaRepository`) | `*.repository` | Provide CRUD and custom derived queries (`existsByEmail`, `findByUserId`, `findByAccommodationId`, `findByUserIdOrderByIncidentDateDesc`, `findByContractId`, `findByEventType`). |
| **Messaging** (`@Component`) | `*.messaging` | `JmsEventProducer` wraps payloads in `EventMessage` JSON and sends via `JmsTemplate`; `JmsEventConsumer` subscribes to Artemis queues with `@JmsListener`. |
| **Configuration** (`@Configuration`) | `*.config` | `JmsConfig` enables `@EnableJms` with `SimpleMessageConverter` (plain JSON `TextMessage` payloads); `OpenApiConfig` configures Swagger/OpenAPI metadata. |

---

## 👤 User Management & JMS Consistency

The mandatory **User Management Module** is implemented end-to-end in `assurance-api`:

- **Persistence (`User.java`)**: Mapped to `assurance."user"` with `id` (`BIGSERIAL`), `name` (`VARCHAR(100)`), `email` (`VARCHAR(254)`, `UNIQUE`), `phoneNumber` (`phone_number`, `VARCHAR(20)`), `createdAt` (populated automatically via `@PrePersist`), and a lazy `@OneToMany` list of `accommodations`.
- **REST API (`UserController`)**:
  - `POST /users` → `201 Created` (creates user + triggers JMS event)
  - `GET /users` → `200 OK` (lists all policyholders)
  - `GET /users/{id}` → `200 OK` or `404 Not Found`
  - `PUT /users/{id}` → `200 OK` or `404 Not Found` / `409 Conflict`
  - `DELETE /users/{id}` → `204 No Content` or `404 Not Found`
- **Validation (`UserRequest`)**: `@NotBlank`, `@Email`, and `@Size` constraints enforced before service invocation.
- **Database / JMS Consistency**: `UserService.create(...)` is wrapped in `@Transactional`. Persistence (`userRepository.save(user)`) executes first: if a database constraint fails (for example, duplicate `email` throwing `DataIntegrityViolationException`), the transaction aborts and `jmsEventProducer.publish(...)` is **never** called—preventing phantom JMS events for unpersisted users. Similarly, if `JmsTemplate` throws an exception when publishing, the `@Transactional` database insert rolls back cleanly.

---

## 🎯 Design Patterns Implemented

| Design Pattern | Implementation Location | Purpose & Architectural Justification |
|---|---|---|
| **Event Message** | `com.example.assurancehabitation.messaging.EventMessage` | Wraps domain notifications in a uniform envelope `{ eventType, payload, eventTime }` so consumers handle heterogeneous business events consistently. |
| **Message Translator** | `com.example.assurancehabitation.messaging.producer.JmsEventProducer` | Converts Java domain DTOs (`UserResponse`, `ContractResponse`, `ClaimResponse`) into broker-neutral ISO-8601 JSON `TextMessage` strings using Jackson `ObjectMapper` (`JavaTimeModule`). |
| **Event-driven Consumer** | `com.example.auditconsumer.messaging.JmsEventConsumer` | Reacts autonomously via `@JmsListener` (`user.created.queue`, `contract.created.queue`, `claim.created.queue`) without polling, decoupling business writes from audit persistence. |
| **Embedded Value** | `com.example.assurancehabitation.entity.assurance.Address` | Models a reusable postal address (`street`, `city`, `country`, `postalCode`) as an `@Embeddable` value object stored inline inside `assurance.accommodation`, avoiding unnecessary table joins. |
| **Lazy Load** | `entity.assurance.*` (`User`, `Accommodation`, `Contract`, `Claim`, `Coverage`) | Enforces `FetchType.LAZY` across `@OneToMany`, `@ManyToOne`, and `@ManyToMany` associations so collections and parent graphs are loaded strictly when required, preventing N+1 query overhead. |

---

## 🔄 End-to-End Flow Scenario

The following scenario traces a complete request across both microservices: **Creating a Policyholder (`POST /users`) → Asynchronous Audit Persistence (`GET /events`)**.

1. **HTTP Request (`REST Client → UserController`)**:
   ```http
   POST http://localhost:8080/users
   Content-Type: application/json

   {
     "name": "Sophie Martin",
     "email": "sophie.martin@example.com",
     "phoneNumber": "+33612345678"
   }
   ```
   `UserController.create(@Valid @RequestBody UserRequest)` validates all fields and delegates to `UserService`.

2. **Persistence (`UserService → UserRepository → PostgreSQL`)**:
   Inside `@Transactional`, `UserService` instantiates `User`, calls `userRepository.save(user)` (generating `id` and `@PrePersist` `createdAt`), and inserts the row into `assurance."user"`.

3. **Translation & Dispatch (`JmsEventProducer → ActiveMQ Artemis`)**:
   `UserService` maps the saved entity to `UserResponse` and calls:
   ```java
   jmsEventProducer.publish("user.created.queue", "USER_CREATED", toResponse(saved));
   ```
   `JmsEventProducer` wraps it into an `EventMessage("USER_CREATED", userResponse, now)` (*Event Message*), serializes it to JSON (*Message Translator*), and sends a `TextMessage` to `user.created.queue` on ActiveMQ Artemis (`tcp://localhost:61616`). Meanwhile, `assurance-api` immediately returns **`201 Created`** to the client without waiting for audit storage.

4. **Asynchronous Consumption (`Artemis → JmsEventConsumer → EventRepository`)**:
   Independently on port `8081`, `@JmsListener(destination = "user.created.queue")` in `JmsEventConsumer` intercepts the JSON message (*Event-driven Consumer*), extracts `eventType` and `eventTime`, appends `consumerReceivedAt`, and persists an immutable `Event` record into `messaging.event`. *(If `audit-consumer` is temporarily stopped, Artemis retains the message and delivers it automatically upon restart.)*

5. **Audit Verification (`Client → EventController`)**:
   ```http
   GET http://localhost:8081/events
   ```
   Returns the recorded audit trail showing both the producer emission timestamp (`eventTime`) and the consumer receipt timestamp (`consumerReceivedAt`):
   ```json
   [
     {
       "id": 1,
       "eventType": "USER_CREATED",
       "payload": "{\"eventType\":\"USER_CREATED\",\"payload\":{\"id\":4,\"name\":\"Sophie Martin\",\"email\":\"sophie.martin@example.com\",\"phoneNumber\":\"+33612345678\",\"createdAt\":\"2026-11-06T12:10:20.493203\"},\"eventTime\":\"2026-11-06T12:10:20.558220\"}",
       "eventTime": "2026-11-06T12:10:20.558220",
       "consumerReceivedAt": "2026-11-06T12:10:20.973401"
     }
   ]
   ```

---

## 🚀 Getting Started

You can run the entire system either **100% inside Docker** (no Java or Maven required on host) or in **Hybrid / Local Developer Mode** (fast iteration in IDE).

### Option 1: 🐳 100% Dockerized Stack (Zero Host Prerequisites)

> [!TIP]
> **Recommended for evaluation, demos, or running on a fresh computer.**
> You only need **Docker** installed. Java 25, Maven, PostgreSQL, and Artemis are completely containerized.

```bash
# Build and launch all 4 services (PostgreSQL, Artemis, assurance-api, audit-consumer)
docker compose up --build -d
```

To stop everything:
```bash
docker compose down
```

> [!IMPORTANT]
> **Database Initialization & Volume Reset**:
> The scripts in `./postgres/init/` (`10-permissions.sh`, `20-schema.sql`, `30-data.sql`) are executed **automatically by PostgreSQL only on the very first container startup when the volume is empty**.
> If you (or a teammate) previously ran an older commit where the database volume was created before the schema scripts were added, PostgreSQL skips initialization.
> To wipe the old volume and trigger a 100% fresh automated initialization and seeding:
> ```bash
> docker compose down -v
> docker compose up --build -d
> ```

---

### Option 2: 💻 Local Developer Mode (IntelliJ / Terminal)

> [!NOTE]
> **Recommended for active feature development and live debugging.**
> Requires Java 25, Maven, and Docker.

#### 1. Start Infrastructure (PostgreSQL & ActiveMQ Artemis)
```bash
docker compose up postgres artemis -d
```

> [!NOTE]
> Database schemas (`assurance`, `messaging`) and initial seed data (standard coverages, sample policyholders, sample contracts) are automatically loaded via scripts in `./postgres/init/` into persistent volume `postgres_data`.
> Environment variables (`POSTGRES_PORT`, `POSTGRES_DB`, etc.) can be customized via `.env` (see `.env.example`).

#### 2. Run Automated Tests (42 Tests Across All Layers)
```bash
mvn test
```

##### 🧪 Test Coverage Across Architectural Layers

| Architectural Layer | `assurance-api` (Port 8080) | `audit-consumer` (Port 8081) | Focus & Assertions |
|---|---|---|---|
| **Controller Layer** | `UserControllerTest`, `ContractControllerTest`, `ClaimControllerTest` | `EventControllerTest` | `@WebMvcTest` MockMvc slice tests verifying HTTP statuses (200, 201, 204, 400, 404), Bean Validation constraints, and `@ExceptionHandler` responses. |
| **Service Layer** | `UserServiceTest`, `ContractServiceTest`, `ClaimServiceTest` | `EventServiceTest` | `@SpringBootTest` & Mockito unit tests verifying business logic, transactions, exception propagation, and JMS event dispatching. |
| **Repository Layer** | `AccommodationRepositoryTest`, `ContractRepositoryTest`, `ClaimRepositoryTest` | `EventRepositoryTest` | `@DataJpaTest` in-memory H2 tests verifying table mappings, `@Embedded` `Address`, enums, relationship navigation, and custom query methods. |
| **Messaging Layer** | `JmsEventProducerTest` | `JmsEventConsumerTest` | Unit tests verifying `EventMessage` envelope serialization, JMS listener routing, payload parsing, and error resilience. |

#### 3. Launch Applications Locally
Open two terminals:

```bash
# Terminal 1: Start Main Business API (Port 8080)
mvn spring-boot:run -pl assurance-api

# Terminal 2: Start Audit Consumer Service (Port 8081)
mvn spring-boot:run -pl audit-consumer
```

---

## 🛑 Shutting Down & Cleanup

### 1. Stopping Docker Stack
Depending on what you want to keep:

```bash
# Option A: Pause containers (keeps data and container state)
docker compose stop

# Option B: Stop and remove containers & network (preserves database data)
docker compose down

# Option C: Complete cleanup (removes containers, networks, AND database volumes)
docker compose down -v
```

### 2. Stopping Local Java / Maven Applications
- **In active terminal**: Press `Ctrl + C` in each terminal window.
- **If background processes linger on ports 8080 / 8081**:
  - **Windows (PowerShell)**:
    ```powershell
    Get-NetTCPConnection -LocalPort 8080, 8081 -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
    ```
  - **Linux / macOS**:
    ```bash
    kill -9 $(lsof -t -i:8080 -i:8081)
    ```

### 3. Check Port Availability
To verify that all project ports are free:
- **Windows (PowerShell)**:
  ```powershell
  Get-NetTCPConnection -LocalPort 8080, 8081, 5432, 61616, 8161 -ErrorAction SilentlyContinue
  ```
- **Linux / macOS**:
  ```bash
  lsof -i :8080,8081,5432,61616,8161
  ```

---

## 🌐 Endpoints, Swagger UI & Postman

- **Core API Swagger UI**: [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)
- **Audit Consumer Swagger UI**: [http://localhost:8081/swagger-ui.html](http://localhost:8081/swagger-ui.html)
- **Apache Artemis Console**: [http://localhost:8161](http://localhost:8161) (`atelier` / `atelier-local-uniquement`)

### 📮 Postman Collection

A complete Postman v2.1 collection covering all **28 requests** across both microservices is included in the repository:
- **File**: [`postman/assurance-habitation.postman_collection.json`](./postman/assurance-habitation.postman_collection.json)
- **Import**: Open Postman → Click **Import** → Drag and drop the `.json` file.
- **Included features**:
  - Preconfigured variables (`assurance_url: http://localhost:8080`, `audit_url: http://localhost:8081`).
  - Automatic variable chaining: `POST` creation scripts automatically store returned IDs (`user_id`, `accommodation_id`, `coverage_id`, `contract_id`, `claim_id`) for downstream `GET`, `PUT`, and `DELETE` calls.
  - Pre-filled realistic payloads aligned with entity enums and Bean Validation rules.
