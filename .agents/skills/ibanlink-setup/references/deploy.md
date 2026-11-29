# Розгортання IBAN Link: Vercel + Neon

Усі команди виконуються з каталогу `ibanlink` (клон репозиторію). Значення секретів у чат не виводити.

## 1. Код і секрети

```bash
git clone <repo-url> ibanlink
cd ibanlink
npm install
```

Файли `.env*` вже в `.gitignore` репозиторію. Інших файлів із секретами не створюйте: усе чутливе — з іменами, що починаються на `.env`.

Згенеруйте три різні секрети: виконайте команду тричі, кожен результат використайте окремо.

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Створіть `.env` (за зразком `.env.example`; для Vercel потрібні лише ці ключі):

```
DATABASE_URL=<pooled connection string Neon>
APP_URL=https://<project>.vercel.app
SESSION_SECRET=<64 hex>
WEBHOOK_ISSUE_SECRET=<64 hex>
WEBHOOK_PAYMENT_SECRET=<64 hex>
OWNER_PASSWORD=<надійний унікальний пароль кабінету>
DB_POOL_MAX=2
```

- `APP_URL` — origin без шляху та сліша в кінці, лише HTTPS. Кабінет доступний лише з цієї адреси, тож значення має точно збігатися з продакшен-доменом.
- `OWNER_PASSWORD` — простий шлях. Сервіс рекомендує `OWNER_PASSWORD_HASH`: згенеруйте його командою `npm run secrets`, візьміть значення з `tmp/generated.env` і задайте замість відкритого пароля — тоді кабінет не показуватиме попередження про відкритий пароль.
- `WEBHOOK_ISSUE_SECRET` і `WEBHOOK_PAYMENT_SECRET` мають бути різними й не коротшими за 32 символів: з коротшим секретом сервіс відповідає 503.

Застосуйте міграції локально. Запускайте через `npm run`: він підхоплює `.env`, а голий `npx tsx scripts/migrate.ts` падає з «Не налаштовано DATABASE_URL».

```bash
npm run migrate      # очікуємо «Міграції застосовано»
```

## 2. База Neon

Створення йде через Vercel; окрема облікова запись Neon не потрібна.

1. Vercel → команда → Storage → Neon → Create.
2. «Accept and Create». Підтвердження кодом із пошти, якщо знадобиться, виконує користувач.
3. Region — Frankfurt, Germany (West) `fra1` (той самий регіон, що й `regions` у `vercel.json`), план Free → Create. Ім’я ресурсу — звичайне поле вводу: заповнюйте реальним введенням, підміна `value` не спрацьовує.
4. На кроці «Connect a Project» натисніть Skip. Змінні внесемо самі, зі звіркою значення.

Рядок підключення: Quickstart → вкладка `.env.local` → «Show secret». Панель рендериться із затримкою: поки кнопка `disabled` або без розмірів, зачекайте й перечитайте стан, а не клікайте навмання.

```js
// Виконати в контексті сторінки магазину Neon після «Show secret»
const lines = [...document.querySelectorAll('code .token-line')].map((e) => (e.textContent || '').trim());
const dbUrl = (lines.find((t) => t.startsWith('DATABASE_URL=')) || '').slice('DATABASE_URL='.length);
const u = new URL(dbUrl);
({
  ok: u.protocol === 'postgresql:' && u.searchParams.get('sslmode') === 'require' && /-pooler\./.test(u.hostname),
  masked: /\*{4,}/.test(dbUrl),
  length: dbUrl.length,
});
```

Чому саме `.token-line`: кожен рядок сніпета — окремий вузол, а його номер лежить у сусідньому `span`. Регулярний вираз по `textContent` всього `<code>` склеює їх і псує значення (до `sslmode=require` додається номер наступного рядка). Якщо верстка Vercel зміниться й `.token-line` зникне, скористайтеся кнопкою «Copy Snippet» і розберіть текст із буфера обміну по рядках.

Значення збережіть у локальний файл `.env.database_url` (не виводьте в чат), підставте в `.env`, потім натисніть «Hide secret».

## 3. Vercel: проєкт, змінні, деплой

Токен створює користувач: Vercel → Account Settings → Tokens → Create Token, scope — команда → All Projects. Випуск токена підтверджується кодом із пошти, а `npx vercel login` вимагає браузерної авторизації — це дії користувача. Без токена можна розгорнути через кнопку Deploy з інструкції `docs/vercel-with-neon.md`; цей runbook описує шлях через CLI, який дає відтворювані деплої.

