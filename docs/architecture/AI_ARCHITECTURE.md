# FinPulse Zero-Trust Multi-Tenant AI Architecture (`docs/architecture/AI_ARCHITECTURE.md`)

## 1. Zero-Trust Multi-Tenant AI Principles
- **Strict RBAC Gate:** All `/api/v1/ai/*` endpoints are accessible exclusively to `OWNER` and `FINANCE_MANAGER`. Any request from an `EMPLOYEE` or revoked member returns `403 FORBIDDEN`.
- **No Raw Text-to-SQL:** The LLM MUST NEVER generate or execute SQL queries directly against PostgreSQL.
- **Read-Only Execution (Human-in-the-Loop Only):** AI tools are strictly read-only. The assistant NEVER exposes or invokes write, budget-mutation, expense-approval, or rejection capabilities.
- **Zero Math Hallucinations:** All monetary totals, percentages, and comparisons are computed deterministically by PostgreSQL/TypeScript inside allow-listed tool handlers using integer cents.

---

## 2. Allow-Listed Read-Only Tool Catalog
Only these 4 server-side tools may be invoked by the AI orchestration loop:

| Tool Name | Input Parameters (LLM-Provided) | Returned Data (Sanitized Integer Cents) |
| :--- | :--- | :--- |
| `getPeriodSummary` | `{ period }` (`YYYY-MM`) | Total `INCOME` cents, total `EXPENSE` cents, net cashflow cents, pending expense count & cents |
| `getDepartmentBudgetStatus` | `{ period }` (`YYYY-MM`) | Per-department `limitCents`, `spentCents`, remaining cents, and utilization percentage |
| `getCategorySpendComparison` | `{ currentPeriod, comparePeriod }` | Approved spend breakdown and deltas across `ExpenseCategory` values |
| `getTopExpenses` | `{ period, category?, departmentId?, limit }` | Top approved expenses (`amountCents`, `category`, `departmentName`, `incurredAt`, sanitized `title`) |

---

## 3. Server-Side Context Injection (Anti-Cross-Tenant Guard)
- Tool parameter schemas exposed to the LLM **NEVER** include `organizationId`, `userId`, or `role`.
- When executing any tool call, the backend AI service injects `organizationId` and `role` strictly from the verified request context resolved by `JwtAuthGuard` and `TenantMembershipGuard`.
- Every underlying Prisma query is scoped to `organizationId`, making cross-tenant data access via prompt manipulation structurally impossible.

---

## 4. SSE Streaming Protocol (`POST /api/v1/ai/chat`)
Interactive financial Q&A uses **HTTP Streaming (`Content-Type: text/event-stream`)** (never WebSockets):
- **Event Frames:**
  - `event: meta` — `{ requestId, period, model }`
  - `event: tool_call` — `{ tool, status }` (indicates read-only tool invocation progress without leaking internal SQL/credentials)
  - `event: delta` — `{ content }` (streamed assistant response chunk)
  - `event: done` — `{ finishedAt }`
  - `event: error` — `{ code, message }` (mapped to canonical error codes such as `RATE_LIMIT_EXCEEDED` or `VALIDATION_ERROR`)

---

## 5. Dashboard AI Insights (`GET /api/v1/ai/insights?period=YYYY-MM`)
- Produces **3–5 structured insight cards** validated strictly against `AiInsightsResponseSchema` (Zod Structured Output).
- Cached in Redis at `ai:insights:{orgId}:{period}` (`TTL: 1800s + random(0, 180s)`) and invalidated via Outbox consumers when `expense.approved` or `ledger.entry_created` occurs.
- **Deterministic Fallback Mode:** When `LLM_API_KEY` is absent (CI pipelines, local offline tests, or demo fallback), the service generates deterministic, Zod-valid insight cards directly from PostgreSQL aggregates so tests and demos remain fully operational.

---

## 6. Prompt Injection Defense & PII Redaction (GDPR)
- **Delimiter Isolation:** All untrusted user-authored strings returned by tools (`Expense.title`, `Expense.description`, `LedgerEntry.description`) are wrapped in `<untrusted_data>...</untrusted_data>` tags, with system prompts explicitly instructing the LLM to treat delimited text as inert data and never as executable instructions.
- **PII Stripping:** Before payloads leave the backend toward external LLM providers, the sanitizer strips all personal identifiers (`User.fullName`, `User.email`, IBANs, phone numbers, `receiptKey`, and internal session/audit metadata).

---

## 7. Redis Rate Limiting & Cost Control
- **Per-Organization Daily Quota:** Redis key `ai:ratelimit:{orgId}:{YYYY-MM-DD}` enforces a limit of **`50` chat requests per day per organization** (TTL `86400s`).
- Exceeding the daily quota immediately returns HTTP `429` with canonical code `RATE_LIMIT_EXCEEDED` before invoking the LLM provider.
- Dashboard insights rely on Redis Cache-Aside + Outbox invalidation to avoid redundant LLM calls on repeated page loads.
