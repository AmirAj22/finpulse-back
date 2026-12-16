# مسیر ۲: دیتابیس، همزمانی، کشینگ و صف‌ها (`02-databases-caching-and-queues.md`)

## PostgreSQL Concurrency & Locking
- [ ] **مکانیزم MVCC و سطوح Isolation در PostgreSQL** — `MVCC`, `Read Uncommitted`, `Read Committed`, `Repeatable Read`, `Serializable / SSI` *(ربط به FinPulse: رفتار تراکنش‌های همزمان داخل Prisma `$transaction`)*
- [ ] **ناهنجاری‌های همزمانی و قفل‌گذاری مالی** — `Lost Update`, `Write Skew`, `Optimistic Locking` (`version`) vs `Pessimistic Locking` (`SELECT ... FOR UPDATE`) *(ربط به FinPulse: قفل دوگانه روی `Budget` و `Expense` در `ApproveExpenseCommand`)*
- [ ] **جلوگیری از Deadlock و قیدهای سلامت داده** — Deterministic Lock Ordering (`id ASC`), Financial `CHECK Constraints` (`spentCents <= limitCents`) *(ربط به FinPulse: قیدهای SQL در `DATA_MODEL.md` و ترتیب قفل‌گذاری در `AGENTS.md`)*

## Indexes, Query Tuning & Pagination
- [ ] **انواع ایندکس و طراحی چندمستاجری** — `B-Tree`, `Composite Index` (`organizationId` first), `Partial Index`, `GIN`, `Covering Index` *(ربط به FinPulse: ایندکس‌های ترکیبی جداول مستاجر و `idx_outbox_events_pending`)*
- [ ] **تحلیل کوئری و پاکسازی حافظه PostgreSQL** — `EXPLAIN (ANALYZE, BUFFERS)`, `VACUUM`, `MVCC Bloat` *(ربط به FinPulse: تیونینگ گزارش‌های `LedgerAnalyticsQuery` و جداول پرنوشت مثل `OutboxEvent`)*
- [ ] **الگوهای صفحه‌بندی سمت سرور** — `Offset Pagination` (`page/limit`) vs `Keyset / Cursor Pagination` *(ربط به FinPulse: صفحه‌بندی `/expenses`، `/ledger/entries` و `/audit-logs`)*

## Scaling & Multi-Tenancy
- [ ] **تکثیر و مقیاس‌پذیری خواندن در PostgreSQL** — `Primary + Read Replicas`, `WAL Streaming`, Async vs Sync, `Replication Lag`, `Read-Your-Own-Writes`, `Failover` *(ربط به FinPulse: توسعه مسیر `queries/` و آگاهی از تاخیر تکثیر)*
- [ ] **معماری‌های ایزوله‌سازی Multi-Tenancy** — `DB-per-Tenant`, `Schema-per-Tenant`, `Row-Level Isolation` (`organizationId`) *(ربط به FinPulse: ایزوله‌سازی سطری با `organizationId` در کل اسکیمای `DATA_MODEL.md`)*
- [ ] **ایزوله‌سازی با PostgreSQL RLS و PgBouncer** — `PostgreSQL RLS` + `Prisma`, `PgBouncer Transaction Pooling`, تله `SET` vs `SET LOCAL` *(ربط به FinPulse: مدیریت امن کانکشن‌پول و کانتکست مستاجر در پروداکشن)*

## Zero-Downtime Migrations & Cache Evolution
- [ ] **مایگریشن‌های بدون قطعی (Zero-Downtime)** — `Expand-and-Contract`, `lock_timeout`, `CREATE INDEX CONCURRENTLY`, `NOT VALID` + `VALIDATE CONSTRAINT`, `Online Batched Backfill` *(ربط به FinPulse: تغییر امن `schema.prisma` و مایگریشن‌های SQL در پروداکشن)*
- [ ] **مدیریت تغییر نسخه کش بدون اختلال** — `Cache Versioning` (جایگزین `FLUSHALL` / `FLUSHDB` در Redis) *(ربط به FinPulse: ارتقای ایمن ساختار کلیدهای `analytics:overview` و `ai:insights`)*

## Caching & Hardened BullMQ
- [ ] **الگوهای کشینگ Redis و باطل‌سازی** — `Cache-Aside`, `Write-Through`, `Write-Behind`, `Refresh-Ahead`, `Event-Driven Cache Invalidation` *(ربط به FinPulse: کش داشبورد و ابطال از Outbox؛ ممنوعیت Write-Behind)*
- [ ] **جلوگیری از هجوم به دیتابیس در کش** — `Cache Stampede / Thundering Herd` (`Mutex` + `TTL Jitter`) *(ربط به FinPulse: Jitter در کش `analytics:overview` و `ai:insights` در `REALTIME_AND_JOBS.md`)*
- [ ] **سخت‌سازی صف‌های BullMQ در پروداکشن** — `Stalled Jobs`, `lockDuration`, `Sandboxed Processors`, `deduplication` vs `jobId`, `maxmemory-policy noeviction` و `AOF` *(ربط به FinPulse: صف‌های ایزوله `finpulse-pdf-reports` و `finpulse-csv-imports` در فاز ۴)*
