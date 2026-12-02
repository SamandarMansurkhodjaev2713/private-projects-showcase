# DentForma / SmileMax

<img src="../assets/covers/smilemax.jpg?v=2" alt="DentForma / SmileMax" width="100%">

Актуальный пользовательский бренд проекта — **SmileMax**; DentForma остаётся названием репозитория и технической продуктовой линии. В приватном репозитории доступны [проверенные снимки действующего интерфейса](https://github.com/SamandarMansurkhodjaev2713/TitanPro3D/tree/main/docs/assets/smilemax-2026-10-18) и отдельно [дизайн-концепты, помеченные как концепты](https://github.com/SamandarMansurkhodjaev2713/TitanPro3D/tree/main/docs/assets/smilemax-design-2026-10-20).

<p><img alt="Dental 3D" src="https://img.shields.io/badge/Dental%203D-private%20workflow-1769aa?style=flat-square"> <img alt="Status" src="https://img.shields.io/badge/Status-engineering%20beta-e3a008?style=flat-square"> <img alt="Quality" src="https://img.shields.io/badge/Quality-executable%20evidence-0f6b52?style=flat-square"></p>

## Русский

> **Главный сигнал:** сложный регулируемый предметный сценарий реализован как контролируемая инженерная система, а не как эффектный WebGL-демоэкран.

**Что это.** DentForma - приватный браузерный workflow для согласования формы зубов. Техник загружает две-четыре STL-модели, врач или пациент оставляет изменения в 3D, а результат фиксируется как неизменяемая ревизия для дальнейшей профессиональной работы.

**Почему это сложно.** В одном продукте сходятся 3D-геометрия, роли техника/врача/пациента, приватные данные, загрузка больших файлов, история изменений, конфликт версий, доступность и эксплуатационная надёжность. Продукт намеренно не выдается за CAD-систему или медицинское сертифицированное ПО.

**Архитектура.** Strict TypeScript monorepo: React/Vite-клиент за Nginx, NestJS/Fastify API, PostgreSQL/Prisma как system of record, приватное S3-совместимое хранилище и transactional outbox для почты. Тяжёлая геометрия живёт в framework-free editor core и Web Worker, а React отвечает за сценарии и жизненный цикл интерфейса. Доступ к STL идёт через короткоживущие signed URLs; сервер повторно валидирует объект и checksum.

**Почему именно так.** Высокочастотное редактирование 3D-модели нельзя безопасно держать в обычном React state. Авторизация, состояние кейса, версии черновика, audit и outbox должны подтверждаться транзакционно на сервере. Такое разделение снижает риск утечки, порчи геометрии и конфликтов при параллельной работе.

**QA и доказательства.** По документации репозитория, engineering beta сопровождается 51 unit/property-проверкой, 55 исполняемыми Playwright-сценариями с 7 явно ограниченными profile skips, visual regression, axe WCAG 2.2 A/AA, live E2E через same-origin proxy, recovery, migration и backup/restore drills. Внешние regulatory/pilot gates остаются открытыми и не заявляются как завершённые.

**Статус.** Engineering beta ready for controlled pilot; локальная/staging-ready поставка без заявления о публичном production, медицинской сертификации или передаче реальных данных пациентов.

## English

> **Main signal:** a complex regulated-domain workflow is built as a controlled engineering system, not as a flashy WebGL screen.

**What it is.** DentForma is a private browser-based workflow for dental-form review. A technician uploads two to four STL models; a doctor or patient records changes in 3D; the result becomes an immutable revision for further professional work.

**Why it is hard.** The product combines 3D geometry, technician/doctor/patient roles, private data, large-file upload, editing history, version conflicts, accessibility and operational reliability. It deliberately does not claim to be a CAD system or certified medical software.

**Architecture.** A strict-TypeScript monorepo: React/Vite client behind Nginx, NestJS/Fastify API, PostgreSQL/Prisma as the system of record, private S3-compatible storage and a transactional email outbox. Framework-free editor core and a Web Worker own heavy geometry; React owns product flows and UI lifecycle. STL access uses short-lived signed URLs and server-side checksum/object validation.

**Why this shape.** High-frequency 3D editing should not live in ordinary React state. Authorization, case state, draft versions, audit and outbox delivery must be transactionally verified server-side. The boundary reduces leakage, geometry corruption and concurrent-work conflicts.

**QA evidence.** Repository documentation records 51 unit/property checks, 55 executable Playwright scenarios with 7 explicitly scoped profile skips, visual regression, axe WCAG 2.2 A/AA, live E2E through the same-origin proxy, recovery, migration and backup/restore drills. External regulatory and pilot gates remain open rather than claimed as complete.

**Status.** Engineering beta ready for a controlled pilot; local/staging-ready delivery with no claim of public production, medical certification or real-patient-data transfer.

---

[Назад к витрине](../README.ru.md) | [Main page](../README.md)
