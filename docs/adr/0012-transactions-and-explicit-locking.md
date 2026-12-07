# ADR 0012: JDBC Transactions and Explicit Row Locking

## Status
Accepted

## Context
Multi-record operations and concurrent requests must not leave the library data in a partially updated state. The API uses PostgreSQL through JDBC, and business rules must remain in the domain and application layers rather than being hidden in a framework or stored procedure.

## Decision

- Orchestrate multi-step writes through the domain `TransactionManager` port, implemented by `TransactionManagerDb`. The infrastructure transaction context reuses one JDBC connection for repository calls made within the transaction.
- Commit only after the complete use case succeeds; roll back on failure. `TransactionAwareDataSource` prevents a repository from closing the transaction-bound connection before commit or rollback.
- Use conditional SQL updates and affected-row checks for state transitions that must be idempotent under concurrency.
- Where a use case needs a current row state protected while it makes a decision, acquire a PostgreSQL row lock with `SELECT ... FOR UPDATE` from the JDBC repository while a transaction is active. The configured lock timeout defaults to 3000 ms.
- Keep orchestration and business decisions in Java. SQL provides persistence and locking primitives, not an alternative implementation of domain rules.

## Alternatives considered

| Alternative | Reason not selected |
|---|---|
| ORM-managed transactions and locking | Adds a persistence framework and obscures the JDBC behavior this project deliberately makes explicit. |
| PostgreSQL functions for business transitions | Moves domain decisions into infrastructure and makes the use case less directly testable in Java. |
| Redis/distributed locks | Adds an external operational dependency when PostgreSQL already owns the records being protected. |
| Conditional updates only for every operation | Appropriate for simple transitions, but insufficient where the operation must read and validate related state before several writes. |

## Consequences

- Repository calls in a transaction share the same connection and transaction boundary.
- Correctness depends on keeping lock acquisition and dependent writes inside the same transaction; concurrency behavior must be exercised with PostgreSQL integration tests.
- Lock timeout and database errors remain visible failures; callers must not treat a failed transaction as a successful state change.
- Pure JDBC and explicit transaction boundaries remain part of the framework-free v1 baseline.
