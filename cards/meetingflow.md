# MeetingFlow RU/UZ

<img src="../assets/covers/meetingflow.jpg?v=2" alt="MeetingFlow RU/UZ" width="100%">

<p><img alt="Automation" src="https://img.shields.io/badge/Meeting%20automation-RU%2FUZ-1769aa?style=flat-square"> <img alt="Status" src="https://img.shields.io/badge/Status-private%20production-e3a008?style=flat-square"> <img alt="Architecture" src="https://img.shields.io/badge/Architecture-serverless-0f6b52?style=flat-square"></p>

## Русский

> **Главный сигнал:** не просто бот с интеграциями, а управляемый корпоративный workflow встречи с повторными доставками, диагностикой и безопасной работой с секретами.

**Что это.** Приватная RU/UZ-автоматизация встречи: сотрудник назначает встречу через Telegram, система создаёт Google Calendar/Meet, принимает запись tl;dv, запускает распознавание ElevenLabs Scribe, сохраняет транскрипт в Google Drive и доставляет отчёт в рабочую Telegram-группу.

**Архитектура.** Telegram relay на Cloudflare Workers принимает внешние апдейты, а бизнес-логика живёт в Google Apps Script. Google Sheets хранит состояния диалогов, встречи, ошибки и статусы доставок; Google Calendar/Meet и Drive/Docs отвечают за календарь и результат. tl;dv и ElevenLabs работают через webhook с резервным polling, а idempotency, retry и подтверждение доставки защищают от повторной обработки и двойной оплаты.

**Почему именно так.** Для этого потока не нужен отдельный сервер или база данных: управляемые Google- и edge-сервисы уменьшают эксплуатационную нагрузку. При этом автоматизация не должна быть «хрупким скриптом», поэтому доступ привязан к стабильным Telegram ID, секреты вынесены в Script Properties/Worker Secrets, а сбои внешних API имеют наблюдаемое восстановление.

**QA и эксплуатация.** В репозитории зафиксированы unit-проверки Apps Script 12/12, тесты Worker, Telegram relay end-to-end, webhook/queue status, managed triggers и ежедневная health-проверка. Документация отделяет текущую production-конфигурацию от ограничений провайдеров: запись зависит от политики tl;dv/Meet, а Apps Script имеет свои квоты.

**Безопасное доказательство.** Публичная карточка раскрывает интеграционную схему, reliability-подход и эксплуатационные границы без токенов, идентификаторов сотрудников, календарей, аудио или корпоративной переписки.

## English

> **Main signal:** not merely a bot with integrations, but a managed corporate meeting workflow with retries, diagnostics and safe secret handling.

**What it is.** A private RU/UZ meeting automation: an employee schedules through Telegram; the system creates Google Calendar/Meet; receives a tl;dv recording; runs ElevenLabs Scribe; saves a transcript in Google Drive; and delivers a report to a working Telegram group.

**Architecture.** A Cloudflare Workers relay receives external Telegram updates while Google Apps Script owns business logic. Google Sheets keeps conversation, meeting, error and delivery state; Calendar/Meet and Drive/Docs own scheduling and output. tl;dv and ElevenLabs use webhooks with polling fallback; idempotency, retries and delivery confirmation prevent duplicate processing and charging.

**Why this shape.** This workflow does not require a standalone server or database: managed Google and edge services reduce operational overhead. It still must not be a fragile script, so access uses stable Telegram IDs, secrets remain in Script Properties/Worker Secrets, and external API failures have observable recovery.

**QA and operations.** The repository records 12/12 Apps Script unit checks, Worker tests, Telegram relay end-to-end, webhook/queue status, managed triggers and a daily health check. Documentation distinguishes the current production configuration from provider limits: recording depends on tl;dv/Meet policy and Apps Script has quotas.

**Safe proof.** The public case exposes the integration map, reliability approach and operational boundaries without tokens, employee identifiers, calendars, audio or corporate conversations.

---

[Назад к витрине](../README.ru.md) | [Main page](../README.md)
