# B24 Agent

<img src="../assets/posters/ru/b24.jpg?v=1" alt="B24 Agent" width="40%">

`Python` `Docker` `Bitrix24` · **Приватный · интеграция / Private · integration**

## Русский

**Что это.** Агент-аналитик продаж для Bitrix24. Он собирает данные из CRM, строит отчёты за неделю и за месяц и фиксирует, откуда взялся каждый показатель.

**Как сделано.** Python-сервис в контейнере с чёткими границами: интеграция с CRM, расчёты и подготовка отчёта живут отдельно. Документация разделяет допущения и источники данных, а тесты и QA-материалы покрывают логику расчётов и устойчивость интеграции.

**Почему так.** Отчёт по продажам бесполезен, если непонятно, откуда цифра. Поэтому проверяемость, учёт валют, запуск по расписанию, повторяемость и безопасное хранение ключей здесь важнее эффектной «AI-аналитики».

## English

**What it is.** A sales analytics agent for Bitrix24. It pulls CRM data, builds weekly and monthly reports and records where every metric comes from.

**How it is built.** A containerised Python service with clear boundaries between CRM integration, calculation and report delivery. The documentation separates assumptions from data sources, and tests and QA materials cover calculation logic and integration stability.

**Why this way.** A sales report is useless if nobody knows where a number came from. Traceability, currencies, scheduled runs, repeatability and safe secret storage matter more here than decorative "AI analytics".

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
