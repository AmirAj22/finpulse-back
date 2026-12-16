# مسیر ۵: تست، مانیتورینگ و عملیات پروداکشن (`05-testing-observability-and-devops.md`)

## Advanced Testing
- [ ] **هرم تست واقعی و تست قراردادها** — `Test Pyramid` (`Unit` vs `Integration` vs `E2E` vs `Contract Testing`) *(ربط به FinPulse: تست منطق مالی و انطباق اسکیماهای `packages/contracts`)*
- [ ] **تست یکپارچه‌سازی با زیرساخت واقعی** — `Testcontainers` (PostgreSQL و Redis واقعی در CI) *(ربط به FinPulse: اجرای تست‌های مایگریشن، قیدهای SQL و کش بدون Mock شکننده)*
- [ ] **تست همزمانی، ویژگی‌محور و تزریق خطا** — `Concurrency & Race Condition Tests` (`Promise.all`), `Stateful Property-Based Testing` (`fast-check` + `fc.scheduler`), `Fault Injection` (`Toxiproxy`) *(ربط به FinPulse: تست‌های اجباری double-approval `409` و سقف بودجه `422` در فاز ۲)*

## Observability & OpenTelemetry
- [ ] **سه ستون Observability و استاندارد متریک‌ها** — `Structured Logs`, `Metrics` (`RED` / `USE`), `Distributed Traces` *(ربط به FinPulse: `LoggingInterceptor` و پایش نرخ خطای Outbox و صف‌های BullMQ)*
- [ ] **انتشار Context در OpenTelemetry از مرزهای ناهمگام** — `HTTP → Outbox → BullMQ → Socket.io → Prisma` با W3C `traceparent` *(ربط به FinPulse: ردیابی یکپارچه درخواست تایید هزینه تا تحویل رویداد و نوتیفیکیشن)*
- [ ] **نمونه‌برداری Trace و جلوگیری از High Cardinality** — `Head-based` vs `Tail-Based Sampling`, خطر `High Cardinality` در Prometheus *(ربط به FinPulse: پرهیز از قرار دادن `organizationId` یا `userId` در labelهای خام Prometheus)*

## Docker, Deployment & Production Ops
- [ ] **ایمیج‌های چندمرحله‌ای Docker در Monorepo** — `Multi-Stage Dockerfiles` (`turbo prune --docker`) *(ربط به FinPulse: تولید ایمیج سبک پروداکشن برای `apps/api` در فاز ۵)*
- [ ] **شبکه‌بندی Docker Compose و خاموشی ایمن** — `Docker Compose Networking`, `Healthchecks`, `Graceful Shutdown` (`SIGTERM`, `worker.close()`, drain اتصالات) *(ربط به FinPulse: تنظیمات `docker-compose.yml` در فاز ۰ و `enableShutdownHooks()` در `main.ts`)*
- [ ] **پروب‌های سلامت و الگوهای استقرار پروداکشن** — `Liveness` vs `Readiness Probes`, `Reverse Proxy` (`Nginx / Caddy / TLS`), `Blue-Green` / `Canary Deployments`, اصول `12-Factor App` *(ربط به FinPulse: آماده‌سازی سرویس پشت پروکسی و انتشار بدون قطعی)*
