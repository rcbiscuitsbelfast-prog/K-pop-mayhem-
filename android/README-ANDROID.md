# Android build

Prereqs:
- Android Studio Flamingo+ or command-line tools
- Android NDK 26.1, CMake 3.22.1

Build locally:
- cd android
- ./gradlew assembleDebug

Artifacts:
- app/build/outputs/apk/debug/app-debug.apk

CI:
- GitHub Actions workflow at `.github/workflows/android-apk.yml` builds the APK and uploads it as an artifact.