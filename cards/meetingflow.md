# MeetingFlow

<p>
<img src="../assets/posters/ru/meetingflow.jpg?v=1" alt="MeetingFlow" width="33%">
<img src="../assets/covers/meetingflow.jpg?v=2" alt="MeetingFlow" width="65%">
</p>

`Google Apps Script` `Cloudflare Workers` `Google Calendar, Meet, Drive` `tl;dv` `ElevenLabs` · **В продакшене / In production**

## Русский

**Что это.** Автоматизация встреч на русском и узбекском. Сотрудник назначает встречу в Telegram, система создаёт событие с Google Meet, получает запись из tl;dv, расшифровывает её через ElevenLabs, сохраняет текст в Google Drive и присылает отчёт в рабочую группу.

**Как устроено.** Telegram-сообщения принимает Cloudflare Worker, логика работает в Google Apps Script, а состояния и ошибки хранятся в Google Sheets. Отдельный сервер и база не нужны. Если вебхук не пришёл, система сама опрашивает сервис, а защита от повторов не даёт обработать и оплатить одну запись дважды.

**Качество.** Модульные тесты Apps Script, тесты Worker, сквозная проверка Telegram и ежедневный автоматический контроль работоспособности. Доступ привязан к Telegram ID сотрудников, ключи хранятся в защищённых настройках.

## English

**What it is.** Meeting automation in Russian and Uzbek. An employee books a meeting in Telegram; the system creates a Google Meet event, receives the tl;dv recording, transcribes it with ElevenLabs, saves the text to Google Drive and posts a report to the team chat.

**How it works.** A Cloudflare Worker receives Telegram updates, the logic runs in Google Apps Script and state and errors live in Google Sheets. No separate server or database is needed. If a webhook is missed the system polls, and duplicate protection prevents processing or paying for a recording twice.

**Quality.** Apps Script unit tests, Worker tests, an end-to-end Telegram check and a daily automated health check. Access is tied to employees’ Telegram IDs and keys are stored in protected settings.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
