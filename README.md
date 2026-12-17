# Asclepius

An Android health companion prototype built with Kotlin, Jetpack Compose and Material 3. Explore a dashboard, record a wellness entry, schedule medication reminders and review sample reports. The debug build has a demo sign-in and a simulated wearable connection.

This repository packages [Qutubuddin’s Asclepius project](https://github.com/mqutubm/Asclepius) from its NVIDIA API edition. It is a demonstration for use with fictional data. It has no clinical validation.

## Run a local demo

1. Install Android Studio with Android SDK Platform 36 and a compatible Gradle JDK. The project targets Java 17 bytecode and uses the included Gradle wrapper. An emulator or device must run Android 8.0 (API 26) or newer.
2. Open the repository root. Register an Android app named `com.health.companion` in your own Firebase project. Save its configuration as `app/google-services.json`. The Google Services build plugin expects this file even with mock sign-in.
3. Sync Gradle, choose the **debug** variant and run the app. Select **Continue as Alex Carter**. Try a sample wellness entry, return to the dashboard and inspect the saved record. Test device pairing with the simulated connection.
4. To build from PowerShell, run the following commands in the repository root.

```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:testDebugUnitTest
```

On macOS or Linux use `sh gradlew :app:assembleDebug`. The debug APK is written to `app/build/outputs/apk/debug/`. This snapshot built successfully with JDK 21, a placeholder Firebase configuration and no NVIDIA key. The app module has no unit tests yet. Check notifications, sign-in and network responses separately on a device.

## How the app fits together

[Gradle settings](settings.gradle.kts) declare 15 modules. The [version catalog](gradle/libs.versions.toml) contains the shared dependency versions.

| Start here | What to follow |
| --- | --- |
| [Application navigation](app/src/main/java/com/health/companion/HealthCompanionApp.kt) | How screens connect to onboarding, the dashboard and feature flows. |
| [Dashboard](feature/dashboard/src/main/java/com/health/companion/feature/dashboard/DashboardScreen.kt) | How Compose displays wellness data. |
| [Data bindings](core/data/src/main/java/com/health/companion/core/data/di/DataModule.kt) | How Hilt wires repositories, Room and the AI service. |
| [Medication reminders](core/reminder/src/main/java/com/health/companion/core/reminder/MedicationReminderScheduler.kt) | How Android schedules an alarm for a saved reminder. |
| [AI adapter](core/ai/src/main/java/com/health/companion/core/ai/service/NvidiaHealthAiService.kt) | How the NVIDIA service handles chat, insights and report requests. |
| [Reports](feature/reports/src/main/java/com/health/companion/feature/reports/ReportsViewModel.kt) | How the reports feature handles analysis and saved results. |

## Optional services and privacy

- **NVIDIA NIM** powers the network-backed AI features. Leave the property blank for a keyless build. For private development, add the property shown in [local.properties.example](local.properties.example) to your own root `local.properties`. Preserve Android Studio’s SDK entry and rebuild after changing it.
- **Credentials** configured through the current build are embedded in the APK. Never distribute a configured APK or commit local configuration. Use a server-side integration before public distribution. Keep all personal records out of demo requests.
- **Google sign-in** uses Firebase in release builds. Enable the provider and register your signing fingerprint in your own Firebase project. The [debug sign-in](core/data/src/debug/java/com/health/companion/core/data/auth/MockAuthClient.kt) uses a sample identity.
- **Wearables** use simulated pairing and sync. The device layer contains integration scaffolding. Real hardware support requires separate implementation and testing.
