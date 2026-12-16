# FinPulse Realtime Messaging & Background Jobs (`docs/architecture/REALTIME_AND_JOBS.md`)

## 1. Socket.io & Redis Pub/Sub Adapter
- **Transport & Namespace:** `Socket.io` server mounted on namespace `/realtime` using `@socket.io/redis-adapter` for horizontal scaling across multiple `apps/api` instances.
- **Handshake Authentication & Anti-IDOR:**
  - Clients authenticate during the WebSocket handshake via `Authorization: Bearer <accessToken>`, Socket.io `auth.token`, or the `access_token` `HttpOnly` cookie.
  - Before joining any room, the gateway resolves `organizationId`, verifies `ACTIVE` `Membership` for `(userId, organizationId)`, and checks Redis `auth:revoked:{orgId}:{userId}`. Unauthorized or revoked connections are disconnected immediately.

---

## 2. Rooms & Typed Event Contracts
Room names and event payloads are typed in `packages/contracts/src/events.schema.ts`:

| Room Pattern | Eligible Subscribers | Purpose |
| :--- | :--- | :--- |
| `org:{orgId}:managers` | `OWNER`, `FINANCE_MANAGER` in `orgId` | Live approvals queue, budget utilization updates, org job completions |
| `user:{userId}:org:{orgId}` | Specific user `userId` in `orgId` | Personal expense status updates, user-specific notifications & job downloads |

**Typed WebSocket Events:**
- `expense.submitted` → emitted to `org:{orgId}:managers`
- `expense.approved` → emitted to `user:{submittedById}:org:{orgId}` and `org:{orgId}:managers`
- `expense.rejected` → emitted to `user:{submittedById}:org:{orgId}` and `org:{orgId}:managers`
- `budget.updated` → emitted to `org:{orgId}:managers`
- `job.completed` → emitted to `org:{orgId}:managers` and `user:{requestedById}:org:{orgId}`
- `notification.created` → emitted to `user:{recipientId}:org:{orgId}`

---

## 3. Outbox Relay & Offline Notifications Persistence
Pub/Sub is ephemeral and NEVER trusted alone for delivery:
1. Domain mutations persist an `OutboxEvent` inside the exact same PostgreSQL `$transaction` as the financial state change.
2. The Outbox Relay Worker polls `PENDING` rows using `SELECT ... FOR UPDATE SKIP LOCKED` (backed by partial index `idx_outbox_events_pending`), applies exponential backoff with Jitter on failure, and dispatches to idempotent consumers.
3. **Offline Guarantee:** `NotificationConsumer` inserts persistent rows into `Notification` (enforcing `@@unique([eventId, recipientId])` for idempotency) **BEFORE** emitting `notification.created` and domain events to Socket.io rooms.
4. Reconnecting or offline users retrieve missed notifications via `GET /api/v1/notifications` and acknowledge them via `PATCH /api/v1/notifications/:id/read` or `POST /api/v1/notifications/read-all`.

---

## 4. Redis Caching Strategy (Cache-Aside + Jitter + Event-Driven Invalidation)
Operational write paths NEVER read from Redis cache. Analytical read paths use Cache-Aside with random TTL Jitter to prevent cache stampedes, invalidated asynchronously by Outbox consumers:

| Cache Key | TTL Policy | Invalidated By (Outbox Events) |
| :--- | :--- | :--- |
| `analytics:overview:{orgId}:{period}` | `300s + random(0, 60s)` | `expense.approved`, `ledger.entry_created`, `budget.updated` |
| `ai:insights:{orgId}:{period}` | `1800s + random(0, 180s)` | `expense.approved`, `ledger.entry_created` |

---

## 5. Hardened BullMQ Infrastructure & Sandboxed Workers
- **Redis Configuration:** Queue Redis MUST run with `--appendonly yes` (AOF persistence) and `--maxmemory-policy noeviction` so BullMQ job locks and state keys are never evicted under memory pressure.
- **Lifecycle Tracking:** Every enqueued background job creates an `AsyncJobRecord` (`QUEUED` → `PROCESSING` → `COMPLETED` | `FAILED`) tracked in PostgreSQL and exposed via `GET /api/v1/jobs`.
- **Sandboxed / Isolated Queues:** CPU-intensive processors run in sandboxed/isolated BullMQ workers so the NestJS HTTP/WebSocket event loop never stalls lock renewals:
  1. **`finpulse-pdf-reports`:**
     - Triggered by `POST /api/v1/jobs/pdf-report` (`OWNER`, `FINANCE_MANAGER`; returns `202 Accepted`).
     - Concurrency `2`, attempts `3`, exponential backoff.
     - Aggregates monthly ledger/budget data, renders PDF report, uploads to private MinIO/S3 (`AsyncJobRecord.resultKey`), writes `OutboxEvent` (`job.completed` / `job.failed`), and serves downloads via short-lived (`300s`) Presigned GET URL (`GET /api/v1/jobs/:id/download`).
  2. **`finpulse-csv-imports`:**
     - Triggered by `POST /api/v1/jobs/csv-import` `[IDEM]` (`OWNER`, `FINANCE_MANAGER`; returns `202 Accepted`).
     - Concurrency `2`, attempts `3`, exponential backoff.
     - Streams CSV from private MinIO/S3 (`fileKey`), validates each row (positive integer `amountCents`, valid type/date/department), inserts valid `LedgerEntry` rows in chunks, records `{ importedCount, failedCount, errors }` in `AsyncJobRecord.summary`, and emits `job.completed` / `job.failed` via Outbox.
- **Graceful Shutdown:** NestJS `enableShutdownHooks()` triggers `worker.close()` on `SIGTERM` to drain active jobs and release locks cleanly.
