# BelfProctor

`C#` `Node.js` `Express` `Prisma` `PostgreSQL` `React` `Vite` · **Приватный · коммерческий проект / Private · commercial project**

## Русский

**Что это.** Система прокторинга и мониторинга: агент для Windows, API для приёма данных и панель администратора, где операторы просматривают события, статусы и материалы проверки.

**Как сделано.** Агент на C# собирает события и отправляет телеметрию и файлы на бэкенд (Node.js, Express, Prisma, PostgreSQL). API проверяет и сохраняет данные, а панель на React и Vite показывает статусы, нарушения и историю. Агент, приём данных и панель разделены, поэтому систему проще наблюдать и защищать. Есть heartbeat, повторные отправки, политики мониторинга и скрипты для установки и обновления.

**Качество.** Интеграционные проверки на xUnit и Moq покрывают сохранение и загрузку политик, формирование отчёта, работу с файлами и передачу результата на сервер. Файловая система изолирована, транспорт подменён, поэтому тесты не требуют живого сервера и пользовательских данных.

**Моя роль.** Бэкенд, доменная логика, интеграции и QA.

**Ссылки:** [Матрица QA](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

## English

**What it is.** A proctoring and monitoring system: a Windows agent, an ingestion API and an admin panel where operators review events, statuses and verification material.

**How it is built.** A C# agent collects events and sends telemetry and uploads to a Node.js/Express backend with Prisma and PostgreSQL. The API validates and stores data; a React/Vite admin panel shows statuses, violations and history. Keeping agent, ingestion and admin separate makes the system easier to observe and secure. It handles heartbeats, retries, monitoring policies and installation and update scripts.

**Quality.** xUnit/Moq integration checks cover policy persistence, report generation, file handling and handoff to the transmission service, with an isolated filesystem and mocked transport, so no live server or user data is needed.

**My role.** Backend, domain logic, integrations and QA.

**Links:** [QA matrix](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
