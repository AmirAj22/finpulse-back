# ADR-005: Socket.io + Redis for Realtime Events vs. SSE for AI Streaming

## Status
Accepted (2026-12-16)

## Context
FinPulse requires two fundamentally different real-time communication mechanisms: multi-tenant workspace event delivery (expense submissions, approvals/rejections, budget updates, background job completions) and unidirectional token streaming for AI financial analyst Q&A.

Using a single transport for both patterns would either couple AI HTTP streams to stateful socket sessions or sacrifice reliable multi-room event fanout.

## Decision
- Use **Socket.io (`/realtime`) + `@socket.io/redis-adapter`** for operational workspace events, authenticating via JWT at handshake and scoping broadcasts strictly to verified `org:{orgId}:managers` and `user:{userId}:org:{orgId}` rooms.
- Guarantee offline delivery by persisting `Notification` rows (`@@unique([eventId, recipientId])`) via the Outbox `NotificationConsumer` before emitting Socket.io events, paired with `GET /api/v1/notifications`.
- Use **HTTP Streaming / Server-Sent Events (`POST /api/v1/ai/chat`, `text/event-stream`)** strictly for AI chat token streaming with structured frames (`meta`, `tool_call`, `delta`, `done`, `error`).

## Consequences

### Positive
- Decouples multi-instance pub/sub event fanout from request-scoped LLM streaming lifecycles.
- Prevents dropped alerts for offline users while delivering sub-second live updates to active sessions.
- Allows AI chat to reuse standard HTTP guards (`JwtAuthGuard`, `TenantMembershipGuard`, `RolesGuard`) and Redis rate limiting (`ai:ratelimit:{orgId}:{YYYY-MM-DD}`).

### Trade-offs & Guardrails
- Requires running both a Socket.io gateway (backed by Redis Pub/Sub) and an SSE HTTP endpoint.
- SSE streams are unidirectional per HTTP request and do not support mid-stream replay if disconnected.
