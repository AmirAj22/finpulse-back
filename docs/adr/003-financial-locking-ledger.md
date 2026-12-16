# ADR-003: Integer Cents, Financial Locking & Immutable Ledger

## Status
Accepted (2026-12-16)

## Context
Corporate financial tracking cannot tolerate IEEE-754 floating-point drift, concurrent double-approvals, lost budget updates, or mutable historical accounting records.

Application-level checks or Redis locks alone are insufficient under parallel HTTP retries or simultaneous manager approvals against PostgreSQL.

## Decision
- Store all monetary amounts (`amountCents`, `limitCents`, `spentCents`) strictly as **PostgreSQL integer cents** with ISO currency codes (`"EUR"`), guarded by raw SQL `CHECK` constraints (`spentCents <= limitCents`, `amountCents > 0`).
- Execute `ApproveExpenseCommand` inside a single short `$transaction` combining **Pessimistic Locking** (`SELECT ... FOR UPDATE` on `Budget`) and **Optimistic Locking** (`Expense.version` + `status = 'PENDING'` → `409 EXPENSE_CONFLICT_OR_ALREADY_FINALIZED`).
- Keep `LedgerEntry` and `AuditLog` strictly **Append-Only** (never `UPDATE` or `DELETE`; corrections use compensating `reversalOfId` entries), backed by `LedgerEntry.expenseId @unique`.
- Enforce HTTP mutation deduplication via `IdempotencyRecord` (`@@unique([organizationId, key, endpoint])` + SHA-256 request hash).

## Consequences

### Positive
- Prevents floating-point rounding bugs and enforces hard budget limits physically inside PostgreSQL.
- Guarantees at most one ledger entry and one budget deduction per approved expense under high concurrency.
- Produces an immutable, auditable accounting history suitable for financial review.

### Trade-offs & Guardrails
- Row locks on `Budget` serialize concurrent approvals for the same `(organizationId, departmentId, period)`, requiring fast transactions with zero external I/O.
- Locking multiple rows MUST follow deterministic `id ASC` ordering to avoid deadlocks.
