# Echelon Desktop

<p>
<img src="../assets/posters/ru/echelon.jpg?v=1" alt="Echelon Desktop" width="33%">
<img src="../assets/covers/echelon.jpg?v=2" alt="Echelon Desktop" width="65%">
</p>

`Astro` `Playwright` `axe-core` `GitHub Pages` · **Публичный сайт / Public site**

## Русский

**Что это.** Презентационный сайт Echelon Desktop — концепта личного помощника владельца бизнеса. Страница рассказывает о продукте через одну рабочую «смену»: входящие события сортируются, правило пользователя запоминается, часть задач выполняется автоматически, а дорогие решения остаются за человеком.

**Как сделано.** Статический сайт на Astro с типизированными словарями RU/EN/UZ, локальным состоянием сессии и сценами из компонентов. Анимации написаны вручную, без UI-фреймворка и анимационного движка: при редизайне тяжёлый GSAP убран из критического пути, а переходы по прокрутке сохранены. Сайт работает с клавиатуры, учитывает настройку «меньше движения» и узкие экраны.

**Качество.** Модульные проверки сессии, локализации и анимаций; сценарии Playwright в Chromium, Firefox, WebKit и на Pixel 7 при ширине 360 px; проверка доступности axe по WCAG 2.1 A/AA; визуальная регрессия по 51 эталонному снимку; контраст, консоль и переполнение. Публикация на GitHub Pages автоматизирована.

**Репозитории.** `echelon-site-main` — актуальная версия, `echelon-site` — предыдущая реализация той же продуктовой линии.

**Ссылки:** [Демо](https://samandarmansurkhodjaev2713.github.io/echelon-site-main/) · [Код](https://github.com/SamandarMansurkhodjaev2713/echelon-site-main)

## English

**What it is.** A presentation site for Echelon Desktop, a personal assistant concept for business owners. The page tells the story as one working shift: events are sorted, a user rule is remembered, some work is automated and high-cost decisions stay with the human.

**How it is built.** A static Astro site with typed RU/EN/UZ dictionaries, local session state and component-driven scenes. Motion is native, with no UI framework or animation engine: the redesign removed heavy GSAP from the critical path while keeping scroll-driven transitions. It supports keyboard use, reduced motion and narrow screens.

**Quality.** Unit checks for session, i18n and motion; Playwright journeys in Chromium, Firefox, WebKit and Pixel 7 at 360 px; axe WCAG 2.1 A/AA; visual regression against 51 baselines; contrast, console and overflow checks. GitHub Pages deployment runs through a workflow.

**Repositories.** `echelon-site-main` is the current version; `echelon-site` is the earlier implementation of the same product line.

**Links:** [Demo](https://samandarmansurkhodjaev2713.github.io/echelon-site-main/) · [Code](https://github.com/SamandarMansurkhodjaev2713/echelon-site-main)

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