```bash
TOKEN=$(tr -d '\r\n' < .env.vercel_token)
npx vercel whoami --token "$TOKEN"
npx vercel link --yes --scope <team> --token "$TOKEN"     # створює проєкт <team>/ibanlink
```

Проєкт отримує ім’я каталогу (`ibanlink`), домен — `<project>.vercel.app`. Фактичний домен беріть із виводу деплою (рядок `Aliased`) і використовуйте в `APP_URL`.

`vercel link` може завершитися помилкою «Failed to link … Login Connection to your GitHub», якщо акаунт Vercel зареєстровано не через GitHub. Проєкт при цьому вже створено, деплой іде з CLI, автодеплой за push не налаштовано. Для автодеплою: Account → Authentication → підключити GitHub, потім `npx vercel git connect`.

Попутно `link` створює `.vercel/` і дописує `.env.local` до `.gitignore` — це очікувано.

Змінні беріть із локального `.env`, щоб у продакшені й на диску були однакові значення:

```bash
for name in DATABASE_URL APP_URL SESSION_SECRET WEBHOOK_ISSUE_SECRET WEBHOOK_PAYMENT_SECRET OWNER_PASSWORD DB_POOL_MAX; do
  printf "%s" "$(grep -E "^$name=" .env | head -n 1 | cut -d= -f2- | tr -d '\r')" \
    | npx vercel env add "$name" production --token "$TOKEN"
done

npx vercel deploy --prod --yes --token "$TOKEN"
curl -s https://<project>.vercel.app/api/health
```

Збірка сама застосовує міграції (`buildCommand` у `vercel.json`): у лозі має бути рядок «Міграції застосовано». На Preview-деплоях міграції пропускаються. Попередження «Detected .env file» під час збірки — очікуване.

## 4. Отримувач у кабінеті

Увійдіть на `/login` із паролем власника, потім `/admin/recipients` → «Додати отримувача»: ключ, назва, бренд, IBAN, ЄДРПОУ, шаблон призначення з `{deal_id}`; логотип і примітка — за бажанням. Сервіс перевірить IBAN і формат полів під час збереження.

Альтернатива без ручного вводу — одноразовий скрипт проти бази сервісу:

```ts
// scripts/seed_recipient.ts — тимчасовий файл, видалити після запуску
import { saveSettings } from '../src/lib/settings';
import { pool } from '../src/lib/db';

await saveSettings({
  recipients: [
    { key: '<ключ>', name: '<ФОП/ТОВ>', brand: '<бренд>', iban: 'UA…', taxId: '<ЄДРПОУ>',
      purposeTemplate: 'Оплата за замовленням №{deal_id}' },
  ],
  stage: '<етап очікування оплати>',
  field: 'Посилання на оплату IBAN',
  linkTtlDays: 7,
  enabled: false,
});
console.log('ok');
await pool().end();
```

```bash
npx tsx --env-file-if-exists=.env scripts/seed_recipient.ts
```

Імпорти йдуть через `../src/…`: tsx розв’язує шляхи відносно файла скрипта, тому `./src/…` із папки `scripts` закінчується «Cannot find module».

Перевірка: `/admin/recipients` показує отримувача зі статусом «Активний» і кнопкою копіювання ключа. Ключ — точний рядок для опції списку в CRM.

## 5. Заміна секрета в продакшені

Значення типу Secret не читаються назад, тому заміна — це видалення й додавання, потім деплой:

```bash
npx vercel env rm DATABASE_URL production --confirm-name DATABASE_URL --token "$TOKEN"
printf "%s" "<нове значення>" | npx vercel env add DATABASE_URL production --token "$TOKEN"
npx vercel deploy --prod --yes --token "$TOKEN"
```

У CLI 68 прапорець `--yes` для `env rm` застарілий і замінений на `--confirm-name <ім’я>`; у старіших версіях CLI працює `--yes`.

Під час заміни `WEBHOOK_*_SECRET` оновіть заголовок `Authorization` у відповідному тригері CRM, інакше сервіс почне відповідати 401.

## 6. Що залишається на диску

У каталозі `ibanlink`: `.env` (робоча копія секретів), `.env.database_url`, `.env.vercel_token` (токен Vercel; якщо його випущено без терміну дії — запитайте користувача, чи залишати), `.vercel/` (прив’язка проєкту). Усі вони в `.gitignore`.
