# FinPulse Backend Implementation Roadmap (`docs/ROADMAP.md`)

> **Execution Rule for Coding Agents:** Implement **ONE sub-task at a time** in strict order. Do NOT skip ahead. Every task requires passing `pnpm typecheck`, `pnpm lint`, and relevant automated tests before proceeding.

---

## Phase 0 — Monorepo, Docker Infra & Prisma 7 Foundation
- **0.1 Monorepo Scaffold:** Initialize `pnpm` workspace + `Turborepo` (`apps/api`, `packages/contracts`, `packages/config`), strict TypeScript config, ESLint/Prettier.
- **0.2 Local Infrastructure (`docker-compose.yml`):** PostgreSQL 17, Redis 7 (`--appendonly yes --maxmemory-policy noeviction`), MinIO (ports 9000/9001 + auto-create bucket `finpulse-receipts`).
- **0.3 `packages/contracts` Setup:** Create pure Zod contract package with error codes, pagination, money helpers, and base schemas.
- **0.4 NestJS Bootstrap:** Setup `apps/api` on port `4000`, URI Versioning (`/api/v1`), `cookie-parser`, `ZodValidationPipe`, `GlobalExceptionFilter`, Swagger at `/api/docs`, and `enableShutdownHooks()`.
- **0.5 Prisma 7 & Seed:** Pin `prisma@7`, `@prisma/client@7`, `@prisma/adapter-pg`, `prisma.config.ts`; write canonical `schema.prisma`, initial migration + custom SQL migration (partial index on `OutboxEvent` + financial `CHECK` constraints), and `prisma/seed.ts` (`Acme Tech GmbH` 3-month dataset + 3 demo accounts + 3 pending expenses).
- **Definition of Done (Phase 0):** `docker compose up -d` healthy; `pnpm --filter api prisma migrate deploy && pnpm --filter api prisma db seed` succeeds; `/api/docs` renders cleanly; `pnpm typecheck` passes.

---

## Phase 1 — Dual-Mode Auth, Multi-Tenancy & RBAC
- **1.1 Auth Core:** `Argon2id` password hashing, `HMAC-SHA256` refresh token hashing, `Session` model, Register & Dual-Mode Login (`X-Client-Type: web | mobile`, `HttpOnly/SameSite=Lax` cookies vs JSON body).
- **1.2 Rotation & Reuse Detection:** `/auth/refresh` with row-level lock on `Session`, single-use `usedAt` marking, and full `familyId` revocation (`401 TOKEN_REUSE_DETECTED`) on reuse; `/auth/logout` & `/auth/logout-all`.
- **1.3 Guards & Instant Revocation:** `JwtAuthGuard` (Bearer first, cookie fallback), `TenantMembershipGuard` (verifies `X-Organization-Id` + active `Membership`), `RolesGuard`, and Redis `perm_version` / deny-list instant revocation on role change or member removal.
- **1.4 Organizations, Members, Departments & Demo Switcher:** Complete CRUD endpoints + `POST /auth/demo/switch-role` (gated by `DEMO_MODE=true`).
- **1.5 Security Tests:** Integration tests verifying: (a) Refresh reuse revokes entire family, (b) Fired/revoked member immediately gets `403` on sensitive mutations, (c) Cross-tenant IDOR request returns `403`.
- **Definition of Done (Phase 1):** All Phase 1 integration tests green; Swagger shows full Auth/Org endpoints.

---

## Phase 2 — Budgets, Receipts & Core Expense Workflow (ACID + Locks + Idempotency)
- **2.1 MinIO/S3 Storage Adapter:** Private Presigned PUT (`POST /expenses/receipts/presign`) and short-lived Presigned GET (`GET /expenses/:id/receipt-url`) with MIME/size validation.
- **2.2 Budgets Module:** `UpsertBudgetCommand` (enforces `limitCents >= spentCents`) & `ListBudgetsQuery` (`EMPLOYEE` restricted to own department).
- **2.3 Idempotency Layer:** `IdempotencyInterceptor` + `IdempotencyRecord` service (SHA-256 request hash check, `409 IDEMPOTENCY_CONFLICT` on payload mismatch, response replay on `COMPLETED`).
- **2.4 Expense Commands & Queries:** `SubmitExpenseCommand`, `UpdateExpenseCommand` (own + `PENDING` + `version`), `CancelExpenseCommand`, `RejectExpenseCommand` (mandatory `rejectionReason` + Self-Approval check + Outbox), and server-side paginated `ListExpensesQuery`.
- **2.5 `ApproveExpenseCommand` (Crown Jewel):** ACID `$transaction` with Self-Approval check + Pessimistic `SELECT ... FOR UPDATE` on `Budget` + Optimistic `version` check on `Expense` + `Budget.spentCents` increment + append-only `LedgerEntry` + `OutboxEvent` insert.
- **2.6 Concurrency & Invariant Tests (MANDATORY):**
  - `Promise.all` sending 2 simultaneous approvals for the same expense → strictly 1 returns `200`, 1 returns `409`.
  - `Promise.all` sending 2 simultaneous approvals for different expenses whose sum exceeds `Budget.limitCents` → strictly 1 succeeds, 1 returns `422 BUDGET_EXCEEDED`, `spentCents <= limitCents`.
  - Duplicate `Idempotency-Key` with same payload replays response; with altered amount returns `409`.
