# ChAT-app — offline-first мессенджер

<img src="../assets/covers/chat-app.jpg?v=2" alt="ChAT-app — offline-first мессенджер" width="100%">

<p>
  <img alt="Status" src="https://img.shields.io/badge/Status-Public%20learning%20project-c64b36?style=flat-square">
  <img alt="React Native" src="https://img.shields.io/badge/React%20Native-Expo-61dafb?style=flat-square">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-Strict-3178c6?style=flat-square">
  <img alt="Quality" src="https://img.shields.io/badge/Quality-234%20automated%20checks-15803d?style=flat-square">
</p>

## Русский

> **Главный сигнал:** мобильный мессенджер спроектирован вокруг сложных реальных состояний: потери сети, перезапуска приложения, повторной отправки, прав доступа и безопасности OTP, а не только вокруг набора экранов.

| Быстрый взгляд | Деталь |
|---|---|
| Статус | Публичный учебный проект; production Firebase и полный device-pass намеренно не заявляются |
| Моя роль | Архитектура, mobile UX, доменная логика, offline-синхронизация, безопасность, тесты и документация |
| Продукт | Direct и group messenger: сообщения, реакции, медиа, presence, typing, read receipts, приглашения и локальный offline outbox |
| Доказательства | 171 client test, 28 Cloud Functions tests и 35 emulator tests для Firestore/RTDB/Storage rules |

**Проблема и ценность:** в обычном чат-приложении самое неприятное происходит не на happy path. Пользователь отправляет сообщение без сети, приложение выгружается из памяти, запрос получает потерянный ответ, а повторная отправка рискует создать дубликат. Параллельно нельзя позволить постороннему прочитать чужой профиль, отредактировать сообщение или повысить себе роль в группе. ChAT-app использует эти сценарии как основу дизайна, а не как поздние исключения.

**Архитектура:** слои `app → features → services → entities` разделяют маршрутизацию, пользовательские сценарии, адаптеры платформы и чистую доменную модель. Границы зависимостей проверяются ESLint: домен не импортирует Firebase или React Native. Firebase предоставляет Auth, Firestore, Realtime Database, Storage и Cloud Functions; SQLite хранит локальную очередь. Zod валидирует данные на границах сети, диска и deep links.

**Ключевое решение:** стандартный кеш Firebase в React Native не заменяет долговечную очередь отправки после перезапуска. Поэтому `SqliteOutboxStore` сохраняет сообщения на диск, присваивает клиентский UUID как idempotency key, атомарно захватывает запись перед отправкой и использует retry с экспоненциальной задержкой и jitter. В результате optimistic UI остаётся быстрым, а reconnect не создаёт второй документ сообщения.

**Безопасность и качество:** OTP на сервере генерируется криптографически, хранится как HMAC-хеш с server-only pepper, сравнивается в constant time и ограничивается по email/IP внутри транзакции. Покрытие разделено по рискам: чистая domain-логика и UI, Cloud Functions, а также security rules на Firebase Emulator Suite. Отдельно проверяется контраст тем по WCAG и запрет опасных импорта между слоями.

**Честная граница:** репозиторий не выдаёт учебную среду за готовый коммерческий сервис: production Firebase, native Google credential, push, камера/микрофон и полный physical-device pass ещё требуют отдельной проверки на реальном устройстве. Это явно зафиксировано в документации и превращено в следующий план тестирования, а не скрыто за красивым интерфейсом.

**Ссылки:** [публичный репозиторий](https://github.com/SamandarMansurkhodjaev2713/ChAT-app) · [русская документация](https://github.com/SamandarMansurkhodjaev2713/ChAT-app/blob/main/README.ru.md) · [архитектура](https://github.com/SamandarMansurkhodjaev2713/ChAT-app/tree/main/docs)

## English

> **Main signal:** a mobile messenger designed around the states that break real products — network loss, restart, retries, access control and OTP security — rather than around a collection of screens.

| Quick view | Detail |
|---|---|
| Status | Public learning project; no production Firebase or complete physical-device pass is claimed |
| Ownership | Architecture, mobile UX, domain logic, offline sync, security, tests and documentation |
| Product | Direct and group messaging with media, presence, typing, read receipts, invitations and a durable offline outbox |
| Evidence | 171 client tests, 28 Cloud Functions tests and 35 Firestore/RTDB/Storage emulator rule tests |

ChAT-app uses `app → features → services → entities` to keep routing, product flows, platform adapters and the pure domain separate. ESLint enforces the dependency direction; the domain cannot import Firebase or React Native. Firebase provides realtime services, while SQLite owns the durable local queue and Zod validates every external boundary.

The key decision is a disk-backed outbox: React Native cannot rely on Firebase's normal web cache after an app restart. Client-generated UUIDs act as idempotency keys, entries are claimed atomically before sending, and retry uses exponential backoff with jitter. That keeps optimistic UI responsive while preventing duplicate messages after a reconnect or lost response.

Security coverage includes cryptographically generated, HMAC-protected OTP codes, constant-time comparison and transactional rate limits. The test strategy combines client/domain checks, Cloud Functions tests and Firebase Emulator security-rule tests. The project is explicit about what still needs real-device and production-environment validation.

**Links:** [public repository](https://github.com/SamandarMansurkhodjaev2713/ChAT-app) · [Russian documentation](https://github.com/SamandarMansurkhodjaev2713/ChAT-app/blob/main/README.ru.md) · [architecture docs](https://github.com/SamandarMansurkhodjaev2713/ChAT-app/tree/main/docs)

---

[Назад к витрине](../README.ru.md) | [Main page](../README.md)
