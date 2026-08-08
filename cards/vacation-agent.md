# Vacation Agent

<p><img alt="Python" src="https://img.shields.io/badge/Python-Telegram%20workflow-3776ab?style=flat-square"> <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-Durable%20data-336791?style=flat-square"> <img alt="Status" src="https://img.shields.io/badge/Status-Private%20operational%20system-0f6b52?style=flat-square"></p>

## Русский

> **Главный сигнал:** корпоративная автоматизация, в которой важнее корректность процесса и подтверждение человека, чем «AI ради AI».

**Что это.** Приватный Telegram-бот для ведения структуры компании и графика отпусков: карточки сотрудников, роли, импорт/экспорт Excel, подготовка приказов, напоминания и контроль незавершённых действий.

**Архитектура.** Python-приложение работает поверх PostgreSQL в Docker; доменная логика отделена от Telegram-интерфейса и хранения данных. Импорт сначала строит diff и ждёт подтверждения, изменения пишутся в журнал, а архив заменяет необратимое удаление. Бэкап, healthcheck и перезапуск защищают повседневную эксплуатацию.

**Почему так.** В кадровом процессе ошибочный «автоматический» шаг опаснее ручной задержки. Поэтому бот готовит документы и контролирует цепочку, но не выдаёт результат человеческого подтверждения за совершённое действие.

**Качество и безопасный показ.** Проверяются роли, импорт с предпросмотром, идемпотентность ежемесячного цикла и восстановление после перезапуска. Репозиторий остаётся приватным из-за реальных персональных данных; публична только эта карточка.

## English

> **Main signal:** operational automation where deterministic workflow and human confirmation matter more than using AI for its own sake.

Private Telegram workflow for organisation structure, vacation schedules, Excel import/export, order preparation, reminders and incomplete-action tracking. Python domain logic is separated from Telegram and PostgreSQL/Docker infrastructure; imports show a diff before confirmation, changes are journaled, and archival replaces destructive deletion. The safe case focuses on roles, idempotent monthly flows and recovery without exposing employee data.

---
[Назад к галерее](README.md) | [Главная витрина](../README.md)
