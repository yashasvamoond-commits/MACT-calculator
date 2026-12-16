# MACT Desk Android project

This is source code, **not a compiled APK**. It loads its embedded calculator without network permissions. It requires Android Studio, Android SDK 35 and Gradle / Android Gradle Plugin downloads for the build. Build dependencies are not needed when running the installed APK.

1. Open this `android` directory as a project in Android Studio and let it install/sync its requested components.
2. Select Build > Build Bundle(s) / APK(s) > Build APK(s). The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.
3. Transfer that file to an Android device and install it after allowing installs from the selected source. For distribution use Android Studio's Generate Signed Bundle / APK flow with your own signing key. Keep the key secure; updates require the same signing key.

The calculator remains a preliminary estimation aid, not a validated legal product. In particular the historical wage dataset and statutory injury coverage are incomplete. Verify all inputs and current law before use. Data are stored in the app's WebView; uninstalling the app deletes saved cases. The APK wrapper and printing/clipboard have not been device-tested.

When changing the root `index.html`, copy it to `app/src/main/assets/index.html` before building.

Android backup export uses the system document picker; import uses the system file picker. Clipboard uses Android's clipboard service. These integrations require testing on target devices, including picker cancellation and configuration changes.
