# ADR-001: Monorepo Structure & REST/Zod/OpenAPI Contracts

## Status
Accepted (2026-12-16)

## Context
FinPulse requires strict type safety, deterministic validation, and clear API boundaries across `apps/api` and client consumers without coupling shared schemas to NestJS or Prisma runtime internals.

Additionally, FinPulse relies on standard HTTP capabilities—`Idempotency-Key` headers, semantic status codes (`409`, `422`, `429`), `HttpOnly` cookie paths (`/api/v1/auth/refresh`), S3/MinIO presigned URLs, and SSE streaming—that fit REST better than RPC abstractions.

## Decision
- Structure the repository as a `pnpm` workspace + `Turborepo` monorepo (`apps/api`, `packages/contracts`, `packages/config`).
- Expose a versioned **REST API (`/api/v1/...`)** using **Zod** + `nestjs-zod` (`createZodDto`, `ZodValidationPipe`, `ZodSerializerInterceptor`) and auto-generated **Swagger/OpenAPI** documentation at `/api/docs`.
- Reject GraphQL and tRPC so REST caching, error envelopes (`GlobalExceptionFilter`), and HTTP streaming remain explicit and standard.
- Enforce strict purity inside `packages/contracts`: zero imports from `@nestjs/*`, `@prisma/*`, `fs`, `crypto`, `Buffer`, or browser globals.

## Consequences

### Positive
- Single source of truth for request validation, explicit response DTO serialization, canonical error codes, and OpenAPI docs.
- `packages/contracts` remains lightweight, portable, and safe to consume across packages without server/ORM coupling.
- Prevents accidental leaks of raw Prisma entities (`passwordHash`, `refreshTokenHash`, internal keys).

### Trade-offs & Guardrails
- Controllers MUST explicitly serialize responses via Zod DTOs rather than returning raw Prisma models.
- All endpoint schema and event payload changes MUST land in `packages/contracts` first.
