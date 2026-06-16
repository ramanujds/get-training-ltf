# 10-Day Software Developer Bootcamp — Detailed Table of Contents

**Duration:** 8 hours/day | **Total:** 80 hours
**Format:** Theory + Demonstrations + Hands-On Labs
**Case Study:** Throughout this program, all concepts are taught using **FinEdge** — a fictional digital finance platform offering personal loans, card payments, and account/ledger management. Use cases and labs build toward a working slice of this platform, culminating in the Day 10 capstone.

---

## Case Study Overview — FinEdge

FinEdge is a digital finance company offering:
- **Accounts & Ledger** — customer accounts, balances, transaction ledger entries
- **Payments** — payment processing, debits/credits, refunds
- **Loans** — loan application, disbursal, EMI schedule, repayment tracking
- **Notifications** — SMS/email alerts for transactions and due EMIs

Mapping to the program:
- Java 21 → modeling `Account`, `Transaction`, `Loan`, `Customer`
- Spring Boot / Spring Data JPA / Spring Data MongoDB → REST APIs and persistence for Accounts (relational) and Notifications (document store)
- Microservices → splitting FinEdge into `account-service`, `payment-service`, `notification-service`
- Docker → containerizing each FinEdge service
- Kubernetes → orchestrating the FinEdge services
- Capstone → assembling a working multi-service FinEdge slice end-to-end

---

## Program Overview

| Day | Topic | Core Focus |
|-----|-------|------------|
| Day 1 | Java 21 — Core Language | Syntax, OOP, collections |
| Day 2 | Java 21 — Functional & Concurrency | Streams, Optional, concurrency basics |
| Day 3 | Spring Boot Fundamentals | REST APIs, DI/IoC, validation, error handling |
| Day 4 | Spring Data JPA | Relational persistence for the Ledger domain |
| Day 5 | Spring Data MongoDB | Document persistence for Notifications domain |
| Day 6 | Microservices — Foundations | Service decomposition, REST communication, resilience |
| Day 7 | Microservices — Communication & Observability | Gateway, messaging, logging/tracing |
| Day 8 | Docker | Containerizing FinEdge services |
| Day 9 | Kubernetes | Orchestrating the FinEdge cluster |
| Day 10 | Capstone Project | End-to-end FinEdge build and demo |

---
---

# DAY 1 — Java 21: Core Language Fundamentals
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 1, participants will be able to:
- Write Java 21 programs using modern syntax
- Apply core OOP principles to model real domain entities
- Use Java's collection framework effectively
- Handle exceptions and model immutable domain data with records

---

### Section 1.1 — Java Platform, Setup, and Syntax Basics
**Time: 1 Hour | Difficulty: Beginner**

- JDK vs JRE vs JVM; why Java 21 LTS
- Installing JDK 21, IDE setup (IntelliJ)
- Variables, `var` inference, operators, text blocks
- Why `BigDecimal` (not `double`) for money

**Real-World Scenario:** FinEdge mandates `BigDecimal` for all monetary fields to avoid EMI rounding drift.

**Hands-On Lab 1: Environment Setup and Safe Money Math (30 min)**
- Install JDK 21, write and run a `HelloFinEdge.java`
- Write an EMI calculation with `double`, observe rounding drift, then fix it with `BigDecimal` + `RoundingMode`

---

### Section 1.2 — Control Flow and Pattern Matching
**Time: 45 min | Difficulty: Beginner**

- `if`/`else`, loops, traditional `switch`
- Enhanced `switch` expressions and pattern matching (Java 21) with guarded patterns

**Hands-On Lab 2: Risk Category Classifier (25 min)**
- Use an enhanced `switch` expression to classify a `Transaction` as LOW/MEDIUM/HIGH risk based on amount, including a guarded pattern

---

### Section 1.3 — Object-Oriented Programming: Classes, Inheritance, Interfaces
**Time: 1.5 Hours | Difficulty: Beginner–Intermediate**

- Classes, encapsulation, constructors, `equals`/`hashCode`/`toString`
- Inheritance, abstract classes vs interfaces, polymorphism
- Sealed interfaces (Java 17+) for restricted hierarchies

**Real-World Scenario:** FinEdge models transaction types (`Payment`, `Refund`, `LoanDisbursal`) as a sealed interface so the compiler enforces exhaustive handling everywhere they're used.

**Hands-On Lab 3: Modeling Customer, Account, and Transaction (50 min)**
- Build `Customer` and `Account` classes with proper `equals`/`hashCode`
- Define `sealed interface Transaction permits Payment, Refund, LoanDisbursal`
- Write an exhaustive `switch` over transaction type to produce a display description

---

### Section 1.4 — Collections, Generics, and Exceptions
**Time: 1.75 Hours | Difficulty: Beginner–Intermediate**

- `List`, `Set`, `Map` and common implementations; `Comparable`/`Comparator`
- Generics basics — a simple generic repository
- Checked vs unchecked exceptions, custom domain exceptions, try-with-resources

**Real-World Scenario:** A withdrawal on FinEdge must fail clearly with `InsufficientFundsException` rather than allow a negative balance.

