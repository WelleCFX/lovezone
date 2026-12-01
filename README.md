# LoveZone — lovezonebg.com (v2)

Custom single-product магазин по техническо задание v2.0.
Next.js 16 (App Router) · TypeScript · Tailwind · Zustand · Supabase Postgres · Stripe (адаптер) · Еконт/Спиди (адаптери) · Resend · Google gtag (GA4 + Ads, без GTM) · Meta Pixel + CAPI.

## Какво има

**Магазин** — продуктова страница с отделни мобилна и десктоп композиции, пакети, количка (bottom sheet / drawer), едностъпков checkout с търсене на офис/автомат, наложен платеж и карта, благодарствена страница със защитен токен, проследяване с втори фактор, всички правни страници, `/faq`, `/politika-za-biskvitki`.

**Поръчки (сървър)** — цените, отстъпките, доставката и наличността се изчисляват само на сървъра в транзакция; idempotency key (без дубликати при двоен клик/refresh); snapshot на пакетите; отделни статуси за поръчка, плащане и пратка; история на поръчката.

**Админ панел `/admin`** — табло с оборот и графика, контролен списък за пускане, поръчки (търсене, филтри, CSV), статуси, бележки, товарителници (API или ръчно), етикет, наложен платеж, възстановявания (API/ръчно), продукт/пакети/цени, наличност с журнал, промо кодове (период, лимити, мин. сума, пакети), съдържание, отзиви (само реални, с разрешение), SEO, настройки, интеграции (статус, синхронизация на офиси, грешки с повторен опит, webhook и имейл лог), потребители с роли (Собственик/Администратор/Оператор/Склад), 2FA, одит.

**Сигурност** — RLS включен на всички таблици + отнети права за anon/authenticated; секретите са само на сървъра; rate limiting в базата; подпис и идемпотентност на webhook-и; плащане се приема само след проверен webhook или server-side проверка; CSP и защитни headers; без лични данни в логовете и в localStorage.

**Аналитика** — Consent Mode v2 (denied по подразбиране), gtag.js (GA4/Ads) и Pixel се зареждат само след съгласие, Enhanced Conversions при покупка, резервен сървърен запис към GA4, запис на съгласията, събития view_item → purchase (+ add_shipping_info, add_payment_info), purchase ledger (без дублиране), CAPI с дедупликация.

## Първо пускане (локално)

```powershell
cd "E:\Сайтове\LoveZone"
npm install
npm run env:init
```

`env:init` създава `.env.local` с генерирани `APP_SECRET`, `ADMIN_SETUP_TOKEN` и `CRON_SECRET` и показва ключа за админ настройката. Добавете `DATABASE_URL` от Supabase. После:

```powershell
cd "E:\Сайтове\LoveZone"
npm run db:migrate
npm run db:seed
npm run dev
```

- Сайт: http://localhost:3000 — в режим „Предварителен преглед“ (noindex) до попълване на данните.
- Админ: http://localhost:3000/admin/login → „Първоначална настройка“ с `ADMIN_SETUP_TOKEN`.

Без `DATABASE_URL` сайтът се отваря с черновите данни, но поръчките са изключени.

## Supabase

1. supabase.com → New project (регион Frankfurt).
2. Project → Connect → **Transaction pooler** → копирайте адреса в `DATABASE_URL` (сменете `[YOUR-PASSWORD]`).
3. `npm run db:migrate` и `npm run db:seed` (или SQL Editor → поред поставете съдържанието на `supabase/migrations/0001_init.sql`, после на `0002_blog.sql`).
4. За качване на снимки: Storage → New bucket `media` (Public) + `NEXT_PUBLIC_SUPABASE_URL` и `SUPABASE_SERVICE_ROLE_KEY`.
5. Backups: Database → Backups (вж. `docs/OPERATIONS.md` за тест на възстановяване).

## Тестове

```powershell
cd "E:\Сайтове\LoveZone"
npm run typecheck
npm run test:unit
npm run test:integration
npm run test:e2e
```

- `test:integration` изисква `TEST_DATABASE_URL` към **отделна** тестова база (схемата се изтрива).
- `test:e2e` изисква работещ сайт (`E2E_BASE_URL`, по подразбиране http://localhost:3000) и първо `npx playwright install chromium`.

## Deployment (Vercel)

1. GitHub → Vercel → Import. Създайте две среди: **Preview** (staging, отделен Supabase проект) и **Production**.
2. Environment Variables — всички от `.env.example` (секретите без `NEXT_PUBLIC_`).
3. Stripe → Webhooks → `https://lovezonebg.com/api/payments/webhook` със събития `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `checkout.session.async_payment_failed`, `checkout.session.expired`.
4. `vercel.json` пуска веднъж дневно проверка за доставени пратки (`CRON_SECRET`).
5. Rollback: Vercel → Deployments → предишен deploy → Promote to Production.

## Решения спрямо заданието

- **Next.js 16** (последната стабилна версия към старта), версиите са заключени в `package-lock.json`.
- **Админ вход** — собствен защитен поток (scrypt пароли, HttpOnly/SameSite=Strict сесии в базата, 30 мин неактивност, заключване след 5 опита, TOTP 2FA) вместо Supabase Auth: една система за роли, тестваема с обикновен Postgres.
- **Достъп до базата** — директна Postgres връзка от сървъра (транзакции, заключване на редове за наличност и промо лимити), вместо REST клиент.
- **Еконт/Спиди** — адаптери по публичната документация; **трябва да се проверят с тестов акаунт**. Без API клиентът въвежда офис ръчно и товарителницата се въвежда ръчно (документиран fallback).
- **Платежен оператор** — Stripe адаптер зад общ интерфейс (`src/lib/payments`); смяна = нов адаптер.

## Чака данни от търговеца (вижте „Готовност за пускане“ в /admin)

Фирмени данни и контакти · реални снимки/видео · потвърдени продуктови текстове и „В кутията“ · цени и срокове за доставка · преглед от юрист на правните страници и текста на бутона за поръчка · Resend домейн · Stripe ключове · Еконт/Спиди договори и API · GA4/Google Ads/Meta ID-та, потвърждения за Search Console/Bing · Shopify експорт за точна карта на 301 пренасочванията (`redirects.ts`) · реални отзиви с разрешение.
"# lovezone" 
