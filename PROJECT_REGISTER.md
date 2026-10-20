# Реестр репозиториев / Repository Register

Актуальная карта GitHub-портфеля Самандара Мансурходжаева, сверенная 21 октября 2026 года. Реестр намеренно не превращает каждый технический вариант, учебную основу или пустую заготовку в «ещё один готовый продукт». Для сильных систем есть подробные двуязычные карточки; для связанных репозиториев честно указана их роль.

> **Как читать:** **Live** — публично доступен; **приватный коммерческий** — описан без кода и данных клиента; **engineering beta** — есть локальные/стендовые доказательства, но нет неподтверждённых внешних или compliance-заявлений; **основа** — активная архитектура или продуктовая заготовка; **навигация** — репозиторий-витрина; **placeholder** — сохранённый, но не продвигаемый пустой/технический репозиторий.

## Сильнейшие системы / Flagship Systems

| Репозиторий | Статус | Что это | Где посмотреть |
| --- | --- | --- | --- |
| `TitanPro3D` | Приватный · engineering beta | **DentForma / SmileMax**: browser-based dental 3D workflow с STL, ролями, приватным хранилищем и исполнимой QA-кампанией. | [Карточка](cards/dentforma.md) |
| `meetingflow-ru-uz` | Приватный · эксплуатационная автоматизация | **MeetingFlow RU/UZ**: Telegram → Calendar/Meet → tl;dv → ElevenLabs → Drive → Telegram, с retry, fallback и наблюдаемой доставкой. | [Карточка](cards/meetingflow.md) |
| `Klawis` | Приватный · live | Legal AI для навигации по правовым вопросам: RAG, источники, цитирование и детерминированные границы. | [Сайт](https://klawis.uz) · [Карточка](cards/klawis.md) |
| `TTYL-platform` | Приватный коммерческий | On-prem платформа командной работы: проекты, задачи, чат, файлы, поиск, роли, аудит и realtime. | [Карточка](cards/ttyl-platform.md) |
| `dostupnoe-pravo` | Публичный · live | Legal CRM: данные, статусы, интеграции, PostgreSQL/RLS, CI и 192 автоматизированные проверки. | [Демо](https://dostupnoe-pravo-alpha.vercel.app) · [Код](https://github.com/SamandarMansurkhodjaev2713/dostupnoe-pravo) · [Карточка](cards/dostupnoe-pravo.md) |
| `CoupleOS` | Приватный · live | **Softly / CoupleOS**: mobile-first продукт для пар, приватные сценарии, PWA и UX вокруг совместных ритуалов. | [Сайт](https://softlylove.uz) · [Карточка](cards/coupleos.md) |
| `telegram-google-sheets-task-bot` | Приватный · release candidate | Telegram task workflow на Apps Script и Google Sheets: атомарные операции, signed callbacks, outbox, retry/DLQ, 126 локальных тестов. | [Карточка](cards/telegram-google-sheets-task-bot.md) |
| `wedding-invitations-uz` | Приватный · активный продукт | Мультиязычная платформа свадебных сайтов: десять арт-направлений, совместный редактор, приватная публикация и RSVP. | [Карточка](cards/wedding-invitations-uz.md) |
| `qa-engineering-portfolio` | Публичный | Проверяемые QA-артефакты: тест-дизайн, API, SQL, UI/E2E и автоматизация. | [Открыть](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio) |

## Продукты и AI-системы / Product & AI Systems

| Репозиторий | Статус | Роль в портфеле |
| --- | --- | --- |
| `CarSuperApp` | Приватный · активная основа | Multi-tenant PWA для автосервисов: изоляция данных, recovery и risk-based QA. [Карточка](cards/carsuperapp.md) |
| `AI-Classroom` | Приватный · активная основа | Privacy-first аналитика обучения с AI-worker и human review. [Карточка](cards/ai-classroom.md) |
| `forge-learning-os` | Приватный · активная основа | Forge / Learning OS: обучение через проекты, evidence и портфельные кейсы. [Карточка](cards/forge-learning-os.md) |
| `growthops-ai` | Публичный | Каталог контролируемых AI-автоматизаций для SMB. [Карточка](cards/growthops-ai.md) |
| `platform` | Приватный · связанная основа | Общий контур AI gateway, каналов, workflows и evaluation; не отдельный продукт. [Карточка](cards/platform-core.md) |
| `System-sales-automation` | Приватный · активная основа | BOMOND engineering pack: требования, решения, аудиты и QA-доказательства для AI-assisted delivery. [Карточка](cards/bomond-engineering-pack.md) |
| `delo` | Приватный · live demo | Компактная Legal CRM с изолированными workspace, state-machine статусами и канбаном. [Карточка](cards/delo.md) |
| `p03-support` | Приватный · активная основа | AI-поддержка с источниками, guardrails и human handoff. [Карточка](cards/p03-support.md) |
| `p04-booking` | Приватный · активная основа | AI-администратор записи: детерминированное бронирование и защита от double booking. [Карточка](cards/p04-booking.md) |
| `p06-leadhunter` | Приватный · активная основа | ICP-driven поиск и квалификация лидов без спама. [Карточка](cards/p06-leadhunter.md) |
| `Klawis-PAA` | Публичный · связанная реализация | Реализация/версия Klawis, показанная как часть одной продуктовой линии, а не второй искусственный продукт. [Карточка](cards/klawis-paa.md) |
| `SoftlyApp` | Приватный · связанная реализация | Исходное рабочее пространство Softly / CoupleOS; относится к одному consumer-продукту. [Карточка CoupleOS](cards/coupleos.md) |
| `tayvero` | Публичный · активная разработка | Open-source CRM и основа Business OS: контакты, сделки, рабочие очереди и контролируемые AI-действия. README разделяет реализованные сценарии и требующие настройки интеграции. [Репозиторий](https://github.com/SamandarMansurkhodjaev2713/tayvero) |
| `therio` | Приватный · продуктовая разработка | Продукт в области самопознания и психологического развития; в публичной карте не раскрываются неподтверждённые детали. |

## Автоматизация, агенты и backend / Automation, Agents & Backend

| Репозиторий | Статус | Роль в портфеле |
| --- | --- | --- |
| `task-manage-bot` | Приватный коммерческий | Voice-to-task автоматизация: роли, сроки, напоминания и workers. [Карточка](cards/task-manage-bot.md) |
| `Task-manager` | Публичный · связанная версия | Открытая Rust-версия task/workflow линии, а не отдельная дублирующая система. [Репозиторий](https://github.com/SamandarMansurkhodjaev2713/Task-manager) |
| `vacation-agent` | Приватный коммерческий | Отпуска, документы, Excel diff, роли и подтверждения. [Карточка](cards/vacation-agent.md) |
| `birthday-agent` | Приватный коммерческий | Корпоративные поздравления, импорт Excel, аудит, Docker и 761 тест. [Карточка](cards/birthday-agent.md) |
| `b24agent` | Приватный коммерческий | Проверяемая аналитика продаж Bitrix24: расписание, Docker и воспроизводимые отчёты. [Карточка](cards/b24agent.md) |
| `marketbot` | Приватный коммерческий | Commerce automation: офферы, подписки, RabbitMQ, Telegram и admin web. [Карточка](cards/marketbot.md) |
| `tg-bot-trading` | Приватный · прототип | AI/Forex research: индикаторы, backtesting, риск-контур и bot workflows. [Карточка](cards/tg-bot-trading.md) |
| `Vfs-killer-main-add-supabase-logic` | Приватный · placeholder/submodule | Сохранённая техническая основа VFS-проекта; не заявляется как самостоятельный готовый продукт. [Карточка линии](cards/vfs-killer-main.md) |

## Mobile, desktop, embedded, data и frontend / Client & Interface Work

| Репозиторий | Статус | Роль в портфеле |
| --- | --- | --- |
| `ChAT-app` | Публичный | Offline-first React Native мессенджер: OTP, realtime, durable outbox и security-rule tests. [Карточка](cards/chat-app.md) |
| `cardioguard` | Публичный · live | Кроссплатформенный health-tech прототип: доменная логика, i18n, PDF и тесты. [Карточка](cards/cardioguard.md) |
| `med-exe` | Приватный | Offline Windows desktop app: Rust domain engine и Tauri UI. [Карточка](cards/med-exe.md) |
| `sentinel-edge-smart-system` | Публичный · live | Edge monitoring: C++/Arduino firmware, Node.js bridge и React dashboard. [Карточка](cards/sentinel-edge.md) |
| `bioflux-observer` | Публичный | Industrial telemetry dashboard для здоровья процесса, тревог и решений оператора. [Карточка](cards/bioflux-observer.md) |
| `lazy-coding` | Приватный | Virtual mouse с OpenCV, MediaPipe и PyAutoGUI. [Карточка](cards/lazy-coding.md) |
| `izatullo-komir-` | Приватный · live | RU/UZ/EN B2B-сайт, SEO, content validation и Playwright E2E. [Карточка](cards/izatulo-bel-alma.md) |
| `echelon-site-main` | Публичный · live | Текущая версия Echelon Desktop: Astro, RU/EN/UZ, a11y/visual QA и reduced motion. [Сайт](https://samandarmansurkhodjaev2713.github.io/echelon-site-main/) · [Карточка](cards/echelon-desktop.md) |
| `echelon-site` | Публичный · связанная версия | Предыдущая версия Echelon; сохраняется как история реализации, не как второй продукт. |
| `helion` | Публичный · live | Cinematic space-tourism site: React, strict TypeScript, video/canvas и RU/UZ. [Карточка](cards/helion.md) |
| `stones` | Публичный | Кинематографичный RU/UZ лендинг о геологическом времени. [Карточка](cards/stones.md) |
| `3d-landing` | Публичный · live | Three.js/WebGL лендинг со scroll motion и адаптивной производительностью. [Карточка](cards/3d-landing.md) |
| `vamos-spanish` | Публичный · активный учебный продукт | Испанский для русскоязычных начинающих: последовательные занятия, разговорная практика, аудио и локальный прогресс. README указывает учебные источники и ограничения автоматической оценки. [Репозиторий](https://github.com/SamandarMansurkhodjaev2713/vamos-spanish) |
| `gorilla-five-signals-concept` | Публичный · evolving concept | Независимое портфолио-исследование для Gorilla Energy Uzbekistan: пять продуктовых миров, RU/UZ/EN, authored motion, accessibility и release gates. [Демо](https://samandarmansurkhodjaev2713.github.io/gorilla-five-signals-concept/) · [Карточка](cards/gorilla-five-signals.md) |
| `YuliaCV` | Публичный | Двуязычное editorial-портфолио SMM-специалиста: React, strict TypeScript, authored motion, accessibility и visual regression. [Карточка](cards/yulia-smm-portfolio.md) |

## Портфолио и навигация / Portfolio & Navigation

| Репозиторий | Роль |
| --- | --- |
| `SamandarMansurkhodjaev2713` | Этот профильный README: сильнейшие работы, стек, QA и product/project delivery. |
| `private-projects-showcase` | Этот атлас: безопасные двуязычные карточки и полный реестр. |
| `CV-Samandar` | Интерактивное CV-портфолио. [Открыть](https://samandarmansurkhodjaev2713.github.io/CV-Samandar/) |
| `selected-work` | Короткая публичная точка входа к сильным работам и кейсам. |
| `frontend-work-index` | Витрина публичных frontend-, product-interface- и live-demo работ. |
| `ttyl.uz` | Открытая карточка архитектуры TTYL без приватного кода. |

## Сохранённые заготовки / Retained Placeholders

| Репозиторий | Честный статус |
| --- | --- |
| `TravelSuperApp` | Пустая заготовка. Сохранена, но не выдаётся за готовый продукт. |
| `ITPU_3D_Meta_VR_Game` | Репозиторий без описания и README на момент аудита. Не продвигается как готовый проект до появления проверяемого описания и материалов. |

## Организационные коммерческие работы / Organization Work

Работы `DRM-Digital-Revolution-Makers/belfProctor` и `DRM-Digital-Revolution-Makers/Vfs-killer-main` представлены как [BelfProctor](cards/belfproctor.md) и [VFS Killer](cards/vfs-killer-main.md) в этом атласе. Карточки раскрывают роль, архитектурный уровень и QA-подход без кода, данных заказчика и названия клиента.

---

# English

This GitHub portfolio map was reviewed on 21 October 2026. It keeps related implementations, foundations and placeholders distinct from independently shipped products. Flagship systems have bilingual case studies; private work is shown without client code, secrets or personal data.

**Legend:** **Live** is publicly available; **private commercial** is safely described client work; **engineering beta** has local/staging evidence without unverified external or compliance claims; **foundation** is active architecture or product groundwork; **navigation** is a portfolio entry point; **placeholder** is retained but not promoted as finished work.

For a role-based route, see the [Project Navigator](project-cards.md). For all bilingual product stories, start with the [Case Library](cards/README.md).
