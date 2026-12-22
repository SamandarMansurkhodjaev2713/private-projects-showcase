# CarSuperApp

<p>
<img src="../assets/posters/ru/carsuperapp.jpg?v=1" alt="CarSuperApp" width="33%">
<img src="../assets/covers/carsuperapp.jpg?v=2" alt="CarSuperApp" width="65%">
</p>

`Next.js · NestJS · PostgreSQL · Redis · BullMQ · PWA` · **Приватный · в разработке / Private · in development**

## Русский

**Что это.** PWA для автосервисов Узбекистана: клиенты, автомобили, заказ-наряды, расписание, фото, платежи, документы и филиалы в одном месте. Подходит и небольшим мастерским, и сетям.

**Как устроено.** Модульный монолит: один сервис с чёткими границами между модулями, который при росте можно разделить. Данные разных автосервисов и филиалов изолированы на уровне базы через PostgreSQL RLS, а журнал действий только дополняется и никогда не переписывается.

**Качество.** CI проверяет типы, линтер, покрытие, сборку, офлайн-режим PWA и зависимости. Изоляция данных тестируется на настоящем PostgreSQL. На этапе 1C прошли все 199 тестов, а найденные серьёзные ошибки исправлены и перепроверены.

## English

**What it is.** A PWA for auto-service workshops in Uzbekistan: clients, cars, work orders, schedules, photos, payments, documents and branches in one place, for single shops and chains alike.

**How it works.** A modular monolith: one service with clear module boundaries that can be split later. Data of different workshops and branches is isolated in the database with PostgreSQL RLS, and the audit log is append-only.

**Quality.** CI checks types, lint, coverage, build, PWA offline behaviour and dependencies. Data isolation is tested on a real PostgreSQL. Phase 1C passed all 199 tests; serious defects found were fixed and re-verified.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
