# FinPulse Backend API Contracts (`docs/architecture/API_CONTRACTS.md`)

## 1. Conventions & Standards
- **Protocol:** REST over HTTP/JSON with URI Versioning (`/api/v1/...`).
- **Auto-Documentation:** Swagger/OpenAPI served at `/api/docs` (generated automatically from Zod DTOs via `nestjs-zod`).
- **Money Format:** All monetary fields in requests and responses use integer cents (`amountCents`, `limitCents`, `spentCents`) + ISO 4217 currency (`"EUR"`).
- **Timestamps & Periods:** All timestamps are ISO-8601 UTC strings; accounting periods are strictly `"YYYY-MM"`.

---

## 2. Standard Request Headers

| Header | Required On | Description |
| :--- | :--- | :--- |
| `Authorization` | Protected routes (mobile / Bearer) | `Bearer <accessToken>` (fallback: `HttpOnly` cookie `access_token` for `web`) |
| `X-Client-Type` | `/auth/register`, `/login`, `/refresh`, `/logout` | `web` (sets `HttpOnly` cookies) or `mobile` (returns tokens in JSON body) |
| `X-Organization-Id` | All tenant-scoped endpoints | Active organization CUID; MUST be verified against active `Membership` |
| `Idempotency-Key` | Critical financial mutations (marked `[IDEM]`) | Client-generated UUID v4; checked with request body SHA-256 hash |

---

## 3. Standard Envelopes & Canonical Error Codes

### Paginated List Response (Server-Side Pagination ONLY)
```json
{
  "data": [],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 142,
    "totalPages": 8
  }
}
```

### Unified Error Envelope (`GlobalExceptionFilter`)
```json
{
  "error": {
    "code": "BUDGET_EXCEEDED",
    "message": "Approving this expense exceeds the Engineering 2026-12 monthly budget limit.",
    "details": { "limitCents": 2500000, "spentCents": 2400000, "requestedCents": 150000 },
    "timestamp": "2026-12-16T10:30:00.000Z",
    "path": "/api/v1/expenses/exp_123/approve"
  }
}
```

### Canonical Error Codes
| HTTP | Code | Meaning |
| :---: | :--- | :--- |
| `400` | `VALIDATION_ERROR` | Zod schema or query parameter validation failed |
| `401` | `UNAUTHORIZED` | Missing, expired, or invalid token / credentials |
| `401` | `TOKEN_REUSE_DETECTED` | Rotated refresh token reused; entire session family revoked |
| `403` | `FORBIDDEN` | Insufficient role or revoked organization membership |
| `403` | `SELF_APPROVAL_FORBIDDEN` | Actor cannot approve/reject their own submitted expense |
| `404` | `NOT_FOUND` | Resource does not exist in the active organization |
| `409` | `IDEMPOTENCY_CONFLICT` | Same `Idempotency-Key` reused with a different request payload |
| `409` | `IDEMPOTENCY_IN_PROGRESS` | Another request with the same key is currently executing |
| `409` | `EXPENSE_CONFLICT_OR_ALREADY_FINALIZED` | Optimistic lock `version` mismatch or non-`PENDING` state |
| `422` | `BUDGET_NOT_CONFIGURED` | No budget exists for `(departmentId, period)` |
| `422` | `BUDGET_EXCEEDED` | Approval would exceed monthly `limitCents` (hard block) |
| `422` | `BUDGET_LIMIT_BELOW_SPENT` | Attempted to lower `limitCents` below current `spentCents` |
| `429` | `RATE_LIMIT_EXCEEDED` | Organization AI or API rate limit exceeded |

---

## 4. `/api/v1` Endpoint Catalog

### 4.1 Auth (`/api/v1/auth`)
- `POST /api/v1/auth/register` — Register new user + create initial Organization (`OWNER`)
- `POST /api/v1/auth/login` — Dual-Mode login (`X-Client-Type: web | mobile`)
- `POST /api/v1/auth/refresh` — Rotate refresh token (reads `HttpOnly` cookie for `web` or `{ refreshToken }` for `mobile`)
- `POST /api/v1/auth/logout` — Revoke current session & clear cookies
- `POST /api/v1/auth/logout-all` — Revoke all active sessions for current user
- `GET  /api/v1/auth/me` — Current user profile + active organization memberships
- `POST /api/v1/auth/demo/switch-role` — *(Enabled ONLY when `DEMO_MODE=true`)* Switch between seeded `Acme Tech GmbH` personas (`OWNER` / `FINANCE_MANAGER` / `EMPLOYEE`)

### 4.2 Organizations, Members & Departments
- `GET    /api/v1/organizations` — List organizations the user belongs to
- `POST   /api/v1/organizations` — Create new organization (caller becomes `OWNER`)
- `PATCH  /api/v1/organizations/current` — Update org settings (`OWNER`)
- `GET    /api/v1/organizations/members` — List org members (`OWNER`, `FINANCE_MANAGER`)
- `POST   /api/v1/organizations/members` — Add/invite member (`OWNER`)
- `PATCH  /api/v1/organizations/members/:memberId` — Update role/department (`OWNER`; bumps Redis `perm_version`)
- `DELETE /api/v1/organizations/members/:memberId` — Revoke membership (`OWNER`; triggers instant Redis revocation)
- `GET    /api/v1/departments` — List departments in active org (All roles)
- `POST   /api/v1/departments` — Create department (`OWNER`)
- `PATCH  /api/v1/departments/:id` — Rename department (`OWNER`)