**Hands-On Lab 4: In-Memory Ledger with Safe Withdrawals (1 hour)**
- Build a generic `InMemoryRepository<T, ID>` and store accounts in a `Map`
- Implement `Account.withdraw()` throwing `InsufficientFundsException`/`AccountNotFoundException`
- Sort and group a `List<Transaction>` by date using `Comparator`

---

### Section 1.5 — Records and Quick-Look Topics
**Time: 1 Hour | Difficulty: Beginner–Intermediate**

- Records as immutable DTOs — `equals`/`hashCode`/`toString` generated for free
- Records vs classes — when to use which

**Hands-On Lab 5: Account Summary DTO (30 min)**
- Define `record AccountSummary(...)` and convert a `List<Account>` to `List<AccountSummary>`

**Overview Only (no lab — covered briefly, revisited as needed):**
- Regular expressions for input validation (PAN-style formats)
- `java.time` (`LocalDate`, `Period`) for date handling
- Reading/writing files with `Files`/`BufferedReader`
- Maven project structure and build lifecycle

---

### Day 1 Capstone Activity — FinEdge Domain Model Build (40 min)
**Difficulty: Beginner–Intermediate**

Teams build the foundational FinEdge domain model: `Customer`/`Account` classes, sealed `Transaction` hierarchy, custom exceptions, a generic in-memory repository, and a small CLI for deposit/withdraw/view-ledger.

---

## Day 1 Summary
- Java 21 setup and modern syntax
- OOP: classes, inheritance, sealed types
- Collections, generics, exception handling
- Records for immutable DTOs

## Common Gotchas — Day 1
- Using `double`/`float` for currency
- Forgetting `equals`/`hashCode` on objects used in `Set`/`Map` keys
- Catching `Exception` broadly and swallowing it

---
---

# DAY 2 — Java 21: Functional & Concurrency Features
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 2, participants will be able to:
- Use lambdas and the Stream API to process collections
- Use `Optional` to avoid null-related bugs
- Understand core Java concurrency and virtual threads at an introductory level
- Write basic unit tests with JUnit 5

---

### Section 2.1 — Lambdas and the Stream API
**Time: 2 Hours | Difficulty: Intermediate**

- Functional interfaces, lambda syntax, method references
- Stream basics: `filter`, `map`, `sorted`, `collect`
- `Collectors`: `groupingBy`, `toMap`, `joining`

**Real-World Scenario:** FinEdge's finance team wants a daily report: transaction volume grouped by type, and accounts below a balance threshold.

**Hands-On Lab 1: Transaction Reporting with Streams (1 hour)**
- Group `List<Transaction>` by type and total amount per group
- Filter accounts below a balance threshold using a `Predicate`
- Build a `Map<String, List<Transaction>>` grouped by account using `groupingBy`

---

### Section 2.2 — Optional for Null Safety
**Time: 45 min | Difficulty: Intermediate**

- The problem with `null`; `Optional.of/empty/ofNullable`
- `map`, `orElse`, `orElseThrow` at service boundaries

**Hands-On Lab 2: Safe Account Lookup (30 min)**
- Refactor a repository's `findById` to return `Optional<Account>`
- Use `orElseThrow` to throw `AccountNotFoundException` at the service layer

---

### Section 2.3 — Concurrency Fundamentals
**Time: 1.5 Hours | Difficulty: Intermediate**

- Race conditions with shared mutable state; `synchronized`
- `ExecutorService` and thread pools for concurrent work
- Virtual threads (Java 21) — what they are and why they help I/O-bound workloads (introductory)

**Real-World Scenario:** Two simultaneous withdrawal requests on the same FinEdge account could both read the same balance and overdraw it.

**Hands-On Lab 3: Race Condition Demo and Fix (1 hour)**
- Simulate concurrent withdrawals without synchronization, observe an incorrect final balance
- Fix with `synchronized`, verify correctness
- Run the same workload using a virtual-thread-per-task executor and compare against a fixed thread pool

---

### Section 2.4 — Testing Java Code with JUnit 5
**Time: 1.5 Hours | Difficulty: Intermediate**

- `@Test`, `@BeforeEach`, assertions, `@ParameterizedTest`
- Mocking a dependency with Mockito (introductory)

**Hands-On Lab 4: Testing the Ledger Logic (1 hour)**
- Write JUnit 5 tests for `Account.withdraw()` covering edge cases (exact balance, zero, insufficient funds)
- Use `@ParameterizedTest` with `@CsvSource` for multiple amount/balance combinations
- Mock a repository dependency in one service-level test with Mockito

**Overview Only (no lab):**
- `flatMap`, `reduce`, and parallel streams
- `CompletableFuture` for async composition
- Record patterns combined with sealed types in `switch`

---

### Day 2 Capstone Activity — FinEdge Daily Report (40 min)
**Difficulty: Intermediate**

Teams build a small tool that: loads a day's transactions, uses Streams to total amounts by account and type, uses `Optional` to safely match against known accounts, and has JUnit 5 tests verifying the totals.

---

## Day 2 Summary
- Lambdas, streams, and collectors for data processing
- `Optional` for null-safe domain code
- Concurrency basics and an introduction to virtual threads
- Unit testing with JUnit 5 and Mockito

## Common Gotchas — Day 2
- Using `Optional.get()` without checking
- Assuming parallel streams always help — overhead can outweigh benefit for small datasets
- Forgetting that shared mutable state needs synchronization

