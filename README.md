# EdGGe — Telegram Mini App для поиска тиммейтов в Dota 2

Полноценный Telegram Mini App на **Next.js + PostgreSQL (Drizzle ORM)**. Визуальная часть проекта сохранена: изменения в этой сборке относятся к документации, безопасности и автоматической загрузке публичных данных Dota.

## Что уже есть

- регистрация через Telegram Mini App (`initData` проверяется на сервере);
- анкета игрока: имя, роль, кого ищет, MMR, возраст, Dota-профиль, описание, аватар и баннер;
- взаимный подбор ролей;
- лайки / пропуски / мэтчи;
- переход в Telegram после мэтча;
- жалобы и рейтинг после мэтча;
- профиль и скрытие анкеты из рекомендаций;
- админ-панель;
- реферальные коды, кошелёк и ежедневные награды;
- webhook Telegram-бота;
- автоматический импорт публичной информации Dota по ссылке на профиль.

## Автоматическая загрузка Dota-профиля

В поле **«Ссылка на профиль (Steam / Dotabuff / Stratz)»** можно вставить:

- `https://www.dotabuff.com/players/ACCOUNT_ID`;
- `https://stratz.com/players/ACCOUNT_ID`;
- `https://www.opendota.com/players/ACCOUNT_ID`;
- `https://steamcommunity.com/profiles/STEAM64`;
- Steam vanity URL `https://steamcommunity.com/id/name` — только если задан `STEAM_WEB_API_KEY`.

После ухода из поля приложение автоматически пытается определить Dota Account ID и получить публичные данные через OpenDota. Если пользователь ещё не менял соответствующие поля вручную, приложение может автоматически подставить:

- Dota nickname;
- аватар Dota-профиля;
- оценочный MMR OpenDota, если он доступен.

Дополнительно в базе сохраняются:

- `dotaAccountId`;
- Steam ID;
- Dota nickname;
- Dota avatar;
- country code;
- rank tier;
- leaderboard rank;
- оценочный MMR;
- wins / losses;
- топ-5 героев по количеству игр;
- дата последней синхронизации.

Синхронизация также выполняется на сервере при сохранении новой ссылки и не блокирует сохранение анкеты, если OpenDota временно недоступен. Повторный запрос для той же ссылки не выполняется чаще одного раза в 6 часов.

> **Важно:** публичные сервисы не гарантируют доступ к точному текущему MMR. `mmr_estimate` OpenDota — оценка, поэтому пользователь всегда может исправить MMR вручную. Behavior Score и Communication Score Dota публично не предоставляются и автоматически импортироваться не могут.

## Администраторы

Предпочтительный способ — указать Telegram ID администраторов через переменную окружения:

```env
ADMIN_TG_IDS=123456789,987654321,555555555
```

Можно указать сколько угодно ID через запятую. При следующем входе такой пользователь автоматически получает `isAdmin=true`.

Legacy-проверка общего кода (`ADMIN_ACCESS_CODE`) оставлена для совместимости API, но **у неё больше нет встроенного пароля по умолчанию**. Если переменная не задана, `/api/admin/verify` отвечает `503`.

## Переменные окружения

Скопируй `.env.example` в `.env.local` для локальной разработки:

```env
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE?sslmode=require

TELEGRAM_BOT_TOKEN=123456:ABC...
TELEGRAM_BOT_USERNAME=my_dota_bot
NEXT_PUBLIC_TELEGRAM_BOT_USERNAME=my_dota_bot
TELEGRAM_WEBHOOK_SECRET=случайная-длинная-строка
APP_URL=https://your-domain.example

ADMIN_TG_IDS=123456789,987654321
ADMIN_ACCESS_CODE=

OPENDOTA_API_KEY=
STEAM_WEB_API_KEY=
BOT_SETUP_SECRET=
```

`OPENDOTA_API_KEY` необязателен: публичный OpenDota API можно использовать без него, но ключ полезен при росте нагрузки. `STEAM_WEB_API_KEY` нужен только для Steam vanity URL вида `/id/name`.

## Установка локально

```bash
npm install
npm run db:push
npm run dev
```

Приложение будет доступно на `http://localhost:3000`.

Если `TELEGRAM_BOT_TOKEN` отсутствует, проект работает в демо-режиме с тестовыми профилями.

## PostgreSQL / Drizzle

Конфиг Drizzle теперь берёт подключение только из `DATABASE_URL`:

```bash
npm run db:push
```

После обновления этой сборки обязательно выполни `npm run db:push`, потому что в таблицу `users` добавлены поля автоматически синхронизируемого Dota-профиля.

## Подключение Telegram-бота

После деплоя и установки переменных окружения один раз настрой webhook и кнопку Mini App.

Без `BOT_SETUP_SECRET`:

```bash
curl https://your-domain.example/api/bot/setup
```

Если задан `BOT_SETUP_SECRET`:

```bash
curl -H "x-setup-secret: YOUR_SECRET" https://your-domain.example/api/bot/setup
```

После этого `/start` у бота отправляет кнопку открытия Mini App, а кнопка меню чата также ведёт в приложение.

## Основные API

| Метод | Путь | Назначение |
|---|---|---|
| `POST` | `/api/auth` | Telegram-авторизация и текущий пользователь |
| `PUT` | `/api/profile` | сохранение / редактирование анкеты |
| `POST` | `/api/dota/profile` | импорт публичного Dota-профиля |
| `GET` | `/api/recommendations` | рекомендации с взаимным подбором ролей |
| `POST` | `/api/like` | лайк / пропуск |
| `GET` | `/api/matches` | мэтчи |
| `POST` | `/api/report` | жалоба |
| `POST` | `/api/rating` | оценка после мэтча |
| `POST` | `/api/checkin` | ежедневная награда |
| `GET` | `/api/admin/users` | пользователи для админ-панели |
| `GET` | `/api/admin/reports` | жалобы для админ-панели |
| `POST` | `/api/bot/webhook` | Telegram webhook |
| `GET` | `/api/bot/setup` | установка webhook / menu button |

Все пользовательские API, кроме Telegram webhook/setup, ожидают валидный Telegram `initData` через заголовок `x-init-data`.

## Cloudflare Workers

Этот проект — Next.js App Router. Для Cloudflare Workers используй официальный OpenNext путь. Cloudflare умеет автоматически подготовить существующий Next.js-проект при запуске Wrangler без `wrangler.jsonc`:

```bash
npx wrangler deploy
```

При первом запуске Wrangler определит Next.js и предложит/создаст нужную конфигурацию OpenNext. Для ручной конфигурации следуй актуальной документации Cloudflare Next.js Workers.

В Cloudflare **Build Variables and secrets** обязательно должны быть настроены как минимум:

- `DATABASE_URL`;
- `TELEGRAM_BOT_TOKEN`;
- `TELEGRAM_BOT_USERNAME`;
- `NEXT_PUBLIC_TELEGRAM_BOT_USERNAME`;
- `APP_URL`;
- `ADMIN_TG_IDS`.

Для PostgreSQL на Workers рекомендуется использовать провайдера/подключение, совместимое с Workers; при большой нагрузке Cloudflare рекомендует Hyperdrive для внешнего PostgreSQL.

## Что специально не менялось

- внешний вид;
- темы;
- расположение элементов;
- карточки рекомендаций;
- нижняя навигация;
- баннеры и анимации.

Автоимпорт использует уже существующие поля формы и не добавляет новый визуальный экран.
