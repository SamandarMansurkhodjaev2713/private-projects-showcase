# Vacation Agent

<img src="../assets/posters/ru/vacation.jpg?v=1" alt="Vacation Agent" width="40%">

`Python` `PostgreSQL` `Docker` `Telegram` · **Приватный · в эксплуатации / Private · in operation**

## Русский

**Что это.** Корпоративный Telegram-бот для структуры компании и графика отпусков: карточки сотрудников, роли, импорт и экспорт Excel, подготовка приказов, напоминания и контроль незавершённых действий.

**Как сделано.** Python-приложение на PostgreSQL в Docker; доменная логика отделена от Telegram и хранения данных. Импорт сначала показывает разницу и ждёт подтверждения, все изменения пишутся в журнал, а вместо безвозвратного удаления — архив. Резервные копии, проверки состояния и автоперезапуск защищают ежедневную работу.

**Почему так.** В кадровом процессе ошибочный автоматический шаг опаснее ручной задержки. Поэтому бот готовит документы и следит за цепочкой, но не выдаёт ожидание подтверждения человека за уже совершённое действие.

**Качество.** Проверяются роли, импорт с предпросмотром, идемпотентность ежемесячного цикла и восстановление после перезапуска. Репозиторий закрыт, потому что содержит реальные персональные данные; публична только эта карточка.

## English

**What it is.** A corporate Telegram bot for company structure and vacation schedules: employee records, roles, Excel import and export, order preparation, reminders and tracking of unfinished actions.

**How it is built.** A Python application on PostgreSQL in Docker, with domain logic separate from Telegram and storage. Imports show a diff and wait for confirmation, every change is journaled, and archiving replaces destructive deletion. Backups, healthchecks and restarts keep daily operation safe.

**Why.** In HR, a wrong automatic step is worse than a manual delay, so the bot prepares documents and tracks the chain but never treats a pending human confirmation as a completed action.

**Quality.** Roles, previewed imports, idempotent monthly cycles and recovery after restart are tested. The repository stays private because it holds real personal data; only this card is public.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
