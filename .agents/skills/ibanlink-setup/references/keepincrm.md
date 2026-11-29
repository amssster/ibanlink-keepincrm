# KeepinCRM: поля угоди, тригери, тест контракту, Telegram

Запити до CRM виконуються з вкладки з активною сесією (`<account>.keepincrm.com/#/app/…`) — у консолі браузера або через evaluate вашого браузерного інструмента. Фрагменти з `await` для evaluate обгорніть в `async () => { … }`.

```js
const xsrf = decodeURIComponent(document.cookie.match(/XSRF-TOKEN=([^;]+)/)?.[1] ?? '');
const headers = { 'Content-Type': 'application/json', 'X-XSRF-TOKEN': xsrf, 'Accept': 'application/json' };
```

## 1. Поля угоди

Поля створює і директор, і власник. Створення — через ресурс `TableField` із плоским payload:

```js
const TF = window.angular.element(document.body).injector().get('TableField');
const saveField = (payload) => new Promise((resolve) =>
  TF.save(
    payload,
    (d) => resolve({ ok: true, id: d.id, name: d.name }),
    (e) => resolve({ ok: false, status: e.status, data: e.data }),
  ));

const base = {
  table_name: 'agreements', all_funnels_included: true,
  enabled: true, visible_on_creating: true, visible: true, region: 'general',
};
const linkField = await saveField({ ...base, title: 'Посилання на оплату IBAN', field_type: 'link' });
const recipientField = await saveField({
  ...base, title: 'Отримувач платежу', field_type: 'list',
  extra: { options: ['<ключ отримувача з кабінету сервісу>'] },
});
```

Повертайте лише скаляри: цілий об’єкт ресурсу не серіалізується («Object reference chain is too long»). Обгортка `table_field` не потрібна — з нею сервер відповідає «не може бути пустим». Перевірте `ok: true` в обох результатів: за невдачі поле не створюється, а помилка легко залишається непоміченою.

`alias_id` читається після створення: `GET /api/v1/table_fields/<id>.json`.

Розміщення. `region` — блок картки (`general` — основний, `finances` — «Фінанси», `hidden` — приховано), `position` — порядок усередині блоку:

```js
const move = (id, alias_id, region, position) =>
  fetch(`/api/v1/table_fields/${id}/aliases/${alias_id}.json`, {
    method: 'PATCH', headers,
    body: JSON.stringify({ id, alias_id, region, position }),
  }).then((r) => r.status);                              // 204

await move(recipientField.id, recipientAliasId, 'finances', 1);
await move(linkField.id, linkAliasId, 'finances', 2);
```

Приховати поле — тим самим PATCH з `enabled: false, region: 'hidden'` і слідом `PUT /api/v1/table_fields/<id>.json` із тілом `{"enabled":false,"region":"hidden","table_field":{"enabled":false,"region":"hidden"}}`.

Перевірка порядку — за серверним шаблоном, а не за відкритою вкладкою:

```js
const html = await (await fetch(`/templates/Agreement/region.html?region=finances&_=${Date.now()}`)).text();
const div = document.createElement('div');
div.innerHTML = html;
const order = [...div.querySelectorAll('li .resource-fields-list-title span')].map((e) => e.textContent.trim());
```

Щоб вкладка підхопила зміни: `window.angular.element(document.body).injector().get('$templateCache').removeAll()`, потім перезавантаження.

Запишіть для наступних кроків: `linkField.name`, `recipientField.name`, їхні `id` та `alias_id`.

## 2. Тригери issue та payment

Потрібна сесія власника CRM. Тригер створюється вимкненим, вмикається окремим запитом:

```js
const createTrigger = async (payload) => {
  const res = await fetch('/api/v1/triggers.json', { method: 'POST', headers, body: JSON.stringify(payload) });
  const text = await res.text();
  if (res.status !== 201) return { error: res.status, text };
  return JSON.parse(text);                               // { id, ... }
};
const enableTrigger = (id) =>
  fetch(`/api/v1/triggers/${id}.json`, {
    method: 'PUT', headers, body: JSON.stringify({ enabled: true }),
  }).then((r) => r.status);                              // 200
```

Випуск посилання — таблиця «Угоди»:

