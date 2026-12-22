# SmartWash

<img src="../assets/posters/ru/smartwash.jpg?v=1" alt="SmartWash" width="40%">

`Python` `FastAPI` `React` `TypeScript` `ONNX` `PostgreSQL` · **Приватный · интеграционный стенд / Private · test bench**

## Русский

**Что это.** Видеоаналитика автомойки. Система собирает наблюдения камер в визиты, помогает оператору разобрать спорные случаи и показывает, насколько загружены боксы.

**Что внутри.**
- **Панель:** загрузка боксов и визиты, есть мобильная версия.
- **Видео:** захват потоков, распознавание, отслеживание машин и контроль качества картинки.
- **Учёт:** очередь событий, решения оператора и повторная обработка.
- **Модели:** подготовка выборок, проверка новых версий и откат.

**Как сделано.** Панель на React и TypeScript, сервер на FastAPI с ролями, модели запускаются через ONNX. Спорные случаи решает человек.

**Статус.** Интеграционный стенд. Автоматический учёт выключен, работа на реальных камерах ещё проверяется.

## English

**What it is.** Video analytics for a car wash. The system turns camera observations into visits, helps the operator resolve disputed cases and shows how busy the bays are.

**Inside.** A panel with bay load and visits, video capture with detection and tracking, an event queue with operator decisions, and tools for checking and rolling back model versions.

**How it is built.** A React and TypeScript panel, a FastAPI server with roles, and models running on ONNX. A person decides the disputed cases.

**Status.** Test bench. Automatic counting is switched off, and work with real cameras is still being verified.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
