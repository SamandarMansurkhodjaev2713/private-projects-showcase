# Дело

`Next.js` · **Публичное демо / Public demo**

## Русский

**Что это.** Небольшая CRM для юриста: таблица клиентов, статусы дел, карточка, канбан, поиск, счётчики и следующий шаг. Каждый посетитель работает в своём изолированном демо-пространстве без входа.

**Как сделано.** Модель статусов отделена от интерфейса, а переходы реализованы как конечный автомат, поэтому интерфейс предлагает только допустимые действия. Изоляция демо-данных делает публичный просмотр безопасным и повторяемым.

**Качество.** Главные риски — неверный статус, потеря контекста и смешение данных разных посетителей. Поэтому в центре внимания инварианты переходов, действия в карточке и границы пространства.

## English

**What it is.** A small CRM for a lawyer: client table, case statuses, client card, kanban, search, counters and next steps. Every visitor gets an isolated demo workspace with no sign-in.

**How it is built.** The status model is kept apart from the UI, and transitions are a finite-state machine, so the interface offers only valid actions. Isolated demo data makes public browsing safe and repeatable.

**Quality.** The main risks are a wrong status, lost context and data leaking between visitors, so the focus is on transition invariants, card actions and workspace boundaries.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