```js
const issue = await createTrigger({
  type: 'CustomJob', on_event: 'on_after_commit', execution_mode: 'immediately_mode', enabled: false,
  model_class_name: 'Agreement', job_klass: 'Trigger::WebhookJob',
  condition_expression: "stage.name == '<етап очікування оплати>'",
  comment: 'IBAN Link: створення платіжного посилання',
  options: {
    url: 'https://<app>/api/webhooks/keepincrm/issue',
    http_method: 'POST', success_http_status: 200,
    http_headers: [
      { name: 'Content-Type', source_value: 'application/json' },
      { name: 'Authorization', source_value: 'Bearer <WEBHOOK_ISSUE_SECRET>' },
    ],
    http_params: [],
    http_body: JSON.stringify({
      event_id: 'issue:{{id}}:{{updated_at}}', deal_id: '{{id}}', event_at: '{{updated_at}}',
      total: '{{total}}', paid: '{{paid}}', currency: 'UAH', stage: '{{stage.name}}',
      recipient_key: '{{custom_fields.<recipientField.name>}}',
    }),
    response_fields: [{ target_field_name: '<linkField.name>', json_path: '$.payment_url' }],
    wait_until_days: 0, wait_until_hours: 0, wait_until_minutes: 0, wait_until_execution_to_date: 'before',
  },
});
```

Закриття посилання — таблиця «Фінанси»:

```js
const payment = await createTrigger({
  type: 'CustomJob', on_event: 'on_after_commit', execution_mode: 'immediately_mode', enabled: false,
  model_class_name: 'Payment', job_klass: 'Trigger::WebhookJob',
  condition_expression: "created_at and kind == 'debit' and parent_id != NULL",
  comment: 'IBAN Link: фіксація проведеної оплати',
  options: {
    url: 'https://<app>/api/webhooks/keepincrm/payment',
    http_method: 'POST', success_http_status: 200,
    http_headers: [
      { name: 'Content-Type', source_value: 'application/json' },
      { name: 'Authorization', source_value: 'Bearer <WEBHOOK_PAYMENT_SECRET>' },
    ],
    http_params: [],
    http_body: JSON.stringify({
      event_id: 'payment:{{id}}', payment_id: '{{id}}', deal_id: '{{parent.id}}', event_at: '{{created_at}}',
      total: '{{parent.total}}', paid: '{{parent.paid}}', currency: '{{currency}}',
      kind: '{{kind}}', planned: '{{planned}}',
    }),
    response_fields: [],
    wait_until_days: 0, wait_until_hours: 0, wait_until_minutes: 0, wait_until_execution_to_date: 'before',
  },
});

await enableTrigger(issue.id);
await enableTrigger(payment.id);
```

Що тут важливо:

- Секрети в тригерів різні: із секретом платежів у тригері угод сервіс відповідає 401.
- `event_id` тригера угод мусить містити `{{updated_at}}`, інакше повторні зміни угоди дають 409.
- Ім’я поля отримувача підставляється з префіксом `custom_fields.`; без нього сервіс отримає порожній ключ і посилання не випустить.
- Умова `created_at` означає «лише під час створення запису»: платіж потрібно одразу реєструвати проведеним. Запланований платіж, підтверджений пізніше, тригер повторно не запустить.
- До сервісу надходять усі вхідні платежі, прив’язані до угод. Для угод без посилання сервіс лише записує подію в «Події» — повідомлень і змін це не спричиняє.

Коди відповіді сервісу, щоб читати журнал тригера:

| Код | Причина |
|---|---|
| 401 | Невідповідний секрет у заголовку `Authorization` або немає `Bearer ` з одним пробілом |
| 400 | Некоректний JSON, сума, валюта або час події |
| 409 | В угоди немає залишку до оплати, або конфлікт `event_id` |
| 503 | Інтеграцію не налаштовано (секрет коротший за 32 символи) або тимчасова помилка бази |

## 3. Тест контракту, активація, прибирання

Сервіс вмикає інтеграцію лише після двох подій однієї угоди, отриманих уже після останньої зміни налаштувань: запиту посилання й проведеної оплати. Обидві проводяться на окремій тестовій угоді через публічний API — з мінімальним помічником без залежностей:

```python
import json, urllib.request

API = "https://api.keepincrm.com/v1"
TOKEN = "<API-ключ KeepinCRM>"

def api(method, path, body=None):
    data = json.dumps(body, ensure_ascii=False).encode("utf-8") if body is not None else None
    req = urllib.request.Request(f"{API}/{path}", data=data, method=method, headers={
        "User-Agent": "ibanlink-setup", "Accept": "application/json",
        "Content-Type": "application/json", "X-Auth-Token": TOKEN,
    })
    with urllib.request.urlopen(req, timeout=30) as resp:
        raw = resp.read()
        return resp.status, json.loads(raw) if raw else None
```

Публічні ID беруться звідти ж: `agreements/stages` (етапи), `payments/purses` (гаманці), `payments/categories` (категорії доходу — `kind: debit`).

