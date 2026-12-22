# Доступное Право

<p>
<img src="../assets/posters/ru/pravo.jpg?v=1" alt="Доступное Право" width="33%">
<img src="../assets/covers/dostupnoe-pravo.jpg?v=2" alt="Доступное Право" width="65%">
</p>

`Next.js 16 · React 19 · TypeScript · Supabase · PostgreSQL` · **Open source / Open source**

## Русский

**Что это.** CRM для частной юридической практики. Клиенты, ход дела и следующий шаг собраны на одном экране: таблица и канбан, карточка клиента, история статусов, заметки, напоминания, поиск, экспорт и уведомления в Telegram и на почту.

**Как устроено.** Слои с зависимостями внутрь: интерфейс → инфраструктура → сценарии → домен. Домен охраняет правила смены статусов, а проверка версии не даёт молча затереть изменения из другой вкладки. Если Telegram недоступен, клиент всё равно сохраняется.

**Качество.** 192 теста: домен, сценарии, устойчивость, переводы и архитектурные границы. Инварианты базы проверяются на живом PostgreSQL, CI запускает типы, линтер, тесты и сборку.

[Код](https://github.com/SamandarMansurkhodjaev2713/dostupnoe-pravo)

## English

**What it is.** A CRM for a private legal practice. Clients, case progress and the next step on one screen: table and kanban, client card, status history, notes, reminders, search, export and Telegram/email notifications.

**How it works.** Layers with inward dependencies: web → infrastructure → use cases → domain. The domain guards status rules, and version checks stop silent overwrites from another tab. If Telegram is down, the client is still saved.

**Quality.** 192 tests cover the domain, use cases, resilience, translations and architecture boundaries. Database invariants are checked on a live PostgreSQL; CI runs types, lint, tests and build.

[Code](https://github.com/SamandarMansurkhodjaev2713/dostupnoe-pravo)

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
