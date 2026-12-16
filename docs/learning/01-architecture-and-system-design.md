# مسیر ۱: معماری و طراحی سیستم (`01-architecture-and-system-design.md`)

## Monorepo & API Paradigms
- [ ] **مدیریت Monorepo و بیلد ایزوله** — Turborepo, pnpm workspaces, `turbo prune --docker`, Independent Deployment *(ربط به FinPulse: ساختار `apps/api` و `packages/*` و ایمیج Docker در فاز ۰ و ۵)*
- [ ] **طراحی قراردادمحور (Contract-First)** — Zod, `nestjs-zod`, `createZodDto`, OpenAPI / Swagger, `packages/contracts` purity *(ربط به FinPulse: قراردادهای `/api/v1` و مستندسازی `/api/docs` در `API_CONTRACTS.md`)*
- [ ] **مقایسه پارادایم‌های API** — `REST` vs `GraphQL` (`N+1`, `DataLoader`) vs `tRPC` vs `gRPC` (`Protobuf`, `HTTP/2`) *(ربط به FinPulse: انتخاب REST + Zod به جای GraphQL و tRPC در `ADR-001`)*
- [ ] **نسخه‌گذاری API و سازگاری رو‌به‌عقب** — URI Versioning (`/api/v1`), Breaking Changes, Backward Compatibility *(ربط به FinPulse: نسخه‌گذاری `/api/v1` در `main.ts` و `API_CONTRACTS.md`)*

## Backend Macro & Internal Architecture
- [ ] **مقایسه ماکرو-معماری‌های بکاند** — Monolith vs Modular Monolith vs Microservices *(ربط به FinPulse: ماژول‌های ایزوله `src/modules/` در `OVERVIEW.md` و `ADR-002`)*
- [ ] **معماری داخلی ماژول‌ها** — Layered Architecture vs Clean / Hexagonal Architecture (`Ports & Adapters`) *(ربط به FinPulse: ایزوله‌سازی `infrastructure/` از منطق دامنه بدون بویلرپلیت اضافی)*
- [ ] **طراحی دامنه‌محور استراتژیک (Strategic DDD)** — `Core Domain` vs `Supporting Domain`, Bounded Contexts, Module Facades *(ربط به FinPulse: تفکیک هسته مالی `expenses`/`budgets`/`ledger` از `organizations`)*
- [ ] **الگوی CQRS و سطوح سه‌گانه آن** — Same-DB CQRS-Lite, Read Replica CQRS, Event-Sourced CQRS *(ربط به FinPulse: جداسازی `commands/` و `queries/` در ماژول‌های مالی)*
- [ ] **معماری رویدادمحور (Event-Driven Architecture)** — Domain Events, Eventual Consistency, Pub/Sub vs Persistent Events *(ربط به FinPulse: مصرف رویدادها در `audit`، `realtime` و ابطال کش `ai`/`ledger`)*

## Distributed Reliability & Financial Patterns
- [ ] **مسئله Dual-Write و الگوی Transactional Outbox** — Polling Relay, Partial Index, `SKIP LOCKED`, `LISTEN/NOTIFY`, CDC / `Debezium` *(ربط به FinPulse: جدول `OutboxEvent` + ایندکس جزئی `idx_outbox_events_pending` در فاز ۳)*
- [ ] **تضمین تحویل و مصرف‌کنندگان Idempotent** — `At-Least-Once` vs `Exactly-Once`, `Idempotent Consumers`, Deduplication Keys *(ربط به FinPulse: کلید یکتای `@@unique([eventId, recipientId])` در `Notification` و `AuditConsumer`)*
- [ ] **الگوی Idempotency به سبک Stripe** — `Idempotency-Key`, `Recovery Points`, `Atomic Phases`, Payload SHA-256 Hash *(ربط به FinPulse: جدول `IdempotencyRecord` و `IdempotencyInterceptor` روی اندپوینت‌های `[IDEM]`)*
- [ ] **نقد قفل‌های توزیع‌شده و Fencing Tokens** — Martin Kleppmann critique of `Redlock`, GC Pauses, `Fencing Tokens` *(ربط به FinPulse: اتکا به قفل‌های PostgreSQL و `UNIQUE` به جای Redlock در `AGENTS.md`)*
- [ ] **مقایسه Event Sourcing با State + Immutable Ledger** — `Replay`, `Snapshots`, `Upcasting`, `Crypto-Shredding` vs `Append-Only Ledger` *(ربط به FinPulse: نگه‌داشتن وضعیت در `Expense` در کنار `LedgerEntry` و `AuditLog` تغییرناپذیر)*
- [ ] **طراحی امن Webhookها** — HMAC Signature, Timestamp Replay Protection, Exponential Retry & Verification *(ربط به FinPulse: الگوی مرجع برای یکپارچه‌سازی‌های مالی پس از v1)*

## Resilience & Traffic Control
- [ ] **الگوریتم‌های Rate Limiting در Redis** — `Fixed Window`, `Sliding Window`, `Token Bucket`, `Leaky Bucket` *(ربط به FinPulse: سهمیه روزانه `ai:ratelimit:{orgId}:{YYYY-MM-DD}` در فاز ۵)*
- [ ] **تاب‌آوری سرویس‌های بیرونی و مدیریت بار** — `Circuit Breaker`, `Exponential Backoff + Jitter`, `Bulkhead`, `Timeout Budgets` *(ربط به FinPulse: ریتری Outbox/BullMQ و کنترل فراخوانی‌های S3/MinIO و LLM)*
