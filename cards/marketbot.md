# Marketbot

`Python` `gRPC` `RabbitMQ` `PostgreSQL` `Telegram` `React` · **Приватный · коммерческий проект / Private · commercial project**

## Русский

**Что это.** Платформа автоматизации для электронной коммерции: собирает предложения магазинов, ведёт подписки пользователей, генерирует партнёрские ссылки и доставляет уведомления в Telegram. Ручной рутины нет, а операционная панель даёт контроль над процессом.

**Как сделано.** Событийная архитектура на Python-сервисах с контрактами gRPC и очередями RabbitMQ:
- **Сбор:** получает и нормализует предложения.
- **Подписки:** хранит интересы пользователей.
- **Уведомления:** доставляет события в Telegram-бот.
- **Ссылки:** генерирует партнёрские ссылки.
- **Панель на React:** контроль и диагностика.

Очереди делают систему устойчивой к задержкам и сбоям внешних источников и к росту числа сценариев.

**Качество.** pytest для доменной логики: защита от дублей, правила цен и скидок, ссылки. Отдельно проверяются повторные попытки, хранение, возврат сообщений в очередь и уведомления в Telegram; есть отчёт о нагрузочном тестировании. Это снижает риск дублей, неверной цены и потерянных уведомлений.

**Моя роль.** Архитектура бэкенда и автоматизации, интеграции и эксплуатационное QA.

**Ссылки:** [Матрица QA](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

## English

**What it is.** An e-commerce automation platform that collects offers, manages user subscriptions, generates affiliate links and delivers Telegram notifications, with an operations panel for control.

**How it is built.** Event-driven Python services with gRPC contracts and RabbitMQ queues: ingestion normalises offers, a subscription service stores interests, a notification service delivers events to the Telegram bot, a link service generates affiliate links, and a React panel provides control and diagnostics. Queues make the system resilient to delays, failing sources and growing scenarios.

**Quality.** pytest for deduplication, price and discount rules and URLs, plus service-level checks for retries, retention, requeueing and Telegram notifications; a load-test report is documented separately.

**My role.** Backend and automation architecture, integrations and operational QA.

**Links:** [QA matrix](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
