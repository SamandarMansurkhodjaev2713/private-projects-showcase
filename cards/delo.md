# Дело

<p><img alt="Next.js" src="https://img.shields.io/badge/Next.js-Live%20CRM-111111?style=flat-square"> <img alt="Status" src="https://img.shields.io/badge/Status-Public%20demo-e3a008?style=flat-square"> <img alt="UX" src="https://img.shields.io/badge/Focus-Workflow%20UX-c2410c?style=flat-square"></p>

## Русский

> **Главный сигнал:** маленький, но законченный workflow-продукт: полезный сценарий, безопасное демо и понятные переходы состояния.

**Что это.** Live CRM-демонстрация для юриста: таблица клиентов, статусы дел, карточка, канбан, поиск, счётчики и следующий шаг. Каждый посетитель работает в изолированном demo-workspace без логина.

**Архитектура.** Next.js-интерфейс держит доменную модель статусов отдельно от отображения; переходы реализованы как конечный автомат, поэтому UI предлагает только допустимые действия. Изоляция demo-data делает публичный просмотр безопасным и повторяемым.

**Качество.** Основные риски — неверный статус, потеря контекста и смешение данных между посетителями. Поэтому в фокусе инварианты переходов, действия карточки и границы workspace.

**Демо:** [delo-mu.vercel.app](https://delo-mu.vercel.app)

## English

> **Main signal:** a small but complete workflow product with a useful scenario, safe demo and explicit state transitions.

Live legal CRM demo with client table, case statuses, cards, kanban, search, counters and next actions. Next.js keeps domain state separate from presentation; a finite-state model offers only valid transitions. Every visitor receives an isolated demo workspace, making public exploration safe and repeatable.

---
[Назад к галерее](README.md) | [Главная витрина](../README.md)
