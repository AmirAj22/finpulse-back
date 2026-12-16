# برنامه مطالعاتی شخصی FinPulse (`docs/learning/`)

> **فقط برای مطالعه انسانی (Human Study Only):** این پوشه جزو مشخصات کدنویسی نیست و ایجنت‌های برنامه‌نویسی باید در زمان تولید کد آن را نادیده بگیرند.

## جدول مسیرهای یادگیری و ارتباط با فازهای پروژه

| مسیر | فایل | فازهای مرتبط در FinPulse | مستندات مرجع پروژه |
| :--- | :--- | :--- | :--- |
| **مسیر ۱** | [`01-architecture-and-system-design.md`](./01-architecture-and-system-design.md) | `Phase 0`, `Phase 2`, `Phase 3` | `OVERVIEW.md`, `ROADMAP.md`, `ADR-001`, `ADR-002`, `ADR-003` |
| **مسیر ۲** | [`02-databases-caching-and-queues.md`](./02-databases-caching-and-queues.md) | `Phase 0`, `Phase 2`, `Phase 3`, `Phase 4` | `DATA_MODEL.md`, `REALTIME_AND_JOBS.md`, `ADR-003` |
| **مسیر ۳** | [`03-nodejs-typescript-nestjs-nextjs.md`](./03-nodejs-typescript-nestjs-nextjs.md) | `Phase 0`–`Phase 4` + `Future Frontend/Mobile` | `OVERVIEW.md`, `API_CONTRACTS.md`, `apps/api/AGENTS.md` |
| **مسیر ۴** | [`04-security-realtime-and-ai.md`](./04-security-realtime-and-ai.md) | `Phase 1`, `Phase 2`, `Phase 4`, `Phase 5` + `Future Frontend/Mobile` | `SECURITY_AND_AUTH.md`, `REALTIME_AND_JOBS.md`, `AI_ARCHITECTURE.md`, `ADR-004`, `ADR-005` |
| **مسیر ۵** | [`05-testing-observability-and-devops.md`](./05-testing-observability-and-devops.md) | `Phase 0`–`Phase 5` | `ROADMAP.md`, `apps/api/AGENTS.md` |

---

## الگوی پرامپت آماده برای مطالعه عمیق (Reusable Study Prompt Template)

این پرامپت را همراه با هر تیک از چک‌لیست‌ها به هر مدل هوش مصنوعی بدهید تا توضیح کوتاه، عمیق و کاربردی بگیرید:

```text
من روی پروژه FinPulse (یک پلتفرم مالی B2B چندمستاجری با NestJS، PostgreSQL، Prisma 7، Redis، BullMQ و Socket.io) کار می‌کنم.
این موضوع از برنامه مطالعاتی من را به صورت دقیق، فشرده و مهندسی (به زبان فارسی با اصطلاحات دقیق انگلیسی) آموزش بده:

[موضوع چک‌لیست را اینجا پیست کن]

ساختار پاسخ دقیقاً این ۴ بخش باشد:
1. **تشبیه ساده روزمره:** یک مثال ملموس و غیردرسی برای درک شهودی مفهوم.
2. **دیاگرام ASCII:** نمایش جریان داده، قفل یا معماری بین اجزا.
3. **دام‌ها و باگ‌های رایج پروداکشن:** ۳ خطای واقعی که در سیستم‌های مالی/پربازدید رخ می‌دهد و راه‌حل دقیق هرکدام.
4. **۳ سوال مصاحبه سطح سینیور:** ۳ سوال چالشی (سناریومحور) همراه با نکات کلیدی پاسخ درست.
```
