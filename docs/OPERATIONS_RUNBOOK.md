# Operations Runbook

This runbook covers v1 authentication bootstrap, key rotation, account recovery, and production verification. Never store passwords, tokens, private JWKs, or database credentials in this repository, issue comments, command history, or logs.

## Secrets inventory

| Secret/configuration | Purpose | Where it is used |
|---|---|---|
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | PostgreSQL connection | ECS task environment, supplied from the production secret store |
| `JWT_SECRET` | ES256 signing keyset (`current` private JWK and optional `previous` public JWK) | ECS task secret; mandatory when `APP_ENV` is not `development` or `test` |
| `AWS_SECRET_ID` | Identifier of the AWS Secrets Manager JSON secret holding the bootstrap token | ECS task environment |
| `AWS_SECRET_NAME` | JSON field name containing the bootstrap token, for example `SA_TOKEN` | ECS task environment |
| Bootstrap token | Authorizes the one-time first super-admin setup request | AWS Secrets Manager JSON field selected by `AWS_SECRET_NAME`; never put in the task definition as plaintext |
| `GOOGLE_BOOKS_API_KEY` | Optional Google Books lookup credential | ECS task secret when metadata lookup is enabled |

Use ECS Secrets Manager references for secret values rather than plaintext task-definition environment values. The application role needs least-privilege read access to the bootstrap secret. Local development uses `.env` or environment variables; local values must not be copied to production.

## First super-admin bootstrap

1. Provision the production secrets and ECS task-definition entries listed above. Generate a unique bootstrap token and store it as a JSON field whose name matches `AWS_SECRET_NAME`.
2. Deploy the application with `APP_ENV=prod` and a valid `JWT_SECRET` keyset. Confirm the service is healthy before creating the first super administrator.
3. Send `POST /setup/super-admin` once with the bootstrap token in `X-Setup-Token` and the owner-provided name, email, and password. Passwords must satisfy the 12–128 character policy and denylist.
4. Confirm the request returns `201`, then log in through `POST /auth/login`. Verify the token on `POST /auth/logout` (`204`), then log in again. The `SA` role has no book, customer, or loan permissions.
5. After successful bootstrap, remove or rotate the bootstrap token from the secret store. The endpoint is one-time and refuses creation once an `SA` exists; this token is not a super-admin password recovery mechanism.
6. Create and activate the required internal `ADMIN` account through the normal invitation flow before business-endpoint smoke tests. Do not invite an external administrator in v1.

Example request shape (use a private method of supplying the token and owner credentials):

```http
POST /setup/super-admin
X-Setup-Token: <bootstrap-token>
Content-Type: application/json

{
  "name": "<owner-name>",
  "email": "<owner-email>",
  "password": "<owner-password>"
}
```

In non-production environments, `AWS_SECRET_ID` supplies the local bootstrap token directly. Production reads the selected field from the JSON value returned by AWS Secrets Manager.

## ES256 signing-key rotation

The application accepts one current private JWK and at most one previous public JWK. Rotate one key at a time; do not overwrite or lose the previous public key while tokens signed by it can still be valid.

1. Generate a new P-256 keyset using `scripts/generate-jwt-secret.sh` in a trusted environment. Do not print or paste the output into shared logs or tickets.
2. Build the new keyset with the generated `current` JWK and the old `current` JWK converted to public-only form as `previous` (retain its `kid`, `kty`, `crv`, `x`, `y`, `use`, and `alg`; remove private field `d`).
3. Securely replace the `JWT_SECRET` value and register a new ECS task-definition revision referencing it. A task restart is required because the keyset is loaded at startup; production deployment goes through the tag-triggered CD workflow.
4. Verify the new task is healthy, `/.well-known/jwks.json` publishes the new and previous public keys, and an authenticated request succeeds.
5. Keep the previous public key until every token signed by it has expired. Use at least the maximum configured token lifetime; the default activation-token lifetime is 720 minutes. Then remove `previous` in a later controlled deployment.

If a private key is suspected compromised, remove it from the trusted keyset through an urgent deployment and treat every token signed by it as compromised. The database does not associate sessions with a signing-key ID; use a controlled operator action to revoke active sessions and require fresh logins. Record the incident and rotate again after recovery. Only one previous public key is supported, so do not start a second rotation before the first overlap has ended.

## Activation-token reissue

