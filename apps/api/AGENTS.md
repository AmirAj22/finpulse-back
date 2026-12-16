# FinPulse Backend (`apps/api`) — Engineering Rules & Guardrails

You are working strictly on the **Backend API** of **FinPulse**, a production-grade B2B Multi-Tenant Corporate Financial & Expense Management platform built with **NestJS**, **PostgreSQL**, **Prisma**, **Redis**, **BullMQ**, **Socket.io**, and **MinIO/S3**.

Follow EVERY rule below strictly. Do NOT deviate, simplify away financial/security invariants, or introduce competing patterns without explicit user approval.

## 1. Tech Stack & Strict Version Rules
- **Runtime & Package Manager:** `Node.js` (TypeScript strict mode), `pnpm`. NEVER use `npm` or `yarn`.
- **Framework:** `NestJS` (REST API with URI Versioning `/api/v1/...`). NEVER introduce GraphQL or tRPC.
- **Database & ORM:** `PostgreSQL` + `Prisma ORM`.
  - **CRITICAL Prisma Rule:** MUST pin `prisma@7` and `@prisma/client@7` with `@prisma/adapter-pg` and `prisma.config.ts`. NEVER install unpinned `prisma@latest` (which may pull breaking v8 pre-releases).
- **Validation & Docs:** `Zod` + `nestjs-zod` (`createZodDto`, `ZodValidationPipe`, `ZodSerializerInterceptor`) + `@nestjs/swagger` for auto-generated OpenAPI docs.
- **Infra:** `Redis` (`ioredis`), `BullMQ`, `Socket.io` + `@socket.io/redis-adapter`, `MinIO / AWS S3` (`@aws-sdk/client-s3`).

## 2. Backend Architecture (Modular Monolith + CQRS-Lite)
1. **Strict Module Boundaries (`src/modules/`):**
   - Core modules: `auth`, `organizations`, `budgets`, `expenses`, `ledger`, `outbox`, `audit`, `realtime`, `jobs`, `ai`.
   - Modules MUST NOT directly write to another module's database tables or import internal private services.
   - Synchronous cross-module reads MUST go through explicitly exported Public Service Facades.
   - Asynchronous cross-module side effects (Audit logs, WebSocket emissions, Redis cache invalidation, Notifications) MUST flow through **Transactional Outbox Domain Events**.
2. **CQRS-Lite (Strategic Complexity):**
   - **Core Financial Domain (`expenses`, `budgets`, `ledger`):** Separate write paths (**Commands** — transactional, locked, validated) from analytical read paths (**Queries** — optimized SQL/Prisma aggregations + Redis Cache-Aside).
   - **Supporting CRUD Modules (`organizations`, `departments`):** Keep clean and straightforward without unnecessary Clean/Hexagonal boilerplate.
3. **API Contracts & Serialization:**
   - Shared schemas/types (`packages/contracts`) MUST stay 100% pure (ONLY Zod schemas, DTO types, Enums, Error Codes, WS event constants, and pure helpers like `formatCents`). NEVER import `@nestjs/*`, `@prisma/*`, or Node-only APIs (`fs`, `Buffer`, `crypto`) inside contract files.
   - NEVER return raw Prisma entities directly from controllers. ALWAYS map explicitly to response DTOs so internal/sensitive fields (`passwordHash`, `refreshTokenHash`, internal keys) can never leak.
   - Enforce a unified error format (`code`, `message`, `details`, `timestamp`, `path`) via a Global Exception Filter covering Prisma errors (`P2002`, `P2025`), Zod validation errors, and domain conflicts.

## 3. Financial Data Integrity, Locking & Reliability (NON-NEGOTIABLE)
1. **Money Precision:**
   - NEVER use `Float` or floating-point arithmetic for currency. ALWAYS store monetary values as **Integer cents** (`amountCents`, `limitCents`, `spentCents`) paired with ISO `currency` (`"EUR"`, `"USD"`).
2. **Immutable Accounting & Audit Tables:**
   - `LedgerEntry` and `AuditLog` are strictly **Append-Only**. NEVER execute `UPDATE` or `DELETE` on them (corrections require compensating reversal entries).
3. **Concurrency & Locking:**
   - **`Expense` Approval/Rejection:** MUST enforce **Optimistic Locking** via `version` (`WHERE id = ? AND version = ? AND status = 'PENDING'`). Return `409 EXPENSE_CONFLICT_OR_ALREADY_FINALIZED` if `count === 0`.
   - **`Budget` Deduction:** MUST run inside a short Prisma `$transaction` using **Pessimistic Locking (`SELECT ... FOR UPDATE`)** or an atomic guarded update (`spentCents + amount <= limitCents`) to prevent overspending and lost updates.
   - When locking multiple rows, ALWAYS lock in deterministic order (`id ASC`) to prevent deadlocks.
4. **No External I/O Inside DB Transactions:**
   - NEVER call external APIs (LLM providers, S3/MinIO, Email, Webhooks) while holding an open PostgreSQL `$transaction` or `FOR UPDATE` lock.
5. **Idempotency & Transactional Outbox:**
   - Critical state-changing financial endpoints MUST support `Idempotency-Key` backed by a DB `UNIQUE` constraint + request payload SHA-256 hash check (return `409 IDEMPOTENCY_CONFLICT` if the same key is reused with different parameters).
   - NEVER rely solely on Redis (`Redlock` or BullMQ `jobId`) as the final deduplication guard; PostgreSQL `UNIQUE` constraints + state checks are the ultimate source of truth.
   - Write domain events to `outbox_events` (`OutboxEvent`) inside the **exact same `$transaction`** as financial mutations.
   - Outbox workers MUST poll using `SELECT ... FOR UPDATE SKIP LOCKED` with a PostgreSQL partial index (`WHERE status = 'PENDING'`). All event consumers MUST be **Idempotent**.