---
---

# DAY 3 — Spring Boot Fundamentals
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 3, participants will be able to:
- Bootstrap a Spring Boot application and use Dependency Injection
- Build and validate REST APIs
- Handle errors consistently across an API
- Use configuration profiles for different environments

---

### Section 3.1 — Spring Boot Basics and Dependency Injection
**Time: 1.5 Hours | Difficulty: Beginner**

- Spring Boot auto-configuration, starters, embedded server
- IoC container; `@Component`/`@Service`/`@Repository`
- Constructor injection (preferred) vs field injection

**Real-World Scenario:** FinEdge's `account-service` wires a controller, service, and repository together without manual object creation.

**Hands-On Lab 1: Bootstrapping account-service (1 hour)**
- Generate a project via Spring Initializr (Web, Validation)
- Create `AccountService` with constructor-injected `AccountRepository` (in-memory for now)
- Run the app and hit the actuator health endpoint

---

### Section 3.2 — Building and Validating REST APIs
**Time: 2 Hours | Difficulty: Beginner–Intermediate**

- `@RestController`, mapping annotations, `@PathVariable`/`@RequestParam`/`@RequestBody`
- `ResponseEntity` and HTTP status code conventions
- Bean Validation (`@NotNull`, `@NotBlank`, `@Min`) with `@Valid`
- DTOs vs entities — controllers should never expose entities directly

**Real-World Scenario:** Designing the `account-service` REST API: create account, get account, deposit, withdraw, transaction history.

**Hands-On Lab 2: Account REST API (1.25 hours)**
- Implement `POST /accounts`, `GET /accounts/{accountNumber}`, deposit, withdraw, and transaction history endpoints
- Add validation annotations to request DTOs
- Test all endpoints with Postman/Bruno

---

### Section 3.3 — Centralized Error Handling
**Time: 1 Hour | Difficulty: Intermediate**

- `@RestControllerAdvice` and `@ExceptionHandler`
- Mapping domain exceptions to HTTP status codes
- A consistent error response shape (timestamp, status, message, path)

**Hands-On Lab 3: Global Exception Handler (45 min)**
- Build a `GlobalExceptionHandler` mapping `AccountNotFoundException` → 404 and `InsufficientFundsException` → 409
- Verify behavior for every error path from Lab 2

---

### Section 3.4 — Configuration and Testing
**Time: 1.5 Hours | Difficulty: Intermediate**

- `application.yml`, `@ConfigurationProperties`, Spring Profiles (dev/prod)
- `@WebMvcTest` with `MockMvc` and `@MockBean`
- `@SpringBootTest` for a full integration test

**Real-World Scenario:** FinEdge needs different database and notification settings per environment without code changes.

**Hands-On Lab 4: Profiles and API Tests (1 hour)**
- Create `application-dev.yml` and `application-prod.yml`; switch profiles via an environment variable
- Write `@WebMvcTest` tests for `AccountController` mocking the service
- Write one `@SpringBootTest` covering the full create-account flow

**Overview Only (no lab):**
- Spring AOP for cross-cutting logging
- API documentation with springdoc-openapi/Swagger
- Spring Boot Actuator beyond the basic health endpoint
- Spring Security basics for securing endpoints

---

### Day 3 Capstone Activity — Complete account-service (40 min)
**Difficulty: Intermediate**

Teams assemble a working `account-service`: REST API for account creation/deposit/withdrawal/history, validated DTOs, centralized exception handling, dev/prod profiles, and tests covering the main flows.

---

## Day 3 Summary
- Spring IoC/DI fundamentals
- Building and validating REST APIs
- Centralized exception handling
- Configuration profiles and testing basics

## Common Gotchas — Day 3
- Field injection makes testing harder — prefer constructor injection
- Exposing JPA/domain entities directly as API responses
- Forgetting `@Valid` on controller parameters

---
---

# DAY 4 — Spring Data JPA: Relational Persistence
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 4, participants will be able to:
- Map Java domain objects to relational tables using JPA/Hibernate
- Build repositories using Spring Data JPA query derivation
- Model relationships between entities correctly
- Manage transactions safely for financial correctness

---

### Section 4.1 — JPA Setup and Entity Mapping
**Time: 1.5 Hours | Difficulty: Beginner–Intermediate**

- ORM concepts; adding Spring Data JPA + a PostgreSQL driver
- `@Entity`, `@Id`, `@GeneratedValue`, `@Column` (precision/scale for money)
- `spring.jpa.hibernate.ddl-auto` and why it's unsafe in production

**Real-World Scenario:** Moving `account-service`'s in-memory accounts to a real PostgreSQL-backed ledger.

**Hands-On Lab 1: First Entities (1 hour)**
- Connect `account-service` to PostgreSQL (run via Docker)
- Create `CustomerEntity` and `AccountEntity`, mapping `balance` with proper precision/scale
- Let Hibernate auto-create the schema for now and inspect the generated DDL

---

### Section 4.2 — Relationships and Fetch Strategy
**Time: 1.5 Hours | Difficulty: Intermediate**

- `@OneToMany`/`@ManyToOne`, owning side vs `mappedBy`
- `LAZY` vs `EAGER` fetch — why `LAZY` is the safer default
- The N+1 select problem — what it looks like and the basic fix (`JOIN FETCH`)

