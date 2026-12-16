# FinPulse Database Schema & Data Integrity (`docs/architecture/DATA_MODEL.md`)

## 1. Prisma 7 Configuration Notes (CRITICAL)
- Pin `prisma@7`, `@prisma/client@7`, and `@prisma/adapter-pg`.
- `DATABASE_URL` lives in `apps/api/prisma.config.ts` (NOT inside `schema.prisma`).
- Generator uses `provider = "prisma-client"`, `output = "../src/generated/prisma"`, `moduleFormat = "cjs"`.

---

## 2. Canonical Prisma Schema (`apps/api/prisma/schema.prisma`)

```prisma
generator client {
  provider     = "prisma-client"
  output       = "../src/generated/prisma"
  moduleFormat = "cjs"
}

datasource db {
  provider = "postgresql"
}

// ==========================================
// 1. AUTH & MULTI-DEVICE SESSIONS
// ==========================================

enum ClientType {
  WEB
  MOBILE
}

model User {
  id           String   @id @default(cuid())
  email        String   @unique
  passwordHash String   // Argon2id
  fullName     String
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  sessions             Session[]
  memberships          Membership[]
  submittedExpenses    Expense[]        @relation("ExpenseSubmittedBy")
  reviewedExpenses     Expense[]        @relation("ExpenseReviewedBy")
  createdLedgerEntries LedgerEntry[]
  auditLogs            AuditLog[]
  notifications        Notification[]
  asyncJobs            AsyncJobRecord[]
}

model Session {
  id               String     @id @default(cuid())
  userId           String
  familyId         String     // Shared across rotated tokens for Reuse Detection
  refreshTokenHash String     @unique // HMAC-SHA256 for O(1) lookup
  clientType       ClientType @default(WEB)
  userAgent        String?
  ipAddress        String?
  usedAt           DateTime?  // Non-null => already rotated; presenting again triggers family revoke
  revokedAt        DateTime?
  expiresAt        DateTime
  createdAt        DateTime   @default(now())

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([familyId])
  @@index([userId, revokedAt])
}

// ==========================================
// 2. MULTI-TENANCY, RBAC & DEPARTMENTS
// ==========================================

enum Role {
  OWNER
  FINANCE_MANAGER
  EMPLOYEE
}

enum MembershipStatus {
  ACTIVE
  REVOKED
}

model Organization {
  id           String   @id @default(cuid())
  name         String
  slug         String   @unique
  baseCurrency String   @default("EUR")
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  memberships        Membership[]
  departments        Department[]
  budgets            Budget[]
  expenses           Expense[]
  ledgerEntries      LedgerEntry[]
  auditLogs          AuditLog[]
  notifications      Notification[]
  outboxEvents       OutboxEvent[]
  idempotencyRecords IdempotencyRecord[]
  asyncJobs          AsyncJobRecord[]
}

model Membership {
  id             String           @id @default(cuid())
  userId         String
  organizationId String
  departmentId   String?
  role           Role             @default(EMPLOYEE)
  status         MembershipStatus @default(ACTIVE)
  createdAt      DateTime         @default(now())
  updatedAt      DateTime         @updatedAt

  user         User         @relation(fields: [userId], references: [id], onDelete: Cascade)
  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  department   Department?  @relation(fields: [departmentId], references: [id], onDelete: SetNull)

  @@unique([userId, organizationId])
  @@index([organizationId, role, status])
}

model Department {
  id             String   @id @default(cuid())
  organizationId String
  name           String
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  organization  Organization  @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  memberships   Membership[]
  budgets       Budget[]
  expenses      Expense[]
  ledgerEntries LedgerEntry[]

  @@unique([organizationId, name])
}

// ==========================================
// 3. BUDGETS & EXPENSE APPROVAL WORKFLOW
// ==========================================

model Budget {
  id             String   @id @default(cuid())
  organizationId String
  departmentId   String
  period         String   // Strictly "YYYY-MM" (UTC)
  limitCents     Int      // Integer cents (NEVER Float)
  spentCents     Int      @default(0)
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  department   Department   @relation(fields: [departmentId], references: [id], onDelete: Cascade)

  @@unique([organizationId, departmentId, period])
  @@index([organizationId, period])
}

enum ExpenseStatus {
  PENDING
  APPROVED
  REJECTED
  CANCELLED
}

enum ExpenseCategory {
  INFRASTRUCTURE
  MARKETING
  TRAVEL
  SOFTWARE
  OFFICE
  OTHER
}

model Expense {
  id              String          @id @default(cuid())
  organizationId  String
  departmentId    String
  submittedById   String
  reviewedById    String?
  title           String
  description     String?
  category        ExpenseCategory
  amountCents     Int             // Integer cents (positive)
  currency        String          @default("EUR")
  status          ExpenseStatus   @default(PENDING)
  receiptKey      String?         // Private MinIO/S3 key ONLY (never public URL)
  rejectionReason String?
  incurredAt      DateTime        @default(now()) // Determines YYYY-MM budget period
  version         Int             @default(1)     // Optimistic Locking counter
  reviewedAt      DateTime?
  createdAt       DateTime        @default(now())
  updatedAt       DateTime        @updatedAt

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  department   Department   @relation(fields: [departmentId], references: [id])
  submittedBy  User         @relation("ExpenseSubmittedBy", fields: [submittedById], references: [id])
  reviewedBy   User?        @relation("ExpenseReviewedBy", fields: [reviewedById], references: [id])
  ledgerEntry  LedgerEntry?

  @@index([organizationId, status, createdAt])
  @@index([organizationId, departmentId, status])
  @@index([organizationId, submittedById, createdAt])
}

// ==========================================
// 4. IMMUTABLE LEDGER & AUDIT LOG (APPEND-ONLY)
// ==========================================

enum LedgerType {
  INCOME
  EXPENSE
}

model LedgerEntry {
  id             String     @id @default(cuid())
  organizationId String
  departmentId   String?
  type           LedgerType
  category       String
  amountCents    Int
  currency       String     @default("EUR")
  description    String
  expenseId      String?    @unique // Ultimate DB guard: max 1 ledger row per approved expense
  reversalOfId   String?    @unique // Optional compensating entry link
  createdById    String
  occurredAt     DateTime   @default(now())
  createdAt      DateTime   @default(now())

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  department   Department?  @relation(fields: [departmentId], references: [id], onDelete: SetNull)
  expense      Expense?     @relation(fields: [expenseId], references: [id])
  reversalOf   LedgerEntry? @relation("LedgerReversal", fields: [reversalOfId], references: [id])
  reversedBy   LedgerEntry? @relation("LedgerReversal")
  createdBy    User         @relation(fields: [createdById], references: [id])

  @@index([organizationId, occurredAt])
  @@index([organizationId, type, occurredAt])
}

model AuditLog {
  id             String   @id @default(cuid())
  organizationId String
  actorId        String
  action         String   // e.g. "EXPENSE_APPROVED", "BUDGET_UPDATED", "MEMBER_REVOKED"
  entityType     String   // e.g. "Expense", "Budget", "Membership"
  entityId       String
  oldValues      Json?
  newValues      Json?
  metadata       Json?    // e.g. { eventId, ipAddress }
  createdAt      DateTime @default(now())

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  actor        User         @relation(fields: [actorId], references: [id])

  @@index([organizationId, createdAt])
  @@index([organizationId, entityType, entityId])
}

// ==========================================
// 5. NOTIFICATIONS, OUTBOX, IDEMPOTENCY & JOBS
// ==========================================

model Notification {
  id             String    @id @default(cuid())
  organizationId String
  recipientId    String
  eventId        String    // OutboxEvent.id for idempotent delivery
  type           String    // e.g. "expense.submitted", "expense.approved", "job.completed"
  title          String
  body           String
  payload        Json?
  readAt         DateTime?
  createdAt      DateTime  @default(now())

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  recipient    User         @relation(fields: [recipientId], references: [id], onDelete: Cascade)

  @@unique([eventId, recipientId]) // Idempotent consumer guarantee
  @@index([organizationId, recipientId, readAt, createdAt])
}

enum OutboxStatus {
  PENDING
  PROCESSED
  FAILED
}

model OutboxEvent {
  id             String       @id @default(cuid())
  organizationId String
  aggregateType  String       // e.g. "Expense", "Budget", "AsyncJob"
  aggregateId    String
  eventType      String       // e.g. "expense.approved"
  payload        Json
  status         OutboxStatus @default(PENDING)
  attempts       Int          @default(0)
  lastError      String?
  processedAt    DateTime?
  createdAt      DateTime     @default(now())

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)

  @@index([status, createdAt])
}

enum IdempotencyStatus {
  IN_PROGRESS
  COMPLETED
  FAILED
}

model IdempotencyRecord {
  id             String            @id @default(cuid())
  organizationId String
  key            String
  endpoint       String            // e.g. "POST /api/v1/expenses/:id/approve"
  requestHash    String            // SHA-256 of canonical request body
  status         IdempotencyStatus @default(IN_PROGRESS)
  statusCode     Int?
  responseBody   Json?
  lockedUntil    DateTime
  expiresAt      DateTime
  createdAt      DateTime          @default(now())
  updatedAt      DateTime          @updatedAt

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)

  @@unique([organizationId, key, endpoint])
  @@index([expiresAt])
}

enum AsyncJobType {
  PDF_MONTHLY_REPORT
  CSV_LEDGER_IMPORT
}

enum AsyncJobStatus {
  QUEUED
  PROCESSING
  COMPLETED
  FAILED
}

model AsyncJobRecord {
  id             String         @id @default(cuid())
  organizationId String
  requestedById  String
  type           AsyncJobType
  status         AsyncJobStatus @default(QUEUED)
  params         Json
  resultKey      String?        // Private MinIO/S3 key for generated PDF
  summary        Json?          // e.g. { importedCount, failedCount, errors }
  errorMessage   String?
  createdAt      DateTime       @default(now())
  completedAt    DateTime?

  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  requestedBy  User         @relation(fields: [requestedById], references: [id])

  @@index([organizationId, createdAt])
}
```

