# Weather Widget (Android Project)

Ready-to-build Kotlin Android project wrapping your Material 3 weather widget HTML with `WebViewAssetLoader`, offline caching, and Android 12+ Material You dynamic color injection.

## Option 1: Build APK on GitHub (No Android Studio needed)

1. Unzip this folder and upload all files (including `.github/workflows/build-apk.yml`) to a new GitHub repository.
2. Open the **Actions** tab in your repository and wait for **Build Android APK** to finish (about 1–2 minutes).
3. Download the **app-debug-apk** artifact, unzip it, and install `app-debug.apk` on your Android device.

## Option 2: Build APK in Android Studio

1. Open this unzipped folder in Android Studio.
2. Wait for Gradle 8.7 sync to complete.
3. Choose **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
4. Find the APK at `app/build/outputs/apk/debug/app-debug.apk`.

## Note on Home-Screen Widgets

Android home-screen widgets cannot directly host a live `WebView`, so this APK opens your widget as a standalone Material You Android app. If you want it directly on your Android home screen as a resizable widget, import `app/src/main/assets/index.html` into an Android HTML-widget host app.
