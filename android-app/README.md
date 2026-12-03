# HydroSentry Android App

A lightweight Android WebView app for the existing HydroSentry website.

- Website: https://hydrosentry-web.vercel.app/
- Application ID: `com.hydrosentry.app`
- Minimum Android version: Android 6.0 (API 23)
- Build output: `app/build/outputs/apk/debug/app-debug.apk`

## Build an APK through GitHub

1. Open the repository's **Actions** tab.
2. Select **Build HydroSentry Android APK**.
3. Choose **Run workflow** if it has not started automatically.
4. Wait for the workflow to finish successfully.
5. Open the completed workflow run and download the **HydroSentry-Android-APK** artifact.
6. Extract the ZIP and install `app-debug.apk` on your Android phone.

The app requires an internet connection. Location permission is requested only when the website asks for location. Photo/file selection is handled by Android's file picker.

This is a WebView wrapper: the website and backend remain hosted separately on Vercel and their existing services.
