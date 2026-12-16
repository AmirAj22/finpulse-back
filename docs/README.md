# FinPulse Product & Backend Documentation

Authoritative index and reading guide for FinPulse product requirements, backend architecture, security standards, and architectural decision records.

## Mandatory Baseline (Read Before Any Task)

Every coding agent working on the FinPulse backend (`apps/api` or `packages/contracts`) **must** read these baseline documents first:

1. [`apps/api/AGENTS.md`](../apps/api/AGENTS.md) — Non-negotiable backend guardrails and red lines
2. [`docs/PRD.md`](./PRD.md) — Product requirements, roles, business rules, and v1 boundaries
3. [`docs/architecture/OVERVIEW.md`](./architecture/OVERVIEW.md) — Modular monolith topology, folder structure, and CQRS-lite boundaries

---

## Documentation Routing Table

Before modifying or implementing a backend domain, read the listed documents in order:

| Domain | Required Reading (In Order) | Primary Scope |
| :--- | :--- | :--- |
| **Auth** | 1. [`apps/api/AGENTS.md`](../apps/api/AGENTS.md)<br>2. [`docs/PRD.md`](./PRD.md)<br>3. [`docs/architecture/SECURITY_AND_AUTH.md`](./architecture/SECURITY_AND_AUTH.md)<br>4. [`docs/architecture/DATA_MODEL.md`](./architecture/DATA_MODEL.md)<br>5. [`docs/architecture/API_CONTRACTS.md`](./architecture/API_CONTRACTS.md)<br>6. [`docs/adr/004-dual-mode-auth-rotation.md`](./adr/004-dual-mode-auth-rotation.md) | Dual-Mode Hybrid Auth, Argon2id/HMAC-SHA256, token rotation & reuse detection, anti-IDOR, Redis instant revocation, presigned URLs |
| **Expenses/Budgets** | 1. [`apps/api/AGENTS.md`](../apps/api/AGENTS.md)<br>2. [`docs/PRD.md`](./PRD.md)<br>3. [`docs/architecture/OVERVIEW.md`](./architecture/OVERVIEW.md)<br>4. [`docs/architecture/DATA_MODEL.md`](./architecture/DATA_MODEL.md)<br>5. [`docs/architecture/API_CONTRACTS.md`](./architecture/API_CONTRACTS.md)<br>6. [`docs/architecture/SECURITY_AND_AUTH.md`](./architecture/SECURITY_AND_AUTH.md)<br>7. [`docs/adr/001-monorepo-and-contracts.md`](./adr/001-monorepo-and-contracts.md)<br>8. [`docs/adr/003-financial-locking-ledger.md`](./adr/003-financial-locking-ledger.md) | Multi-tenant expense & budget workflows, integer-cents math, optimistic/pessimistic locking, REST/Zod contracts, tenant isolation |
| **Ledger/Outbox** | 1. [`apps/api/AGENTS.md`](../apps/api/AGENTS.md)<br>2. [`docs/architecture/OVERVIEW.md`](./architecture/OVERVIEW.md)<br>3. [`docs/architecture/DATA_MODEL.md`](./architecture/DATA_MODEL.md)<br>4. [`docs/architecture/REALTIME_AND_JOBS.md`](./architecture/REALTIME_AND_JOBS.md)<br>5. [`docs/adr/002-modular-monolith-outbox.md`](./adr/002-modular-monolith-outbox.md)<br>6. [`docs/adr/003-financial-locking-ledger.md`](./adr/003-financial-locking-ledger.md) | Append-only financial ledger, transactional outbox relay, idempotency keys, CQRS-lite module boundaries |
| **Realtime/Jobs** | 1. [`apps/api/AGENTS.md`](../apps/api/AGENTS.md)<br>2. [`docs/architecture/REALTIME_AND_JOBS.md`](./architecture/REALTIME_AND_JOBS.md)<br>3. [`docs/architecture/DATA_MODEL.md`](./architecture/DATA_MODEL.md)<br>4. [`docs/architecture/SECURITY_AND_AUTH.md`](./architecture/SECURITY_AND_AUTH.md)<br>5. [`docs/adr/002-modular-monolith-outbox.md`](./adr/002-modular-monolith-outbox.md)<br>6. [`docs/adr/005-realtime-ws-vs-ai-sse.md`](./adr/005-realtime-ws-vs-ai-sse.md) | Socket.io + Redis Pub/Sub adapter, tenant rooms & events, offline notification persistence, `noeviction` BullMQ & sandboxed PDF/CSV workers |
| **AI** | 1. [`apps/api/AGENTS.md`](../apps/api/AGENTS.md)<br>2. [`docs/PRD.md`](./PRD.md)<br>3. [`docs/architecture/AI_ARCHITECTURE.md`](./architecture/AI_ARCHITECTURE.md)<br>4. [`docs/architecture/SECURITY_AND_AUTH.md`](./architecture/SECURITY_AND_AUTH.md)<br>5. [`docs/architecture/DATA_MODEL.md`](./architecture/DATA_MODEL.md)<br>6. [`docs/architecture/API_CONTRACTS.md`](./architecture/API_CONTRACTS.md)<br>7. [`docs/adr/005-realtime-ws-vs-ai-sse.md`](./adr/005-realtime-ws-vs-ai-sse.md) | Zero-trust multi-tenant AI, allow-listed read-only tools, server-side context injection, SSE streaming, prompt injection defense, PII redaction, Redis caching/rate limiting |
| **Contracts & Roadmap** | 1. [`apps/api/AGENTS.md`](../apps/api/AGENTS.md)<br>2. [`docs/ROADMAP.md`](./ROADMAP.md)<br>3. [`docs/architecture/OVERVIEW.md`](./architecture/OVERVIEW.md)<br>4. [`docs/architecture/API_CONTRACTS.md`](./architecture/API_CONTRACTS.md)<br>5. [`docs/adr/001-monorepo-and-contracts.md`](./adr/001-monorepo-and-contracts.md) | `/api/v1` headers & error envelope, `packages/contracts` purity rules, phased backend tasks & Definition of Done |

---

## Architecture Decision Records (ADRs)

Do not deviate from these settled decisions without an explicit ADR superseding them:

- [`001-monorepo-and-contracts.md`](./adr/001-monorepo-and-contracts.md) — Monorepo Structure & REST/Zod/OpenAPI Contracts
- [`002-modular-monolith-outbox.md`](./adr/002-modular-monolith-outbox.md) — Modular Monolith, CQRS-lite & Transactional Outbox
- [`003-financial-locking-ledger.md`](./adr/003-financial-locking-ledger.md) — Integer Cents, Financial Locking & Immutable Ledger
- [`004-dual-mode-auth-rotation.md`](./adr/004-dual-mode-auth-rotation.md) — Dual-Mode Hybrid Auth & Refresh Token Rotation
- [`005-realtime-ws-vs-ai-sse.md`](./adr/005-realtime-ws-vs-ai-sse.md) — Socket.io + Redis for Realtime Events vs. SSE for AI Streaming

---

## Personal Study Syllabus (`docs/learning/`)

> **Agent Notice:** `docs/learning/` is **Human Study Only** — coding agents MUST ignore it during code generation to avoid context bloat.