---

## 3. Custom Raw SQL Constraints & Partial Indexes (Add in Migration)
After generating the initial Prisma migration, add these PostgreSQL guards directly in a custom SQL migration:
1. **Partial Index for Zero-Overhead Outbox Polling:**
   ```sql
   CREATE INDEX idx_outbox_events_pending ON "OutboxEvent" ("createdAt") WHERE status = 'PENDING';
   ```
2. **Database-Level Financial Sanity Checks:**
   ```sql
   ALTER TABLE "Budget"  ADD CONSTRAINT chk_budget_non_negative CHECK ("limitCents" >= 0 AND "spentCents" >= 0 AND "spentCents" <= "limitCents");
   ALTER TABLE "Expense" ADD CONSTRAINT chk_expense_positive    CHECK ("amountCents" > 0);
   ALTER TABLE "LedgerEntry" ADD CONSTRAINT chk_ledger_positive CHECK ("amountCents" > 0);
   ```

---

## 4. Mandatory Expense Approval Transaction Flow (ACID + Locks + Outbox)
Inside `ApproveExpenseCommand`:
1. Verify `Membership` (active `OWNER` or `FINANCE_MANAGER`) and enforce Self-Approval Prohibition (`PRD.md` §3.2).
2. Begin `prisma.$transaction(async (tx) => { ... })`:
   - **Step A (Pessimistic Lock on Budget):** `SELECT id, "limitCents", "spentCents" FROM "Budget" WHERE "organizationId" = $1 AND "departmentId" = $2 AND period = $3 FOR UPDATE`.
     - If missing → throw `422 BUDGET_NOT_CONFIGURED`.
     - If `spentCents + expense.amountCents > limitCents` → throw `422 BUDGET_EXCEEDED`.
   - **Step B (Optimistic Lock on Expense):** `tx.expense.updateMany({ where: { id, organizationId, version: expectedVersion, status: 'PENDING' }, data: { status: 'APPROVED', reviewedById, reviewedAt: now, version: { increment: 1 } } })`.
     - If `count === 0` → throw `409 EXPENSE_CONFLICT_OR_ALREADY_FINALIZED`.
   - **Step C (Update Budget):** Increment `Budget.spentCents` by `expense.amountCents`.
   - **Step D (Append Ledger):** Insert `LedgerEntry` (`type: EXPENSE`, `expenseId: expense.id`).
   - **Step E (Write Outbox):** Insert `OutboxEvent` (`eventType: 'expense.approved'`, payload includes orgId, expenseId, departmentId, period, amountCents, submittedById, reviewedById).
3. Commit transaction. External side effects (WebSocket, AuditLog, Notification, Redis cache invalidation) execute strictly asynchronously via the Outbox Relay Worker!
