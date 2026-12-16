# ADR-004: Dual-Mode Hybrid Auth & Refresh Token Rotation

## Status
Accepted (2026-12-16)

## Context
FinPulse supports both browser sessions (requiring XSS-safe cookie storage) and mobile/API clients (requiring Bearer and JSON token delivery).

Purely stateless JWTs cannot detect stolen refresh token replay or immediately block access when a member is downgraded or removed from an organization.

## Decision
- Implement **Dual-Mode Hybrid Authentication** via `X-Client-Type: web | mobile`, pairing short-lived stateless JWT `Access Token` (`10m`) with stateful 256-bit opaque `Refresh Token` (`14d`) hashed with `HMAC-SHA256` in `Session` (passwords hashed with `Argon2id`).
- For `web`, set `HttpOnly`/`SameSite=Lax` cookies (`refresh_token` scoped to `/api/v1/auth/refresh`); for `mobile`, return tokens in JSON. `JwtAuthGuard` extracts `Authorization: Bearer` first, falling back to `access_token` cookie.
- Enforce single-use **Refresh Token Rotation + Reuse Detection (`familyId`)** via `SELECT ... FOR UPDATE` on `Session` (`401 TOKEN_REUSE_DETECTED`).
- Enforce **Redis Instant Revocation** (`auth:revoked:{orgId}:{userId}`, TTL `10m`) and `perm_version` / live `Membership` verification on sensitive mutations.

## Consequences

### Positive
- Shields browser credentials from JavaScript XSS while supporting mobile and API clients cleanly.
- Detects refresh token theft on first replay and revokes the entire compromised session family.
- Terminates access immediately upon role downgrade or membership removal instead of waiting `10m`.

### Trade-offs & Guardrails
- Token refresh requires a row-locked database transaction per rotation; sensitive routes add a fast Redis/DB check.
- Production deployments must enable `Secure` cookies and align cookie domain/TLS configuration.
