# AI Booking Administrator

<p><img alt="AI" src="https://img.shields.io/badge/AI-Booking%20safety-e3a008?style=flat-square"> <img alt="Status" src="https://img.shields.io/badge/Status-Active%20foundation-0f6b52?style=flat-square"> <img alt="Rule" src="https://img.shields.io/badge/Rule-No%20double%20booking-c2410c?style=flat-square"></p>

## Русский

> **Главный сигнал:** диалоговый AI-администратор никогда не подтверждает то, что система не зарезервировала.

**Что это.** Активная продуктовая основа для записи в сервисном бизнесе: салоны, барбершопы и клиники. Она ведёт клиента по диалогу, но не придумывает свободное время и не допускает двойного бронирования.

**Архитектура.** LLM отвечает за язык и уточнение намерения, а слот, резервирование и подтверждение принадлежат детерминированному доменному контуру. Контракт между диалогом и календарём превращает рискованный текстовый сценарий в проверяемую транзакцию.

**Качество.** Критичные проверки: параллельные запросы на слот, устаревшее сообщение, отмена, недоступный ресурс и отсутствие подтверждённой резервации.

## English

> **Main signal:** a conversational AI administrator never confirms what the system has not reserved.

Active foundation for appointment booking in service businesses. The LLM handles language and intent clarification; availability, reservation and confirmation stay deterministic. This contract turns a risky text interaction into a verifiable transaction, with priority on double-booking, stale interaction, cancellation and unavailable-resource cases.

---
[Назад к витрине](../README.ru.md) | [Main page](../README.md)
