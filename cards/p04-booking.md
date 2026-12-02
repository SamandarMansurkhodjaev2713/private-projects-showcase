# AI Booking Administrator

`LLM` · **Фундамент в работе / Foundation in progress**

## Русский

**Что это.** Основа для онлайн-записи в сервисном бизнесе — салонах, барбершопах и клиниках. AI-администратор ведёт диалог с клиентом, но никогда не подтверждает то, что система не зарезервировала: не придумывает свободное время и не допускает двойной записи.

**Как сделано.** Языковая модель отвечает за речь и уточнение намерения, а выбор слота, резервирование и подтверждение принадлежат детерминированной доменной логике. Контракт между диалогом и календарём превращает рискованный текстовый сценарий в проверяемую транзакцию.

**Качество.** Критичные проверки: одновременные запросы на один слот, устаревшее сообщение, отмена, недоступный ресурс и отсутствие подтверждённой брони.

## English

**What it is.** A foundation for appointment booking in service businesses — salons, barbershops and clinics. The AI administrator talks to the customer but never confirms anything the system has not reserved: no invented availability and no double bookings.

**How it is built.** The language model handles wording and intent clarification, while slot selection, reservation and confirmation stay in deterministic domain logic. The contract between dialogue and calendar turns a risky text exchange into a verifiable transaction.

**Quality.** Critical checks: concurrent requests for the same slot, stale messages, cancellations, unavailable resources and missing confirmed reservations.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
