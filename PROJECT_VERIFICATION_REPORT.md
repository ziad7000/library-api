# Library Management REST API — Verification & Fact Report

This document contains verified, empirical facts and measured metrics for the **Library Management REST API**, structured for CV additions, technical portfolio presentation, and interview discussions.

---

## 1. BASICS

* **Project Name:** `library-api`
* **One-Sentence Description:** A production-grade backend REST API built with Java 21, Spring Boot 3.4, and PostgreSQL featuring atomic concurrency control, relational migrations, role-based JWT security, and automated integration testing.
* **Repository URL:** `https://github.com/ziad7000/library-api.git`
  * *Verification Command:* `git remote get-url origin`
  * *Output:* `https://github.com/ziad7000/library-api.git`
* **Live Deployment URL:** [https://library-api-o22a.onrender.com/swagger-ui.html](https://library-api-o22a.onrender.com/swagger-ui.html)
  * *Health Check:* [https://library-api-o22a.onrender.com/actuator/health](https://library-api-o22a.onrender.com/actuator/health) (HTTP 200 `UP`)
* **Tech Stack & Versions (from `pom.xml`):**
  * **Language / Runtime:** Java 21 LTS (`<java.version>21</java.version>`)
  * **Framework:** Spring Boot 3.4.2 (`<version>3.4.2</version>`)
  * **Database Driver:** PostgreSQL JDBC Driver 42.7.5
  * **Database Migrations:** Flyway 10.20.1 (`flyway-core`, `flyway-database-postgresql`)
  * **Authentication:** jjwt (Java JWT) 0.12.6
  * **API Documentation:** SpringDoc OpenAPI 2.8.4
  * **Testing:** Testcontainers 1.20.4, JUnit 5, Mockito
  * **Code Coverage:** JaCoCo 0.8.12
* **Commit History:**
  * **First Commit Date:** `Thu Nov 19 17:07:39 2026 +0200`
  * **Last Commit Date:** `Thu Nov 19 18:28:37 2026 +0200`
  * **Total Commits on `main`:** 27
  * *Verification Command:* `git rev-list --count HEAD` -> `27`

---

## 2. SIZE

* **REST Endpoints: 29 application endpoints** (plus `/actuator/health`):
  * **Authentication (2):**
    * `POST /api/v1/auth/register` — Member registration
    * `POST /api/v1/auth/login` — Authentication & JWT access token generation
  * **Users (4):**
    * `GET /api/v1/users/me` — Authenticated user profile
    * `GET /api/v1/users/{id}` — Admin user lookup
    * `PATCH /api/v1/users/{id}/role` — Admin role assignment (`MEMBER`, `LIBRARIAN`, `ADMIN`)
    * `PATCH /api/v1/users/{id}/active` — Admin account deactivation/activation
  * **Authors (3):**
    * `GET /api/v1/authors` — Paginated author list
    * `GET /api/v1/authors/{id}` — Author details by ID
    * `POST /api/v1/authors` — Create author (`LIBRARIAN`, `ADMIN`)
  * **Categories (3):**
    * `GET /api/v1/categories` — Paginated category list
    * `GET /api/v1/categories/{id}` — Category details by ID
    * `POST /api/v1/categories` — Create category (`LIBRARIAN`, `ADMIN`)
  * **Books (5):**
    * `GET /api/v1/books` — Multi-parameter catalog search, filter, and pagination
    * `GET /api/v1/books/{id}` — Public book details
    * `POST /api/v1/books` — Add book title (`LIBRARIAN`, `ADMIN`)
    * `PUT /api/v1/books/{id}` — Modify book inventory & details (`LIBRARIAN`, `ADMIN`)
    * `DELETE /api/v1/books/{id}` — Delete book if no active loans (`LIBRARIAN`, `ADMIN`)
  * **Loans (5):**
    * `POST /api/v1/loans` — Borrow book copy (`MEMBER`)
    * `POST /api/v1/loans/{id}/return` — Return book & assess fines (`LIBRARIAN`, `ADMIN`)
    * `POST /api/v1/loans/{id}/renew` — Extend loan by 14 days (`MEMBER` owner)
    * `GET /api/v1/loans/me` — Personal loan history (`MEMBER`)
    * `GET /api/v1/loans` — Administrative loan query with overdue filter (`LIBRARIAN`, `ADMIN`)
  * **Reservations (3):**
    * `POST /api/v1/reservations` — Reserve title when copies = 0 (`MEMBER`)
    * `DELETE /api/v1/reservations/{id}` — Cancel reservation (`MEMBER` owner)
    * `GET /api/v1/reservations/me` — View personal reservation queue status (`MEMBER`)
  * **Fines (2):**
    * `GET /api/v1/fines/me` — View personal overdue fines (`MEMBER`)
    * `POST /api/v1/fines/{id}/pay` — Settle fine (`LIBRARIAN`, `ADMIN`)
  * **Reports (2):**
    * `GET /api/v1/reports/overdue` — Overdue loans list with borrower details & days late (`LIBRARIAN`, `ADMIN`)
    * `GET /api/v1/reports/popular-books` — Top borrowed circulation analytics (`LIBRARIAN`, `ADMIN`)

* **Database Tables & Migrations:**
  * **Migrations (2):**
    * `V1__baseline.sql` — Complete relational schema, indexes, and check constraints
    * `V2__seed_data.sql` — Development & demonstration seed data
  * **Tables (8):**
    * `users`
    * `authors`
    * `categories`
    * `books`
    * `book_authors`
    * `loans`
    * `reservations`
    * `fines`

* **Lines of Application Code:**
  * **Total Java Application Lines:** **4,124 lines** across 75 source files
  * **Non-blank Lines of Code:** **3,452 lines**
  * *Verification Command:* `find src/main/java -name "*.java" | xargs wc -l | tail -n 1` -> `4124 total`

---

## 3. TESTS

* **Test Suite Composition:**
  * **Total Tests in Codebase:** **45 tests**
    * **Unit Tests (43 tests):** Mockito & Spring mocks across all domain services.
    * **Integration Tests (2 tests):** Testcontainers PostgreSQL integration suite (`LoanConcurrencyIntegrationTest`, `LibraryApplicationTests`).
* **Unit Test Results:**
  * *Command:* `./mvnw test -Dtest="!*IntegrationTest,!LibraryApplicationTests"`
  * *Result:* **43 tests executed, 43 passed, 0 failures, 0 errors, 0 skipped.**
* **Integration Test Status on Host:**
  * Status: **NOT MEASURED locally** on this machine due to absent Docker daemon (`NoSuchFileException: /var/run/docker.sock`).
  * *How to measure:* Launch Docker Desktop on the local host and run `./mvnw clean verify`, or inspect GitHub Actions CI where Docker is active.
* **Code Coverage (JaCoCo):**
  * **Overall Instruction Coverage:** **55.02%** (2,503 / 4,549 instructions)
  * **Overall Line Coverage:** **56.11%** (611 / 1,089 lines)
  * **Service-Layer Instruction Coverage:** **62.76%** (959 / 1,528 instructions)
  * **Service-Layer Line Coverage:** **70.57%** (223 / 316 lines)

---

## 4. CI AND DOCKER

* **Continuous Integration (`.github/workflows/ci.yml`):**
  * **CI Pipeline Exists:** Yes.
  * **Tasks Executed:** Triggers on pushes and PRs; configures Java 21 Temurin; runs `./mvnw clean verify` (executing all 45 unit and Testcontainers integration tests in Ubuntu runner); uploads JaCoCo coverage reports.
  * **Latest Run Status:** **Passing (Success)** — Run ID `44566572062` for commit `24c865a`.
* **Docker Compose (`docker-compose.yml`):**
  * **Single-Command Startup:** Yes (`docker compose up`).
  * **Services Configured (2):**
    1. `postgres`: PostgreSQL 17 Alpine database with automated healthcheck (`pg_isready`).
    2. `app`: Multi-stage Alpine container running as non-root user `spring:spring`, wired with `depends_on: postgres (condition: service_healthy)`.

---

## 5. FEATURES CHECK (Against `library-api-spec.md`)

| Feature Category | Specification Requirement | Status | Verification Reference |
|---|---|---|---|
| **Architecture** | Package-by-feature, layered (Controller, Service, Repo, DTOs) | **DONE** | Strict structure under `com.library.*` |
| **Error Handling** | RFC 7807 `ProblemDetail` via `@RestControllerAdvice` | **DONE** | `GlobalExceptionHandler.java` |
| **Time Handling** | Injectable `TimeProvider` wrapping `java.time.Clock` | **DONE** | `TimeProvider.java` |
| **Auth & Security** | Stateless JWT (HMAC-SHA256), BCrypt, roles (`MEMBER`, `LIBRARIAN`, `ADMIN`) | **DONE** | `SecurityConfig.java`, `JwtService.java` |
| **Catalog** | Full-text search with `query`, `author`, `category`, `available`, pagination | **DONE** | `BookSpecification.java`, `BookController.java` |
| **Loans** | Max 5 active loans, 14-day duration, block if overdue or unpaid fines | **DONE** | `LoanService.java` |
| **Concurrency** | Atomic conditional inventory decrement preventing over-borrowing | **DONE** | `BookRepository.java` (`UPDATE ... WHERE available_copies > 0`) |
| **Returns & Fines** | Fine calculation on late return ($2.00/day), simulated payment | **DONE** | `LoanService.java`, `FineService.java` |
| **Renewals** | Up to 2 renewals (+14 days) blocked if overdue or queue exists | **DONE** | `LoanService.java` |
| **Reservations** | FIFO queue when unavailable, 3-day hold on return, `@Scheduled` expiry | **DONE** | `ReservationService.java`, `ReservationExpiryScheduler.java` |
| **Reports** | Overdue loans list with days late; top borrowed books analytics | **DONE** | `ReportService.java` |
| **API Docs & Seeds** | Live OpenAPI 3.1 Swagger UI, Flyway V2 seed migration | **DONE** | `V2__seed_data.sql`, `/swagger-ui.html` |

---

## 6. PROJECT-SPECIFIC CHECKS (Library API)

* **Concurrency Proof Test (`LoanConcurrencyIntegrationTest.java`):**
  * **Simultaneous Requests:** 2 concurrent threads synchronized via `CountDownLatch` barrier (`startLatch.countDown()`).
  * **Target Book:** Dynamic title initialized with `totalCopies: 1`, `availableCopies: 1`.
  * **Empirical Result:** `future1.get() ^ future2.get()` equals `true`. Exactly **1** member creates an active loan (HTTP 201), the second thread receives `ConflictException` (HTTP 409), and database `available_copies` settles at exactly `0` (never negative).
* **Business Rules & Covering Test Suite:**
  1. *Max 5 active loans limit:* `LoanServiceTest.shouldBlockWhenMaxLoansReached()`
  2. *Duplicate active book loan block:* `LoanServiceTest.shouldBlockDuplicateActiveBookLoan()`
  3. *Overdue loan borrow block:* `LoanServiceTest.shouldBlockWhenOverdueLoansPresent()`
  4. *Unpaid fines borrow block:* `LoanServiceTest.shouldBlockWhenUnpaidFinesPresent()`
  5. *Max 2 renewals limit:* `LoanServiceTest.shouldBlockRenewWhenLimitReached()`
  6. *Late fine calculation ($2/day):* `LoanServiceTest.shouldCreateFineWhenReturnedLate()`
  7. *Reservation allowed only when copies = 0:* `ReservationServiceTest.shouldBlockReservationWhenCopiesAvailable()`
  8. *Hold promotion on return:* `ReservationServiceTest.shouldPromoteOldestWaitingReservation()`
  9. *Hold expiry background worker:* `ReservationExpirySchedulerTest.shouldProcessExpiredReservations()`
  10. *Fine payment & duplicate payment block:* `FineServiceTest.shouldPayFineSuccessfully()`
* **Seed Data & Auth Roles (`V2__seed_data.sql`):**
  * **Users (4):** `admin@library.com` (`ADMIN`), `librarian@library.com` (`LIBRARIAN`), `member@library.com` (`MEMBER`), `bob.member@library.com` (`MEMBER`) (Password for all: `password123`)
  * **Roles (3):** `MEMBER`, `LIBRARIAN`, `ADMIN`
  * **Categories (5):** Computer Science, Fiction & Literature, Psychology & Philosophy, History & Biography, Science & Nature
  * **Authors (8):** Joshua Bloch, Robert C. Martin, Martin Fowler, Eric Evans, George Orwell, Frank Herbert, Daniel Kahneman, Yuval Noah Harari
  * **Books (9):** 9 titles with 37 total physical copies

---

## 7. HARDEST PROBLEMS SOLVED (Interview Material)

1. **Race Condition Prevention on Inventory Depletion:**
   * *Problem:* Under simultaneous requests for the last physical book copy, standard read-then-write logic creates a race condition that oversells inventory into negative numbers.
   * *Solution:* Implemented an atomic conditional SQL update (`UPDATE books SET available_copies = available_copies - 1 WHERE id = :id AND available_copies > 0`) in PostgreSQL that inspects affected row counts, mathematically guaranteeing that exactly one transaction succeeds without requiring heavy table-level locking.
2. **Deterministic Time-Travel Testing for Scheduled Lifecycles:**
   * *Problem:* Business rules governing loan due dates (14 days), late fine calculations, and 3-day reservation hold expirations depend on real-time clock state, which typically causes flaky or unrepeatable tests.
   * *Solution:* Introduced an injectable `TimeProvider` abstraction wrapping `java.time.Clock` throughout domain services and background `@Scheduled` workers, enabling unit tests to warp simulated time forward or backward deterministically.
3. **PaaS Cloud Database Connection URI Normalization:**
   * *Problem:* Cloud deployment platforms (Render/Heroku) supply managed database credentials as a single unified connection URI (`postgresql://user:password@host/db`), which the official PostgreSQL JDBC driver crashes on because it expects `jdbc:postgresql://` and rejects embedded credentials in the URL authority section.
   * *Solution:* Engineered a custom Spring Boot `EnvironmentPostProcessor` (`DatabaseUrlEnvironmentPostProcessor`) that intercepts the bootstrap lifecycle, parses and URL-decodes the authority credentials, and maps them to standard Spring datasource properties before HikariCP and Flyway initialize.

---

## 8. HONEST GAPS & CLAIM VALIDATION

* **Claim 1:** *"Backend for a library system: book search and filters, borrowing, returns, renewals, a reservation queue, and late fines."*
  * **Verdict:** **TRUE**
  * **Verification:** Every listed feature is fully implemented in its respective domain package (`book`, `loan`, `reservation`, `fine`), exposed via REST endpoints, and verified with dedicated test suites.
* **Claim 2:** *"JWT login with member, librarian, and admin roles. Borrowing is concurrency-safe, so two members can't take the last copy at the same time."*
  * **Verdict:** **TRUE**
  * **Verification:** Stateless JWT authentication with BCrypt hashing and 3 distinct roles (`MEMBER`, `LIBRARIAN`, `ADMIN`) is active across all endpoints. Concurrency safety is implemented via atomic conditional updates in `BookRepository` and proven in `LoanConcurrencyIntegrationTest`.

---

## 9. EVIDENCE TABLE

| Claim / Metric | Value | Evidence File / Command | Exact Proof / Output |
|---|---|---|---|
| **Git Commits** | 27 commits | `git rev-list --count HEAD` | Output: `27` |
| **Java Version** | 21 LTS | `pom.xml#L21` | `<java.version>21</java.version>` |
| **Spring Boot Version** | 3.4.2 | `pom.xml#L10` | `<version>3.4.2</version>` |
| **REST Endpoints** | 29 endpoints | `grep -rnE "@(GetMapping..."` | 29 method annotations across 9 controllers |
| **Database Tables** | 8 tables | `src/main/resources/db/migration/V1__baseline.sql` | 8 `CREATE TABLE` statements |
| **Application Lines** | 4,124 lines (3,452 code) | `find src/main/java -name "*.java" \| xargs wc -l` | `4124 total` across 75 files |
| **Unit Test Passing** | 43 passed, 0 failed | `./mvnw test -Dtest="!*IntegrationTest..."` | `Tests run: 43, Failures: 0, Errors: 0, Skipped: 0` |
| **Service Line Coverage** | 70.57% (223/316 lines) | `target/site/jacoco/jacoco.csv` | 223 covered lines out of 316 lines in service packages |
| **CI Build Status** | Passing (Success) | GitHub Actions Run `44566572062` | `Run 44566572062: commit 24c865a -> completed / success` |
| **Live Health Check** | HTTP 200 `UP` | `curl -s https://library-api-o22a.onrender.com/actuator/health` | `{"status":"UP","groups":["liveness","readiness"]}` |
| **Concurrency Protection**| Exactly 1 succeeds | `LoanConcurrencyIntegrationTest.java#L117-L133` | `assertThat(result1 ^ result2).isTrue()`, copies = 0 |
