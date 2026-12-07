# ADR 0013: Authentication, Session-Bound Tokens, and Account Lockout

## Status
Accepted

## Context
Library Express's business API initially had no authentication. The v1 security design must protect every business route, support invited staff accounts without sharing passwords, and make access revocable before token expiry while preserving the project's framework-free architecture. ADR 0012 records the transaction and locking decisions that these session and lockout transitions rely on.

## Decision

- Sign access, refresh, and activation tokens with **ES256** (P-256). Publish public signing keys at `/.well-known/jwks.json`; verifiers accept only ES256. `JWT_SECRET` contains the current private JWK and, during rotation, the previous public JWK.
- Hash passwords with **Argon2id** using the configured memory, iteration, and parallelism settings. Bound concurrent password hashing to prevent verification from exhausting application resources.
- Separate credentials and authentication state into the `Identity` aggregate; keep the staff name and role in `User`. A pending identity has no password hash.
- Bind access, refresh, and activation tokens to a persisted session ID (`sid`). PostgreSQL is authoritative for session expiry and revocation. Token types use separate `typ` and audience values. Access and refresh token lifetimes default to 60 minutes; activation tokens default to 720 minutes. Authentication sessions have a fixed 12-hour maximum lifetime that refresh does not extend.
- Make activation tokens single-use. Persist the activation session, never the token. Reissuing an activation token revokes its predecessor; activation revokes existing authentication sessions.
- Require bearer authentication on business and user-management routes. Apply explicit permission checks after authentication and resolve the current role from PostgreSQL, not from a JWT role claim.
- Count failed password attempts for active identities. The fourth consecutive failure locks the account for 30 minutes; the fifth failure after the lock expires changes the identity to `BLOCKED`. An authorized superior can unlock a subordinate; the single super administrator has no self-service unlock path.
- Store revocable session state in PostgreSQL and use atomic conditional updates for token consumption, revocation, and lockout transitions.

## Alternatives considered

| Alternative | Reason not selected |
|---|---|
| HS256 | Every verifier would need symmetric signing material. ES256 lets the API publish verification keys without exposing its private signing key. |
| BCrypt | It is CPU-hard but not memory-hard; Argon2id provides the selected memory-hard password hashing. |
| External identity provider | Adds an operational dependency and does not meet the v1 invitation and session requirements. |
| Spring Security | Would add Spring to the intentionally framework-free v1; Spring is reserved for v2. |
| Redis-backed revocation | Adds a production service; PostgreSQL already stores durable sessions and supports indexed lookup by `sid`. |
| Exponential backoff | Adds state and complexity; the fixed lockout and block thresholds are deterministic and testable for v1. |
| Username login | Email is already the unique identity key, so a separate username is unnecessary. |

## Consequences

- Logout and activation can revoke sessions immediately without waiting for token expiry.
- Login, refresh, and authorization depend on database session lookups; database failures must remain visible as service failures, never become successful authentication.
- The role hierarchy is intentionally internal-user administration only. `SA` has no book, customer, or loan permissions.
- Lockout thresholds and duration are domain rules in v1, not runtime configuration.
- External organization accounts must wait for tenant isolation; v1 does not create external administrator accounts.
