# مسیر ۳: زیرپوست Node.js، TypeScript، NestJS و Next.js (`03-nodejs-typescript-nestjs-nextjs.md`)

## Node.js Internals
- [ ] **فازهای Event Loop و صف‌های اجرا** — `Timers`, `Poll`, `Check`, `Microtasks` vs `process.nextTick` *(ربط به FinPulse: جلوگیری از قفل‌شدن Event Loop در هندلینگ همزمان HTTP و Socket.io)*
- [ ] **کانتکست ناهمگام با AsyncLocalStorage** — `AsyncLocalStorage` و چرا کدهای sync/بلاک‌کننده مثل `deasync` آن را خراب می‌کنند *(ربط به FinPulse: ردیابی `requestId` و `organizationId` در `LoggingInterceptor`)*
- [ ] **جریان داده با Streams & Backpressure** — `Streams`, `Backpressure`, پردازش کم‌مصرف فایل‌های حجیم *(ربط به FinPulse: پارس استریمی CSV در کارگر `finpulse-csv-imports`)*
- [ ] **پردازش سنگین خارج از Event Loop** — `Worker Threads` vs `Child Processes` *(ربط به FinPulse: جداسازی پردازش CPU-heavy تولید PDF و CSV در BullMQ Sandboxed Workers)*
- [ ] **مدیریت حافظه V8 و عیب‌یابی نشت حافظه** — `V8 GC`, Heap Snapshots, تشخیص `Memory Leaks` *(ربط به FinPulse: پایداری طولانی‌مدت API، Outbox Relay و Workerها)*

## TypeScript Senior Patterns
- [ ] **ایمن‌سازی مقادیر دامنه با Branded Types** — `Branded Types` (جلوگیری از قاطی شدن `Cents` با `Euro` یا `OrgId` با `UserId`) *(ربط به FinPulse: ایمنی محاسبات پولی و شناسه‌های مستاجر در `packages/contracts`)*
- [ ] **مدل‌سازی دقیق با الگوهای پیشرفته TS** — `Discriminated Unions`, `Strict Type Narrowing`, `satisfies`, `Generics`, Inference از `Zod` *(ربط به FinPulse: اسکیمای خطاها، رویدادهای WS/SSE و DTOهای بدون `any`)*

## NestJS & Prisma 7 Internals
- [ ] **چرخه دقیق درخواست در NestJS** — `Middleware → Guard → Interceptor → Pipe → Controller → Interceptor → ExceptionFilter` *(ربط به FinPulse: ترتیب اجرای گاردها، `IdempotencyInterceptor` و `GlobalExceptionFilter`)*
- [ ] **مدیریت DI Scope و ماژول‌های توسعه‌پذیر** — تله پرفورمنسی `REQUEST-Scoped DI` در برابر `DEFAULT`, `Dynamic Modules`, `Custom Decorators & Metadata Reflection` *(ربط به FinPulse: دکوریتورهای `@CurrentUser()`، `@CurrentOrg()`، `@Roles()` و `@Idempotent()`)*
- [ ] **معماری داخلی Prisma 7** — `@prisma/adapter-pg`, `prisma.config.ts`, `prisma-client`, `$extends` *(ربط به FinPulse: تنظیمات `PrismaService` و Tenant Extension در `infrastructure/prisma/`)*

## Frontend Architecture (Next.js / React — برای فاز فرانت)
- [ ] **مدل ذهنی Next.js App Router** — `RSC` vs `Client Components`, `Streaming / Suspense` *(ربط به FinPulse: معماری داشبورد وب پس از تکمیل بکاند)*
- [ ] **معماری ماژولار و تفکیک سه‌گانه State** — `Feature-Sliced Architecture`, `TanStack Query` + `URL State` + `UI State` *(ربط به FinPulse: مدیریت فیلترها و صفحه‌بندی `/expenses` و `/ledger/entries`)*
- [ ] **الگوی BFF و امنیت سشن در کلاینت** — `BFF`, قفل `Refresh Mutex` در HTTP Client, `Optimistic UI`, `Core Web Vitals` *(ربط به FinPulse: اتصال امن به `Dual-Mode Web Auth` و جلوگیری از رفرش تکراری توکن)*
