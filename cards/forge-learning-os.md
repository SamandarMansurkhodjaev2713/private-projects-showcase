# Forge / Learning OS

`Next.js 15` `React 19` `Prisma` `Auth.js` `Zod` · **Приватный · в активной разработке / Private · in active development**

## Русский

**Что это.** Мой личный продукт: платформа обучения с AI, где прогресс измеряется не просмотренными уроками, а реальными результатами — проектами, подтверждениями навыка, кейсами для портфолио и коммерческими предложениями клиентам.

**Что внутри.**
- **Треки и миссии:** обучение разбито на задания с контрольными точками.
- **Подтверждения:** что человек построил и какие проверки прошёл.
- **Портфолио:** кейсы, которые можно показать рынку.
- **Предложения клиентам:** путь от навыка к коммерческому офферу.

**Как сделано.** Модель данных описывает треки, миссии, контрольные точки, подтверждения и кейсы. Приложение разделяет обучение, проверку, портфолио и предложения клиентам; бизнес-логика живёт в сервисном слое отдельно от интерфейса, а типизированная валидация на Zod держит данные в порядке. Контент загружается из типизированного сида, действия выполняются через server actions.

**Качество.** Ключевые риски — приватность данных, переходы между состояниями обучения, восстановление длинных сценариев и качество ответов AI. Публичной автоматизации нет; следующий шаг — эталонные сценарии обучения, проверки прав, восстановление сценариев и набор данных для оценки модели.

**Моя роль.** Основатель: архитектура продукта, UX и разработка всего стека.

**Ссылки:** [Матрица QA](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

## English

**What it is.** My own product: an AI-native learning platform where progress is measured not by lessons watched but by real output — projects, evidence of skill, portfolio cases and client offers.

**Inside.** Tracks and missions with gates, an evidence engine, portfolio cases and a workflow that turns skills into client offers.

**How it is built.** The data model covers tracks, missions, gates, evidence and portfolio cases. The app separates learning, validation, portfolio and client offers; business logic sits in a service layer away from the UI, and typed Zod validation keeps data consistent. Content comes from a typed seed, and actions run through server actions.

**Quality.** The key risks are user-data privacy, learning-state transitions, recovery of long workflows and AI output quality. No public automation yet; next come golden learning scenarios, permission checks, workflow recovery and a model-evaluation dataset.

**My role.** Founder: product architecture, UX and full-stack engineering.

**Links:** [QA matrix](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio/blob/master/docs/project-quality-matrix.md)

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
