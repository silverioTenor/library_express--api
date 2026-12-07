# Library Express

Library Express is a framework-free library management API built with Java 21. It manages books, customers, and loans using an embedded HTTP server, direct JDBC persistence, PostgreSQL, and a cleanly separated Maven multi-module architecture.

The project is an incremental learning and engineering environment focused on software architecture, concurrency, persistence, testing, and production deployment. It intentionally avoids Spring and other application frameworks.

## Features

- Register books manually or through Google Books metadata lookup
- Search and paginate books
- Create and search customers
- Update customer email addresses
- Create, return, search, and close loans
- Validate ISBNs and loan periods
- Prevent duplicate ISBN and email records
- Return structured errors with trace identifiers
- Enforce idempotent and concurrency-safe loan transitions
- Authenticate internal users with session-bound ES256 access, refresh, and activation tokens
- Enforce role permissions, account activation, lockout, and administrator unlock
- Serve Swagger UI and an OpenAPI contract

## Architecture

```text
infrastructure -> application -> domain
```

| Module | Responsibility |
|---|---|
| `domain` | Entities, value objects, business rules, validators, repository and gateway ports |
| `application` | Use-case orchestration, DTOs, and entity/DTO mappers |
| `infrastructure` | HTTP server, routing, JDBC repositories, transactions, external gateways, configuration |
| `coverage-report` | Aggregate JaCoCo coverage report |

The project follows Clean Architecture and a ports-and-adapters style:

- Domain logic does not depend on frameworks or persistence.
- Application use cases depend only on domain contracts.
- Infrastructure implements repository, gateway, transaction, and logging ports.
- `AppContext` is the explicit composition root.

See [Project Overview](docs/PROJECT_OVERVIEW.md) for the full architecture and design details.

## Technology Stack

- Java 21
- Maven multi-module build
- PostgreSQL 17
- Pure JDBC
- HikariCP
- Flyway
- JDK embedded HTTP server
- Jackson
- MapStruct
- JUnit 5
- Mockito
- Testcontainers
- JaCoCo
- SLF4J and Logback
- Swagger/OpenAPI
- Docker and Docker Compose
- GitHub Actions
- AWS ECS/ECR and Neon PostgreSQL

## REST API

Base URL:

```text
http://localhost:3000
```

| Resource | Method | Endpoint | Purpose |
|---|---|---|---|
| Books | `POST` | `/books` | Register a book |
| Books | `GET` | `/books/{isbn}` | Find a book |
| Books | `GET` | `/books` | Search paginated books |
| Customers | `POST` | `/customers` | Create a customer |
| Customers | `GET` | `/customers` | Search paginated customers |
| Customers | `PATCH` | `/customers/{id}/update-email` | Update an email |
| Loans | `POST` | `/loans` | Create a loan |
| Loans | `GET` | `/loans` | Search paginated loans |
| Loans | `POST` | `/loans/{loanId}/returns` | Return a loan |
| Loans | `PATCH` | `/loans/{loanId}/close-overdue` | Close an overdue loan |
| Authentication | `POST` | `/auth/login` | Sign in with email and password |
| Authentication | `POST` | `/auth/refresh` | Renew tokens for the existing session |
| Authentication | `POST` | `/auth/logout` | Revoke the current session |
| Authentication | `POST` | `/auth/activate` | Set the password for an invited account |
| Users | `POST` | `/users` | Create an internal user and issue an activation token |
| Users | `POST` | `/users/{id}/activation-token` | Reissue an activation token |
| Users | `POST` | `/users/{id}/unlock` | Unlock a blocked account |
| Setup | `POST` | `/setup/super-admin` | Create the first super administrator |

List endpoints accept zero-based `page` and `limit` parameters. API responses use structured JSON errors and include `X-Trace-Id`.

All book, customer, loan, and user-management requests require an access token in `Authorization: Bearer <access-token>`. Login, refresh, activation, documentation, and JWKS are public; first super-admin setup requires `X-Setup-Token`. Token-bearing responses use `Cache-Control: no-store`.

