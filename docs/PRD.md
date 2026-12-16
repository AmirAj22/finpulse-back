# FinPulse — Product Requirements Document (`docs/PRD.md`)

## 1. Product Vision & Overview
**FinPulse** is a multi-tenant B2B Corporate Financial & Expense Management platform designed for startups, agencies, and SMBs. It enables organizations to define departmental monthly budgets, manage employee expense submissions with receipt attachments, enforce real-time financial approvals, maintain an immutable income/expense ledger with full audit trails, export async financial reports, and query real-time financial analytics via a Zero-Trust AI Financial Assistant.

## 2. User Roles & Permissions Matrix (RBAC)
Every user may belong to one or more Organizations (`Workspace`), holding one role per organization:

| Capability | `OWNER` | `FINANCE_MANAGER` | `EMPLOYEE` |
| :--- | :---: | :---: | :---: |
| Manage organization settings & base currency | ✅ | ❌ | ❌ |
| Invite / remove members & change roles | ✅ | ❌ | ❌ |
| Create / update departments | ✅ | ❌ | ❌ |
| Create / increase / adjust monthly department budgets | ✅ | View Only | View Own Dept |
| Submit expense requests (with private receipt upload) | ✅ | ✅ | ✅ |
| Edit / cancel own expense (ONLY while `PENDING`) | ✅ | ✅ | ✅ |
| View all organization expenses | ✅ | ✅ | ❌ (Own Only) |
| Approve / reject expenses | ✅* | ✅* | ❌ |
| Record manual `INCOME` or ledger reversal entries | ✅ | ✅ | ❌ |
| View full Ledger, P&L summaries & Analytics | ✅ | ✅ | ❌ |
| View Audit Logs (`AuditLog`) | ✅ | ✅ (Read-Only) | ❌ |
| Trigger PDF Financial Report export / Bulk CSV import | ✅ | ✅ | ❌ |
| Use AI Financial Insights & AI Chat (SSE) | ✅ | ✅ | ❌ |

*\*Subject to the Self-Approval Prohibition rule below.*

## 3. Core Business Rules & Domain Invariants (STRICT)

### 3.1 Expense Lifecycle & State Machine
- Valid states: `PENDING` → `APPROVED` | `REJECTED` | `CANCELLED`.
- `APPROVED`, `REJECTED`, and `CANCELLED` are **terminal states**; once transitioned, an expense can NEVER be edited, deleted, or transitioned again (`409 EXPENSE_CONFLICT_OR_ALREADY_FINALIZED`).
- Employees may edit or soft-cancel (`CANCELLED`) their own expense **ONLY** while `status === 'PENDING'`.
- Transitioning an expense to `REJECTED` **MUST** include a non-empty `rejectionReason` (minimum 5 characters; otherwise `400 VALIDATION_ERROR`).
- Receipt uploads are optional on creation (or attachable while `PENDING`) via private S3/MinIO Presigned URLs.

### 3.2 Self-Approval Prohibition
- A user **MUST NOT** approve or reject an expense that they submitted themselves (`expense.submittedById === actor.userId` → return `403 SELF_APPROVAL_FORBIDDEN`).
- **Sole-Approver Exception:** An `OWNER` may self-approve ONLY if no other active `OWNER` or `FINANCE_MANAGER` membership exists in that organization.

### 3.3 Hard Budget Enforcement
- Every expense is assigned to a `Department` and mapped to an accounting period (`YYYY-MM`, derived from `expense.incurredAt` in UTC).
- If no `Budget` record exists for `(organizationId, departmentId, period)` at approval time → reject approval with `422 BUDGET_NOT_CONFIGURED`.
- **Hard Block on Overspend:** If `budget.spentCents + expense.amountCents > budget.limitCents` → reject approval with `422 BUDGET_EXCEEDED`. Approval cannot proceed until an `OWNER` raises the department's `limitCents` for that period.
- An `OWNER` **MUST NOT** reduce a budget's `limitCents` below its current `spentCents` (`422 BUDGET_LIMIT_BELOW_SPENT`).

### 3.4 Immutable Ledger & Accounting Rules
- Upon transitioning an expense to `APPROVED`, the system MUST atomically (in the same DB transaction):
  1. Increment `Budget.spentCents` by `expense.amountCents`.
  2. Insert an append-only `LedgerEntry` (`type: EXPENSE`, linked via unique `expenseId`).
- `OWNER` and `FINANCE_MANAGER` can record `INCOME` entries directly into `LedgerEntry`.
- Ledger entries are **never updated or deleted**. Any accounting correction MUST be recorded as a new compensating reversal entry referencing `reversalOfId`.

### 3.5 Real-Time & Persistent Notifications
- **On `expense.submitted`:** Persist a notification and push a live WebSocket event to all `OWNER` and `FINANCE_MANAGER` members of the organization.
- **On `expense.approved` / `expense.rejected`:**
  1. Persist a notification and push a live WebSocket event to the submitting `EMPLOYEE`.
  2. Broadcast a live budget/analytics update event to the organization's manager room (`org:{orgId}:managers`).
- Offline users MUST see missed notifications from the persisted `Notification` table upon next login.

### 3.6 Async Background Jobs (PDF Export & CSV Import)
- **Monthly Financial Report (PDF):** Managers/Owners request a PDF summary for a given month (`YYYY-MM`). Processed asynchronously via BullMQ, uploaded to private MinIO/S3, and delivered via notification + short-lived Presigned GET URL.
- **Bulk CSV Import:** Managers/Owners upload a CSV of historical income/expense ledger entries. Processed asynchronously via BullMQ with row-level validation, returning counts of imported vs. failed rows.

### 3.7 AI Financial Assistant (Scope & Access)
- **Access:** Strictly restricted to `OWNER` and `FINANCE_MANAGER` (`EMPLOYEE` receives `403`).
- **Dashboard AI Insights:** Generates 3–5 structured insight cards cached in Redis and invalidated on financial changes.
- **Interactive Financial Chat (SSE):** Answers natural-language questions strictly using read-only database tools. AI NEVER modifies data or approves expenses.

## 4. Demo & Seed Data Specification
The database seed script MUST provision:
- **Organization:** `Acme Tech GmbH` (`baseCurrency: "EUR"`).
- **Departments:** `Engineering`, `Marketing`, `Operations`.
- **Demo Accounts:**
  - `owner@acmetech.demo` (`OWNER`)
  - `finance@acmetech.demo` (`FINANCE_MANAGER`)
  - `employee@acmetech.demo` (`EMPLOYEE`, assigned to `Engineering`)
- **Historical Data:** 3 consecutive months of realistic monthly budgets, `INCOME` ledger entries, approved `Expense` records (with realistic spikes for AI Insights), and **3 `PENDING` expenses** ready for live approval testing.

## 5. Explicit Scope Boundaries (v1)
- **In-Scope:** Multi-tenant Organizations, Memberships, Dual-Mode Auth, RBAC; Departments & Monthly Budgets; Expense Submissions, Private Receipt Presigned Uploads, Real-Time Approvals; Immutable Ledger & Audit Trail; Analytics Aggregations; Async PDF Export & Bulk CSV Import (BullMQ); Zero-Trust AI Insights & SSE Chat (Read-Only Tool Calling).
- **Out-of-Scope (DO NOT BUILD in v1):** External Client Invoicing; Real bank transfers/Stripe payouts; Payroll/HR/Tax filing; Real-time multi-currency FX conversion; RAG / Vector search over policy PDFs (reserved for v2).