**Real-World Scenario:** One `Customer` has many `Account`s; each `Account` has many `TransactionEntity` ledger rows. A report listing customers with accounts shouldn't trigger hundreds of extra queries.

**Hands-On Lab 2: Modeling Relationships (1 hour)**
- Add `@OneToMany`/`@ManyToOne` between `Customer` and `Account`, and `Account`/`TransactionEntity`
- Build an endpoint listing customers with accounts, observe N+1 in the logs, then fix it with a `JOIN FETCH` query

---

### Section 4.3 — Spring Data JPA Repositories
**Time: 1.5 Hours | Difficulty: Intermediate**

- `JpaRepository` CRUD; query derivation from method names
- `@Query` with JPQL; pagination with `Pageable`/`Page<T>`

**Real-World Scenario:** FinEdge needs to search transactions by account and date range, paginated, for the customer statement view.

**Hands-On Lab 3: Repository Queries (1 hour)**
- Build `AccountRepository` with derived query methods (e.g., low-balance accounts)
- Implement a paginated `findTransactions(accountId, fromDate, toDate, Pageable)` method

---

### Section 4.4 — Transactions and Safe Concurrent Updates
**Time: 1.5 Hours | Difficulty: Intermediate**

- `@Transactional` placement (service layer) and rollback rules
- Optimistic locking with `@Version` — preventing lost updates on concurrent balance changes

**Real-World Scenario:** Two concurrent transfer requests modifying the same account could silently overwrite each other's update without locking.

**Hands-On Lab 4: Transfer with Optimistic Locking (1 hour)**
- Add `@Version` to `AccountEntity`
- Implement `transferFunds()` wrapped in `@Transactional`
- Simulate two concurrent transfers on the same account, observe `OptimisticLockException`, and retry

---

### Section 4.5 — Schema Migrations with Flyway
**Time: 1 Hour | Difficulty: Intermediate**

- Why `ddl-auto: update` is unsafe for production
- Flyway versioned migrations (`V1__`, `V2__`)

**Hands-On Lab 5: Migrating to Flyway (45 min)**
- Disable `ddl-auto`, add Flyway
- Write `V1__init_schema.sql` and one additive `V2__` migration, verify they apply in order

**Overview Only (no lab):**
- Soft deletes vs hard deletes for financial records
- `@DataJpaTest`/Testcontainers for repository testing
- Connection pooling (HikariCP) tuning

---

### Day 4 Capstone Activity — Production-Ready Ledger Persistence (40 min)
**Difficulty: Intermediate**

Teams upgrade `account-service`: full entity model with relationships, Flyway-managed schema, `transferFunds` with optimistic locking, and a paginated transaction search endpoint.

---

## Day 4 Summary
- JPA entity mapping, relationships, and fetch strategy
- Spring Data JPA repositories: derived queries, JPQL, pagination
- Transaction management and optimistic locking
- Flyway migrations replacing unsafe auto-DDL

## Common Gotchas — Day 4
- `EAGER` fetch causing unexpected full-table loads — default to `LAZY`
- `@Transactional` placed on the repository/controller instead of the service layer
- Using `ddl-auto: update` in production instead of Flyway

---
---

# DAY 5 — Spring Data MongoDB: Document Persistence
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 5, participants will be able to:
- Model document-oriented data for notification/audit logs
- Use Spring Data MongoDB repositories
- Decide when to embed vs reference data
- Build basic aggregation queries for reporting

---

### Section 5.1 — Why FinEdge Needs a Document Store
**Time: 45 min | Difficulty: Beginner**

- Recap: SQL vs NoSQL trade-offs
- Where MongoDB fits: `notification-service` delivery logs with variable, flexible structure
- Connecting Spring Data MongoDB to a local MongoDB instance

**Hands-On Lab 1: Connecting notification-service to MongoDB (30 min)**
- Add `spring-boot-starter-data-mongodb`, configure the connection URI
- Verify connectivity via a basic health check

---

### Section 5.2 — Document Mapping and Repositories
**Time: 2 Hours | Difficulty: Intermediate**

- `@Document`, `@Id`, `@Indexed`
- Embedding nested objects/lists directly in a document
- `MongoRepository` — CRUD and query derivation (`findByRecipientIdAndChannel`)

**Real-World Scenario:** Modeling a `NotificationLog` document: recipient, channel, message, and an embedded list of status events.

**Hands-On Lab 2: NotificationLog Document and Repository (1.25 hours)**
- Create `@Document NotificationLog` with an embedded `List<StatusEvent>`
- Build `NotificationLogRepository` with derived query methods for recipient/date search
- Insert sample documents and query them via a REST endpoint

---

### Section 5.3 — Embedding vs Referencing
**Time: 45 min | Difficulty: Intermediate**

- When to embed (read together, bounded size) vs reference (independently updated, large)
- Document size limits and why unbounded arrays are risky

**Real-World Scenario:** Should `NotificationLog` embed a full `Customer` snapshot or just reference `customerId`? FinEdge denormalizes a small snapshot for fast display.

**Hands-On Lab 3: Embedding Decision Exercise (30 min)**
- Refactor `NotificationLog` to embed a small `CustomerSnapshot` (id, name, preferred channel) instead of just an ID
- Document the trade-off in a short design note

