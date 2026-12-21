# 📱 My First Android App

A clean Android application built with **Kotlin** in **Android Studio**, designed with a modern edge-to-edge UI and tested on a real Android phone.

## Demo

![App demo](docs/demo.gif)

▶️ [Watch the demo video](docs/demo.mp4)

## Highlights

- **Kotlin + AndroidX** — modern, concise Android development
- **Edge-to-edge display** — content draws beautifully behind the system bars, with proper window-inset handling so nothing is hidden
- **ConstraintLayout UI** — responsive layout that adapts to different screen sizes
- **Material theming** — day and night themes included
- **Tested on a real device** — built, installed and verified on an Android phone, not just an emulator

## Tech Stack

| Area | Technology |
|---|---|
| Language | Kotlin |
| IDE | Android Studio |
| UI | ConstraintLayout, AndroidX AppCompat |
| Build | Gradle (Kotlin DSL) |
| Min. approach | Edge-to-edge with WindowInsets |

## Project Structure

```text
app/
  src/
    main/
      java/com/androidapp/myapplication/
        MainActivity.kt        # App entry point, edge-to-edge setup
      res/
        layout/activity_main.xml
        values/                # Colors, strings, themes
        values-night/          # Dark theme
        mipmap-*/              # Launcher icons
    test/                      # Unit tests
    androidTest/               # Instrumented tests
```

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/rohithyalla718-pixel/my-android-app.git
   ```
2. Open the project in **Android Studio**.
3. Connect an Android phone (USB debugging on) or start an emulator.
4. Click **Run ▶** — the app installs and launches on the device.

## What I Learned

- Setting up a complete Android Studio project from scratch
- Kotlin activity lifecycle and `onCreate` flow
- Edge-to-edge UI with `enableEdgeToEdge()` and window insets
- ConstraintLayout positioning
- Building, installing and running on a physical device

## Author

**Rohith Yalla**
GitHub: [@rohithyalla718-pixel](https://github.com/rohithyalla718-pixel)
