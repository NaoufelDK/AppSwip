# AppSwipe Android APK Project

This Android project wraps your live AppSwipe app (https://ais-dev-qheh6belxoi3gcd7vuqhfx-1023641903644.europe-west2.run.app) into a native Android APK with full Google Play Store deep-linking.

## Fastest way to get the .apk (no Android Studio needed)
1. Create a new repository on GitHub and upload the contents of this folder.
2. Open the **Actions** tab in your GitHub repo and wait ~90 seconds for **Build Android APK** to finish.
3. Download the **AppSwipe-debug-apk** artifact, unzip `app-debug.apk`, send it to your friend's Android phone, and tap to install.

## Build locally in Android Studio
1. Open this folder in Android Studio.
2. Wait for Gradle sync to complete.
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Find the installable APK at `app/build/outputs/apk/debug/app-debug.apk`.
