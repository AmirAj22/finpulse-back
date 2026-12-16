# FinPulse Backend Architecture Overview (`docs/architecture/OVERVIEW.md`)

## 1. Macro Architecture Style
- **Monorepo:** `pnpm` workspaces + `Turborepo` (`apps/api`, `packages/contracts`, `packages/config`).
- **Backend Pattern:** **Modular Monolith** with **Transactional Outbox (Event-Driven)** and **CQRS-Lite**.
- **API Style:** REST (`/api/v1/...`) with Zod contracts (`packages/contracts` + `nestjs-zod`) and auto-generated OpenAPI/Swagger (`/api/docs`).

---

## 2. Exact `apps/api` Folder Structure (MANDATORY)

```text
apps/api/
├── AGENTS.md
├── prisma.config.ts               # Prisma 7 config (DATABASE_URL & migrations path)
├── prisma/
│   ├── schema.prisma              # Single source of truth for PostgreSQL models
│   ├── migrations/                # SQL migrations (including custom partial indexes)
│   └── seed.ts                    # Acme Tech GmbH demo seed (3 months + pending items)
└── src/
    ├── main.ts                    # Bootstrap, URI Versioning (/api/v1), Swagger, CookieParser, Graceful Shutdown
    ├── app.module.ts              # Root module wiring
    ├── generated/prisma/          # Prisma 7 generated client (gitignored)
    ├── common/                    # Cross-cutting NestJS primitives (NO business logic)
    │   ├── decorators/            # @CurrentUser(), @CurrentOrg(), @Roles(), @Idempotent()
    │   ├── filters/               # GlobalExceptionFilter (Prisma P2002/P2025, Zod, Domain errors)
    │   ├── guards/                # JwtAuthGuard, TenantMembershipGuard, RolesGuard
    │   ├── interceptors/          # IdempotencyInterceptor, LoggingInterceptor
    │   └── utils/                 # hashPayload, moneyHelpers, periodHelper (YYYY-MM)
    ├── infrastructure/            # External adapters (DB, Cache, Queue, Storage, LLM)
    │   ├── prisma/                # PrismaService (@prisma/adapter-pg) + Tenant extension helper
    │   ├── redis/                 # RedisService (cache + pub/sub + rate-limit + perm_version)
    │   ├── storage/               # S3/MinIO Presigned URL service
    │   └── llm/                   # LLM provider wrapper (streaming + structured output)
    └── modules/                   # Strictly isolated domain modules
        ├── auth/                  # Dual-Mode Auth, Argon2id, Sessions, Rotation & Reuse Detection
        ├── organizations/         # Workspaces, Memberships, Departments, RBAC management
        ├── budgets/               # Monthly department budgets (commands/ & queries/)
        ├── expenses/              # Core workflow: submit, receipt presign, approve/reject (commands/ & queries/)
        ├── ledger/                # Append-only LedgerEntry, reversals, analytics queries + Redis cache
        ├── outbox/                # OutboxEvent writer helper + SKIP LOCKED polling relay worker
        ├── audit/                 # Append-only AuditLog consumer (listens to outbox events)
        ├── realtime/              # Socket.io Gateway + Redis Adapter + persistent Notification service
        ├── jobs/                  # BullMQ queues & sandboxed workers (PDF report, CSV import)
        └── ai/                    # Zero-Trust AI Insights (cached) + SSE Chat + Read-Only Tool Registry
```

---

## 3. Module Ownership & Boundary Matrix (STRICT)

No module may directly `INSERT`, `UPDATE`, or `DELETE` tables owned by another module.

| Module | Owned Prisma Tables | Public Exports (Sync Reads Only) | Domain Events Emitted / Consumed |
| :--- | :--- | :--- | :--- |
| `auth` | `User`, `Session` | `JwtStrategy`, `AuthService` (verify) | Emits: `auth.session_revoked` |
| `organizations` | `Organization`, `Membership`, `Department` | `MembershipReader` (for Guards & AI) | Emits: `member.role_changed`, `member.revoked` |
| `budgets` | `Budget` | `BudgetReader`, `BudgetReservationHelper` (called inside `expenses` `$transaction`) | Emits: `budget.updated` |
| `expenses` | `Expense` | `ExpenseReader` (for AI tools & analytics) | Emits: `expense.submitted`, `expense.approved`, `expense.rejected`, `expense.cancelled` |
| `ledger` | `LedgerEntry` | `LedgerAnalyticsQuery` (for Dashboard & AI) | Emits: `ledger.entry_created` / Consumes: `expense.approved` (cache invalidation) |
| `outbox` | `OutboxEvent` | `OutboxWriter` (tx-scoped insert) | Relays ALL persisted domain events reliably |
| `audit` | `AuditLog` | `AuditQueryService` | Consumes: ALL domain mutation events (idempotent) |
| `realtime` | `Notification` | `NotificationQueryService` | Consumes: `expense.*`, `budget.updated`, `job.completed` |
| `jobs` | `AsyncJobRecord` | `JobsService` (enqueue & status) | Emits: `job.completed`, `job.failed` |
| `ai` | *(Read-Only via Readers + Redis)* | None | Consumes: `expense.approved`, `ledger.entry_created` (invalidates cached insights) |

---

## 4. CQRS-Lite Pattern Inside Core Financial Modules
Inside `expenses/`, `budgets/`, and `ledger/`:
- **`commands/`:** Handle mutations (`SubmitExpenseCommand`, `ApproveExpenseCommand`, `RejectExpenseCommand`, `UpsertBudgetCommand`, `RecordIncomeCommand`). Always run inside ACID `$transaction` with locks + outbox writes. NEVER read from Redis cache.
- **`queries/`:** Handle read paths (`ListExpensesQuery`, `GetDashboardSummaryQuery`, `GetCashflowSeriesQuery`). Use optimized Prisma/SQL aggregations, Server-Side pagination, and Redis Cache-Aside with Jitter.
