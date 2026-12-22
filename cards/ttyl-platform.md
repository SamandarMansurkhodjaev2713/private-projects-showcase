# TTYL Platform

<p>
<img src="../assets/posters/ru/ttyl.jpg?v=1" alt="TTYL Platform" width="33%">
<img src="../assets/covers/ttyl.jpg?v=2" alt="TTYL Platform" width="65%">
</p>

`NestJS · Next.js · PostgreSQL · Redis · MinIO · WebSocket` · **Приватный · коммерческий / Private · commercial**

## Русский

**Что это.** Платформа для командной работы, которая разворачивается на серверах компании: проекты, задачи, чаты, файлы, поиск, уведомления, роли и журнал действий. Данные не уходят в сторонние облачные сервисы.

**Как устроено.** Система разделена на модули: пользователи, рабочие пространства, проекты, сообщения, файлы, поиск, уведомления, аудит и realtime-шлюз. Файлы хранятся отдельно от базы, а права проверяются через единую модель ролей.

**Качество.** Модульные, интеграционные и сквозные проверки авторизации и ролей, MFA, защиты от повторов и CSRF, WebSocket, файловых операций и очередей. Главный риск — ошибки на стыке сервисов, поэтому тесты сосредоточены там.

**Моя роль.** 11 месяцев: продукт и проекты, техническое лидерство, разработка модулей, интеграции и приёмка релизов.

## English

**What it is.** A team collaboration platform deployed on the company’s own servers: projects, tasks, chat, files, search, notifications, roles and an audit log. Data never leaves for third-party cloud services.

**How it works.** The system is split into modules: identity, workspaces, projects, messaging, files, search, notifications, audit and a realtime gateway. Files are stored apart from the database and permissions go through one role model.

**Quality.** Unit, integration and end-to-end checks for auth and roles, MFA, idempotency, CSRF, WebSocket, file operations and queues. The main risk is at service boundaries, so that is where testing focuses.

**My role.** 11 months: product and project management, technical leadership, module development, integrations and release acceptance.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
