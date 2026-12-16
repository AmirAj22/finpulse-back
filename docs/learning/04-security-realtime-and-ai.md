# مسیر ۴: امنیت، احراز هویت، ریل‌تایم و مهندسی AI (`04-security-realtime-and-ai.md`)

## Authentication & Cryptography
- [ ] **معماری احراز هویت ترکیبی دوتوکنی** — `Hybrid Two-Token Auth` (`JWT` کوتاه‌عمر + `Opaque Refresh Token` دیتابیسی) *(ربط به FinPulse: Access 10m + Refresh 14d در جدول `Session`)*
- [ ] **چرخش توکن و کشف سرقت (Reuse Detection)** — `Refresh Token Rotation & Reuse Detection` (`familyId`) + `FOR UPDATE` *(ربط به FinPulse: ابطال کل خانواده سشن و خطای `401 TOKEN_REUSE_DETECTED`)*
- [ ] **احراز هویت دوحالته (Dual-Mode Auth)** — `HttpOnly / Secure / SameSite` Cookies vs `Bearer` + `SecureStore` *(ربط به FinPulse: پشتیبانی همزمان وب و موبایل با هدر `X-Client-Type`)*
- [ ] **انتخاب الگوریتم هش و ابطال آنی دسترسی** — `Argon2id` برای رمز vs `HMAC-SHA256` برای توکن، `Instant Revocation` با Redis *(ربط به FinPulse: هش پسورد/توکن و کلید `auth:revoked:{orgId}:{userId}`)*

## Authorization (AuthZ) Beyond RBAC
- [ ] **مقایسه مدل‌های کنترل دسترسی** — `RBAC` vs `ABAC` vs `ReBAC` (`Google Zanzibar`, `OpenFGA`, `SpiceDB`) vs `PBAC` (`AWS Cedar`, `OPA`) *(ربط به FinPulse: مدل RBAC فعلی و مسیر تکامل به قوانین دسترسی ریزدانه)*
- [ ] **مسائل پیشرفته کش و فیلتر لیست دسترسی** — `New Enemy Problem`, `Zookie / Epoch Token`, `List-Filtering` با Pagination *(ربط به FinPulse: همگام‌سازی `perm_version` و فیلتر `EMPLOYEE` در `ListExpensesQuery`)*

## API Security & Object Storage
- [ ] **آسیب‌پذیری‌های حیاتی OWASP API Top 10** — `IDOR / BOLA`, `Mass Assignment`, `SSRF`, `XSS`, `CSRF`, `Injection` *(ربط به FinPulse: مسدودسازی تزریق `organizationId`/`role` از بدنه و قفل Anti-IDOR)*
- [ ] **هدرهای امنیتی و ذخیره‌سازی خصوصی فایل‌ها** — `Helmet`, `CSP`, `CORS`, `Presigned PUT/GET URLs` در `S3 / MinIO`, مدیریت کلید خصوصی فایل‌ها *(ربط به FinPulse: آپلود/دانلود امن `receiptKey` و گزارش PDF در `SECURITY_AND_AUTH.md`)*

## Real-Time & Streaming
- [ ] **مقیاس‌پذیری WebSockets و تحویل مطمئن** — `Redis Pub/Sub Adapter`, `Sticky Sessions`, ماهیت `Fire-and-Forget` و ذخیره پشتیبان در DB *(ربط به FinPulse: اتاق‌های `org:{orgId}:managers` / `user:{userId}:org:{orgId}` و جدول `Notification`)*
- [ ] **مقایسه WebSocket با SSE و HTTP Streams** — `WebSocket` vs `SSE (Server-Sent Events)`, `HTTP ReadableStream` *(ربط به FinPulse: چرایی استفاده از SSE برای `POST /api/v1/ai/chat` در `ADR-005`)*

## Zero-Trust Multi-Tenant AI Engineering
- [ ] **مقایسه RAG با Tool Calling در داده‌های مالی** — `RAG` (`pgvector`, `Embeddings`, `Pre-Filtering` vs `Post-Filtering`) vs `Tool Calling` *(ربط به FinPulse: ابزارهای خواندنی فاز ۵ در برابر RAG برای v2)*
- [ ] **دفاع در برابر Prompt Injection و تزریق کانتکست امن** — `Direct & Indirect Prompt Injection`, `<untrusted_data>`, `Server-Side Context Injection` *(ربط به FinPulse: تزریق سروری `organizationId` و جداسازی عنوان هزینه‌ها در `AI_ARCHITECTURE.md`)*
- [ ] **محدودیت‌های Zero-Trust و خروجی ساخت‌یافته AI** — ممنوعیت `Text-to-SQL`, ابزارهای `Read-Only` + `Human-in-the-Loop (HITL)`, `Structured Outputs (Zod)` *(ربط به FinPulse: ممانعت از تغییر داده و خطای ریاضی در ابزارها و کارت‌های بینش)*
- [ ] **حریم خصوصی، کنترل بودجه توکن و ارزیابی AI** — حذف `PII` (`GDPR`), `Token Budgeting`, `LLM Evals` *(ربط به FinPulse: پاکسازی نام/ایمیل/IBAN، کش Redis و سقف `50` چت روزانه در `ai:ratelimit`)*
