# VFS Killer Main

`Python` `Playwright` `Camoufox` `aiogram` `Redis` `Docker` · **Приватный · коммерческий проект / Private · commercial project**

## Русский

**Что это.** Система автоматизации браузера для сложного внешнего процесса, которой оператор управляет через Telegram-бота. Реальные сценарии в браузере ломаются из-за таймингов, сессий, внешнего состояния, сетевых сбоев, прокси, нестабильных страниц и защиты от автоматизации, поэтому «скрипта, который нажимает кнопки», здесь недостаточно.

**Как сделано.** Движок сценариев управляет шагами, слой браузера изолирует автоматизацию, Telegram-бот даёт оператору контроль и статусы, диагностика помогает быстро понять причину сбоя, а Docker делает запуск повторяемым. Повторы, логи, скриншоты и чёткие границы состояния не дают системе превратиться в чёрный ящик при первом нестабильном случае.

**Качество.** Тесты на pytest и асинхронный интеграционный сценарий проверяли конфигурацию, работу воркера, обнаружение сигнала и его передачу через Redis на следующий этап. Поведение внешнего сайта отделено от детерминированной логики: нестабильная третья сторона не может быть единственной основой регрессии.

**Моя роль.** Архитектура автоматизации, сценарии в браузере, диагностика и тестирование.

**Ссылки:** [Матрица QA](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

## English

**What it is.** A browser automation system for a complex external workflow, controlled by an operator through a Telegram bot. Real browser workflows break because of timing, sessions, external state, network errors, proxies, unstable pages and anti-automation measures, so "a script that clicks buttons" is not enough.

**How it is built.** A workflow engine drives the steps, a browser layer isolates automation, the Telegram bot gives the operator control and status, diagnostics make failures quick to understand, and Docker makes runs repeatable. Retries, logs, screenshots and clear state boundaries keep the system from becoming a black box at the first unstable case.

**Quality.** pytest and an asynchronous integration flow covered configuration, worker behaviour, signal detection and handing the signal on through Redis. External-site behaviour is kept apart from deterministic logic, because an unstable third party should never be the only regression oracle.

**My role.** Automation architecture, browser workflows, diagnostics and QA.

**Links:** [QA matrix](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
