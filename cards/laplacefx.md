# LaplaceFX

<p><img alt="Python" src="https://img.shields.io/badge/Python-Trading%20research-3776ab?style=flat-square"> <img alt="Status" src="https://img.shields.io/badge/Status-Private%20demo%20execution-0f6b52?style=flat-square"> <img alt="Risk" src="https://img.shields.io/badge/Focus-Risk%20management-c2410c?style=flat-square"></p>

## Русский

> **Главный сигнал:** финансовый прототип оценивается по устойчивости и управлению риском, а не по обещанию «сигналов с высокой точностью».

**Что это.** Приватный Telegram-бот для Forex research, сигналов и demo-автотрейдинга. Он объясняет решение, считает риск, ведёт позиции, показывает статистику и не скрывает размер выборки или ограничения стратегии.

**Архитектура.** Гексагональная Python-архитектура: Telegram UX, FastAPI health/metrics, PostgreSQL + TimescaleDB, Redis, планировщик, Prometheus/Grafana и Docker Compose. Рыночный сигнал, исполнение, риск и наблюдаемость разделены.

**Качество.** Идеи проходят walk-forward, проверку устойчивости к сдвигу окна и Deflated Sharpe Ratio до demo-исполнения. Это исследовательский продукт на демо-счёте, не инвестиционная рекомендация и не обещание доходности.

## English

> **Main signal:** a financial prototype is judged by robustness and risk management, not by a promise of highly accurate signals.

Private Telegram bot for Forex research, explainable signals and demo execution. Hexagonal Python architecture separates UX, signal engine, execution, risk and observability across FastAPI, PostgreSQL/TimescaleDB, Redis, Prometheus/Grafana and Docker. Strategies are checked with walk-forward analysis, window-shift robustness and Deflated Sharpe Ratio before demo execution. It is research on a demo account, not investment advice.

---
[Назад к витрине](../README.ru.md) | [Main page](../README.md)
