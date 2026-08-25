# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build commands

```bash
# Build Android debug APK
./gradlew :composeApp:assembleDebug

# Run all tests
./gradlew test

# Run tests for a specific module
./gradlew :shared:test
./gradlew :composeApp:testDebugUnitTest

# Run a single test class
./gradlew :shared:test --tests "org.example.project.SharedCommonTest"
```

iOS must be built from Xcode or the IDE run configuration — open `iosApp/iosApp.xcodeproj`.

## Architecture

Two Gradle modules:

**`shared/`** — Kotlin Multiplatform library consumed by both platforms.
- `commonMain`: cross-platform interfaces and logic (`Platform`, `Greeting`). Uses `expect/actual` for platform-specific implementations.
- `androidMain` / `iosMain`: `actual` implementations of `getPlatform()`.
- Compiled as an Android library AAR and a static iOS framework (`Shared.framework`).

**`composeApp/`** — Android application module.
- All UI currently lives in `androidMain/kotlin/org/example/project/App.kt` as a single `@Composable` `App()` function.
- `MainActivity` just calls `setContent { App() }` with edge-to-edge enabled.
- Uses Compose Multiplatform 1.10.3 with Material3 (`1.10.0-alpha05`). `DatePickerDialog` and other Material3 experimental APIs require `@OptIn(ExperimentalMaterial3Api::class)`.

**iOS** (`iosApp/`) — SwiftUI entry point that imports the `Shared` KMP framework. The iOS UI is currently implemented in SwiftUI (`ContentView.swift`), independent of the Compose UI in `composeApp`.

## Key conventions

- Package: `org.example.project` throughout all modules.
- `App.kt` is in `androidMain` (not `commonMain`) — it may use Android/Java APIs directly (e.g., `java.util.Calendar`, `java.text.NumberFormat`).
- New cross-platform logic belongs in `shared/src/commonMain`; Android-only UI logic belongs in `composeApp/src/androidMain`.
