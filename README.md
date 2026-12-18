# MeteoWidget PL (Android Jetpack Glance Project)

## How to Build the Installable APK

### Option 1: GitHub Actions (No Android Studio Required)
1. Push this folder to a new GitHub repository.
2. Open the **Actions** tab and run **Build Android APK**.
3. Download the `MeteoWidgetPL-debug-apk` artifact and install `app-debug.apk` on your phone.

### Option 2: Android Studio (Local)
1. Open this folder in **Android Studio**.
2. Let Gradle sync, then select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
3. Copy `app/build/outputs/apk/debug/app-debug.apk` to your Android phone and tap to install.
