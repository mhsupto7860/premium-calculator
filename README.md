# Supto Calculator

<p align="center">
  <strong>A lightweight, offline-first calculator for Android and the web.</strong><br />
  Scientific calculations, unit conversions, and a clean interface — without an account or network connection.
</p>

<p align="center">
  <a href="https://github.com/mhsupto7860/premium-calculator/actions"><img alt="Build" src="https://github.com/mhsupto7860/premium-calculator/actions/workflows/android-build.yml/badge.svg" /></a>
  <a href="https://github.com/mhsupto7860/premium-calculator"><img alt="Platform" src="https://img.shields.io/badge/platform-Android%20%7C%20Web-3DDC84" /></a>
  <a href="https://github.com/mhsupto7860/premium-calculator"><img alt="Offline" src="https://img.shields.io/badge/core%20features-offline-brightgreen" /></a>
</p>

## Overview

Supto Calculator is a responsive calculator application built with web technologies and packaged for Android. Its core calculator experience works locally, with no account required.

- **Project:** Supto Calculator
- **Current app version:** 3.0
- **Android application ID:** `com.supto.calculator`
- **Minimum Android:** 5.0 (API 21)
- **Target SDK:** 36 (Android 16)
- **Web app:** [Open Supto Calculator](https://mhsupto7860.github.io/premium-calculator/)
- **Privacy policy:** [Read the privacy policy](https://mhsupto7860.github.io/premium-calculator/privacy.html)

## Features

- Basic arithmetic and scientific calculations
- Degree and radian angle modes
- Calculation history and memory functions
- Unit conversion for length, mass, temperature, area, volume, speed, time, and data
- Dark and light themes
- Responsive phone and tablet layout
- Offline-first calculator experience
- Android app packaged with WebView

## Get the Android app

1. Open [GitHub Actions](https://github.com/mhsupto7860/premium-calculator/actions).
2. Select the latest successful Android build workflow.
3. Find the APK artifact in the **Artifacts** section and download it.
4. Extract the downloaded ZIP and install the APK on your Android device.

> **Build signing:** CI APKs are debug-signed for testing and direct installation. They are not production release-signed. A separately managed release key is required before publishing a production build or distributing through Google Play. Keep that key and its passwords private.

## Build from source

### Requirements

- Git
- Android Studio or Android SDK command-line tools
- JDK 17
- Android SDK 36

### Build

1. Clone this repository:
   ```bash
   git clone https://github.com/mhsupto7860/premium-calculator.git
   cd premium-calculator
   ```
2. Open the Android project in Android Studio, or use the Gradle wrapper if it is present in the checkout.
3. Build the debug APK:
   ```bash
   ./gradlew assembleDebug
   ```
4. Find the generated APK under the app module's `build/outputs/apk/debug/` directory.

On Windows, use `gradlew.bat assembleDebug`.

## Continuous integration

Android builds are automated with GitHub Actions. Open the [Actions page](https://github.com/mhsupto7860/premium-calculator/actions) to inspect workflow runs and download build artifacts. A successful workflow run is required before treating its artifact as a verified build.

## Project structure

The repository contains the Android wrapper, web application assets, and GitHub Actions automation. The exact source layout may evolve; use the directory tree in GitHub as the source of truth.

## Privacy and security

- The calculator is designed to perform its core calculations locally.
- Review the [privacy policy](https://mhsupto7860.github.io/premium-calculator/privacy.html) for the app's privacy information.
- Please report suspected security vulnerabilities privately. See [SECURITY.md](SECURITY.md).
- Never commit passwords, API keys, signing keys, keystores, or other credentials.

## Contributing

Bug reports, thoughtful suggestions, and code contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## Support

For bugs and feature requests, use the repository's [GitHub Issues](https://github.com/mhsupto7860/premium-calculator/issues).

## License

No open-source license has been declared in this repository yet. Until a license is added by the project owner, reuse, redistribution, and modification are not automatically granted. See [Choose a License](https://choosealicense.com/) for help selecting one.
