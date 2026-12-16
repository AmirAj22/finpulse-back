# FinPulse Security & Authentication Architecture (`docs/architecture/SECURITY_AND_AUTH.md`)

## 1. Dual-Mode Hybrid Authentication (`X-Client-Type: web | mobile`)
FinPulse uses a short-lived stateless JWT **Access Token** (`10m`) paired with a stateful opaque 256-bit **Refresh Token** (`14d`) stored per-device in PostgreSQL `Session`:
- **Access Token Payload:** `{ sub: userId, email, sid: sessionId, jti }`.
- **Client Mode (`X-Client-Type` on `/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout`):**
  - **`web`:** Sets `access_token` (`HttpOnly`, `Secure` in production, `SameSite=Lax`, `Path=/`) and `refresh_token` (`HttpOnly`, `Secure` in production, `SameSite=Lax`, `Path=/api/v1/auth/refresh`) cookies. Tokens are NEVER exposed in the JSON response body.
  - **`mobile`:** Returns `{ accessToken, refreshToken }` in the JSON response body; no auth cookies are set.
- **JWT Extraction Precedence:** `JwtAuthGuard` inspects `Authorization: Bearer <token>` first and falls back to the `access_token` `HttpOnly` cookie.
- **Demo Role Switcher (`POST /api/v1/auth/demo/switch-role`):** Strictly gated by `DEMO_MODE=true`; switches only among seeded `Acme Tech GmbH` personas (`OWNER`, `FINANCE_MANAGER`, `EMPLOYEE`).

---

## 2. Password Hashing & Token Cryptography
- **Passwords:** Hashed exclusively with **`Argon2id`** (`User.passwordHash`).
- **Refresh Tokens:** 256-bit CSPRNG opaque tokens hashed with **`HMAC-SHA256`** (`Session.refreshTokenHash`, `@unique`) for deterministic `O(1)` database lookup without storing plaintext tokens at rest.
- **DTO Serialization:** Controllers NEVER return raw Prisma entities. Explicit Zod output DTOs (`ZodSerializerInterceptor`) ensure `passwordHash`, `refreshTokenHash`, and internal metadata never leak.

---

## 3. Refresh Token Rotation & Reuse Detection (`familyId`)
Every `Session` belongs to a `familyId` shared across its rotation chain (`POST /api/v1/auth/refresh`):
1. Extract refresh token from the `refresh_token` cookie (`web`) or `{ refreshToken }` JSON body (`mobile`), and compute `HMAC-SHA256`.
2. Execute inside a short `prisma.$transaction`:
   - Acquire a row-level lock: `SELECT * FROM "Session" WHERE "refreshTokenHash" = $1 FOR UPDATE`.
   - Reject missing, revoked (`revokedAt !== null`), or expired (`expiresAt <= now()`) sessions with `401 UNAUTHORIZED`.
   - **Reuse Detection:** If `usedAt !== null`, revoke ALL sessions sharing `familyId` (`UPDATE "Session" SET "revokedAt" = now() WHERE "familyId" = $1 AND "revokedAt" IS NULL`), emit `auth.session_revoked`, and throw `401 TOKEN_REUSE_DETECTED`.
   - Otherwise, set `usedAt = now()`, issue a fresh 256-bit refresh token in a new `Session` row with the **same `familyId`**, and sign a new `10m` Access Token.
- **`POST /api/v1/auth/logout`:** Revokes the current `Session` (`revokedAt = now()`) and clears auth cookies (`web`).
- **`POST /api/v1/auth/logout-all`:** Revokes all active `Session` rows for `userId` (`revokedAt = now()`).

---

## 4. Guard Pipeline, Anti-IDOR & Tenant Isolation
Every tenant-scoped endpoint enforces this exact NestJS pipeline order:
1. **`JwtAuthGuard`** — Validates Access Token signature/expiry and attaches `@CurrentUser()`.
2. **`TenantMembershipGuard`** — Resolves `organizationId` strictly from the `X-Organization-Id` header (NEVER from request body or query params), verifies an `ACTIVE` `Membership` for `(userId, organizationId)`, and attaches `@CurrentOrg()`. Revoked or non-members receive `403 FORBIDDEN`.
3. **`RolesGuard`** — Enforces `@Roles(...)` (`OWNER`, `FINANCE_MANAGER`, `EMPLOYEE`); insufficient roles receive `403 FORBIDDEN`.
4. **`IdempotencyInterceptor`** — Runs on `[IDEM]` endpoints after auth/RBAC checks succeed.

**Anti-IDOR Guarantees:**
- All tenant-scoped queries run through a scoped Prisma Client Extension / tenant repository enforcing `organizationId` predicates. Cross-tenant resource IDs return `404 NOT_FOUND` or `403 FORBIDDEN`.
- `EMPLOYEE` queries on `/expenses` and `/budgets` are further restricted to own expenses (`submittedById = userId`) or own `departmentId`.
- **Self-Approval Prohibition:** `ApproveExpenseCommand` and `RejectExpenseCommand` reject `expense.submittedById === actor.userId` with `403 SELF_APPROVAL_FORBIDDEN` (subject only to the Sole-Approver `OWNER` exception in `PRD.md` §3.2).

---

## 5. Redis Instant Revocation & Permission Versioning
Because JWT Access Tokens remain valid for up to `10m`, role downgrades and member revocations MUST take effect immediately without waiting for token expiry:
- **Revocation Key:** `auth:revoked:{orgId}:{userId}` with TTL `600s` (`10m`), set immediately upon:
  - `DELETE /api/v1/organizations/members/:memberId` (member removal/revocation)
  - `PATCH /api/v1/organizations/members/:memberId` (role downgrade or department reassignment, paired with bumping Redis `perm_version`)
- **Enforcement:** Sensitive financial mutations (`approve`, `reject`, `budgets`, `ledger`, `organizations/members`) and `TenantMembershipGuard` check `auth:revoked:{orgId}:{userId}` and verify live `Membership` status/role so demoted or revoked users are blocked immediately with `403 FORBIDDEN`.

---

## 6. Presigned URLs & Object Storage Security (MinIO / S3)
FinPulse stores receipts and generated PDF reports exclusively in private MinIO/S3 object storage (`finpulse-receipts`):
- **Receipt Key Format:** `orgs/{orgId}/receipts/{uuid}.{ext}` (stored ONLY as `Expense.receiptKey`; never permanent public URLs).
- **Upload Guardrails (`POST /api/v1/expenses/receipts/presign`):**
  - MIME allow-list: `image/jpeg`, `image/png`, `image/webp`, `application/pdf`.
  - Maximum file size: `5MB`.
  - Presigned PUT URL TTL: **`180s`** (direct client-to-MinIO upload; binaries NEVER buffer through NestJS memory).
- **Download Guardrails (`GET /api/v1/expenses/:id/receipt-url`, `GET /api/v1/jobs/:id/download`):**
  - Presigned GET URL TTL: **`300s`**.
  - `GET /api/v1/expenses/:id/receipt-url` verifies tenant membership and restricts access to `OWNER`, `FINANCE_MANAGER`, or the submitting `EMPLOYEE` (`expense.submittedById === actor.userId`).
