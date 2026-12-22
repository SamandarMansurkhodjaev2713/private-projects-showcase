# SmileMax · DentForma

<p>
<img src="../assets/posters/ru/smilemax.jpg?v=1" alt="SmileMax" width="33%">
<img src="../assets/covers/smilemax.jpg?v=2" alt="SmileMax · DentForma" width="65%">
</p>

`React · Three.js · NestJS · Fastify · PostgreSQL · Prisma · S3 · Playwright` · **Приватный · бета, готов к пилоту / Private · beta, ready for a pilot**

## Русский

**Что это.** Браузерная система согласования формы зубов. Техник загружает от двух до четырёх STL-моделей, врач или пациент вносит правки прямо в 3D, а результат сохраняется как неизменяемая версия для дальнейшей работы. Рабочее название репозитория — DentForma, бренд для пользователей — SmileMax.

**Почему это сложно.** В одном продукте сходятся 3D-геометрия, три роли с разными правами, приватные данные, большие файлы, история изменений и конфликты версий. При этом продукт сознательно не выдаёт себя за CAD или сертифицированное медицинское ПО.

**Как устроено.** React-клиент, сервер на NestJS/Fastify, PostgreSQL как источник истины и приватное S3-хранилище. Тяжёлая геометрия считается в отдельном ядре редактора и Web Worker, чтобы интерфейс не тормозил. Файлы отдаются по короткоживущим подписанным ссылкам, а сервер сверяет контрольные суммы.

**Качество.** 51 модульная проверка, 55 сценариев Playwright, визуальные регрессии, проверка доступности по WCAG 2.2, учения по восстановлению и миграциям. Внешние регуляторные шаги и пилот ещё впереди — это честно указано в документации.

[Следующее поколение — DENTORVI Studio](dentorvi.md)

## English

**What it is.** A browser-based system for agreeing on tooth shape. A technician uploads two to four STL models, a doctor or patient makes changes in 3D, and the result is saved as an immutable revision. The repository name is DentForma; the user-facing brand is SmileMax.

**Why it is hard.** One product combines 3D geometry, three roles with different rights, private data, large files, change history and version conflicts. It deliberately does not claim to be CAD or certified medical software.

**How it works.** A React client, a NestJS/Fastify API, PostgreSQL as the source of truth and private S3 storage. Heavy geometry runs in a separate editor core and a Web Worker so the UI stays smooth. Files are served via short-lived signed URLs and the server verifies checksums.

**Quality.** 51 unit and property checks, 55 Playwright scenarios, visual regression, WCAG 2.2 accessibility checks, recovery and migration drills. Regulatory steps and the pilot are still ahead, as the documentation states.

[Next generation — DENTORVI Studio](dentorvi.md)

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
