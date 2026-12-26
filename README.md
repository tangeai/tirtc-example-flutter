# TiRTC Flutter Example

Two-page downlink demo application for the [`tirtc_flutter`](https://github.com/tangeai/tirtc-sdk-flutter) plugin, demonstrating configuration, token acquisition, QR code scanning, real-time audio/video downlink playback, command channel interactions, stream messages, and diagnostics across Android, iOS, macOS, and HarmonyOS (OHOS).

## Prerequisites

- Dart SDK: `>=3.1.0 <4.0.0`
- Flutter: `>=3.13.0`
- Platform toolchains as required by your target platform (Android SDK, Xcode / CocoaPods for iOS & macOS, or HarmonyOS / DevEco tooling for OHOS).

## Getting Started

```sh
flutter pub get
flutter run
```

## Project Structure

- `lib/main.dart` — Application entry point (`DemoConfigurePage`)
- `lib/src/pages/` — Configuration, player, QR scanner, and settings pages
- `lib/src/widgets/` — Command panel, downlink metrics overlay, stream message bubbles, and token acquisition widgets
- `lib/src/settings/` — Local configuration and preference persistence
- `integration_test/` & `tool/` — Automated smoke, integration, stability, performance, and stress test runners

## Documentation

- [Tange AI Official Website](https://tange.ai)
- [TiRTC Developer Documentation](https://docs.tange.ai)

## Security

Please report security vulnerabilities responsibly to `security@tange.ai` instead of opening public issues.

## License

This repository is licensed under the [Apache License, Version 2.0](./LICENSE).
