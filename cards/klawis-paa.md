# Klawis PAA — Product Architecture

<img src="../assets/covers/klawis.jpg?v=2" alt="Klawis PAA — Product Architecture" width="100%">

<p><img alt="Legal AI" src="https://img.shields.io/badge/Legal%20AI-RAG%20%2B%20rules-e3a008?style=flat-square"> <img alt="Status" src="https://img.shields.io/badge/Status-Private%20product%20implementation-0f6b52?style=flat-square"> <img alt="Live" src="https://img.shields.io/badge/Klawis-live-e3a008?style=flat-square"></p>

## Русский

> **Главный сигнал:** это техническая продуктовая реализация Klawis, а не искусственно раздутый второй проект.

**Связь с продуктом.** Репозиторий содержит приватную монорепо-реализацию legal AI-навигации, которую публично представляет [Klawis](https://klawis.uz). Он остаётся отдельным в реестре ради прозрачности истории разработки, но оценивается как одна продуктовая линия.

**Архитектура.** Next.js web, FastAPI API, Supabase/PostgreSQL + pgvector, ingestion, rules engine, evaluation и deployment-контуры. AI-ответы заземляются на источники, а подсудность определяет детерминированный движок; это снижает риск выдуманных правовых рекомендаций.

**Качество.** Проверяются E2E маршрут, SSE-ответы с цитатами, hybrid search и юридические ветки. Live-статус относится к продукту, а не является обещанием раскрыть приватный исходный код.

## English

> **Main signal:** this is the private product implementation of Klawis, not an artificially inflated second project.

Private monorepo implementation behind the public [Klawis](https://klawis.uz) product: Next.js, FastAPI, Supabase/PostgreSQL + pgvector, ingestion, deterministic rules, evaluation and deployment. Source grounding and deterministic jurisdiction logic reduce the risk of fabricated legal advice. The repository is listed for transparency, while the work is evaluated as one product line.

---
[Открыть Klawis](https://klawis.uz) | [Основная карточка](klawis.md) | [Назад к витрине](../README.ru.md)
