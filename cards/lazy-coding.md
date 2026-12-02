# Lazy Coding — Gesture Mouse

<p><img alt="Python" src="https://img.shields.io/badge/Python-Computer%20vision-3776ab?style=flat-square"> <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-MediaPipe-0f6b52?style=flat-square"> <img alt="Status" src="https://img.shields.io/badge/Status-Private%20prototype-c2410c?style=flat-square"></p>

## Русский

> **Главный сигнал:** широта инженерного интереса за пределами web: камера, CV-пайплайн и управление ОС.

**Что это.** Прототип виртуальной мыши: жесты руки с камеры преобразуются в перемещение курсора и действия в операционной системе.

**Архитектура.** Python связывает OpenCV, MediaPipe и PyAutoGUI. Пайплайн отделяет захват кадра, landmarks/распознавание жеста, сглаживание координат и адаптер управления ОС, чтобы калибровка и поведение не были одним неразделимым циклом.

**Честный статус.** Приватный исследовательский прототип, не позиционируется как готовое accessibility-приложение. Его ценность — работа с realtime input, шумом, latency и границей между ML/CV выводом и безопасным действием ОС.

## English

> **Main signal:** engineering range beyond web: camera input, a CV pipeline and operating-system control.

Private research prototype that turns hand gestures from a camera into cursor movement and actions. Python connects OpenCV, MediaPipe and PyAutoGUI while separating frame capture, landmarks/gesture recognition, coordinate smoothing and OS control. It is not presented as a finished accessibility app; its value is real-time input, noise, latency and safe OS-action boundaries.

---
[Назад к витрине](../README.ru.md) | [Main page](../README.md)
