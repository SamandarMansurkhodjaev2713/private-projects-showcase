# BioFlux Observer

`React` `TypeScript` `Vite` `TanStack Query` `Recharts` `Vitest` · **Публичный прототип / Public prototype**

## Русский

**Что это.** Панель наблюдения за биогазовой станцией, работающая только на чтение. Оператор за секунды видит стабильность процесса, дрейф сигналов, приоритет аварий, достоверность данных и экономику станции.

**Что внутри.** Телеметрия, схема процесса, аварии, качество данных, отчёты и экономика для инвестора.

**Как сделано.** Типы описывают станции, сигналы, уровни критичности, участки процесса, роли и права. Имитация API повторяет будущий контракт бэкенда, поэтому сценарий можно проверить до подключения контроллеров и реальной телеметрии. Прототип намеренно не отправляет команды оборудованию: наблюдение отделено от управления. Симуляция воспроизводит штатный режим, дрейф, аварию и плохие данные без физической станции.

**Качество.** Сборка проходит; в публичном наборе Vitest пока один смоук-тест. Следующий шаг — тесты правил аварий и качества данных, контрактные тесты со шлюзом телеметрии и визуальная регрессия плотных экранов.

**Моя роль.** Предметная модель, UX панели, архитектура фронтенда и тестирование.

## English

**What it is.** A read-only monitoring dashboard for a biogas plant. In seconds an operator can see process stability, signal drift, alarm priority, data trustworthiness and the plant's economics.

**Inside.** Telemetry, a process map, alarms, data quality, reports and investor economics.

**How it is built.** Types describe stations, signals, severity, process areas, roles and permissions. A mock API mirrors the future backend contract, so the product flow can be tested before PLCs and real telemetry are connected. The prototype deliberately sends no commands to equipment, keeping monitoring apart from control. Simulated scenarios cover normal operation, drift, alarms and poor data without a physical plant.

**Quality.** The production build passes; the public Vitest suite has a single smoke test so far. Next: tests for alarm and data-quality rules, contract tests against the telemetry gateway and visual regression for dense screens.

**My role.** Domain modelling, dashboard UX, frontend architecture and testing.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
