# Change Log

Prelude Flutter SDK Change Log

## [0.7.0] - 2026-12-18

- Update native Android SDK to version 0.7.0. The minimum Android version is now API 24 (Android 7.0), down from API 26. An app with `minSdk` 24 or 25 must turn on core library desugaring in `android/app/build.gradle.kts`, or every dispatch fails on API 24 and 25 devices (the app does not crash):

  ```kotlin
  android {
      compileOptions { isCoreLibraryDesugaringEnabled = true }
  }
  dependencies { coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.5") }
  ```

  Apps with `minSdk` 26 or higher need no change. The device name signal is empty on API 24.
- Silent verification on Android now asks the system to bring up cellular data when the device is on Wi-Fi (native Android SDK 0.6.3).

## [0.6.2] - 2026-11-19

- Update native iOS SDK to version 0.6.1. It no longer collects the device boot time, and it fixes the CPU architecture signal.

## [0.6.1] - 2026-08-19

- Update native Android SDK to version 0.6.2. Improves host lookup retry mechanism.

## [0.6.0] - 2026-06-11

- Update native Android SDK to version 0.6.1 and iOS SDK to version 0.6.0. These updates add collection of the device screen brightness signal, harden signal dispatch on unstable cellular connections, and prefer validated, Internet-capable network routes.

## [0.5.1] - 2026-04-21

- Update native iOS SDK to version 0.5.1. Fixes a build failure introduced in 0.5.0.

## [0.5.0] - 2026-04-17

- Update native Android SDK to version 0.5.0 and iOS SDK to version 0.5.0. These updates include improved Silent Network Authentication per carrier configuration, stronger device signals, and an improved signal dispatch algorithm.

## [0.4.0] - 2026-02-18

- Update native Android SDK to version 0.4.1 and iOS SDK to version 0.4.0. These updates include auto-retries during Silent Network Authentication redirection flow, optimized signals collection, and general performance improvements.

## [0.2.2] - 2026-01-29

- Update native Android SDK to version 0.3.0. It includes improvements in carrier-specific settings for SNA, native libraries handling and obfuscation settings.

## [0.2.1] - 2026-01-22

* Update native Android SDK to version 0.2.5. Adds network-bound DNS resolver for improved Silent Network Authentication (SNA) reliability.

## [0.2.0] - 2025-12-17

* Added example that shows how to use the SDK.
* Updated to use the latest native SDKs versions.
* Updated documentation.

## [0.1.0] - 2025-12-05

* Initial release of the Prelude Flutter SDK. This SDK wraps the native Android and iOS Prelude SDKs providing an easy-to-use interface for Flutter applications that integrate Prelude's services.
