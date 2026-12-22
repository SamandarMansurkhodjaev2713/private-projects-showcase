# med-exe

`Rust` `Tauri` `React` `TypeScript` `SQLite` · **Приватный · десктоп / Private · desktop**

## Русский

**Что это.** Офлайн-приложение для компьютера, которое выполняет медицинские и исследовательские расчёты и хранит профили пациентов. Всё работает локально: в этой области важны точность, воспроизводимость и приватность.

**Как сделано.** Tauri даёт десктопную оболочку, интерфейс на React отвечает за формы и сценарии, ядро на Rust — за расчёты и правила предметной области, SQLite — за локальное хранение. Граница между интерфейсом и ядром проходит через типизированный IPC: чувствительная логика отделена от интерфейса, её проще тестировать, а случайные ошибки в интерфейсе её не задевают.

**Качество.** Тесты на React и Vitest проверяют формы, рабочее пространство расчётов, локализацию и отчёты; интеграционный тест на Rust и SQLite проверяет воспроизводимость результата. Главный критерий — одинаковый вход даёт одинаковый результат, а формула остаётся прозрачной.

**Моя роль.** Архитектура продукта, реализация предметной логики, десктопный UX и валидация.

**Ссылки:** [Матрица QA](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

## English

**What it is.** An offline desktop app for medical and research calculations and patient profiles. Everything runs locally, because accuracy, reproducibility and privacy are what matter in this domain.

**How it is built.** Tauri provides the desktop shell, the React UI handles forms and workflows, the Rust core owns calculations and domain rules, and SQLite stores data locally. UI and core talk over typed IPC, so sensitive logic stays separate from the interface, is easier to test and is shielded from accidental UI errors.

**Quality.** React and Vitest tests cover forms, the calculation workspace, localisation and reports; a Rust and SQLite integration test checks that results are reproducible. The core rule: identical inputs give identical, explainable outputs.

**My role.** Product architecture, domain implementation, desktop UX and validation.

**Links:** [QA matrix](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