### Authentication and roles

Create the first super administrator exactly once through `POST /setup/super-admin`. The request must include the bootstrap secret in `X-Setup-Token`. In production, `AWS_SECRET_ID` identifies the AWS Secrets Manager JSON secret, and `AWS_SECRET_NAME` selects the field containing the bootstrap token (for example, `SA_TOKEN`). In local development, set `AWS_SECRET_ID` to the bootstrap token value; use a throwaway local value and never commit it. The bootstrap endpoint refuses the request after a super administrator exists.

An authorized administrator invites a colleague through `POST /users`; the account is created in `PENDING_ACTIVATION` and the response contains a single-use activation token valid for 12 hours by default. The invited person submits that token and a policy-compliant password (12–128 characters, excluding the password denylist) to `POST /auth/activate`. Tokens are never persisted. Reissuing an activation token revokes its predecessor.

| Role | User administration | Books | Customers | Loans |
|---|---|---|---|---|
| `SA` | Create/reissue/unlock `ADMIN` only | None | None | None |
| `ADMIN` | Create/reissue/unlock `SUPERVISOR` and `OPERATOR` | Read/write | Manage | Manage |
| `SUPERVISOR` | None | Read/write | Manage | Manage |
| `OPERATOR` | None | Read | Manage | Manage |

Access, refresh, and activation tokens are signed using ES256 and bound to persisted sessions. Access and refresh tokens last 60 minutes by default; an authentication session has a fixed 12-hour deadline that refresh never extends. Logging out revokes the session immediately. Four consecutive failed passwords lock an active account for 30 minutes; a fifth failure after the lock expires blocks the account. An authorized superior can unlock a blocked subordinate without changing its password. The sole super administrator has no self-service unlock or password-reset endpoint; see the [operations runbook](docs/OPERATIONS_RUNBOOK.md) for controlled manual recovery.

To run locally without a key, leave `JWT_SECRET` empty and use `APP_ENV=development` (the default) or `APP_ENV=test`; the application creates an ephemeral ES256 key pair. Tokens stop working when the process restarts. If you want to supply a generated key for one local launch:

```bash
JWT_SECRET="$(scripts/generate-jwt-secret.sh)" mvn exec:java
```

The command generates a fresh key for that process; restarting without saving and reusing the value invalidates existing tokens. The script prints one-line JSON with a private P-256 `current` JWK and `previous: null`. Keep this value private and do not commit it. Production requires `JWT_SECRET` to contain a keyset with the current private key and, during rotation, the previous public key. Use the [runbook](docs/OPERATIONS_RUNBOOK.md) to rotate keys without invalidating outstanding tokens. The activation audience is `library-express-activation` and its lifetime defaults to 720 minutes.

The supported owner and staff roles in v1 are for one library. Do not create accounts for external administrators until tenant isolation is implemented in v2.

- Swagger UI: `/docs`
- OpenAPI JSON: `/openapi.json`

## Configuration

Configuration is resolved in this order:

1. JVM system properties
2. Environment variables
3. Local `.env`
4. `application.properties`

```dotenv
API_PORT=4000
APP_ENV=development
DB_HOST=localhost
DB_PORT=5432
DB_NAME=dev_library_express
DB_USER=postgres
DB_PASSWORD=postgres
GOOGLE_BOOKS_API_KEY=
AWS_SECRET_ID=
AWS_SECRET_NAME=SA_TOKEN
JWT_SECRET=
```

Use `.env.example` as a starting point.

`APP_ENV` supports `prod`, `test`, and local values such as `development`. The `test` profile uses a fake Google Books gateway. `JWT_SECRET` is required outside `development` and `test`; it must be a JSON EC P-256 keyset with `current` (private JWK) and optional `previous` (public JWK). `AWS_SECRET_ID` is the production Secrets Manager secret identifier and `AWS_SECRET_NAME` is the JSON field containing the bootstrap token. In local development, `AWS_SECRET_ID` supplies the bootstrap token value directly.

