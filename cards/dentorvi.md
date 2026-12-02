# DENTORVI Studio

<img src="../assets/covers/dentorvi.jpg?v=2" alt="DENTORVI Studio" width="100%">

`React` `Three.js` `NestJS` `Fastify` `Prisma` `PostgreSQL` `S3` `Playwright` · **Приватный · preview / Private · preview**

## Русский

**Что это.** Следующее поколение [SmileMax / DentForma](dentforma.md). Лаборатория, врач и пациент согласуют эстетическую форму зубов в 3D. Это не CAD и не диагностика, а общее понимание результата до начала работы.

**Что добавилось.** Раунды согласования, комментарии, задачи, презентации для пациента, шаблоны лаборатории и зашифрованное восстановление доступа.

**Как сделано.** React-приложение, отдельное ядро 3D-редактора (сцена, камера, правки, история) и сервер на NestJS/Fastify с Prisma. Исходные и опубликованные модели неизменяемы. Пациент не редактирует геометрию и не видит внутреннее обсуждение. Новые внешние функции выключены по умолчанию: вложения проходят антивирусную проверку, а загрузка больших файлов проверяется по контрольной сумме.

**Статус.** Preview. Ограничения и непроверенные части честно описаны в документации; к production проект пока не готов.

## English

**What it is.** The next generation of [SmileMax / DentForma](dentforma.md). A lab, a doctor and a patient agree on an aesthetic tooth shape in 3D. It is not CAD or diagnostics; it builds a shared understanding before work begins.

**What is new.** Review rounds, comments, tasks, patient presentations, lab templates and encrypted access recovery.

**How it is built.** A React app, a separate 3D editor core (scene, camera, edits, history) and a NestJS/Fastify API with Prisma. Original and published models are immutable. Patients cannot edit geometry or see internal discussion. New external features are off by default: attachments are virus-scanned and large uploads are checksum-verified.

**Status.** Preview. Limits and unverified areas are documented openly; not production-ready yet.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
