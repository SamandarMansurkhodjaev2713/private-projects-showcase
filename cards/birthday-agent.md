# Birthday Agent

<p><img alt="Python" src="https://img.shields.io/badge/Python-Clean%20Architecture-3776ab?style=flat-square"> <img alt="Quality" src="https://img.shields.io/badge/Quality-718%20tests-1769aa?style=flat-square"> <img alt="Status" src="https://img.shields.io/badge/Status-Private%20operational%20system-0f6b52?style=flat-square"></p>

## Русский

> **Главный сигнал:** небольшая внешне задача спроектирована как надёжная система: не потерять данные, не поздравить дважды и не ошибиться публично.

**Что это.** Приватный корпоративный Telegram-бот, который ведёт список сотрудников и автоматически публикует поздравления в канал в нужный день. Есть импорт Excel с предпросмотром, архив, экспорт, проверка прав канала, библиотека авторских шаблонов и неизменяемый журнал действий.

**Архитектура.** Чистые слои `domain → application → infrastructure`: календарная и кадровая логика не зависит от Telegram, базы или текущего времени. PostgreSQL, миграции, Docker, scheduler и healthchecks образуют эксплуатационный контур.

**Качество.** В репозитории зафиксированы **718 тестов**, strict typing и CI. Приоритет — дедупликация публикаций, импорт с подтверждением, права доступа, корректные даты и невозможность случайно раскрыть возраст или персональные данные.

## English

> **Main signal:** a seemingly small task is engineered as a reliable system: do not lose data, congratulate twice or make a public mistake.

Private corporate Telegram bot for employee records and scheduled channel congratulations. It combines previewed Excel import, archive/export, channel-permission checks, immutable audit history and curated templates. Clean `domain → application → infrastructure` boundaries keep core rules independent from Telegram and storage. The repository records 718 tests, strict typing and CI, with risk focus on deduplication, dates, permissions and personal-data safety.

---
[Назад к галерее](README.md) | [Главная витрина](../README.md)
