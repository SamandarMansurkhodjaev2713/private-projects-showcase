# Атлас проектов Самандара Мансурходжаева

**Продуктовая разработка · product/project delivery · прикладной AI · автоматизация · инженерия качества**

Это не склад ссылок. Здесь собраны живые публичные продукты и безопасные карточки приватных систем: проблема, зона ответственности, архитектура, причины решений, QA-подход и честный статус. Исходный код клиентов, секреты и персональные данные не публикуются.

[Все карточки](cards/README.md) · [Полный реестр](PROJECT_REGISTER.md) · [QA-портфолио](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio) · [Демо и доказательства](proof.md)

## Product & Project Delivery

**1,7 года коммерческой и фриланс-практики в разработке и product/project delivery.** Внутри этого опыта — **11 месяцев в TTYL** в совмещённой зоне Product / Project Manager, Technical Lead, QA и AI Automation Engineer. От проблемного запроса до релиза: декомпозиция, приоритизация, требования и сценарии, планирование, синхронизация разработки/дизайна, риски, приёмка, демонстрация результата и документация решения.

<sub><b>1.7 years of commercial and freelance product/engineering delivery, including 11 months at TTYL</b> across Product / Project Management, Technical Lead, QA and AI Automation responsibilities. From an ambiguous request to a release: decomposition, prioritization, requirements and flows, planning, engineering/design alignment, risks, acceptance, demos and documented decisions.</sub>

## Сильнейшие системы

### [DentForma / SmileMax](cards/dentforma.md) — private dental 3D workflow

