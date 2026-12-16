# ADR-002: Modular Monolith, CQRS-Lite & Transactional Outbox

## Status
Accepted (2026-12-16)

## Context
FinPulse integrates tightly coupled financial workflows—expense approvals, monthly budget enforcement, immutable ledger entries, audit trails, real-time notifications, cache invalidation, and background jobs—that demand strict ACID guarantees.

Running distributed microservices in v1 would introduce network partitions, distributed sagas, and deployment complexity without meaningful scale benefits.

## Decision
- Build `apps/api` as a **Modular Monolith** with strictly isolated modules under `src/modules/` (`auth`, `organizations`, `budgets`, `expenses`, `ledger`, `outbox`, `audit`, `realtime`, `jobs`, `ai`).
- Forbid direct cross-module table writes or private service imports; allow synchronous cross-module reads only via exported Public Service Facades.
- Apply **CQRS-Lite** selectively inside `expenses/`, `budgets/`, and `ledger/`: transactional `commands/` separate from Redis-cached analytical `queries/`.
- Record cross-module side effects as `OutboxEvent` rows inside the same PostgreSQL `$transaction`, relayed via `SELECT ... FOR UPDATE SKIP LOCKED` (`idx_outbox_events_pending`) to idempotent consumers.

## Consequences

### Positive
- Eliminates dual-write race conditions between PostgreSQL commits and Redis/WebSocket/audit side effects.
- Keeps external I/O (`Socket.io`, Redis, S3, LLM) completely outside open PostgreSQL transactions and row locks.
- Preserves clean module seams if heavy processors (`jobs`, `ai`) are extracted later.

### Trade-offs & Guardrails
- Downstream side effects (`AuditLog`, `Notification`, cache invalidation) are eventually consistent within relay polling intervals.
- Every outbox consumer MUST be strictly idempotent (e.g., `@@unique([eventId, recipientId])` on `Notification`).
