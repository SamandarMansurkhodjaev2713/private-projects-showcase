# B24 Agent

<p><img alt="Bitrix24" src="https://img.shields.io/badge/Bitrix24-Sales%20analytics-1769aa?style=flat-square"> <img alt="Python" src="https://img.shields.io/badge/Python-Docker-3776ab?style=flat-square"> <img alt="Status" src="https://img.shields.io/badge/Status-Private%20integration-0f6b52?style=flat-square"></p>

## Русский

> **Главный сигнал:** аналитический агент не «рисует отчёт», а делает цифры CRM проверяемыми и объяснимыми.

**Что это.** Приватный агент-аналитик продаж для Bitrix24: собирает данные CRM, формирует периоды week/month, готовит отчёты и фиксирует происхождение показателей.

**Архитектура.** Контейнеризированный Python-сервис с явными границами интеграции, доменной обработки и представления отчёта. Документация отделяет допущения от источников, а тесты и QA-материалы покрывают логику расчётов и стабильность интеграции.

**Почему так.** Решение для продаж теряет ценность, если пользователь не понимает, откуда взялась цифра. Поэтому проверяемость, валюты, расписание, повторный запуск и безопасное хранение ключей важнее декоративной «AI-аналитики».

## English

> **Main signal:** the agent does not merely render a report; it makes CRM numbers traceable and explainable.

Private Bitrix24 sales-analysis agent for CRM extraction, weekly/monthly reporting and explicit metric provenance. Containerised Python boundaries separate integration, domain calculation and report delivery. Documentation and QA materials focus on calculation integrity, currencies, scheduled runs, repeatability and secret safety rather than decorative AI.

---
[Назад к галерее](README.md) | [Главная витрина](../README.md)
