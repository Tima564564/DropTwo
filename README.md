# Telegram Cases Bot

Проект для Telegram-бота с кейсами, оплатой через Telegram Stars, TON-заявками, выпадением призов и полноценной веб-админкой.

## Что умеет

- Бот показывает каталог кейсов и принимает оплату в Telegram Stars.
- Mini App открывается прямо внутри Telegram и работает как основной пользовательский интерфейс.
- TON-оплаты создаются как заявки с комментарием, после проверки админ подтверждает их на сайте.
- Призы выпадают по весам: внутренние Stars, Telegram Gift или текстовый приз.
- Внутренние Stars можно снова тратить на открытие кейсов.
- Админ-сайт управляет кейсами, призами, платежами и Telegram Gift ID.

## Локальный запуск

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .
Copy-Item .env.example .env
```

Заполни `.env`:

```env
BOT_TOKEN=токен_от_BotFather
ADMIN_USERNAME=admin
ADMIN_PASSWORD=сложный_пароль
DATABASE_PATH=./data/app.db
PUBLIC_BASE_URL=http://localhost:8000
WEBHOOK_SECRET=случайная_секретная_строка
TON_WALLET_ADDRESS=твой_ton_кошелек
TON_PAYMENT_COMMENT_PREFIX=casebot
```

Запуск бота и админ-сайта одним процессом:

```powershell
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Админка: `http://127.0.0.1:8000`

Локально используется polling. На хостинге, если `PUBLIC_BASE_URL` начинается с `https://`, бот сам переключится на Telegram webhook.

## Деплой

Бот не загружается внутрь Telegram. Telegram хранит только токен и настройки бота, а код должен постоянно работать на сервере.

### Вариант Koyeb

1. Создай GitHub-репозиторий и загрузи туда проект.
2. На Koyeb создай новый Web Service из GitHub.
3. Выбери Dockerfile.
4. Добавь переменные окружения из `.env.example`.
5. В `PUBLIC_BASE_URL` укажи URL вида `https://your-app.koyeb.app`.
6. Укажи порт `8000`, если платформа попросит порт.

### Вариант Render

В проект добавлен `render.yaml`. На Render можно создать Blueprint из GitHub-репозитория и заполнить секретные переменные окружения в интерфейсе.

Для деплоя на Render/Railway/VPS используй команду:

```bash
uvicorn app.main:app --host 0.0.0.0 --port $PORT
```

В переменных окружения на сервере укажи значения из `.env.example`. Для Docker уже добавлен `Dockerfile`, для Procfile-платформ добавлен `Procfile`.

## Админ-сайт

- `/app` — Telegram Mini App для пользователей.
- `/` — статистика, пользователи, открытия, последние платежи.
- `/cases` — создание и редактирование кейсов и призов.
- `/payments` — TON-заявки и кнопка подтверждения.
- `/gifts` — доступные Telegram Gifts, откуда можно скопировать `gift_id`.

Вход защищен HTTP Basic логином и паролем из `ADMIN_USERNAME` и `ADMIN_PASSWORD`.

## Важные ограничения

- Telegram Stars для цифровых товаров работают через `currency="XTR"`.
- Stars, которые выпадают как приз, являются внутренним балансом проекта. Bot API не дает свободно переводить Stars пользователю как обычные деньги.
- Для Telegram Gift нужен актуальный `gift_id`, а у бота должен быть баланс Stars для отправки подарка.
- TON сейчас подтверждается вручную в админке. Для полного автомата нужно подключить TonAPI/Toncenter и проверять транзакции по комментарию.
