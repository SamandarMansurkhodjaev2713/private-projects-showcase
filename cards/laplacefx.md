# LaplaceFX

`Python` `FastAPI` `PostgreSQL` `TimescaleDB` `Redis` `Prometheus` `Grafana` `Docker` · **Приватный · демо-счёт / Private · demo account**

## Русский

**Что это.** Telegram-бот для исследований на рынке Forex, сигналов и автоторговли на демо-счёте. Он объясняет каждое решение, считает риск, ведёт позиции и показывает статистику, не скрывая размер выборки и ограничения стратегии. Это исследовательский продукт, а не инвестиционная рекомендация и не обещание доходности.

**Как сделано.** Гексагональная архитектура на Python: интерфейс в Telegram, FastAPI для проверки состояния и метрик, PostgreSQL с TimescaleDB, Redis, планировщик, Prometheus и Grafana, Docker Compose. Сигналы, исполнение, управление риском и наблюдаемость разделены.

**Качество.** Прежде чем попасть на демо-счёт, стратегия проходит walk-forward-анализ, проверку устойчивости к сдвигу окна и Deflated Sharpe Ratio. Прототип оценивается по устойчивости и контролю риска, а не по «точности сигналов».

## English

**What it is.** A Telegram bot for Forex research, explainable signals and automated trading on a demo account. It explains each decision, calculates risk, manages positions and shows statistics without hiding sample size or strategy limits. It is research, not investment advice or a promise of returns.

**How it is built.** Hexagonal Python architecture: Telegram UI, FastAPI for health and metrics, PostgreSQL with TimescaleDB, Redis, a scheduler, Prometheus/Grafana and Docker Compose. Signals, execution, risk and observability are separate.

**Quality.** Strategies pass walk-forward analysis, window-shift robustness checks and the Deflated Sharpe Ratio before demo execution. The prototype is judged by robustness and risk control, not by signal accuracy.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
