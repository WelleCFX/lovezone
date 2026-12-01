# Оперативни процедури

## Обработка на поръчка
1. Админ → Поръчки → филтър „Нова“.
2. Проверете данните (ако офисът е въведен ръчно — потвърдете с клиента).
3. Статус „Потвърдена“/„Подготвя се“.
4. Товарителница: „Създай през Еконт/Спиди“ или, при проблем с API, създайте я в системата на куриера и я въведете в „Ръчно въведен номер“.
5. Статус „Предадена на куриер“ → клиентът получава имейл с номера.
6. „Доставена“ се отбелязва автоматично (дневна проверка) или ръчно.
7. Наложен платеж: когато куриерът преведе сумата → „Отбележи наложения платеж като получен“.

## Отказ, връщане, възстановяване
- Отказ на неплатена поръчка → статус „Отказана“ (наличността и промо кодът се връщат автоматично).
- Платена поръчка → първо „Възстанови сума“ (през оператора или ръчно записване на банков превод), после статус.
- „Ръчно“ само записва вече направен превод — не превежда пари.

## Неплатени поръчки с карта
Ако клиентът не плати, Stripe изпраща `checkout.session.expired` (до 2 часа) → поръчката се отказва и наличността се връща.

## Грешки в интеграции
Админ → Интеграции → „Неразрешени грешки“ → „Повтори“ (товарителници, имейли) или „Решено“ след ръчна обработка.

## Backup и възстановяване
- Supabase прави автоматични дневни backups (според плана; Pro има Point-in-Time Recovery).
- Допълнително, веднъж месечно: `pg_dump "<DATABASE_URL с порт 5432>" -Fc -f lovezone-ГГГГ-ММ.dump`.
- **Тест на възстановяване (на всеки 3 месеца):** създайте временен Supabase проект → `pg_restore -d "<URL на временния проект>" --no-owner lovezone-ГГГГ-ММ.dump` → пуснете `npm run test:integration` с `TEST_DATABASE_URL` към друга празна база и проверете броя поръчки в админ панела на staging. Backup без тест за restore не се счита за доказан.

## Аналитика и реклами (без Google Tag Manager)
Всичко се зарежда директно от сайта и **само след съгласие** в банера. Променливите се задават във Vercel → Settings → Environment Variables; `NEXT_PUBLIC_*` се вграждат при билд, затова след промяна направете нов deploy.

1. **GA4** — analytics.google.com → Admin → Data streams → Web → копирайте Measurement ID (`G-…`) в `NEXT_PUBLIC_GA4_ID`. Сайтът праща `page_view` (и при навигация), `view_item`, `add_to_cart`, `begin_checkout`, `add_shipping_info`, `add_payment_info`, `purchase`. В GA4 маркирайте `purchase` като ключово събитие (Admin → Events → Mark as key event).
2. **Google Ads конверсия „Покупка“** — Ads → Goals → Conversions → New → Website → ръчно (manual) → категория Purchase, стойност „различна за всяка конверсия“, валута EUR. От кода на тага вземете `AW-XXXXXXXXX` → `NEXT_PUBLIC_GOOGLE_ADS_ID` и частта след `/` → `NEXT_PUBLIC_GOOGLE_ADS_PURCHASE_LABEL`. Включете и **Enhanced conversions for web** (Goals → Settings → Enhanced conversions → „Google tag“): сайтът вече подава имейл/телефон/име/град при покупка (хешират се в браузъра), само с рекламно съгласие.
3. **Резервен запис към GA4** (за покупки, които браузърът не е изпратил) — GA4 → Data streams → Measurement Protocol API secrets → Create → `GA4_API_SECRET` (само сървър). Работи през дневния cron: поръчки, потвърдени преди >30 мин, без браузърно purchase, със съгласие. Не дублира — `transaction_id` и ledger `orders.ga4_sent_at`. Изисква `CRON_SECRET`.
4. **Meta Pixel + Conversions API** — Events Manager → Pixel ID → `NEXT_PUBLIC_META_PIXEL_ID`; Settings → Conversions API → Generate access token → `META_CAPI_ACCESS_TOKEN`. Тест: `META_CAPI_TEST_EVENT_CODE` (махнете го в production).
5. **Потвърждения на собственост** — Google Search Console → URL prefix → HTML tag: копирайте само стойността на `content` в `GOOGLE_SITE_VERIFICATION`; Bing Webmaster → `BING_SITE_VERIFICATION`; Meta Business Settings → Brand safety → Domains → `META_DOMAIN_VERIFICATION`. След deploy натиснете „Verify“. После подайте `https://домейн/sitemap.xml`.
6. **Google Merchant Center** (по желание) — Products → Feeds → Scheduled fetch → `https://домейн/feeds/google-merchant.xml` (работи само в режим „На живо“). Внимание: продукти „за над 18 г.“ имат ограничения в политиките на Google и feed-ът може да бъде отказан.
7. **Проверка**: Google Tag Assistant / GA4 DebugView (Admin → DebugView) и Meta Events Manager → Test events. В DevTools → Network при непотвърдени бисквитки не трябва да има заявки към google/facebook.

## Блог (SEO статии)
- **Админ → Блог → Нова статия.** Пишете заглавие, кратко описание (то е и описанието в Google) и текст. Статусът „Чернова“ не се вижда в сайта; „Публикувана“ я пуска веднага. Бъдеща дата = планирана за 09:00 ч.
- Форматиране: `## Заглавие`, `### Подзаглавие`, `- списък`, `1. номериран списък`, `> цитат`, `**удебелено**`, `*курсив*`, `[текст](/produkt)`, `![описание](https://…)`. Суров HTML не се поддържа (за сигурност).
- Три начални статии се зареждат като **чернови** с `npm run db:seed` — прегледайте ги, допълнете със свои думи и публикувайте. Уникален, личен текст работи най-добре за Google.
- Всяка статия получава автоматично: уникален адрес `/blog/адрес`, canonical, Open Graph, Article + BreadcrumbList маркиране и място в `sitemap.xml`. Празен блог и страница „Отзиви“ без отзиви са `noindex`, докато има какво да се покаже.
- Добър ритъм: 1–2 статии седмично, всяка за конкретен въпрос, който хората търсят („идеи за вечер за двама“, „подарък за годишнина“). Винаги връзка към `/produkt`.

## Миграции
Нова промяна в схемата = нов файл `supabase/migrations/000N_описание.sql` → първо staging (`npm run db:migrate` с staging `DATABASE_URL`), после production. Не редактирайте вече приложени миграции.

## Пускане (cutover от Shopify)
1. Експорт от Shopify: продукти, страници, всички индексирани URL (Search Console → Pages, Shopify sitemap).
2. Попълнете `redirects.ts` — по един ред за всеки реален стар адрес към най-близкия нов (без масово пренасочване към началната).
3. Staging тест: пълна поръчка с COD и карта (Stripe test mode), товарителница, проследяване.
4. Админ → Настройки → Режим „Публичен“ (позволено само при изпълнен контролен списък).
5. DNS към Vercel, проверка на SSL и redirect-ите, нов sitemap в Search Console.
6. Shopify остава активен, докато не се потвърдят първите поръчки и redirect-ите; следете 404 в Search Console няколко седмици.
