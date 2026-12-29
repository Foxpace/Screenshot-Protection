<p align="center">
  <img src="docs/images/readme/icon.svg" width="132" alt="Screenshot protection on Android icon">
</p>

<h1 align="center">Screenshot protection on Android</h1>

<p align="center">
  Compare screenshot controls and Recents previews across Android activities.
</p>

<p align="center">
  <img alt="Android API 28+" src="https://img.shields.io/badge/Android-API%2028%2B-26885E?logo=android&amp;logoColor=white">
  <img alt="Language Kotlin" src="https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&amp;logoColor=white">
  <img alt="UI Jetpack Compose" src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&amp;logoColor=white">
  <a href="LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT-228363"></a>
</p>

## The idea

A screenshot taken while an app is open and a preview in Recents capture the UI at different moments. This sample puts each approach in its own activity so you can compare the results on the same device.

## Try it

Install Android SDK Platform 34. Use a device or emulator running API 28 or later.

```sh
sh gradlew :app:installDebug
```

1. Choose **Secure flag** and try taking a screenshot.
2. Open Recents and inspect the app preview.
3. Repeat with **Secure flag with toggle button** and the window focus examples.
4. On API 33 or later, try **Set recent screenshot** and compare both captures again.

## Where to look

- [MainActivity.kt](app/src/main/java/com/tomasrepcik/screenshotprotection/MainActivity.kt) lists the activities and checks availability for the Recents option.
- [Activity examples](app/src/main/java/com/tomasrepcik/screenshotprotection/activities) show how each flag or lifecycle callback affects the window.

[Read the original tutorial](https://proandroiddev.com/multitasking-intrusion-and-preventing-screenshots-in-android-app-15bd8757c24d)
