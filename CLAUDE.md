# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

E-Registry is a hospital internship registry system for HUJB (Hospital Universitário Júlio Bandeira). It tracks intern check-ins/check-outs across hospital sectors with preceptor approval workflows, QR code verification, and real-time terminal displays. All timestamps use `America/Sao_Paulo` timezone.

## Repository Structure

This is a multi-project workspace with four components that share a single backend API:

| Directory | Description | Tech |
|-----------|-------------|------|
| `backend-latest/` | REST API + Go report sidecar | Spring Boot 3.4.5 / Java 21 / Maven |
| `administrator/` | Admin/intern desktop app | Flutter (SDK ^3.8.0) / Provider / Dio |
| `registry_desktop/` | Registry check-in/out desktop app | Flutter (SDK >=3.2.0) / Provider / Dio |
| `validator/e-registry-validator/` | Preceptor validation desktop app | Flutter (SDK ^3.8.0) / Provider / Dio / WebSocket |

## Build & Run Commands

### Backend (`backend-latest/`)

```bash
mvn clean package -DskipTests      # Build without tests
mvn clean package                   # Build with tests
mvn test                            # Run all tests
mvn test -Dtest=MyTestClass         # Run single test class
mvn test -Dtest=MyTestClass#myMethod # Run single test method
mvn spotbugs:check                  # Security analysis (SpotBugs + FindSecBugs)
mvn test jacoco:report              # Code coverage → target/site/jacoco/
java -jar target/app.jar            # Run the app (port 7105)
```

### Flutter Apps (each directory)

```bash
flutter pub get                     # Install dependencies
flutter run -d windows              # Run on Windows desktop
flutter build windows               # Build Windows release
flutter test                        # Run tests
flutter analyze                     # Static analysis
```

### Docker (all-in-one image: PostgreSQL + PostGIS + Redis + Nginx + API)

```bash
docker build -f Dockerfile.unified -t eregistry-api:latest .
docker run -d -p 80:80 eregistry-api:latest --http --db-auto-seed   # Dev with test data
docker run -d -p 443:443 eregistry-api:latest --https-self-signed --db-auto  # Homolog
```

Flags: `--http` | `--https-self-signed` | `--https` / `--db-auto` | `--db-auto-seed` | `--db-external`

## Backend Architecture

See `backend-latest/CLAUDE.md` for full details. Key points:

**Package:** `com.hujb.eregistry.api` — Layered: Controllers → Services → Repositories → Entities

**Spring Data JDBC (not JPA):** No lazy loading, no entity manager. Entities are immutable `final` classes with `@PersistenceCreator`. `JdbcConfig` provides camelCase → snake_case naming and PostGIS type converters.

**Redis-First Registry Lifecycle:** Registries live in Redis until confirmed:
1. Open → Redis only
2. Close → update in Redis
3. Add description → update in Redis
4. Confirm → first INSERT to PostgreSQL

This is critical because `Persistable<String>` with pre-generated ULIDs would otherwise trigger UPDATE instead of INSERT.

**Authentication:** JWT with RSA256 (NimbusJWT), BCrypt (strength 14), Redis-backed sessions, `@PreAuthorize` method-level security. Roles: INTERN, PRECEPTOR, ADMIN, STUDENT.

**Go Report Sidecar** (`report-service/`): Port 7892, generates PDFs via gofpdf. Spring Boot calls it at `report.service.url`.

**Real-Time:** SSE via `LiveService` for registry events; WebSocket for terminal communication.

**Database:** PostgreSQL 16 + PostGIS. Flyway migrations V1-V11 in `src/main/resources/db/migration/`. CPF fields are AES-encrypted with SHA256-indexed lookup.

**Testing:** JUnit 5 + Mockito + AssertJ + REST Assured. TestContainers for PostgreSQL/Redis integration tests. Files must match `**/*Test.java` or `**/*Tests.java`.

## Flutter App Architecture

All three Flutter apps follow the same patterns:
- **State Management:** Provider
- **HTTP Client:** Dio (all apps hit the backend API at `/api` on port 7105)
- **Auth:** JWT tokens stored via `shared_preferences`
- **Platform:** Windows desktop (all use `flutter_acrylic` or `window_manager` for native window styling)

**administrator/** — Admin panel for managing users, sectors, terminals, courses. Uses SSE (`flutter_client_sse`) for real-time updates, `data_table_2` for tabular data, CPF validation.

**registry_desktop/** — Minimal check-in/check-out interface. Login → Panel → Confirm → Dashboard flow.

**validator/e-registry-validator/** — Preceptor app for reviewing/approving registries. Uses WebSocket (`web_socket_channel`) for real-time notifications, `desktop_notifications` for system alerts.

## Local Development Prerequisites

- **Java 21**, Maven 3.9+
- **PostgreSQL 16** with PostGIS (localhost:5432, db: `db`, user: `postgres`, password: `123`)
- **Redis 7** (localhost:6379)
- **RSA key pair** at `backend-latest/src/main/resources/keys/` (`private_key_pkcs8.pem`, `public_key.pem`)
- **Flutter SDK** 3.8.0+ (for administrator and validator) or 3.2.0+ (for registry_desktop)
- Alternatively: run `docker run -d -p 80:80 eregistry-api:latest --http --db-auto-seed` for a self-contained backend

## Seed Data (Docker `--db-auto-seed`)

Default password for all seed users: `Test@123`
- Admins: CPF `11111111101` to `11111111110`
- Interns: CPF `22222222201` to `22222222215`
- Preceptors: CPF `33333333301` to `33333333310`

## Configuration

Backend config: `backend-latest/src/main/resources/application.properties`. Key settings: server port 7105, base URL `/api`, QR code TTL 10 min, shift windows (morning 7-8, afternoon 13-14, evening 19-20), IP subnet whitelist, Prometheus metrics on `/actuator`. Spring properties can be overridden via environment variables (e.g., `SPRING_DATASOURCE_URL`).