### 4.3 Budgets (`/api/v1/budgets`)
- `GET /api/v1/budgets?period=YYYY-MM` — List budgets (`EMPLOYEE` scoped to own department only)
- `PUT /api/v1/budgets` — Upsert `(departmentId, period, limitCents)` (`OWNER`; enforces `limitCents >= spentCents`)

### 4.4 Expenses & Private Receipts (`/api/v1/expenses`)
- `POST  /api/v1/expenses/receipts/presign` — Generate short-lived MinIO/S3 Presigned PUT URL + `receiptKey` (All roles)
- `GET   /api/v1/expenses/:id/receipt-url` — Generate short-lived Presigned GET URL (Managers/Owner or submitting Employee)
- `POST  /api/v1/expenses` `[IDEM]` — Submit new expense (All roles)
- `GET   /api/v1/expenses` — Server-side paginated list (`?page&limit&status&departmentId&category&search&sortBy&sortOrder`; `EMPLOYEE` sees own only)
- `GET   /api/v1/expenses/:id` — Single expense details (`EMPLOYEE` own only)
- `PATCH /api/v1/expenses/:id` — Edit own expense while `PENDING` (requires `version`)
- `POST  /api/v1/expenses/:id/cancel` — Soft-cancel own expense while `PENDING` (sets `CANCELLED`)
- `POST  /api/v1/expenses/:id/approve` `[IDEM]` — Approve expense (`OWNER`, `FINANCE_MANAGER`; body `{ version }`; ACID + Locks + Outbox)
- `POST  /api/v1/expenses/:id/reject` `[IDEM]` — Reject expense (`OWNER`, `FINANCE_MANAGER`; body `{ version, rejectionReason }`; Outbox)

### 4.5 Ledger & Financial Analytics (`/api/v1/ledger`, `/api/v1/analytics`)
- `GET  /api/v1/ledger/entries` — Paginated ledger (`OWNER`, `FINANCE_MANAGER`; filters: `type`, `category`, `from`, `to`)
- `POST /api/v1/ledger/entries` `[IDEM]` — Record manual `INCOME` entry (`OWNER`, `FINANCE_MANAGER`)
- `POST /api/v1/ledger/entries/:id/reverse` `[IDEM]` — Append compensating reversal entry (`OWNER`, `FINANCE_MANAGER`)
- `GET  /api/v1/analytics/overview?period=YYYY-MM` — KPIs, 6-month Income vs. Expense series, department utilization (`OWNER`, `FINANCE_MANAGER`; Redis Cache-Aside + Jitter)

### 4.6 Audit Logs & Notifications
- `GET   /api/v1/audit-logs` — Paginated audit log (`OWNER`, `FINANCE_MANAGER`; filters: `entityType`, `action`, `actorId`)
- `GET   /api/v1/notifications` — Paginated user notifications for active org (All roles)
- `PATCH /api/v1/notifications/:id/read` — Mark single notification read
- `POST  /api/v1/notifications/read-all` — Mark all org notifications read

### 4.7 Async Jobs (`/api/v1/jobs`)
- `POST /api/v1/jobs/pdf-report` — Enqueue monthly PDF financial summary (`OWNER`, `FINANCE_MANAGER`; returns `202 Accepted`)
- `POST /api/v1/jobs/csv-import` `[IDEM]` — Enqueue bulk CSV ledger import from presigned `fileKey` (`OWNER`, `FINANCE_MANAGER`; returns `202 Accepted`)
- `GET  /api/v1/jobs` — List org async job records & statuses (`OWNER`, `FINANCE_MANAGER`)
- `GET  /api/v1/jobs/:id/download` — Presigned GET URL for completed PDF report (`OWNER`, `FINANCE_MANAGER`)

### 4.8 AI Financial Analyst (`/api/v1/ai`)
- `GET  /api/v1/ai/insights?period=YYYY-MM` — 3–5 Zod-validated structured insight cards (`OWNER`, `FINANCE_MANAGER`; Redis cached)
- `POST /api/v1/ai/chat` — **SSE (`text/event-stream`)** streaming financial Q&A (`OWNER`, `FINANCE_MANAGER`; Read-Only Tool Calling + per-org Redis rate limit)

---

## 5. `packages/contracts` Structure & Purity Contract
```text
packages/contracts/src/
├── index.ts                 # Barrel exports
├── errors.ts                # Canonical ErrorCode enum & ErrorEnvelopeSchema
├── pagination.ts            # PaginationQuerySchema & PaginatedResponse helper
├── money.ts                 # Pure integer-cents formatting helpers (EUR/USD)
├── events.schema.ts         # WebSocket & Domain event names + payload Zod schemas
├── auth.schema.ts           # Register, Login, Refresh, DemoSwitch schemas
├── organization.schema.ts   # Organization, Membership, Department schemas
├── budget.schema.ts         # UpsertBudget, BudgetResponse schemas
├── expense.schema.ts        # Create, Update, Approve, Reject, Presign, ExpenseResponse
├── ledger.schema.ts         # LedgerEntry, Reversal, AnalyticsOverview schemas
├── job.schema.ts            # PdfReport, CsvImport, AsyncJobRecord schemas
└── ai.schema.ts             # AiInsightCardSchema (Structured Output), AiChatRequestSchema
```
**Strict Purity Rule:** ZERO imports of `@nestjs/*`, `@prisma/*`, `fs`, `crypto`, `Buffer`, or browser globals inside `packages/contracts`.
