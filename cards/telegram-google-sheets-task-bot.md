# Telegram Task Bot for Google Sheets

<img src="../assets/covers/sheets-bot.jpg?v=2" alt="Telegram Task Bot for Google Sheets" width="100%">

<p><img alt="Telegram" src="https://img.shields.io/badge/Telegram-task%20workflow-1769aa?style=flat-square"> <img alt="Architecture" src="https://img.shields.io/badge/Google%20Sheets-transactional%20store-e3a008?style=flat-square"> <img alt="Quality" src="https://img.shields.io/badge/QA-126%20local%20tests-0f6b52?style=flat-square"></p>

## Русский

> **Главный сигнал:** бюджетный корпоративный бот можно построить без сервера и всё равно не отказаться от прав доступа, транзакционной целостности, audit и quality gates.

**Что это.** Приватный Telegram-бот для задач, где единственное постоянное хранилище - Google Sheets. Сотрудники работают через private chat: получают свои задачи, проходят контролируемые статусы, создают задачи, подтверждают интерпретацию текста/голоса, получают напоминания и недельные отчёты.

**Архитектура.** Runtime - Google Apps Script V8 с минутным polling Telegram `getUpdates`; без webhook, отдельного сервера, Docker-образа или платного хостинга. Доменный слой проверяет роль на каждом действии, Google Sheets хранит задачи, audit, session, idempotency marker, outbox и update offset через один atomic `batchUpdate`. AI-ввод работает только через schema-validated preview и подтверждение; callback-кнопки HMAC-подписаны и versioned.

**Почему именно так.** В простом корпоративном контуре Google Sheets дешевле и понятнее отдельной базы, но обычные прямые записи легко ломают данные. Поэтому бот добавляет transactional plan, protected columns, durable outbox, retry/DLQ, cursor и ограничения AI-бюджета, превращая таблицу в контролируемый operational store.

**QA и реальный статус.** Локальный release gate включает format, strict type-aware lint, strict TypeScript, bundle, dependency audit, secret scan, coverage gates и 126 тестов в 26 файлах; среди сценариев есть snapshot на 20 000 задач, конфликтные callback, сбои Telegram, retry/DLQ, текст/голос и AI-бюджет. Deployed Apps Script, Telegram acceptance и live AI/STT явно не заявляются завершёнными до предоставления окружения и preflight.

## English

> **Main signal:** a budget-friendly corporate bot can run without a server while still preserving access control, transactional integrity, audit and quality gates.

**What it is.** A private Telegram task bot using Google Sheets as its only persistent store. Employees work in private chat: view their tasks, move through controlled statuses, create tasks, confirm text/voice interpretation, receive reminders and Friday reports.

**Architecture.** Google Apps Script V8 polls Telegram `getUpdates` every minute; there is no webhook, standalone server, Docker image or paid hosting. The domain layer rechecks role permissions for every action. Google Sheets stores tasks, audit, sessions, idempotency markers, outbox and update offset through a single atomic `batchUpdate`. AI input is schema-validated and previewed before confirmation; callback buttons are HMAC-signed and versioned.

**Why this shape.** In a small corporate workflow Google Sheets can be cheaper and clearer than a separate database, but direct edits can corrupt data. Transaction plans, protected columns, durable outbox, retry/DLQ, cursor handling and AI-budget limits turn a spreadsheet into a controlled operational store.

**QA and actual maturity.** The local release gate includes format, strict type-aware lint, strict TypeScript, bundle, dependency audit, secret scan, coverage gates and 126 tests in 26 files; scenarios include a 20,000-task snapshot, conflicting callbacks, Telegram failures, retry/DLQ, text/voice and AI-budget paths. Deployed Apps Script, Telegram acceptance and live AI/STT are explicitly not claimed complete until the environment and preflight are available.

---

[Назад к витрине](../README.ru.md) | [Main page](../README.md)