---

### Section 5.4 — Aggregation Basics
**Time: 1.5 Hours | Difficulty: Intermediate**

- The aggregation pipeline: `match`, `group`, `project`, `sort`, `limit`
- Building a typed aggregation with `MongoTemplate`

**Real-World Scenario:** FinEdge's ops dashboard needs notification delivery success rate per channel per day.

**Hands-On Lab 4: Notification Analytics Pipeline (1 hour)**
- Build an aggregation: `match` (date range) → `group` by channel/status → success rate
- Expose it as a reporting endpoint in `notification-service`

**Overview Only (no lab):**
- TTL indexes for auto-expiring old logs
- MongoDB multi-document transactions
- Schema validation and `@DataMongoTest`/Testcontainers

---

### Day 5 Capstone Activity — Complete notification-service (40 min)
**Difficulty: Intermediate**

Teams build `notification-service`: `NotificationLog` document with embedded status history, repository with derived queries, and one aggregation-based reporting endpoint.

---

## Day 5 Summary
- Document modeling: embedding vs referencing
- Spring Data MongoDB repositories and query derivation
- Aggregation pipeline basics for reporting

## Common Gotchas — Day 5
- Embedding unbounded arrays — risk of hitting the document size limit
- Forgetting indexes on fields used in `find`/aggregation `$match` stages
- Treating MongoDB as a drop-in SQL replacement instead of designing documents around access patterns

---
---

# DAY 6 — Microservices: Foundations
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 6, participants will be able to:
- Decompose a monolith into well-bounded services
- Call another service synchronously over REST
- Apply basic resilience patterns: timeouts, retries, circuit breakers
- Understand why idempotency matters for retried operations

---

### Section 6.1 — From Monolith to Microservices
**Time: 1 Hour | Difficulty: Beginner**

- Monolith vs microservices trade-offs
- Identifying service boundaries by business capability
- Database-per-service — why shared databases break service autonomy

**Real-World Scenario:** FinEdge started as one Spring Boot app. As the payments and loans teams grew independently, splitting into services let them release on their own schedules.

**Hands-On Lab 1: Service Boundary Mapping (30 min)**
- Teams draw bounded contexts for FinEdge: `account-service`, `payment-service`, `notification-service`
- Identify which data each service owns and what cross-service calls are needed

---

### Section 6.2 — Synchronous Communication: REST Clients
**Time: 1.5 Hours | Difficulty: Intermediate**

- `RestClient` for typed HTTP calls between services
- Timeouts and connection pooling settings
- Propagating a correlation ID across service calls

**Real-World Scenario:** `payment-service` must call `account-service` to check balance and debit an account before confirming a payment.

**Hands-On Lab 2: Cross-Service REST Call (1 hour)**
- Build an `AccountClient` in `payment-service` calling `account-service`'s balance-check and withdraw endpoints
- Configure connection/read timeouts and propagate a correlation header
- Test the full flow with both services running locally

---

### Section 6.3 — Resilience Patterns
**Time: 2 Hours | Difficulty: Intermediate**

- Why distributed systems fail partially, not all at once
- Timeouts, retries with backoff, and the Circuit Breaker pattern (Resilience4j)
- Fallback responses instead of hanging or cascading failure

**Real-World Scenario:** If `account-service` is down, `payment-service` should fail fast with a clear message instead of hanging.

**Hands-On Lab 3: Resilience4j Integration (1.25 hours)**
- Wrap the `AccountClient` call with `@CircuitBreaker`, `@Retry`, and `@TimeLimiter`
- Stop `account-service` and observe the circuit breaker open and the fallback trigger
- Restart it and observe recovery

---

### Section 6.4 — Idempotency in Distributed Calls
**Time: 1 Hour | Difficulty: Intermediate**

- Why retries make idempotency necessary for write operations
- Idempotency keys — checking for a prior request before reprocessing

**Real-World Scenario:** A network blip causes `payment-service`'s retry to resend the same "debit $500" request. Without an idempotency key, the customer would be debited twice.

**Hands-On Lab 4: Idempotent Withdraw Endpoint (45 min)**
- Add an `Idempotency-Key` header requirement to the withdraw endpoint
- Store processed keys with their result; return the cached result on a repeat
- Test by sending the same request twice and confirming only one debit occurs

**Overview Only (no lab):**
- Saga pattern and compensating transactions for multi-step business processes
- Securing service-to-service calls with OAuth2/JWT
- Centralized configuration with Spring Cloud Config
- Stubbing downstream services in tests with WireMock

---

### Day 6 Capstone Activity — Resilient Payment Flow (40 min)
**Difficulty: Intermediate**

Teams wire `payment-service` and `account-service` together: typed REST client with timeouts, circuit breaker + retry + fallback, and idempotency key support on the withdraw call.

---

## Day 6 Summary
- Decomposing a monolith into bounded, autonomous services
- Synchronous REST communication with timeouts
- Resilience patterns: retry, circuit breaker, fallback
- Idempotency for safely retried operations

## Common Gotchas — Day 6
- Calling a downstream service without a timeout
- Retrying non-idempotent operations — risk of duplicate financial transactions
- Sharing a database between two "independent" services

---
---

