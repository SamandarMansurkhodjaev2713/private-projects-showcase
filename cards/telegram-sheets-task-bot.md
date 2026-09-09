# Telegram + Google Sheets Task Bot

`Private automation` · `TypeScript` · `Google Apps Script` · `Gemini`

## Русский

Рабочий Telegram-бот для задач и статусов, где Google Sheets остаётся единственным постоянным хранилищем. Решение не требует отдельного сервера, базы или платного хостинга.

**Моя зона ответственности:** бизнес-процесс, роли, state machine, команды и мастер создания задач, голосовой ввод, AI-разбор, атомарная запись, аудит, лимиты расходов и релизная документация.

**Надёжность:** HMAC-подписанные callbacks, повторная авторизация каждого действия, idempotency marker, outbox и состояние сессии записываются одной транзакцией Sheets API. AI-результат проходит schema validation, сверяется только с разрешёнными задачами и применяется после подтверждения пользователя.

**Проверка:** strict TypeScript, ESLint, coverage-gated Vitest, сборка Apps Script, CI и отдельный snapshot-тест на 20 000 задач.

## English

A production-oriented Telegram task workflow with Google Sheets as the only persistent store. It combines signed callbacks, repeated authorization, atomic Sheets transactions, outbox delivery, schema-validated AI interpretation, explicit user confirmation and a hard AI cost ceiling.

---

[Project gallery](README.md) · [Portfolio](https://samandarmansurkhodjaev2713.github.io/CV-Samandar/projects/telegram-sheets-task-bot/)
