<div align="center">

<img src="docs/app-icon.png" width="150" alt="Custom UI Component Library app icon" />

# ✨ Custom UI Component Library

### Module 1 · Hands-on 1 — Mobile Application Development using Android

[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Android Studio](https://img.shields.io/badge/Android%20Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white)](https://developer.android.com/studio)
[![Material 3](https://img.shields.io/badge/Material%203-6750A4?style=for-the-badge&logo=materialdesign&logoColor=white)](https://m3.material.io/)
[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)

A polished Android showcase of **reusable, customizable UI components** — stylized
gradient buttons and smart validated input fields, styled from **XML or Kotlin**,
built and tested on a real Android phone.

**By Rohith Yalla**

</div>

---

## 🎬 Demo

<div align="center">

<img src="docs/demo.gif" width="320" alt="Demo of the Custom UI Component Library app" />

**▶️ [Watch the full demo video (MP4)](docs/demo.mp4)**

</div>

| Stylized Buttons | Validated Form & Success |
| :---: | :---: |
| <img src="docs/screenshots/01-buttons.png" width="280" alt="Stylized buttons screen" /> | <img src="docs/screenshots/02-validated-form.png" width="280" alt="Validated input fields with success card" /> |

---

## ✨ Highlights

- **Animated gradient header** — indigo → violet with floating glow orbs
- **Custom app icon** — designed for this project, adaptive-icon safe
- **Press feedback** — buttons respond with a soft shrink + shadow
- **Live validation** — errors shake, turn red and explain themselves; valid fields turn green with "Looks good ✓"
- **Password strength meter** — animated progress with live feedback
- **Success card** — a clean summary after a valid submit, password never shown

## 🎛️ Component 1 — Stylized Buttons

| Style | Look | Interaction |
| --- | --- | --- |
| **Filled** | Indigo → violet gradient, white bold text | Tap to cycle gradient palettes from Kotlin |
| **Outline** | White with a colored border | Tap to toggle corner radius |
| **Soft** | Light violet tint | Tap for feedback |

## 🧩 Component 2 — Validated Input Fields

| Field | Rule | Feedback |
| --- | --- | --- |
| Full name | Non-empty, letters | Green border + "Looks good ✓" |
| Email | Valid email pattern | Red error + shake when invalid |
| Phone | 10 digits | Live check while typing |
| Password | Minimum length + strength | Animated strength meter |

## 🎨 Customize

Buttons are drawn programmatically with `GradientDrawable`, so palettes and
corner radius change from Kotlin in one line:

```kotlin
button.background = gradient(start = "#312E81", end = "#C026D3", radiusDp = 28f)
```

## 📁 Project Structure

```text
my-android-app/
├── app/
│   └── src/
│       ├── main/
│       │   ├── java/com/androidapp/myapplication/
│       │   │   └── MainActivity.kt        # Buttons, validation, success card
│       │   ├── res/
│       │   │   ├── layout/
│       │   │   │   └── activity_main.xml  # Custom UI layout
│       │   │   ├── values/                # Colors, strings, themes
│       │   │   └── mipmap-*/              # App launcher icons
│       │   └── AndroidManifest.xml
│       ├── test/                          # Unit tests
│       └── androidTest/                   # Instrumented tests
├── docs/
│   ├── app-icon.png
│   ├── demo.gif
│   ├── demo.mp4
│   └── screenshots/
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## 🛠️ Tech Stack

| Area | Technology |
| --- | --- |
| Language | Kotlin |
| IDE | Android Studio |
| UI | XML layouts, Material 3, custom drawables |
| Build | Gradle (Kotlin DSL) |

## ▶️ How to Run

1. Clone: `git clone https://github.com/rohithyalla718-pixel/my-android-app.git`
2. Open in **Android Studio**
3. Connect an Android phone (USB debugging on) or start an emulator
4. Click **Run ▶**

## 📚 What I Learned

- Building reusable custom UI components in Android
- Drawing gradients and rounded shapes in Kotlin
- Live form validation with friendly error feedback
- Adaptive app icons with Image Asset
- Testing on a real device

## 👨‍💻 Author

**Rohith Yalla** — [@rohithyalla718-pixel](https://github.com/rohithyalla718-pixel)

---

## 🌐 Hands-on 2 — Multi-Language Support App

### Module 1 · Hands-on 2 — Mobile Application Development using Android

**One app, four languages.** English, తెలుగు (Telugu), हिन्दी (Hindi) and Español (Spanish) — powered by Android string resources and resource qualifiers, exactly the way real internationalized apps are built. Code lives in [`handson2/`](handson2/).

<div align="center">

<img src="docs/screenshots/03-handson2-english.png" width="300" alt="Multi-Language Support App running on a real phone" />

<sub>Running on a real Android phone.</sub>

</div>

| Language | Resource folder | Greeting |
| --- | --- | --- |
| English | `values/` | Hello, ROHITH YALLA! 👋 |
| తెలుగు (Telugu) | `values-te/` | హలో, ROHITH YALLA! 👋 |
| हिन्दी (Hindi) | `values-hi/` | नमस्ते, ROHITH YALLA! 👋 |
| Español (Spanish) | `values-es/` | ¡Hola, ROHITH YALLA! 👋 |

### ✨ Highlights

- **4 languages** — every word on screen comes from string resources, nothing hard-coded
- **Resource qualifiers** — Android auto-selects translations from the device locale
- **In-app language switcher** — choice saved and restored on next launch
- **Instant transform** — the whole UI switches language immediately

### 📁 Hands-on 2 Structure

```text
handson2/
└── app/src/main/
    ├── java/module1/handson2/multilanguagesupportapp/
    │   └── MainActivity.kt          # Language switcher logic
    ├── res/
    │   ├── layout/activity_main.xml # Multi-language UI
    │   ├── values/strings.xml       # English
    │   ├── values-te/strings.xml    # Telugu
    │   ├── values-hi/strings.xml    # Hindi
    │   └── values-es/strings.xml    # Spanish
    └── AndroidManifest.xml
```

### 📚 What I Learned

- Internationalization (i18n) with string resources
- Resource qualifiers (`values-te`, `values-hi`, `values-es`)
- Saving user language preference across launches
