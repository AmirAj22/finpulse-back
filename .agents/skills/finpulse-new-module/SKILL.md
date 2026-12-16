---
name: finpulse-new-module
description: Use when creating or extending a NestJS module, controller, command, query, or Zod contract under apps/api/src/modules/ or packages/contracts.
---

# FinPulse New Module & Endpoint Checklist

Follow `apps/api/AGENTS.md`, `docs/architecture/OVERVIEW.md`, and `docs/architecture/API_CONTRACTS.md` whenever creating or modifying backend modules.

## 1. Modular Monolith Boundaries
- Place domain code strictly inside `apps/api/src/modules/<domain>/`.
- Never write directly to another module's Prisma tables (`INSERT`/`UPDATE`/`DELETE`) or import another module's internal private services.
- Perform synchronous cross-module reads strictly through explicitly exported Public Service Facades (e.g., `MembershipReader`, `BudgetReader`, `ExpenseReader`, `LedgerAnalyticsQuery`).
- Emit asynchronous cross-module side effects (`AuditLog`, `Notification`, WebSocket broadcasts, Redis cache invalidation) strictly via `OutboxEvent` inside the originating transaction.

## 2. CQRS-Lite Separation
- **Core financial domains (`expenses`, `budgets`, `ledger`):**
  - `commands/`: Mutating handlers inside ACID `$transaction` with locks and outbox writes; NEVER read from Redis cache.
  - `queries/`: Read-only analytical handlers using optimized Prisma/SQL aggregations, server-side pagination, and Redis Cache-Aside with TTL Jitter.
- **Supporting CRUD domains (`organizations`, `departments`):** Keep straightforward without unnecessary Clean/Hexagonal boilerplate.

## 3. Pure Contracts & Explicit DTO Serialization
- Define request/response schemas, enums, error codes, and WS event payloads inside `packages/contracts/src/` using pure Zod and TypeScript ONLY (zero `@nestjs/*`, `@prisma/*`, `fs`, `crypto`, `Buffer`, or browser globals).
- Wire DTOs in `apps/api` using `nestjs-zod` (`createZodDto`, `ZodValidationPipe`, `ZodSerializerInterceptor`) and `@nestjs/swagger` for `/api/docs`.
- Never return raw Prisma entities from controllers; always map through explicit response DTOs so sensitive fields (`passwordHash`, `refreshTokenHash`, `receiptKey`) never leak.
- Map all errors through `GlobalExceptionFilter` to the unified `{ error: { code, message, details, timestamp, path } }` envelope using canonical codes from `API_CONTRACTS.md`.

## 4. Guard & Interceptor Pipeline Order
Apply decorators/guards on tenant-scoped endpoints in exact NestJS order:
1. `JwtAuthGuard` (`Authorization: Bearer` first, fallback `access_token` cookie)
2. `TenantMembershipGuard` (resolves `X-Organization-Id` header, verifies `ACTIVE` `Membership`)
3. `RolesGuard` (`@Roles(...)`)
4. `IdempotencyInterceptor` (`@Idempotent()` on `[IDEM]` financial mutations)

## Verification
- Run `pnpm typecheck`, `pnpm lint`, and module unit/integration tests before marking the task complete.
