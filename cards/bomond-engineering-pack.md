# BOMOND Engineering Pack

<p><img alt="AI Delivery" src="https://img.shields.io/badge/AI-Delivery%20governance-e3a008?style=flat-square"> <img alt="Quality" src="https://img.shields.io/badge/Quality-Evidence%20first-1769aa?style=flat-square"> <img alt="Status" src="https://img.shields.io/badge/Status-Private%20engineering%20pack-0f6b52?style=flat-square"></p>

## Русский

> **Главный сигнал:** работа с AI-агентами требует не «напиши код», а управляемого контура требований, решений, аудита и доказательств качества.

**Что это.** Приватный engineering pack для доставки BOMOND v1 с Claude Code, Codex или другим repository-aware агентом. Это не продуктовый код, а control plane: спецификации, реестр решений, источники, авторизация задач, аудиты, тестовые доказательства и правила работы с контекстом.

**Архитектурный принцип.** Каноническая иерархия запрещает агенту молча превращать догадку в требование. Перед реализацией запускается проверка pack, затем работа начинается в read-only/plan режиме. Financial logic, внешние записи, revision history и residual risks выделены как явные контрольные точки.

**Почему это важно.** Это показывает зрелую сторону AI-assisted разработки: скорость возникает не из бесконтрольной генерации, а из хорошо спроектированных ограничений и воспроизводимой проверки результата.

## English

> **Main signal:** AI-agent work needs an explicit system for requirements, decisions, audits and quality evidence, not just a prompt to write code.

Private engineering pack for delivering BOMOND v1 with Claude Code, Codex or another repository-aware agent. It is a control plane rather than product code: specifications, decision register, source evidence, task authorization, audits, test evidence and context rules. The canonical hierarchy prevents an agent from silently promoting inference into a requirement; validation and read-only planning precede implementation.

---
[Назад к галерее](README.md) | [Главная витрина](../README.md)