# DAY 7 — Microservices: Communication & Observability
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 7, participants will be able to:
- Route requests through a central API gateway
- Use asynchronous messaging to decouple services
- Apply correlation IDs and basic tracing across services
- Read application metrics for a multi-service system

---

### Section 7.1 — API Gateway Pattern
**Time: 1.5 Hours | Difficulty: Intermediate**

- Why clients shouldn't call every microservice directly
- Spring Cloud Gateway — routes, predicates, filters

**Real-World Scenario:** FinEdge's mobile app calls a single gateway endpoint, which routes `/accounts/**` to `account-service`, `/payments/**` to `payment-service`, etc.

**Hands-On Lab 1: Spring Cloud Gateway Setup (1 hour)**
- Stand up Spring Cloud Gateway and define routes for `account-service`, `payment-service`, `notification-service`
- Add a global filter for request logging and correlation ID injection
- Test routing through the gateway end-to-end

---

### Section 7.2 — Asynchronous Messaging Basics
**Time: 2 Hours | Difficulty: Intermediate**

- Synchronous vs asynchronous trade-offs
- Message broker basics: producer, consumer, topic
- Spring Kafka basics — `@KafkaListener`, `KafkaTemplate`

**Real-World Scenario:** When a payment succeeds, `notification-service` should be told without `payment-service` knowing or caring who's listening.

**Hands-On Lab 2: Kafka Event Publishing (1.25 hours)**
- Run Kafka locally via Docker Compose
- Publish a `PaymentCompletedEvent` from `payment-service` after a successful payment
- Build a `@KafkaListener` in `notification-service` consuming the event and triggering a notification

---

### Section 7.3 — Correlation IDs and Centralized Logging
**Time: 1 Hour | Difficulty: Intermediate**

- Structured (JSON) logging basics
- Correlation IDs tying together log lines across services for one logical request

**Hands-On Lab 3: Structured Logging with Correlation IDs (45 min)**
- Configure JSON logging for `account-service` and `payment-service`
- Ensure the gateway's correlation ID flows through MDC into every log line
- Trigger a payment flow and trace it across both services' logs by correlation ID

---

### Section 7.4 — Basic Metrics and Dashboards
**Time: 1 Hour | Difficulty: Intermediate**

- Micrometer metrics recap — counters, timers
- Exposing `/actuator/prometheus` and viewing it in a simple Grafana dashboard

**Hands-On Lab 4: Prometheus + Grafana Dashboard (45 min)**
- Expose `/actuator/prometheus` on `payment-service`
- Add a custom counter for "payments processed" and "payments failed"
- Build one Grafana panel showing payment success rate over time

**Overview Only (no lab):**
- Service discovery with Eureka
- The transactional outbox pattern for reliable event publishing
- Distributed tracing with Zipkin/OpenTelemetry
- Alerting rules and SLOs

---

### Day 7 Capstone Activity — Event-Driven FinEdge Slice (40 min)
**Difficulty: Intermediate**

Teams extend the Day 6 payment flow: requests enter through the gateway, `payment-service` publishes a Kafka event on success, `notification-service` consumes it, and a correlation ID ties the logs together end-to-end.

---

## Day 7 Summary
- API gateway routing
- Asynchronous messaging with Kafka
- Correlation IDs and structured logging
- Basic metrics dashboards

## Common Gotchas — Day 7
- Bypassing the gateway and calling services directly from the client
- Missing correlation ID propagation through async consumers — breaks end-to-end traceability
- Adding metrics only after something breaks, instead of from the start

---
---

# DAY 8 — Docker
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 8, participants will be able to:
- Explain containers vs virtual machines
- Write efficient Dockerfiles for Spring Boot applications
- Use volumes and networks for stateful, multi-container apps
- Run the full FinEdge stack locally with Docker Compose

---

### Section 8.1 — Container Fundamentals
**Time: 1 Hour | Difficulty: Beginner**

- Containers vs VMs; why containers fit microservices
- Images vs containers; pulling from Docker Hub
- Container lifecycle: `run`, `stop`, `logs`, `exec`

**Hands-On Lab 1: Docker Basics (45 min)**
- Run `docker run hello-world`, then an `nginx` container with port mapping
- Run a PostgreSQL container and connect to it locally

---

### Section 8.2 — Writing Dockerfiles and Multi-Stage Builds
**Time: 2 Hours | Difficulty: Beginner–Intermediate**

- Dockerfile instructions: `FROM`, `WORKDIR`, `COPY`, `RUN`, `CMD`
- Multi-stage builds — separating build tools from the runtime image
- Layer caching — ordering instructions for faster rebuilds

**Real-World Scenario:** Packaging `account-service`'s Spring Boot JAR into a small, fast-to-build container image.

**Hands-On Lab 2: Dockerizing account-service (1.25 hours)**
- Write a single-stage Dockerfile, build, run, and verify the API responds
- Rewrite as a multi-stage build (Maven build stage + slim JRE runtime stage)
- Compare image sizes and reorder instructions so dependency layers are cached separately from source changes

---

### Section 8.3 — Volumes and Networking
**Time: 1.5 Hours | Difficulty: Intermediate**

- Why container filesystems are ephemeral; named volumes for persistence
- Custom networks so containers reach each other by name instead of `localhost`