```python
cl = api("POST", "clients", {"company": "ТЕСТ IBAN Link (видалити)", "lead": True})[1]
deal = api("POST", "agreements", {
    "title": "ТЕСТ IBAN Link (видалити)", "client_id": cl["id"], "source_id": SOURCE_ID,
    "funnel_id": FUNNEL_ID, "stage_id": STAGE_BEFORE_PAYMENT,
    "total": 10, "products_total_as_total": False,
})[1]
api("PATCH", f"agreements/{deal['id']}", {"custom_fields": [{"name": "Отримувач платежу", "value": RECIPIENT_KEY}]})
api("PATCH", f"agreements/{deal['id']}", {"stage_id": STAGE_AWAITING_PAYMENT})     # подія issue
pay = api("POST", "payments", {                                                     # подія payment
    "parent_id": deal["id"], "amount": 10, "kind": "debit",
    "purse_id": PURSE_ID, "category_id": INCOME_CATEGORY_ID, "comment": "ТЕСТ IBAN Link",
})[1]
```

- Суму угоди задавайте явно (`total`, `products_total_as_total: false`): ціна позиції під час створення через API не проставляється.
- `custom_fields` передається списком `{name, value}` з назвою поля; об’єкт-словник дає 500.
- У відповіді публічного API `custom_fields` — словник із назвами полів у ключах (`deal["custom_fields"]["Посилання на оплату IBAN"]`), а не з системними іменами. Системні імена — в `custom_fields_detailed[].name`. Пошук за системним іменем повертає порожнє значення й виглядає так, ніби поле очищено.
- Тіло платежу плоске: обгортка `{"payment": …}` або відсутність `purse_id` і `category_id` дає 422.
- Беріть невелику суму: тестовий платіж — реальний запис у фінансах.

Далі:

1. `/admin/events` — з’явилося «Запит на посилання» зі статусом «Перевірка контракту»; в полі угоди записане тестове посилання `https://<app>/integration-check`.
2. `/admin/events` — з’явилося «Проведення платежу» зі статусом «Перевірка контракту» тією самою угодою.
3. `/admin/settings` — відзначте обидва прапорці («Я перевірив…» й «Увімкнути інтеграцію») і збережіть одним збереженням. Має з’явитися статус «Інтеграція активна».

Сервіс звіряє події так: запит посилання — на етапі очікування оплати з ключем отримувача з налаштувань; платіж — вхідний і проведений, сума угоди в ньому збігається із запитом, оплачена сума більша за нуль, час платежу не раніше запиту. За помилок «Потрібні тестові події…», «Потрібні події однієї тестової угоди» чи «Перевірте зв’язок сум і часу…» повторіть кроки 1–2 з урахуванням цих умов.

Перевірити бойовий випуск: переведіть тестову угоду із залишком на етап оплати ще раз. У полі має з’явитися посилання `https://<app>/p/<token>`, а в «Посилання» — рядок зі статусом «Очікує оплати». Таке посилання після перевірки закрийте («Вимкнути»), якщо оплата за ним не реєструвалася.

Прибирання. Платіж і угоду видаляє сесійний API власника (публічний API на `DELETE /v1/payments/<id>` відповідає 404):

```js
await fetch(`/api/v1/payments/${pay.id}.json`, { method: 'DELETE', headers }).then((r) => r.status);    // 204
await fetch(`/api/v1/agreements/${deal.id}.json`, { method: 'DELETE', headers }).then((r) => r.status);  // 204
```

```python
api("DELETE", f"clients/{cl['id']}")     # 200
```

## 4. Telegram-повідомлення

Налаштування: `/admin/settings` → «Сповіщення Telegram» → токен бота та ID чата → «Зберегти налаштування». Після збереження поле токена показує «токен встановлено»; очистити його можна прапорцем «Видалити збережений токен».

Перед налаштуванням перевірте chat_id пробною відправкою через Bot API (`POST https://api.telegram.org/bot<token>/sendMessage`): відповідь `400 … chat not found` означає, що отримувач ще не почав діалог із ботом.

Як поводиться повідомлення (за кодом сервісу, `src/lib/pipeline.ts`):

- Відправляється лише за платежами угод, у яких уже є посилання IBAN Link. Наявні, еквайринг і накладені платежі за угодами без посилання повідомлень не дають.
- Текст фіксований: «Оплату підтверджено: угова №<ID угоди> · сума <сума> ₴ · отримувач <ключ> · повністю» або «частково (накопичено)».
- Статус видно в «Події». `skipped` — Telegram не налаштовано. Невдала відправка автоматично не повторюється; перед ручним повтором перевірте чат, щоб не створити дубль.

Перевірка від кінця до кінця — лише на реальному ланцюжку: тестова угода з робочим посиланням і проведеним платежем, як у §3.
