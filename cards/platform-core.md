# Platform Core

`Go` `NestJS` `Python` `Chatwoot` · **Приватный · каркас в работе / Private · scaffolding in progress**

## Русский

**Что это.** Общее ядро для набора AI-продуктов. Вместо того чтобы в каждом продукте заново подключать LLM-провайдеров, каналы и оценку качества, они получают единый эксплуатационный контур. Иначе быстро появляются разные форматы, непредсказуемые расходы, слабые запасные варианты, дублирование кода и невозможность централизованно проверять поведение моделей.

**Что внутри.**
- **AI Gateway (Go):** маршрутизация запросов между LLM-провайдерами, запасной провайдер, кэш, лимиты запросов и учёт стоимости.
- **Omnichannel Hub (NestJS):** единый формат событий из Telegram, WhatsApp, Instagram и веба, передача диалога живому оператору через Chatwoot.
- **Eval Harness (Python):** наборы диалогов, превращающие регрессию поведения AI в проверку в CI.

**Как сделано.** Языки выбраны по задаче, а не ради микросервисов: Go — для компактного конкурентного шлюза, NestJS — для событийной омниканальной оркестрации, Python — для оценки и AI-инструментов. Общие контракты, адаптеры и пресеты уменьшают расхождения между продуктами.

**Качество.** Проверяется не только «HTTP 200», но и маршрутизация с переключением, ограничения стоимости, контракты схем, идемпотентность каналов, передача оператору и регрессия качества ответов. Архитектура и границы готовы; промышленная нагрузка не заявляется.

**Моя роль.** Системная архитектура, границы сервисов, контракты и базовая реализация.

## English

**What it is.** A shared core for a portfolio of AI products. Instead of each product wiring up LLM providers, channels and evaluation on its own, they share one operational layer — avoiding mismatched formats, unpredictable costs, weak fallbacks, duplication and no central way to test model behaviour.

**Inside.** A Go AI Gateway for provider routing, fallback, caching, rate limits and cost accounting; a NestJS Omnichannel Hub that normalises Telegram, WhatsApp, Instagram and web events and hands conversations to humans via Chatwoot; and a Python Eval Harness whose dialogue datasets make AI regressions a CI gate.

**How it is built.** Each language fits its job rather than a microservices fashion: Go for a compact concurrent gateway, NestJS for event-driven orchestration, Python for evaluation and AI tooling. Shared contracts, adapters and presets reduce drift between products.

**Quality.** Checks go beyond HTTP 200: routing and fallback, cost limits, schema contracts, channel idempotency, human takeover and answer-quality regression. The architecture and boundaries are in place; production load is not claimed.

**My role.** System architecture, service boundaries, contracts and foundation implementation.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
