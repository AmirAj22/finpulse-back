---
name: finpulse-financial-tx
description: Use when writing or modifying any code, transaction, or test touching Expense, Budget, LedgerEntry, AuditLog, OutboxEvent, or IdempotencyRecord.
---

# FinPulse Financial Transaction & Concurrency Rules

Follow `apps/api/AGENTS.md` §3 and `docs/architecture/DATA_MODEL.md` §3–4 strictly. Financial invariants are non-negotiable.

## 1. Money & Append-Only Accounting
- Represent all monetary values as **integer cents** (`amountCents`, `limitCents`, `spentCents`) paired with ISO currency (`"EUR"`). Never use `Float` or floating-point arithmetic.
- Treat `LedgerEntry` and `AuditLog` as strictly **Append-Only** (never execute `UPDATE` or `DELETE`). Accounting corrections must insert a new compensating entry referencing `reversalOfId`.
- Rely on `LedgerEntry.expenseId @unique` and SQL `CHECK` constraints (`spentCents <= limitCents`, `amountCents > 0`) as final database guards.

## 2. ACID `$transaction`, Dual Locking & Zero External I/O
Execute `ApproveExpenseCommand` and similar financial mutations inside a short `prisma.$transaction`:
1. Verify live `Membership` (`OWNER` or `FINANCE_MANAGER`) and enforce Self-Approval Prohibition (`403 SELF_APPROVAL_FORBIDDEN`, unless Sole-Approver `OWNER` exception applies).
2. **Pessimistic Lock on `Budget`:** `SELECT id, "limitCents", "spentCents" FROM "Budget" WHERE "organizationId" = $1 AND "departmentId" = $2 AND period = $3 FOR UPDATE` (missing → `422 BUDGET_NOT_CONFIGURED`; `spentCents + amountCents > limitCents` → `422 BUDGET_EXCEEDED`).
3. **Optimistic Lock on `Expense`:** `updateMany` with `WHERE id = ? AND organizationId = ? AND version = ? AND status = 'PENDING'` and `version: { increment: 1 }` (`count === 0` → `409 EXPENSE_CONFLICT_OR_ALREADY_FINALIZED`).
4. **Deterministic Lock Order:** When locking multiple rows, always acquire locks in `id ASC` order to prevent deadlocks.
5. **No External I/O:** Never call S3/MinIO, LLM providers, Socket.io, Email, or external HTTP inside an open `$transaction` or `FOR UPDATE` lock.

## 3. Transactional Outbox & PostgreSQL Idempotency
- Insert `OutboxEvent` rows inside the **exact same `$transaction`** as the financial state change.
- Outbox workers MUST poll with `SELECT ... FOR UPDATE SKIP LOCKED` (backed by partial index `idx_outbox_events_pending`), and all consumers must be idempotent.
- Protect `[IDEM]` endpoints with `Idempotency-Key` + `IdempotencyRecord` (`@@unique([organizationId, key, endpoint])`) and canonical payload SHA-256 hash (`409 IDEMPOTENCY_CONFLICT` on mismatch; `409 IDEMPOTENCY_IN_PROGRESS` while locked). Never rely solely on Redis (`Redlock` or BullMQ `jobId`) as final deduplication truth.

## 4. Mandatory Concurrency & Invariant Tests
Every financial mutation slice must include real-PostgreSQL `Promise.all` tests proving:
- Two concurrent approvals for the same expense → strictly 1 `200`, 1 `409`.
- Two concurrent approvals exceeding `Budget.limitCents` → strictly 1 succeeds, 1 `422 BUDGET_EXCEEDED`, `spentCents <= limitCents`.
- Duplicate `Idempotency-Key` replays on identical payload and returns `409` on altered payload.