**Real-World Scenario:** FinEdge's local PostgreSQL container shouldn't lose ledger data on every restart, and `payment-service` needs to reach `account-service` by container name.

**Hands-On Lab 3: Persistence and Connectivity (1 hour)**
- Run PostgreSQL with a named volume; restart the container and verify data persists
- Create a custom network, put `account-service` and PostgreSQL on it, and connect using the container name as host

---

### Section 8.4 — Docker Compose
**Time: 1.5 Hours | Difficulty: Intermediate**

- Why managing multiple `docker run` commands by hand doesn't scale
- `docker-compose.yml` structure: services, `depends_on`, environment variables

**Real-World Scenario:** Running FinEdge's full local stack — `account-service`, `payment-service`, `notification-service`, PostgreSQL, MongoDB — with one command.

**Hands-On Lab 4: FinEdge Compose Stack (1 hour)**
- Write a `docker-compose.yml` for all FinEdge services plus PostgreSQL and MongoDB
- Bring up the stack with `docker compose up` and verify the services can communicate
- Run the end-to-end flow (create account → pay → notify) through the Compose stack

**Overview Only (no lab):**
- `HEALTHCHECK` instructions and Compose health-based startup ordering
- Running containers as a non-root user and pinning base image versions
- Basic image vulnerability scanning

---

### Day 8 Capstone Activity — Full FinEdge Local Stack (40 min)
**Difficulty: Intermediate**

Teams containerize `account-service`, `payment-service`, and `notification-service` with multi-stage Dockerfiles and run the complete stack via Docker Compose, demonstrating the end-to-end payment flow.

---

## Day 8 Summary
- Containers vs VMs and why they suit microservices
- Writing and optimizing Dockerfiles with multi-stage builds
- Volumes for persistence and custom networks for service communication
- Docker Compose for running a multi-service stack locally

## Common Gotchas — Day 8
- Forgetting `.dockerignore` — copying unnecessary files into the build context
- Using `localhost` between containers instead of the container/service name
- Not pinning base image versions — `latest` can silently change later

---
---

# DAY 9 — Kubernetes
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 9, participants will be able to:
- Explain core Kubernetes concepts: Pods, Deployments, Services
- Deploy the FinEdge microservices to a local Kubernetes cluster
- Manage configuration and secrets using ConfigMaps and Secrets
- Use basic `kubectl` commands for day-to-day operations

---

### Section 9.1 — Why Kubernetes and Core Concepts
**Time: 1.5 Hours | Difficulty: Beginner**

- The problem with running containers manually across machines
- Kubernetes architecture overview: control plane and worker nodes
- Pods — the smallest deployable unit, and why bare Pods aren't used directly in practice
- Local cluster options: Minikube/Kind

**Real-World Scenario:** FinEdge's Docker Compose setup works on one laptop, but production needs multiple machines and automatic restarts when a service crashes.

**Hands-On Lab 1: Cluster Setup and First Pod (1 hour)**
- Start a local cluster with Minikube/Kind, verify with `kubectl get nodes`
- Write and apply a Pod manifest for `account-service`, view logs, then delete it and observe it does not restart

---

### Section 9.2 — Deployments and Services
**Time: 2 Hours | Difficulty: Beginner–Intermediate**

- Deployments and ReplicaSets — self-healing and desired replica count
- Services — stable networking and DNS-based discovery for Pods

**Real-World Scenario:** FinEdge wants 3 replicas of `account-service` running at all times, and `payment-service` needs a stable way to reach it regardless of which Pods are running.

**Hands-On Lab 2: Deploying and Exposing account-service (1.25 hours)**
- Convert the Pod into a Deployment with `replicas: 3`; delete one Pod and watch it get recreated
- Create a `ClusterIP` Service for `account-service`
- Deploy `payment-service` and call `account-service` using its Service DNS name

---

### Section 9.3 — ConfigMaps and Secrets
**Time: 1.5 Hours | Difficulty: Intermediate**

