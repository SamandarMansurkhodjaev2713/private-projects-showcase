# ChAT

<p>
<img src="../assets/posters/ru/chat.jpg?v=1" alt="ChAT" width="33%">
<img src="../assets/covers/chat-app.jpg?v=2" alt="ChAT" width="65%">
</p>

`React Native · Expo · Firebase · SQLite · Zod` · **Open source · учебный проект / Open source · study project**

## Русский

**Что это.** Мессенджер для личных и групповых чатов: сообщения, реакции, медиа, статус «в сети», «печатает», прочтение и приглашения. Он продолжает работать без интернета.

**Как устроено.** Сообщения без сети сохраняются в локальную очередь SQLite и отправляются, когда связь вернётся. Каждое сообщение получает уникальный ключ, поэтому при повторной отправке не появляется дубль. Слои кода разделены, и доменная логика не зависит от Firebase.

**Качество.** 171 клиентский тест, 28 тестов Cloud Functions и 35 тестов правил доступа в эмуляторе Firebase. Одноразовые коды входа хранятся как HMAC-хеш и ограничены по частоте. Проверка на реальных устройствах ещё предстоит.

[Код](https://github.com/SamandarMansurkhodjaev2713/ChAT-app)

## English

**What it is.** A messenger for direct and group chats: messages, reactions, media, presence, typing, read receipts and invitations. It keeps working offline.

**How it works.** Offline messages go into a local SQLite queue and are sent when the connection returns. Each message has a unique key, so retries never create duplicates. Code layers are separated, and domain logic does not depend on Firebase.

**Quality.** 171 client tests, 28 Cloud Functions tests and 35 security-rule tests in the Firebase emulator. One-time sign-in codes are stored as HMAC hashes and rate-limited. Testing on physical devices is still ahead.

[Code](https://github.com/SamandarMansurkhodjaev2713/ChAT-app)

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
