# Навигатор по проектам / Role-Based Project Navigator

Быстрый маршрут по работам под конкретную роль. Русский раздел идёт первым; каждая карточка открывается с русским описанием и английской версией ниже. Подробности, архитектура, QA и фактический статус находятся в самой карточке.

## Full-stack и продуктовая разработка / Full-stack & Product Engineering

| Проект | Что показывает |
| --- | --- |
| **[DentForma](cards/dentforma.md)** | Полный путь сложного browser-product: роли, 3D-данные, приватное хранение, API, аудит и проверки качества. |
| **[Доступное Право](cards/dostupnoe-pravo.md)** | Публичная Legal CRM: UX, Next.js, данные, RLS, интеграции, CI и 192 проверки. |
| **[Klawis](cards/klawis.md)** | Legal AI: RAG, источники, правила, границы чувствительного домена и live delivery. |
| **[Softly / CoupleOS](cards/coupleos.md)** | Founder-led mobile-first продукт: позиционирование, private flows, PWA и аккуратный consumer UX. |
| **[Wedding Invitations Uzbekistan](cards/wedding-invitations-uz.md)** | Мультиязычная продуктовая платформа: editor workflow, приватная публикация, RSVP, API-контракт и release planning. |
| **[Echelon Desktop](cards/echelon-desktop.md)** | Astro, мультиязычный продуктовый narrative, accessibility, visual regression и production-ready frontend discipline. |

## Backend, интеграции и system design / Backend, Integrations & System Design

| Проект | Что показывает |
| --- | --- |
| **[TTYL Platform](cards/ttyl-platform.md)** | On-prem collaboration: RBAC, realtime, storage, поиск, аудит и границы сервисов. |
| **[MeetingFlow RU/UZ](cards/meetingflow.md)** | Serverless-интеграции: Telegram, Google APIs, tl;dv, ElevenLabs, fallback, idempotency и delivery proof. |
| **[Telegram Task Bot](cards/telegram-google-sheets-task-bot.md)** | Атомарные spreadsheet-транзакции, outbox, retry/DLQ, signed callbacks и контролируемый AI. |
| **[BelfProctor](cards/belfproctor.md)** | Desktop agent, интеграции, защищённая передача данных и политики системы. |
| **[Marketbot](cards/marketbot.md)** | Event-driven commerce: очереди, офферы, подписки, уведомления и admin web. |

## AI и автоматизация процессов / AI & Business Automation

| Проект | Что показывает |
| --- | --- |
| **[GrowthOps AI](cards/growthops-ai.md)** | Каталог прикладных AI-автоматизаций: deterministic rules, human-in-the-loop и управляемый риск. |
| **[Platform Core](cards/platform-core.md)** | Provider routing, омниканальные события, общие контракты и AI evaluations. |
| **[BOMOND Engineering Pack](cards/bomond-engineering-pack.md)** | Требования, решения, аудиты, QA-доказательства и безопасная AI-assisted delivery. |
| **[B24 Agent](cards/b24agent.md)** | Bitrix24 sales analytics с проверяемыми цифрами, расписанием и воспроизводимыми отчётами. |
| **[Vacation Agent](cards/vacation-agent.md)** / **[Birthday Agent](cards/birthday-agent.md)** | Корпоративные workflow: роли, журналирование, документы, импорт и Docker. |
| **[AI Support](cards/p03-support.md)** / **[AI Booking](cards/p04-booking.md)** / **[LeadHunter](cards/p06-leadhunter.md)** | Узкие продукты, в которых guardrails и контроль важнее «автоматизировать всё». |

## QA / Quality Engineering

| Проект | QA-доказательство |
| --- | --- |
| **[QA-портфолио](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio)** | Тест-дизайн, API, SQL, UI/E2E, автоматизация и тестовая документация. |
| **[DentForma](cards/dentforma.md)** | Unit/property/parser/editor/contracts, 55 Playwright scenarios, visual/a11y, browser matrix, backup/recovery и security checks; инженерная beta без лишних сертификационных заявлений. |
| **[Telegram Task Bot](cards/telegram-google-sheets-task-bot.md)** | 126 локальных тестов, coverage gates, 20 000-task snapshot, QA-матрица и честный preflight до внешнего запуска. |
| **[TTYL Platform](cards/ttyl-platform.md)** | Доступы, сервисные границы, асинхронные процессы и критичные E2E-сценарии. |
| **[Доступное Право](cards/dostupnoe-pravo.md)** | 192 проверки, RLS, конкурентные обновления и CI. |
| **[ChAT-app](cards/chat-app.md)** | Offline sync, OTP, Firebase security rules и 234 automated checks. |

## Product & Project Delivery

**1,7 года коммерческой и фриланс-практики, включая 11 месяцев в TTYL.** В этой части работы фокус — не на «координации ради координации», а на том, чтобы превратить неясную задачу в управляемую поставку:

1. Уточнить проблему, пользователя, границы и критерии приёмки.
2. Разбить работу на релизный объём, зависимости, риски и следующий проверяемый шаг.
3. Синхронизировать разработку, дизайн и заинтересованных участников вокруг одной версии решения.
4. Принять результат по сценариям и рискам, задокументировать решение и определить следующий приоритет.

Примеры такой связки особенно хорошо видны в [DentForma](cards/dentforma.md), [Softly / CoupleOS](cards/coupleos.md), [Klawis](cards/klawis.md), [TTYL](cards/ttyl-platform.md) и [MeetingFlow](cards/meetingflow.md).

## Frontend, mobile, desktop, embedded и данные / Client, Edge & Interface Work

| Направление | Проекты |
| --- | --- |
| **Mobile и desktop** | [ChAT-app](cards/chat-app.md), [CardioGuard](cards/cardioguard.md), [med-exe](cards/med-exe.md) |
| **Edge, IoT и telemetry** | [Sentinel Edge](cards/sentinel-edge.md), [BioFlux Observer](cards/bioflux-observer.md), [Lazy Coding](cards/lazy-coding.md) |
| **B2B и визуальный frontend** | [IZATULO / BEL ALMA](cards/izatulo-bel-alma.md), [Gorilla Five Signals](cards/gorilla-five-signals.md), [Yulia SMM Portfolio](cards/yulia-smm-portfolio.md), [Helion](cards/helion.md), [Stones](cards/stones.md), [3D Landing](cards/3d-landing.md), [Echelon](cards/echelon-desktop.md) |

Полная инвентаризация, включая связанные реализации и сохранённые заготовки: [Project Register](PROJECT_REGISTER.md). Все карточки: [Case Library](cards/README.md).

---

# English

Use this guide to select work by role: full-stack/product engineering, backend and integrations, AI/business automation, QA/quality engineering, product/project delivery, or client/edge/interface work. Every linked case is bilingual and documents actual maturity and available evidence; the [Project Register](PROJECT_REGISTER.md) keeps related versions and placeholders visible without presenting them as separate shipped products.

**Product/project delivery:** 1.7 years of commercial and freelance product/engineering delivery, including 11 months at TTYL across Product / Project Management, Technical Lead, QA and AI Automation responsibilities.