- **Definition of Done (Phase 2):** All financial concurrency & idempotency tests pass against real Docker PostgreSQL.

---

## Phase 3 — Transactional Outbox Relay, Audit Trail & Cached Analytics
- **3.1 Outbox Relay Worker:** Background polling service using `SELECT ... FOR UPDATE SKIP LOCKED` on `PENDING` outbox rows, exponential backoff with Jitter on failure, and clean dispatcher to registered idempotent handlers.
- **3.2 Audit Module:** Append-only `AuditConsumer` (idempotent via `eventId`) + paginated `GET /api/v1/audit-logs`.
- **3.3 Ledger & Analytics Module:** Manual `INCOME` entries & compensating `reversalOfId` entries; `GetDashboardOverviewQuery` (KPIs, 6-month series, department utilization) with Redis **Cache-Aside + TTL Jitter** + Event-Driven cache invalidation triggered by Outbox (`expense.approved`, `ledger.entry_created`, `budget.updated`).
- **Definition of Done (Phase 3):** Approving an expense automatically creates an `AuditLog` row and invalidates Redis analytics cache within 2 seconds; verified by integration test.

---

## Phase 4 — Real-Time WebSockets & Hardened BullMQ Jobs
- **4.1 Persistent Notifications & WebSocket Gateway:** `Socket.io` + `@socket.io/redis-adapter`, JWT handshake auth, tenant/role Rooms (`org:{orgId}:managers`, `user:{userId}:org:{orgId}`), idempotent `NotificationConsumer` (`@@unique([eventId, recipientId])`), and `/api/v1/notifications` read endpoints.
- **4.2 Hardened BullMQ Infrastructure:** Queue setup on `noeviction` Redis + graceful `SIGTERM` `worker.close()` + `AsyncJobRecord` lifecycle tracking.
- **4.3 PDF Monthly Report & Bulk CSV Import Workers:** Sandboxed/isolated BullMQ processors for generating monthly PDF reports (uploaded to MinIO + Presigned download URL + Outbox `job.completed` notification) and row-validated CSV ledger imports.
- **Definition of Done (Phase 4):** Real-time WebSocket test confirms manager room receives live `expense.submitted` and `expense.approved` events; PDF report job produces valid downloadable PDF; CSV import reports exact valid/invalid row counts.

---

## Phase 5 — Zero-Trust Multi-Tenant AI Analyst & Production Polish
- **5.1 Read-Only Financial Tool Registry:** Implement allow-listed Prisma query tools (`getPeriodSummary`, `getDepartmentBudgetStatus`, `getCategorySpendComparison`, `getTopExpenses`) with strict server-side `organizationId`/`role` injection (NEVER in tool schemas) and PII stripping.
- **5.2 AI Insights (`GET /api/v1/ai/insights`):** Generate 3–5 Zod-validated insight cards using Structured Outputs + Redis caching + Outbox invalidation + fallback mock/deterministic mode when `LLM_API_KEY` is absent in CI/demo tests.
- **5.3 AI Chat SSE (`POST /api/v1/ai/chat`):** HTTP Streaming (`text/event-stream`) with `<untrusted_data>` wrapping, Tool Calling loop, and per-organization Redis rate limiting.
- **5.4 AI Security Tests & Docker Build Verification:** Tests verifying `EMPLOYEE` receives `403` on AI endpoints, tool execution cannot cross tenant boundaries, and `turbo prune api --docker` produces a working production Docker image.
- **Definition of Done (Phase 5):** Full test suite green, Swagger spec complete, production Docker build verified.
