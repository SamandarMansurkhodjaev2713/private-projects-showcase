# Task Bot × Google Sheets

<p>
<img src="../assets/posters/ru/sheets-bot.jpg?v=1" alt="Task Bot × Sheets" width="33%">
<img src="../assets/covers/sheets-bot.jpg?v=2" alt="Task Bot × Google Sheets" width="65%">
</p>

`TypeScript · Google Apps Script · Google Sheets · Telegram` · **Приватный / Private**

## Русский

**Что это.** Telegram-бот для задач, где единственное хранилище — Google Sheets. Сотрудники получают свои задачи, меняют статусы, создают новые голосом или текстом, получают напоминания и недельные отчёты.

**Как устроено.** Без сервера и платного хостинга: бот работает в Google Apps Script. Каждое действие проверяет роль, а все изменения пишутся в таблицу одной атомарной операцией. AI только предлагает разбор текста или голоса, а пользователь подтверждает его кнопкой.

**Качество.** 126 тестов в 26 файлах, строгая типизация, проверка секретов и покрытия. Среди сценариев — таблица на 20 000 задач, конфликтующие нажатия, сбои Telegram и лимит расходов на AI.

## English

**What it is.** A Telegram task bot whose only storage is Google Sheets. Employees get their tasks, change statuses, create new ones by voice or text, and receive reminders and weekly reports.

**How it works.** No server or paid hosting: the bot runs in Google Apps Script. Every action checks the role, and all changes are written to the sheet in one atomic operation. AI only proposes how to parse text or voice; the user confirms it.

**Quality.** 126 tests in 26 files, strict typing, secret and coverage checks. Scenarios include a 20,000-task sheet, conflicting button presses, Telegram failures and an AI spending cap.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
