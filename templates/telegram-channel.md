# Telegram Showcase Channel Templates (`@vrosk_z`)

Fresh screenshots ready to upload live in `media/`:
- `media/maralys-ru-dark.png` & `media/maralys-ru-light.png`
- `media/argument-ru-dark.png` & `media/argument-ru-light.png`

## 1. Pinned first message

```text
vrosk — сайты, Telegram-боты, API, парсеры и утилиты.

Ссылки:
• Портфолио: https://vrosk-z.github.io/
• GitHub: https://github.com/vrosk-z
• Профиль Lolz: https://lolz.team/members/11150239/
• Написать / заказать: @vrosk

Ниже — кейсы и демо-работы. У каждого поста указан формат (коммерческий, пет-проект или демо), стек и лицензия.
```

## 2. Post 1 — Maralys Meta (attach `maralys-ru-dark.png` + `maralys-ru-light.png`)

```text
Maralys Meta — демо · MIT

Инструмент для просмотра, редактирования и очистки метаданных в JPEG, PNG, WebP, PDF и DOCX прямо в браузере. Файлы разбираются в Web Workers и не загружаются на сервер.

• объяснение рисков простым языком и полный сырой список полей;
• офлайн-карта GPS без внешних запросов;
• редактирование каждого поля: оставить, перезаписать или удалить;
• квитанция «до / после» с повторным сканом очищенных байтов;
• EN / RU, светлая и тёмная темы, REST API, Docker и 229 тестов (172 без внешних фикстур и exiftool/qpdf).

Стек: TypeScript, Next.js 16, React 19, Web Workers, Vitest, Playwright, Docker
Примечание: прошлое демо, созданное с помощью AI. Интерфейс обновлён.

Демо: https://meta.xook.duckdns.org
Код: https://github.com/vrosk-z/maralys-meta-demo
```

## 3. Post 2 — Аргумент / Argument Law (attach `argument-ru-dark.png` + `argument-ru-light.png`)

```text
Аргумент — демо-сайт юридической компании · MIT

Многостраничный SSR-сайт вымышленной юридической компании с каталогом услуг, таблицами цен, карточками юристов, FAQ, формами заявок и личным кабинетом.

• быстрый серверный рендер без тяжёлого фронтенд-фреймворка;
• регистрация, вход и сессии (Argon2id + хешированные токены в SQLite);
• валидация форм на клиенте и сервере через Zod;
• EN / RU, светлая и тёмная темы, мобильное меню.

Стек: Bun, Hono, SQLite, Zod, Argon2id
Важно: все данные на сайте вымышленные. Прошлое демо, созданное с помощью AI.

Демо: https://law.xook.duckdns.org
Код: https://github.com/vrosk-z/argument-law-demo
```