1. An authorized superior authenticates with `Authorization: Bearer <access-token>`.
2. Call `POST /users/{id}/activation-token` for the intended internal user.
3. Deliver the returned activation token to that user through an approved private channel. The response is `Cache-Control: no-store`; do not log or persist the token.
4. The new activation session revokes its predecessor. The user submits the token and a policy-compliant password to `POST /auth/activate`.

Blocked identities cannot receive a reissued activation token. Unlock the blocked subordinate first.

## Account unlock

An authorized superior calls `POST /users/{id}/unlock` with a bearer access token. This operation applies only to an identity in the `BLOCKED` state; it resets the failed-login state and does not change the password. A normal 30-minute lock expires automatically and is not the same as the blocked state. The super administrator cannot unlock itself through the API.

## Manual super-admin password or lockout recovery

There is deliberately no public password-reset or self-unlock route for the single super administrator. Use this procedure only with authorized database-operator access and an incident/change record:

1. Place the service in maintenance mode or otherwise prevent concurrent login attempts. Take and verify a database backup.
2. Generate a new password hash with the application's Argon2id implementation and current configured parameters. The database value must be the Argon2id PHC hash, never plaintext. Apply the normal password policy.
3. In a reviewed database transaction, update the existing `SA` identity's `password_hash`, set status to `ACTIVE`, reset `failed_attempts` to zero, clear `locked_until`, and revoke its active rows in `auth_session`.
4. Verify exactly one super-admin identity was changed before committing. Resume the service, log in with the new password, and confirm a protected read succeeds.
5. Remove any temporary recovery tooling and credentials, retain the audit record, and monitor authentication logs.

SQL outline for the authorized operator. Replace the hash placeholder only with a PHC hash generated by the application; never place the plaintext password here:

```sql
BEGIN;

UPDATE identity
SET password_hash = '<argon2id-phc-hash-generated-by-the-application>',
    status_id = (SELECT id FROM identity_status WHERE name = 'ACTIVE'),
    failed_attempts = 0,
    locked_until = NULL
WHERE id = (
    SELECT identity_id
    FROM admin_user
    WHERE role_id = (SELECT id FROM role WHERE name = 'SA')
);

UPDATE auth_session
SET revoked_at = CURRENT_TIMESTAMP
WHERE identity_id = (
    SELECT identity_id
    FROM admin_user
    WHERE role_id = (SELECT id FROM role WHERE name = 'SA')
)
AND revoked_at IS NULL;

-- Verify affected-row counts before issuing COMMIT; use ROLLBACK if they are unexpected.
```

Run the statements interactively: check affected-row counts before issuing `COMMIT`, and issue `ROLLBACK` if the super-admin identity is missing or the query identifies anything other than one account. Investigate rather than creating another administrator manually. Never create an external administrator in v1.

## Rollout and authenticated smoke test

Run the full CI-quality verification before a production rollout:

```bash
mvn verify
```

After deployment and ECS service stabilization:

1. Confirm a business endpoint rejects an unauthenticated request with `401`:

   ```bash
   curl -i "$API_BASE_URL/books"
   ```

2. Confirm the public contract and JWKS endpoints respond successfully:

   ```bash
   curl -fsS "$API_BASE_URL/openapi.json" >/dev/null
   curl -fsS "$API_BASE_URL/.well-known/jwks.json" >/dev/null
   ```

3. Log in using the approved internal `ADMIN`, `SUPERVISOR`, or `OPERATOR` smoke-test account (not the `SA`, which has no business-resource permissions). Keep the response and tokens out of logs. Use its access token to make authenticated reads against `/books?page=0&limit=10`, `/customers?page=0&limit=10`, and `/loans?page=0&limit=10`; each should return `200`.
4. Exercise refresh with the refresh token and verify that logout revokes the active session. Confirm the old access token is rejected after logout.
5. Confirm the account invite/activation and authorized-role flows using the E2E suite or a controlled test account; never create an external-organization user in v1.
6. Record the image/task-definition revision, test results, `X-Trace-Id` values for any failures, and rollout decision in the deployment record.

## Release procedure reference

The CD workflow runs only for pushed version tags matching `v*.*.*`. The documented v1 release sequence is: create a release branch from `main`, set the clean Maven version `1.0.0` before opening the PR, merge the approved release change, validate production rollout, then create and push `v1.0.0` and publish its GitHub Release notes. The current workflow uses the Git tag name as its Docker image tag (`v1.0.0`), while the US acceptance criterion calls for the image tag `1.0.0`; resolve this pipeline/image-tag mismatch before release. None of these release actions are performed by this documentation change.