Authentication tuning is configured in `infrastructure/src/main/resources/application.properties`:

| Property | Default | Purpose |
|---|---:|---|
| `jwt.issuer` | `library-express` | JWT issuer |
| `jwt.access-audience` | `library-express-api` | Access-token audience |
| `jwt.refresh-audience` | `library-express-auth` | Refresh-token audience |
| `jwt.activation-audience` | `library-express-activation` | Activation-token audience |
| `jwt.access-ttl-minutes` | `60` | Access-token lifetime |
| `jwt.refresh-ttl-minutes` | `60` | Refresh-token lifetime |
| `jwt.activation-ttl-minutes` | `720` | Activation-token lifetime |
| `argon2.memory-kib` | `19456` | Argon2id memory cost |
| `argon2.iterations` | `2` | Argon2id time cost |
| `argon2.parallelism` | `1` | Argon2id parallelism |
| `auth.hash.max-concurrency` | `2` | Maximum concurrent password hashes/verifications |
| `auth.hash.queue-timeout-ms` | `500` | Maximum wait for a hashing slot |

## Run Locally

### Prerequisites

- Java 21
- Maven 3.9+
- Docker and Docker Compose

### Docker Compose

```bash
docker compose up --build
```

Stop the application and remove local database data:

```bash
docker compose down -v
```

### Executable JAR

```bash
mvn clean package -DskipTests
java -jar infrastructure/target/infrastructure-<version>.jar
```

### Maven

```bash
mvn exec:java
```

The application entrypoint is in the `infrastructure` module.

## Database

Flyway migrations are stored in:

```text
infrastructure/src/main/resources/db/migration
```

The initial schema contains the `admin_user`, `customer`, `book`, and `loan` tables. Applied migrations must not be edited; new schema changes require a higher-numbered migration.

## Concurrency and Transactions

Loan creation and return operations use explicit database transactions. Repository operations inside the same thread reuse the transaction-bound connection.

Concurrent or repeated loan transitions use conditional updates and idempotent responses so a second request cannot duplicate or reverse a completed transition.

## Testing

Run the unit test suite:

```bash
mvn test
```

Run the integration suite with Testcontainers:

```bash
mvn verify
```

Tests are separated by module and tagged for unit or integration execution:

- `domain`: entities, value objects, and business rules
- `application`: use-case orchestration
- `infrastructure`: JDBC, HTTP routing, transactions, locking, configuration, and PostgreSQL integration

JaCoCo produces module reports after tests:

```text
<module>/target/site/jacoco/index.html
```

An aggregate report is generated at:

```text
coverage-report/target/site/jacoco-aggregate/index.html
```

## Continuous Integration and Delivery

GitHub Actions validates builds, unit tests, integration tests, and JaCoCo thresholds on the `develop` branch and pull requests targeting `main`.

Version tags using `vX.Y.Z` trigger the delivery workflow, which builds the Docker image, publishes it to Amazon ECR, and deploys it to Amazon ECS.

Production infrastructure includes Cloudflare, Nginx, Let's Encrypt, Amazon ECS, Amazon ECR, and Neon PostgreSQL.

## Project Documentation

- [Project overview](docs/PROJECT_OVERVIEW.md)
- [Engineering backlog](docs/BACKLOG.md)
- [Architecture Decision Records](docs/adr/)
- [Operations runbook](docs/OPERATIONS_RUNBOOK.md)

### Version 1 closure

Version `1.0.0` is the version that marks the close of the framework-free v1 API; the release must follow the documented release and rollout flow. Epics E11, E12, E13, E17, and E18 are moved to v2. V2 moves Library Express to Spring and starts with API/OpenAPI/E2E parity before new epics; the Internet Banking project follows that baseline. See ADRs 0012–0014. V1 deliberately has no tenant isolation, so do not create accounts for external organizations.

## License

MIT
