# Birthday Agent

<img src="../assets/posters/ru/birthday.jpg?v=1" alt="Birthday Agent" width="40%">

`Python` `PostgreSQL` `Docker` `Telegram` · **Приватный · в эксплуатации / Private · in operation**

## Русский

**Что это.** Корпоративный Telegram-бот, который ведёт список сотрудников и в нужный день сам публикует поздравление в канале. Небольшая на вид задача сделана как надёжная система: не потерять данные, не поздравить дважды и не ошибиться публично.

**Что внутри.**
- **Импорт из Excel** с предпросмотром и подтверждением.
- **Архив и экспорт** данных.
- **Проверка прав** бота в канале.
- **Библиотека авторских шаблонов** поздравлений.
- **Неизменяемый журнал** действий.

**Как сделано.** Чистые слои `domain → application → infrastructure`: календарная и кадровая логика не зависит от Telegram, базы и текущего времени. PostgreSQL, миграции, Docker, планировщик и проверки состояния отвечают за эксплуатацию.

**Качество.** 761 тест, строгая типизация и CI. В приоритете — защита от повторных публикаций, импорт с подтверждением, права доступа, корректные даты и невозможность случайно раскрыть возраст или персональные данные.

## English

**What it is.** A corporate Telegram bot that keeps employee records and posts a congratulation to the channel on the right day. A seemingly small task, engineered not to lose data, congratulate twice or make a public mistake.

**Inside.** Previewed Excel import, archive and export, channel-permission checks, a library of curated templates and an immutable audit log.

**How it is built.** Clean `domain → application → infrastructure` layers keep calendar and staff rules independent of Telegram, storage and the clock. PostgreSQL, migrations, Docker, a scheduler and healthchecks handle operations.

**Quality.** 761 tests, strict typing and CI, focused on deduplication, confirmed imports, permissions, correct dates and never exposing age or personal data by accident.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