## 4. Multi-Tenancy, Auth & Security (BANK-GRADE)
1. **Strict Tenant Isolation & Anti-IDOR:**
   - Every tenant-scoped table MUST include `organizationId` and composite indexes starting with `organizationId`.
   - Every tenant-scoped request MUST resolve `organizationId` (from `X-Organization-Id` header) and verify active `Membership` + `Role` (`OWNER`, `FINANCE_MANAGER`, `EMPLOYEE`) in a NestJS Guard. NEVER trust `organizationId` or `role` from the request body.
   - Enforce tenant scoping consistently via a scoped Prisma Client Extension / tenant-aware repository layer.
2. **Dual-Mode Hybrid Authentication:**
   - Short-lived stateless JWT `Access Token` (10 min) + stateful opaque 256-bit `Refresh Token` (14 days) stored per-device in `Session`.
   - Hash passwords with **`Argon2id`**. Hash refresh tokens with **`HMAC-SHA256`** for secure `O(1)` lookup.
   - **Refresh Token Rotation + Reuse Detection (`familyId`):** Each refresh token is single-use. If an already-used token is presented again, immediately revoke the entire `familyId` and return `401 TOKEN_REUSE_DETECTED`. Guard rotation with a row-level lock on `Session`.
   - Support `X-Client-Type: web | mobile`:
     - `web`: Set tokens in `HttpOnly`, `Secure` (prod), `SameSite=Lax` cookies (scope Refresh cookie to `Path=/api/v1/auth/refresh`); do NOT expose tokens in JSON body.
     - `mobile`: Return tokens in JSON body.
   - JWT extractor MUST read `Authorization: Bearer <token>` first, then fallback to `HttpOnly` cookie.
   - **Instant Revocation:** Sensitive financial & RBAC mutations MUST verify live membership or Redis `auth:revoked:{orgId}:{userId}` so demoted/fired users lose access immediately.
3. **Private Receipt Storage:**
   - Handle file uploads/downloads strictly via **S3/MinIO Presigned PUT/GET URLs**. Store ONLY `receiptKey` in PostgreSQL (never permanent public URLs). NEVER buffer receipt binaries in NestJS memory.

## 5. Caching, Queues & Real-Time Protocols
1. **Redis Caching:**
   - Use **Cache-Aside** with **Event-Driven Invalidation** + TTL **Jitter** (`baseTTL + random(0, jitter)`) for dashboard analytics and AI insights.
   - NEVER use Write-Behind caching for financial records. NEVER cache operational write-path checks (e.g., budget balance during approval).
2. **BullMQ Hardening:**
   - Queue Redis MUST run with `maxmemory-policy noeviction` and AOF enabled.
   - Implement Graceful Shutdown (`worker.close()` on `SIGTERM`). Offload CPU-heavy jobs (PDF generation, bulk CSV parsing) to sandboxed/isolated workers so the event loop never stalls lock renewals.
3. **Real-Time & Streaming:**
   - **WebSockets (`Socket.io` + `@socket.io/redis-adapter`):** Authenticate via JWT during handshake; scope broadcasts strictly to tenant/role Rooms (`org:{orgId}:managers`, `user:{userId}:org:{orgId}`). Persist important notifications in PostgreSQL (do not rely on fire-and-forget Pub/Sub for offline users).
   - **SSE (`POST /api/v1/ai/chat`):** Use HTTP Streaming / SSE strictly for AI chat responses. NEVER use WebSockets for AI token streaming.

## 6. Zero-Trust Multi-Tenant AI Backend
1. **Structured Tool Calling Only (Zero Math Hallucinations):**
   - Financial queries MUST execute allow-listed, **Read-Only** server-side Tool Calling functions against PostgreSQL.
   - NEVER generate or execute raw Text-to-SQL. NEVER expose write/approve tools to the LLM (Human-in-the-Loop only).
2. **Server-Side Context Injection:**
   - NEVER include `organizationId`, `userId`, or `role` in LLM tool parameter schemas. Inject them strictly from verified server Request Context when executing tool handlers.
3. **Prompt Injection Defense, Privacy (GDPR) & Cost Control:**
   - Wrap untrusted user fields (`title`, `description`) in `<untrusted_data>...</untrusted_data>` delimiters.
   - Strip PII (emails, full personal names, IBANs) before sending payloads to external LLM APIs.
   - Validate automated dashboard AI insights with strict **Zod Structured Outputs**.
   - Enforce per-organization Redis rate limiting / token budgets and cache AI insight cards in Redis.

## 7. Testing & Agent Execution Discipline
- Work on **ONE small vertical slice at a time** following `docs/ROADMAP.md`.
- NEVER use `any`, `@ts-ignore`, or disable strict TypeScript/ESLint rules to silence errors.
- Before marking any task complete, MUST run `pnpm typecheck`, `pnpm lint`, and automated tests.
- Write Integration / Concurrency tests for every critical invariant:
  1. Concurrent double-approval rejected via Optimistic Lock (`409`).
  2. Concurrent budget approvals never exceed `limitCents` (`FOR UPDATE` / atomic guard).
  3. Refresh Token Reuse Detection revokes the entire session family (`401`).
  4. Cross-tenant IDOR & unauthorized RBAC requests strictly return `403`.
- If a requirement is ambiguous or conflicts with these rules, **STOP and ask the user** before writing code.
