# AI Classroom Intelligence Platform

`Python` `FastAPI` `React` `TypeScript` `PostgreSQL` `Pydantic` · **Приватный · фундамент продукта / Private · product foundation**

## Русский

**Что это.** Аналитика учебных занятий, построенная вокруг приватности. Каждый вывод хранится как проверяемое событие: временной отрезок, источник, уверенность модели, качество данных и статус проверки человеком. Вместо одной непрозрачной оценки — цепочка доказательств.

**Как сделано.** API на FastAPI, дашборд на React и TypeScript, Python-обработчики для AI, общие контракты, очереди, локальное файловое хранилище и слой данных, совместимый с SQLite и PostgreSQL. Доменная логика не зависит от инфраструктуры: модели и внешние инструменты подключаются через порты и адаптеры. Видео и аудио обрабатываются локально, а спорные выводы уходят на проверку человеку.

**Качество.** Строгая валидация на Pydantic, модульные, интеграционные и API-тесты, проверка жизненного цикла задач, хранилища, каталога медиа и адаптеров моделей. Детерминированные демо-данные и эталонные отчёты позволяют показывать систему и ловить регрессии ещё до установки камер. Низкая уверенность и плохие данные не маскируются, а отправляют событие на проверку.

**Моя роль.** Архитектура, доменная модель, основа AI и бэкенда, дашборд и QA.

## English

**What it is.** Privacy-first classroom analytics. Every conclusion is stored as a traceable evidence event with a time range, source model, confidence, data-quality state and human-review status, instead of a single opaque score.

**How it is built.** A FastAPI boundary, a React/TypeScript dashboard, Python AI workers, shared contracts, queues, local object storage and a persistence layer compatible with SQLite and PostgreSQL. The domain does not depend on infrastructure; models and external tools plug in through ports and adapters. Media is processed locally, and uncertain findings go to human review.

**Quality.** Strict Pydantic validation, unit, integration and API tests, plus checks for the job lifecycle, storage, media catalogue and model adapters. Deterministic demo data and golden reports make the system reviewable and regression-testable before real-room hardware is connected.

**My role.** Architecture, domain model, AI and backend foundation, dashboard and QA.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
