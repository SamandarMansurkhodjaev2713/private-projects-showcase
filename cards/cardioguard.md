# CardioGuard

<img src="../assets/covers/cardioguard.jpg?v=2" alt="CardioGuard" width="100%">

`React Native` `Expo` `TypeScript` `Zustand` `Zod` `Kotlin` `Jetpack Compose` `Jest` · **Учебный прототип · публичное демо / Academic prototype · public demo**

## Русский

**Что это.** Кроссплатформенный прототип для кардиометаболического мониторинга — для пациента и для врача или исследователя. Клинические алгоритмы здесь демонстрационные и требуют экспертной проверки; проект прямо об этом говорит.

**Что внутри.**
- **Пациент:** профиль и медкарта, показатели, напоминания и приверженность лечению, психоэмоциональное состояние.
- **Риск:** демо-калькуляторы SCORE2 и Framingham, локальные тренды, ранние предупреждения и рекомендации.
- **Исследователь:** аналитика по когортам и отчёт в PDF.

**Как сделано.** Актуальная версия — React Native и Expo с Zustand, AsyncStorage и Zod; исходная Android-версия — Kotlin, Compose и MVVM. Расчётные модули отделены от интерфейса и ввода-вывода, поэтому они детерминированы и тестируются без устройства.

**Качество.** 206 тестов на Jest покрывают калькуляторы, движки рисков и предупреждений, данные, хранилище состояния, базовые компоненты и экраны. Строгий TypeScript и CI. Повреждённые сохранённые данные не ломают приложение, Error Boundary защищает интерфейс, доступность и локализация ru/uz проверяются отдельно.

**Моя роль.** Кроссплатформенная архитектура, доменная логика, мобильный интерфейс, автотесты и техническая документация.

**Ссылки:** [Демо](https://samandarmansurkhodjaev2713.github.io/cardioguard/) · [Код](https://github.com/SamandarMansurkhodjaev2713/cardioguard)

## English

**What it is.** A cross-platform cardiometabolic monitoring prototype for patients and for doctors or researchers. The clinical algorithms are for demonstration and need expert validation; it is not a clinically validated medical device.

**Inside.** Profiles and medical records, vital tracking, reminders and adherence, emotional wellbeing, SCORE2 and Framingham demo calculators, on-device trends, early warnings, recommendations, cohort analytics and a PDF report.

**How it is built.** The current version uses React Native/Expo with Zustand, AsyncStorage and Zod; the original Android version uses Kotlin, Compose and MVVM. Deterministic calculators and engines are kept apart from UI and I/O, so they are testable without a device.

**Quality.** 206 Jest tests cover calculations, risk and alert engines, persistence, the store, UI primitives and screens, with strict TypeScript and CI. Corrupted storage degrades safely, an error boundary protects the UI, and accessibility and ru/uz localisation are checked separately.

**My role.** Cross-platform architecture, domain logic, mobile UI, automated tests and technical documentation.

**Links:** [Demo](https://samandarmansurkhodjaev2713.github.io/cardioguard/) · [Code](https://github.com/SamandarMansurkhodjaev2713/cardioguard)

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