Приватная ролевая browser-система для стоматологических 3D-моделей. В репозитории продуктовая линия называется DentForma, текущий пользовательский бренд — SmileMax. Engineering beta имеет исполнимые QA-доказательства; статусы и ограничения описаны без заявлений о клинической готовности или сертификации. [Скриншоты реального интерфейса](https://github.com/SamandarMansurkhodjaev2713/TitanPro3D/tree/main/docs/assets/smilemax-2026-10-18) · [Дизайн-концепты, отдельно помеченные как макеты](https://github.com/SamandarMansurkhodjaev2713/TitanPro3D/tree/main/docs/assets/smilemax-design-2026-10-20).

### [MeetingFlow RU/UZ](cards/meetingflow.md) — production meeting automation

Корпоративный маршрут Telegram → Google Calendar/Meet → tl;dv → ElevenLabs → Drive → Telegram. Управляемая serverless-архитектура с idempotency, retry, polling fallback, delivery proof и безопасным хранением секретов.

### [Telegram Task Bot for Google Sheets](cards/telegram-google-sheets-task-bot.md) — controlled spreadsheet workflow

Приватный task workflow без сервера и отдельной базы: atomic Sheets updates, signed callbacks, durable outbox, retry/DLQ, AI confirmation и 126 локальных тестов. Внешняя acceptance-поставка помечена как следующий честный gate.

### [Wedding Invitations Uzbekistan](cards/wedding-invitations-uz.md) — multilingual product platform

Платформа свадебных сайтов для Узбекистана: десять самостоятельных арт-направлений, совместный редактор, приватная публикация и RSVP на русском, узбекской латинице и кириллице. Продуктовая логика, API-контракт, локализация и QA собраны в одном управляемом контуре.

## Главные точки входа

### [Klawis](cards/klawis.md) — Legal AI с источниками, правилами и ответственным UX

Живой продукт для навигации по правовым вопросам Узбекистана. Здесь важны не только RAG и chat: маршрутизация, цитирование, детерминированная подсудность, проверка вывода и понятные границы юридической информации.

[Открыть klawis.uz](https://klawis.uz)

### [Доступное Право](cards/dostupnoe-pravo.md) — публичная Legal CRM

Клиенты, дела, статусы, история, следующий шаг и интеграции. Архитектура, RLS, конкурентные обновления, CI и **192 проверки** доступны для изучения в публичном репозитории.

[Открыть демо](https://dostupnoe-pravo-alpha.vercel.app) · [Открыть код](https://github.com/SamandarMansurkhodjaev2713/dostupnoe-pravo)

### [TTYL Platform](cards/ttyl-platform.md) — on-prem collaboration system

Приватная корпоративная система: проекты, чаты, файлы, поиск, роли, аудит и realtime. Публичная карточка раскрывает инженерную глубину без раскрытия клиентского кода.

### [GrowthOps AI](cards/growthops-ai.md) — прикладная автоматизация для SMB

Каталог операционных AI-продуктов, построенный на принципе: детерминированные правила для денег и необратимых действий, AI — только как контролируемый помощник, человек — в рискованных точках.

### [QA-портфолио](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio) — качество, которое можно проверить

Тест-дизайн, API, SQL, UI/E2E, автоматизация и QA-кейсы по реальным продуктовым рискам, а не учебные «логин-пароль» примеры.

## Полная работа по направлениям

<details open>
<summary><b>Продукты, AI и system design</b></summary>

- [CarSuperApp](cards/carsuperapp.md) — multi-tenant PWA для автосервисов: изоляция, recovery, CI и risk-based QA.
- [Klawis](cards/klawis.md) и [Klawis PAA](cards/klawis-paa.md) — публичная продуктовая витрина и приватная реализация legal AI-навигации.
- [Softly / CoupleOS](cards/coupleos.md) — founder-led продукт для пар, privacy-first UX и PWA.
- [AI Classroom](cards/ai-classroom.md) — evidence-first аналитика аудитории с human review.
- [Forge / Learning OS](cards/forge-learning-os.md) — project-first learning platform и evidence engine.
- [Дело](cards/delo.md) — небольшая live CRM-демонстрация с изолированным workspace и канбаном.
- [Platform Core](cards/platform-core.md) — общий контур AI gateway, омниканального hub и evaluation.
- [BOMOND Engineering Pack](cards/bomond-engineering-pack.md) — управляемый контур требований, решений, аудитов и QA для доставки AI-продукта.
- [DentForma](cards/dentforma.md) — browser-based dental 3D workflow с private storage, role boundaries и executable QA evidence.
- [Wedding Invitations Uzbekistan](cards/wedding-invitations-uz.md) — мультиязычная платформа приглашений с editor workflow, приватной публикацией и RSVP.
</details>

<details>
<summary><b>Автоматизация, агенты и backend</b></summary>

- [TTYL Platform](cards/ttyl-platform.md), [BelfProctor](cards/belfproctor.md), [Marketbot](cards/marketbot.md), [VFS Killer](cards/vfs-killer-main.md).
- [Task Manage Bot](cards/task-manage-bot.md) и публичный [Task-manager](https://github.com/SamandarMansurkhodjaev2713/Task-manager) — task/workflow automation.
- [Vacation Agent](cards/vacation-agent.md) — отпуска, документы, импорт Excel, роли и подтверждения.
- [Birthday Agent](cards/birthday-agent.md) — корпоративные поздравления, неизменяемый журнал и 761 тест.
- [B24 Agent](cards/b24agent.md) — анализ продаж Bitrix24 и проверяемость цифр.
- [AI Support](cards/p03-support.md), [AI Booking](cards/p04-booking.md), [LeadHunter](cards/p06-leadhunter.md) — три узких продукта с сильными safety-ограничениями.
- [LaplaceFX](cards/laplacefx.md) — demo-исполнение Forex-стратегии, risk management и наблюдаемость.
- [MeetingFlow RU/UZ](cards/meetingflow.md) — production meeting automation с serverless-интеграциями и наблюдаемым восстановлением.
- [Telegram Task Bot for Google Sheets](cards/telegram-google-sheets-task-bot.md) — private task workflow: atomic Sheets transactions, AI confirmation, retry/DLQ и release gates.
- [Tayvero](https://github.com/SamandarMansurkhodjaev2713/tayvero) — открытая CRM и развиваемая основа Business OS; README отделяет реализованные функции от интеграций, требующих настройки.
- `therio` — приватный продуктовый проект в области самопознания и психологического развития; описание ограничено метаданными репозитория.
</details>

<details>
<summary><b>Mobile, desktop, embedded, data и frontend</b></summary>

- [ChAT-app](cards/chat-app.md) — offline-first React Native messenger, OTP и security-rule tests.
- [CardioGuard](cards/cardioguard.md) и [med-exe](cards/med-exe.md) — health-tech на mobile и desktop.
- [Sentinel Edge](cards/sentinel-edge.md) и [BioFlux Observer](cards/bioflux-observer.md) — от firmware/telemetry до операторского dashboard.
- [Lazy Coding](cards/lazy-coding.md) — жестовое управление компьютером через computer vision.
- [IZATULO / BEL ALMA](cards/izatulo-bel-alma.md) — RU/UZ/EN B2B-сайт, SEO и Playwright E2E.
- [Helion](cards/helion.md), [Stones](cards/stones.md), [3D Landing](cards/3d-landing.md) — публичные фронтенд-проекты с заметной визуальной инженерией.
- [¡Vamos! Spanish](https://github.com/SamandarMansurkhodjaev2713/vamos-spanish) — испанский для русскоязычных начинающих: последовательные уроки, разговорная практика, аудио и локальный прогресс.
- [Echelon Desktop](cards/echelon-desktop.md) — live Astro-представление продукта с RU/EN/UZ, session narrative, reduced motion и visual/a11y evidence.
- [Gorilla Five Signals](cards/gorilla-five-signals.md) — независимый Astro-концепт с пятью продуктовыми мирами, RU/UZ/EN, authored motion и строгими quality gates.
- [Yulia SMM Portfolio](cards/yulia-smm-portfolio.md) — двуязычное editorial-портфолио на React с accessibility, visual regression и GitHub Pages delivery.
</details>

## Как читать статусы

**Live** — доступен публично. **Приватный коммерческий** — реальная система, описанная безопасно. **Engineering beta** — локально/стендово проверенная система без неподтверждённых external или compliance claims. **Активная основа** — код и архитектура существуют, но зрелость не выдается за production. **Прототип** — исследовательская или учебная реализация. **Реестр** — полный список, где будущие или пустые репозитории помечены именно так.

---

# English

## Samandar Mansurkhodjaev — Project Atlas

This is a curated portfolio of public products and code-safe private case studies. Each card states the problem, ownership, architecture, quality approach, available proof and actual maturity without exposing client code, secrets or personal data.

[All cards](cards/README.md) · [Complete register](PROJECT_REGISTER.md) · [QA portfolio](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio) · [Demos and evidence](proof.md)

**Product/project delivery:** 1.7 years of commercial and freelance product/engineering delivery, including 11 months at TTYL across Product / Project Management, Technical Lead, QA and AI Automation responsibilities.

**Start with:** [DentForma / SmileMax](cards/dentforma.md) for private dental 3D workflow and executable QA evidence; [MeetingFlow RU/UZ](cards/meetingflow.md) for production meeting automation; [Tayvero](https://github.com/SamandarMansurkhodjaev2713/tayvero) for open-source CRM and governed AI workflows; [Wedding Invitations Uzbekistan](cards/wedding-invitations-uz.md) for multilingual product delivery; [¡Vamos! Spanish](https://github.com/SamandarMansurkhodjaev2713/vamos-spanish) for a learning product; [Klawis](cards/klawis.md) for source-grounded legal AI; [Dostupnoe Pravo](cards/dostupnoe-pravo.md) for public full-stack CRM and 192 tests; [TTYL Platform](cards/ttyl-platform.md) for private enterprise system design; and the [QA portfolio](https://github.com/SamandarMansurkhodjaev2713/qa-engineering-portfolio) for evidence across requirements, APIs, data, UI and E2E.

The full atlas is organised into product/AI systems, automation/backend, and mobile/desktop/embedded/frontend. The register distinguishes shipped products from foundations, experiments and empty placeholders. Recent additions include [Gorilla Five Signals](https://github.com/SamandarMansurkhodjaev2713/gorilla-five-signals-concept) and private product lines in self-development and multilingual event invitations; their listing does not imply a public launch.
