# Task-manager / Task Manage Bot

<img src="../assets/posters/ru/taskmgr.jpg?v=1" alt="Task-manager" width="40%">

`Rust` `Teloxide` `SQLx` `Python` `aiogram` `PostgreSQL` `Docker` `GitHub Actions` · **Публичный код + приватная рабочая версия / Public code + private production version**

## Русский

**Что это.** Автоматизация задач в Telegram. Задачи из чатов, голосовых и быстрых переписок легко теряются — бот превращает их в задачи со сроками, исполнителями, напоминаниями и статусами. Есть публичный бот `Task-manager` на Rust и приватный `Task Manage Bot`, который умеет делать задачи из голосовых сообщений с помощью AI.

**Как сделано.** Слой бота принимает команды и сообщения, доменный слой отвечает за задачи и статусы, слой хранения — за данные, а планировщик с outbox рассылает напоминания. Повторные попытки и идемпотентность защищают процесс от сбоев. Публичная версия — Rust, Teloxide, SQLx и Docker с CI на GitHub Actions; приватная — Python и aiogram, PostgreSQL или SQLite, структурированные логи.

**Качество.** Модульные, регрессионные и интеграционные тесты на Rust для ролей и прав, онбординга, сроков, уведомлений, обработки голоса, схем промптов и хранения. Автоматизированы правила, ошибка в которых даёт неверного исполнителя, статус или уведомление.

**Моя роль.** Всё в одиночку: архитектура, бот и бэкенд, развёртывание и QA.

**Ссылки:** [Код](https://github.com/SamandarMansurkhodjaev2713/Task-manager) · [Матрица QA](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

## English

**What it is.** Task automation in Telegram. Tasks buried in chats, voice notes and quick messages are easy to lose; the bot turns them into tasks with deadlines, assignees, reminders and statuses. There is a public Rust bot, `Task-manager`, and a private `Task Manage Bot` that uses AI to create tasks from voice messages.

**How it is built.** A bot layer handles commands and messages, a domain layer owns tasks and statuses, a storage layer persists data, and a scheduler with an outbox sends reminders. Retries and idempotency protect the workflow from failures. The public version uses Rust, Teloxide, SQLx and Docker with GitHub Actions CI; the private one uses Python/aiogram, PostgreSQL or SQLite and structured logging.

**Quality.** Rust unit, regression and repository-integration tests for RBAC, onboarding, deadlines, notifications, voice processing, prompt schemas and persistence, targeting rules where a bug means a wrong assignee, status or notification.

**My role.** Solo: architecture, bot and backend, deployment and QA.

**Links:** [Code](https://github.com/SamandarMansurkhodjaev2713/Task-manager) · [QA matrix](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
