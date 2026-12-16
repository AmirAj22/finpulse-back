---
name: finpulse-security-audit
description: Use when reviewing backend code, verifying security boundaries, or completing a phase in docs/ROADMAP.md before committing.
---

# FinPulse Security & Phase Completion Audit

Run this checklist against `apps/api/AGENTS.md`, `docs/architecture/SECURITY_AND_AUTH.md`, `docs/architecture/AI_ARCHITECTURE.md`, and `docs/architecture/REALTIME_AND_JOBS.md` before finishing any phase or committing.

## 1. Multi-Tenancy, Anti-IDOR & RBAC
- [ ] `organizationId` is resolved strictly from `X-Organization-Id` via `TenantMembershipGuard` (never trusted from body/query for authz).
- [ ] Active `Membership` and `@Roles(...)` (`RolesGuard`) are enforced on every tenant-scoped endpoint; scoped Prisma Client Extension / repository filters every query by `organizationId`.
- [ ] `EMPLOYEE` reads are restricted to own expenses (`submittedById = userId`) and own `departmentId` budgets.
- [ ] Self-Approval Prohibition (`403 SELF_APPROVAL_FORBIDDEN`) is enforced on `approve` and `reject` (with Sole-Approver `OWNER` check).

## 2. Dual-Mode Auth, Rotation & Instant Revocation
- [ ] Passwords hashed with `Argon2id`; 256-bit refresh tokens hashed with `HMAC-SHA256` (`Session.refreshTokenHash`).
- [ ] `X-Client-Type: web` sets `HttpOnly`/`Secure` (prod)/`SameSite=Lax` cookies (`refresh_token` scoped to `/api/v1/auth/refresh`) with zero tokens in JSON; `mobile` returns tokens in JSON; `JwtAuthGuard` reads `Bearer` first then cookie.
- [ ] `/api/v1/auth/refresh` locks `Session` (`FOR UPDATE`), marks `usedAt`, and revokes all sessions sharing `familyId` on reuse (`401 TOKEN_REUSE_DETECTED`).
- [ ] Redis `auth:revoked:{orgId}:{userId}` (TTL `10m`) and `perm_version` / live `Membership` checks block demoted or revoked members immediately on sensitive mutations.

## 3. Private Storage, Realtime & Hardened Queues
- [ ] Receipts and PDF reports use private MinIO/S3 Presigned URLs (`receiptKey` / `resultKey` only; MIME allow-list, max `5MB`, PUT `180s`, GET `300s`); no binary buffering in NestJS memory; download ownership verified.
- [ ] Socket.io (`/realtime`) authenticates JWT on handshake, verifies active membership, and scopes events to `org:{orgId}:managers` and `user:{userId}:org:{orgId}` with pre-emit `Notification` persistence.
- [ ] BullMQ queues use `noeviction` + AOF Redis, sandboxed PDF/CSV workers, and `worker.close()` on `SIGTERM`.

## 4. Zero-Trust AI & Type Safety
- [ ] `/api/v1/ai/*` rejects `EMPLOYEE` with `403`; read-only allow-listed tools only (zero Text-to-SQL, zero write tools).
- [ ] Tool schemas omit `organizationId`, `userId`, and `role` (injected strictly server-side).
- [ ] Untrusted strings wrapped in `<untrusted_data>...</untrusted_data>`, PII stripped, insights Zod-validated, and `ai:ratelimit:{orgId}:{YYYY-MM-DD}` (`50`/day → `429 RATE_LIMIT_EXCEEDED`) enforced.
- [ ] Zero `any`, `@ts-ignore`, disabled ESLint rules, or raw Prisma entities returned from controllers; `pnpm typecheck`, `pnpm lint`, and integration/security tests all pass.
