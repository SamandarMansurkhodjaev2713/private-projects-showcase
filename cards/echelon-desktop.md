# Echelon Desktop

<img src="../assets/covers/echelon.jpg?v=2" alt="Echelon Desktop" width="100%">

<p><img alt="Astro" src="https://img.shields.io/badge/Astro-product%20narrative-1769aa?style=flat-square"> <img alt="Status" src="https://img.shields.io/badge/Status-live%20presentation-0f6b52?style=flat-square"> <img alt="Quality" src="https://img.shields.io/badge/Quality-i18n%20%2B%20a11y-e3a008?style=flat-square"></p>

## Русский

> **Главный сигнал:** презентационный сайт сам объясняет ценность продукта через работающий сценарий, а не через набор маркетинговых блоков.

**Что это.** Публичный презентационный сайт Echelon Desktop - концепта персонального помощника владельца бизнеса. Страница устроена как одна «смена»: входящие события классифицируются, правило пользователя запоминается, часть задач автоматизируется, а решение с высокой ценой остаётся за человеком.

**Архитектура и UX.** Astro static site с типизированными RU/EN/UZ-словарями, локальным session state, компонентной сценографией и нативной motion-логикой без UI framework и animation engine. Редизайн сознательно убрал тяжёлый GSAP с critical path, сохранив сценарные scroll-переходы и адаптировав сайт под клавиатуру, reduced motion и узкие экраны.

**Качество.** Репозиторий фиксирует unit-проверки session/i18n/motion, Playwright-пути в Chromium, Firefox, WebKit и на Pixel 7/360 px, axe WCAG 2.1 A/AA, visual regression с 51 baseline, проверки contrast, console и overflow. Публикация на GitHub Pages автоматизирована workflow.

**Связанные репозитории.** `echelon-site-main` - актуальная live-версия; `echelon-site` сохранён как предыдущая реализация. Это одна продуктовая линия, а не два независимых продукта.

## English

> **Main signal:** the presentation site explains product value through a working narrative, not through a stack of marketing blocks.

**What it is.** A public presentation site for Echelon Desktop, a personal assistant concept for a business owner. The page behaves like one operating shift: events are classified, a user rule is remembered, some work is automated and high-cost decisions remain with the human.

**Architecture and UX.** An Astro static site with typed RU/EN/UZ dictionaries, local session state, component-driven scenes and native motion without a UI framework or animation engine. The redesign deliberately removed heavy GSAP from the critical path while preserving scenario-based scroll transitions and supporting keyboard use, reduced motion and narrow screens.

**Quality.** The repository records unit coverage for session/i18n/motion, Playwright journeys in Chromium, Firefox, WebKit and Pixel 7/360 px, axe WCAG 2.1 A/AA, visual regression with 51 baselines, contrast/console/overflow checks and GitHub Pages deployment through a workflow.

**Related repositories.** `echelon-site-main` is the current live version; `echelon-site` is retained as the earlier implementation. They are one product line, not two unrelated products.

---

[Сайт / Live](https://samandarmansurkhodjaev2713.github.io/echelon-site-main/) | [Код / Code](https://github.com/SamandarMansurkhodjaev2713/echelon-site-main) | [Назад к витрине](../README.ru.md)
