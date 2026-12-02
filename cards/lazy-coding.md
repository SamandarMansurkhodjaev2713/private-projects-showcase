# Lazy Coding — Gesture Mouse

`Python` `OpenCV` `MediaPipe` `PyAutoGUI` · **Приватный · прототип / Private · prototype**

## Русский

**Что это.** Исследовательский прототип виртуальной мыши: жесты руки, снятые камерой, превращаются в движение курсора и действия в операционной системе. Это не готовое приложение для людей с ограниченными возможностями, а эксперимент за пределами веба.

**Как сделано.** Python связывает OpenCV, MediaPipe и PyAutoGUI. Конвейер разбит на этапы: захват кадра, поиск ключевых точек руки и распознавание жеста, сглаживание координат и управление системой. Поэтому калибровку и поведение можно настраивать по отдельности, а не в одном неразделимом цикле.

**Чем интересен.** Работа с вводом в реальном времени, шумом и задержкой, а также граница между выводом компьютерного зрения и безопасным действием в системе.

## English

**What it is.** A research prototype of a virtual mouse: hand gestures captured by a camera become cursor movement and system actions. It is not a finished accessibility app but an experiment beyond the web.

**How it is built.** Python ties together OpenCV, MediaPipe and PyAutoGUI. The pipeline is split into stages — frame capture, hand landmarks and gesture recognition, coordinate smoothing and OS control — so calibration and behaviour can be tuned separately rather than in one tangled loop.

**Why it is interesting.** Real-time input, noise and latency, and the boundary between computer-vision output and a safe system action.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
