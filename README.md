# OpenNow-For-Andoird

Android app (Kotlin / Jetpack Compose) for OpenNOW, copied from the `android-native`
branch of https://github.com/OpenCloudGaming/OpenNOW (commit bf1b275).

## Build the APK

- GitHub: the `android-apk` workflow builds on every push; download the APK from the run's artifacts.
- Locally: JDK 17, Android SDK, Rust with the Android targets, Python 3, then
  `cd android && ./gradlew :app:assembleDebug` → `android/app/build/outputs/apk/debug/`.

See `android/README.md` for details. License: see `LICENSE`.
