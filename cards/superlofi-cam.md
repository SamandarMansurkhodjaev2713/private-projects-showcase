# Super LoFi Cam

<p>
<img src="../assets/posters/ru/superlofi.jpg?v=1" alt="Super LoFi Cam" width="33%">
<img src="../assets/covers/superlofi.jpg?v=2" alt="Super LoFi Cam" width="65%">
</p>

`Kotlin Multiplatform` `Jetpack Compose` `CameraX` `OpenGL ES` `SwiftUI` `AVFoundation` `Metal` · **Приватный · в разработке / Private · in development**

## Русский

**Что это.** Нативная камера с характером для iOS и Android. Это не фильтр поверх готового снимка: каждый кадр проявляется на GPU по рецепту выбранной камеры, а оригинал хранится отдельно, поэтому рецепт можно переиграть в любой момент.

**Возможности.**
- **220 виртуальных камер** в 12 коллекциях: CCD-мыльницы, плёнка, моментальные снимки, ч/б, ночные.
- **Pro-режим:** ISO, выдержка, баланс белого, ручной фокус, RAW/DNG, LUT.
- **Скопы:** гистограмма, waveform, RGB-парад, вектороскоп, зебра, false colour, peaking.
- **Редактор:** свет, цвет, детали, кроп, перспектива и автовыравнивание.
- **Наборы:** камеры, LUT и оформления в одном файле, которым можно поделиться.
- **Приватность:** без аккаунта, аналитики и сети; экспорт без геометок.
- **Три языка:** русский, узбекский и английский, включая VoiceOver и TalkBack.

**Как сделано.** Общая доменная модель на Kotlin Multiplatform описывает камеры, рецепты, LUT и наборы. Android и iOS — полностью нативные приложения поверх неё. На обложке — утверждённые дизайн-концепты 2.0, по которым строятся нативные экраны.

## English

**What it is.** A native camera with character for iOS and Android. It is not a filter over a finished photo: every frame is developed on the GPU from the chosen camera's recipe, and the original is kept separately so the recipe can be changed later.

**Features.** 220 virtual cameras in 12 collections, a Pro mode with RAW/DNG and LUTs, professional scopes, a full editor, shareable kits, no account or analytics, and Russian, Uzbek and English with VoiceOver and TalkBack.

**How it is built.** A shared Kotlin Multiplatform domain model for cameras, recipes, LUTs and kits, with fully native Android and iOS apps on top. The cover shows the approved 2.0 design concepts used for the native screens.

---

[← Все проекты](../README.ru.md) · [← All projects](../README.md)
