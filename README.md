# OKRs Backend

REST backend for managing **OKRs (Objectives and Key Results)**: create objectives, attach up to five measurable key results to each, and search/filter them with pagination. Built with Spring Boot 2.7 as a multi-module Maven project.

## Features

- **Objectives**: CRUD with type, content, reason, status and deadline. Status starts as `NOT_STARTED` (`IN_PROGRESS`, `DONE`, `UNKNOWN` also exist).
- **Key results**: CRUD per objective with target, current achievement, unit (`MONEY`, `PERCENT`, `NUMBER`, `BINARY`), status and deadline.
- **Business rules**
  - An objective can have at most **5 key results**.
  - Deadlines must be in the future; a key result's deadline cannot exceed its objective's deadline.
  - Objective/key-result `content` must be unique.
  - Deleting an objective also deletes its key results.
- **One-shot creation**: `POST /api/v1/okrs` creates an objective and its key results in a single transaction.
- **Filtering, paging and sorting**: dynamic JPA `Specification` filters (`LIKE` on text fields, status, created-at range), `pageNum`/`pageSize`/`sorts` parameters.
- **Caching**: Spring Cache annotations (`@Cacheable`, `@CachePut`, `@CacheEvict`) on get/update/delete.
- **Concurrency**: `PESSIMISTIC_READ` lock on `findById` in both repositories.
- **i18n error messages** (English and Vietnamese) and a global `@RestControllerAdvice` for consistent error responses.
- **Schema migrations** with Liquibase.

## Tech stack

| Area | Technology |
|---|---|
| Language | Java 11 |
| Framework | Spring Boot 2.7.3 (Web, Data JPA, Validation) |
| Database | MySQL (`mysql-connector-java`, version managed by Boot) |
| Migrations | Liquibase (version managed by Boot) |
| Mapping | ModelMapper 3.1.0 |
| Utilities | Lombok, Apache Commons Lang3, Commons Collections 4.4 |
| Build | Maven (wrapper included), multi-module |

## Architecture

The project is split so that HTTP concerns, business logic and error handling can evolve independently.

```
okrs/
├── api/               # Runnable Spring Boot app: controllers, application.properties
├── core-business/     # Entities, repositories, services, DTOs, Liquibase changelogs
└── core-exception/    # Shared exception types, @RestControllerAdvice, message helper
```

```mermaid
graph TD
    api["api<br/>(controllers, main class)"] --> cb["core-business<br/>(services, JPA, DTOs, migrations)"]
    cb --> ce["core-exception<br/>(exceptions, advice, i18n)"]
```

- **api** is a thin web layer: three controllers (`ObjectiveController`, `KeyResultController`, `OkrsController`) that delegate to service interfaces. It is the only module packaged as an executable app.
- **core-business** holds the domain: `Objective` / `KeyResult` entities, Spring Data repositories, service interfaces and implementations, request/response DTOs, criteria classes that build JPA specifications, and the Liquibase changelogs. It is wired through an `@EnableCoreBusiness` annotation and `OkrsConfiguration`, which declares the service beans explicitly.
- **core-exception** is a reusable error-handling library: `BadRequestException`, `NotFoundException`, `ConflictException`, `InternalServerException`, a global advice mapping them to HTTP responses, and a `MessageHelper` for localized messages. It is enabled via `@EnableCoreException`.

Dependencies point one way (`api` -> `core-business` -> `core-exception`), so the error-handling module has no knowledge of the domain.

## API overview

Default port: `8081`. CORS is open (`@CrossOrigin("*")`).

| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/objectives` | Create an objective |
| GET | `/api/v1/objectives` | List/filter objectives (paged) |
| GET | `/api/v1/objectives/{id}` | Get an objective (with key results) |
| PUT | `/api/v1/objectives/{id}` | Update an objective |
| DELETE | `/api/v1/objectives/{id}` | Delete an objective and its key results |
| POST | `/api/v1/objective/{objectiveId}/key-results` | Create a key result |
| GET | `/api/v1/objective/key-results` | List/filter key results (paged) |
| GET | `/api/v1/objective/{objectiveId}/key-results/{id}` | Get a key result |
| PUT | `/api/v1/objective/{objectiveId}/key-results/{id}` | Update a key result |
| DELETE | `/api/v1/objective/{objectiveId}/key-results/{id}` | Delete a key result |
| POST | `/api/v1/okrs` | Create an objective with its key results in one request |

Query parameters for list endpoints: `pageNum` (default 1), `pageSize` (default 10), `sorts`, `status`, `content`, `startTime`/`endTime` (compared against `createdAt`); objectives also accept `type` and `reason`; key results also accept `target` and `currentAchievement`.

## Getting started

**Prerequisites:** JDK 11+, MySQL, (Maven is optional; the wrapper is included).

1. Create the database:
   ```sql
   CREATE DATABASE okrs;
   ```
2. Configure the datasource in `api/src/main/resources/application.properties` (`spring.datasource.url`, `username`, `password`). Liquibase creates the `objective` and `key_result` tables on startup.
3. Build and run:
   ```bash
   ./mvnw clean install
   ./mvnw -pl api spring-boot:run
   ```
4. The API is available at `http://localhost:8081`.

## Team and my role

Team project (the base package is `org.aibles.okrs`). The repository has 25 commits, 24 of them by me (Nguyen Song Toan); the first is the initial project commit by a teammate. My commits (Aug-Oct 2022) cover:

- Creating all three modules: `core-exception`, `core-business`, and `api`.
- Domain model, Liquibase migrations, repositories, services and the REST controllers.
- Follow-up work: date/deadline validation, i18n error messages and localization fixes, CORS fix, key-result filter logic and cache eviction on delete, an enum `contains` helper for status filtering, pessimistic locking, API path fixes, and refactoring.
- Work was done on feature branches (`feature/core-business`, `feature/api`, `feature/fix-*`, ...) merged into `develop` via GitLab merge requests.

## Possible improvements

- **Tests**: there are no unit or integration tests yet; add service tests and Testcontainers-based repository tests.
- **Configuration and secrets**: database credentials are hard-coded in `application.properties`; move them to environment variables or profiles.
- **Security**: no authentication/authorization, and CORS allows all origins.
- **Enum persistence**: `Status` and `Unit` entity fields have no `@Enumerated`, so JPA defaults to ordinal storage; use `EnumType.STRING` explicitly.
- **Validation details**: content uniqueness is checked globally (not per objective); the `objectiveId` path variable on key-result create is not cross-checked against the request body.
- **Data model**: `current_achievement` is `varchar` in the migration but `Long` in the entity; add DB-level uniqueness/indexes.
- **Caching**: uses the default in-memory cache; plug in a real provider (Caffeine/Redis) with TTLs.
- **Ops**: add Dockerfile/docker-compose for MySQL, Actuator health checks, OpenAPI/Swagger docs, CI pipeline.
