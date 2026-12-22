# Sentinel Edge / smart-system

<p>
<img src="../assets/posters/ru/sentinel.jpg?v=1" alt="Sentinel Edge" width="33%">
<img src="../assets/covers/sentinel.jpg?v=2" alt="Sentinel Edge / smart-system" width="65%">
</p>

`C++` `Arduino` `Node.js` `WebSocket` `React` `Vite` · **Публичный проект · демо дашборда / Public project · dashboard demo**

## Русский

**Что это.** Локальная система «умной среды»: от прошивки до дашборда в реальном времени. Многие встраиваемые демо заканчиваются выводом показаний датчика, а здесь виден весь контур: телеметрия, обучение на базовом уровне, оценка аномалий, события и пульт оператора.

**Как сделано.**
- **Прошивка** на C++ в стиле Arduino отвечает за датчики, базовый уровень и события.
- **Последовательный протокол** передаёт кадры `TEL`, `EVT` и `CMD`.
- **Мост на Node.js** превращает поток с порта в WebSocket и API.
- **Дашборд на React и Vite** показывает состояние, графики, события и элементы управления.

Слои разделены, поэтому железо, протокол и интерфейс можно проверять по отдельности и объяснять систему без доступа к устройству.

**Качество.** Главные риски — граничные значения датчиков, повреждённые кадры, переподключение, дубли телеметрии и рассинхронизация дашборда. Публичного набора автотестов пока нет; следующий шаг — фикстуры протокола, интеграционные тесты моста и smoke-проверка с реальным железом.

**Моя роль.** Архитектура системы, связка прошивки, моста и дашборда, планирование QA.

**Ссылки:** [Демо](https://samandarmansurkhodjaev2713.github.io/sentinel-edge-smart-system/) · [Код](https://github.com/SamandarMansurkhodjaev2713/sentinel-edge-smart-system) · [Матрица QA](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

## English

**What it is.** A local smart-environment system covering the full path from firmware to a realtime dashboard: telemetry, baseline learning, anomaly scoring, events and operator controls, not just printed sensor values.

**How it is built.** Arduino-style C++ firmware handles sensors, baselines and events; a serial protocol carries `TEL`, `EVT` and `CMD` frames; a Node.js bridge turns the serial stream into WebSocket and an API; a React/Vite dashboard shows state, charts, events and controls. Each layer can be tested and explained on its own, without the physical device.

**Quality.** Key risks are sensor boundaries, malformed frames, reconnects, duplicate telemetry and dashboard desync. No public automated suite is claimed yet; next come protocol fixtures, bridge integration tests and hardware-in-the-loop smoke tests.

**My role.** System architecture, firmware, bridge and dashboard integration, and QA planning.

**Links:** [Demo](https://samandarmansurkhodjaev2713.github.io/sentinel-edge-smart-system/) · [Code](https://github.com/SamandarMansurkhodjaev2713/sentinel-edge-smart-system) · [QA matrix](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