- ConfigMaps for non-sensitive configuration
- Secrets for sensitive data (and why base64 isn't encryption)

**Real-World Scenario:** FinEdge's database password must never appear in plain YAML committed to Git, while feature flags and log levels can live in a ConfigMap.

**Hands-On Lab 3: Externalizing Configuration (1 hour)**
- Create a ConfigMap for non-sensitive `account-service` settings, reference it as environment variables
- Create a Secret for the PostgreSQL password, reference it as an environment variable
- Update the ConfigMap and restart the Deployment to apply changes

---

### Section 9.4 — Health Probes and Rolling Updates
**Time: 1.5 Hours | Difficulty: Intermediate**

- Readiness vs liveness probes
- Rolling updates and rollback with `kubectl rollout`

**Real-World Scenario:** A bad deployment of `account-service` should be rolled back instantly without manual intervention.

**Hands-On Lab 4: Probes and a Rollout (1 hour)**
- Add readiness/liveness probes pointing at the Spring Boot health endpoint
- Update the image to a new version, watch the rollout, then deploy a broken version and roll it back

**Overview Only (no lab):**
- Namespaces for organizing resources
- Persistent Volumes/Claims for stateful workloads
- Horizontal Pod Autoscaler (HPA)

---

### Day 9 Capstone Activity — FinEdge on Kubernetes (40 min)
**Difficulty: Intermediate**

Teams deploy `account-service`, `payment-service`, and `notification-service` to the cluster with Deployments and Services, a ConfigMap and Secret, and readiness/liveness probes — then demo a rolling update and rollback.

---

## Day 9 Summary
- Kubernetes architecture and core building blocks
- Deployments, ReplicaSets, and self-healing
- Services and DNS-based discovery
- ConfigMaps, Secrets, probes, and rolling updates

## Common Gotchas — Day 9
- Creating bare Pods instead of Deployments — no self-healing
- Missing readiness probes — traffic routed to Pods that aren't ready
- Storing secrets in plain ConfigMaps instead of Secrets

---
---

# DAY 10 — Capstone Project: FinEdge End-to-End
**Total Duration: 8 Hours**

## Learning Objectives
By end of Day 10, participants will be able to:
- Integrate Java 21, Spring Boot, persistence, microservices, Docker, and Kubernetes into one working system
- Demonstrate a complete user journey through the FinEdge platform
- Present and explain their architecture to peers

---

## Required End-to-End User Journey
1. Create a customer and an account (`account-service`)
2. Make a payment that debits the account (`payment-service` → `account-service`)
3. Trigger a notification on successful payment (`notification-service`)
4. View the account's transaction history via the API
5. Demonstrate graceful behavior when a dependency is briefly unavailable (Day 6 resilience pattern)

**Stretch Goals (if time allows):** a Grafana panel showing live payment success rate, or a basic loan-application endpoint.

---

### Block 1 — Service Review and Integration
**Time: 1.5 Hours | Difficulty: Intermediate**

Teams pull together their best implementations of `account-service`, `payment-service`, and `notification-service`, resolve inconsistencies, and agree on the final REST contract before wiring services together.

**Checkpoint:** Each service builds, starts, and responds to a health check.

---

### Block 2 — Containerizing the Stack
**Time: 1.5 Hours | Difficulty: Intermediate**

Finalize multi-stage Dockerfiles and a `docker-compose.yml` covering all services plus PostgreSQL and MongoDB. Run the end-to-end journey manually via Postman/Bruno.

**Checkpoint:** The full user journey works end-to-end through Docker Compose.

---

### Block 3 — Deploying to Kubernetes
**Time: 1.5 Hours | Difficulty: Intermediate**

Write Deployment/Service manifests, set up ConfigMaps and Secrets, add readiness/liveness probes, and verify the journey works against the cluster.

**Checkpoint:** The full user journey works end-to-end against Kubernetes, not just Compose.

---

### Block 4 — Resilience Check and Demo Prep
**Time: 1 Hour | Difficulty: Intermediate**

Verify the resilience pattern actually triggers when `account-service` is stopped. Prepare a short architecture diagram and rehearse the demo.

**Checkpoint:** Team can demo the full journey live, including the failure-recovery scenario, in under 8 minutes.

---

## Part 2 — Demos and Wrap-Up
**Time: 1.5 Hours**

### Team Demos (1 Hour)
Each team presents (8 min): architecture overview, live demo of the user journey, live demo of the resilience scenario, and one design decision they're proud of.

### Group Review and Next Steps (30 min)
Compare approaches across teams, discuss trade-offs observed, and a brief look at what this capstone deliberately simplified (security depth, full observability, CI/CD) and where to go next.

---

## Day 10 Summary
- Full integration of the entire program into one working FinEdge slice
- Hands-on experience integrating independently-built services
- A live demo proving the system works end-to-end, including under a dependency failure

## Common Gotchas — Day 10
- Underestimating integration time — services that work alone often reveal contract mismatches once wired together
- Skipping the resilience demo because "it probably works"
- Not rehearsing the demo

---
---

# Program Summary

## Labs and Activities by Day

| Day | Topic | Labs | Capstone/Activity |
|-----|-------|------|--------------------|
| Day 1 | Java 21 — Core Language | 5 labs | FinEdge Domain Model Build |
| Day 2 | Java 21 — Functional & Concurrency | 4 labs | FinEdge Daily Report |
| Day 3 | Spring Boot Fundamentals | 4 labs | Complete account-service |
| Day 4 | Spring Data JPA | 5 labs | Production-Ready Ledger Persistence |
| Day 5 | Spring Data MongoDB | 4 labs | Complete notification-service |
| Day 6 | Microservices — Foundations | 4 labs | Resilient Payment Flow |
| Day 7 | Microservices — Communication & Observability | 4 labs | Event-Driven FinEdge Slice |
| Day 8 | Docker | 4 labs | Full FinEdge Local Stack |
| Day 9 | Kubernetes | 4 labs | FinEdge on Kubernetes |
| Day 10 | Capstone Project | 4 build blocks | End-to-End FinEdge Demo |
| **Total** | | **42 labs** | **10 capstones/activities** |

---

## Prerequisites for Participants
- Basic programming knowledge (any object-oriented language)
- Laptop with admin access for installations
- GitHub account (free)
- Comfort with using a terminal/command line

## Tools to Install Before Day 1
- JDK 21, IntelliJ IDEA, Maven, Git
- PostgreSQL and MongoDB (or run via Docker from Day 8 onward)
- Docker Desktop
- `kubectl` and Minikube or Kind
- Postman or Bruno

---

*End of Table of Contents*
