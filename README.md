# Signature – Passwordless Web Authentication App

Signature is a Flutter application I built to deliver frictionless, passwordless sign-ins for the web. It combines trusted device enrollment, biometric security, and QR-driven session handshakes so users can authenticate with confidence in seconds.

## Overview
- Passwordless authentication that fuses Firebase phone OTP with fingerprint unlock for secure access.
- Real-time session monitoring and audit history fed by live WebSocket streams.
- Built with production-ready Flutter patterns, modular views/models, and reusable components.

## Feature Highlights
- **Biometric-first login** – secure device unlock powered by `local_auth`, layered on top of Firebase phone verification.
- **QR handshake** – scan Signature-issued QR codes, decode JWT payloads, and confirm or reject sign-in attempts instantly.
- **Session timeline** – stream onboarding, login, and activity events into a responsive feed using `web_socket_channel`.
- **Privacy-aware settings** – mask phone numbers, derive human-readable communication keys, and toggle advanced controls with `settings_ui`.
- **Guided onboarding** – polished multi-screen introduction backed by persisted state in `shared_preferences`.

## Architecture at a Glance
- `lib/main.dart` performs Firebase initialization and routes between onboarding and the authenticated experience.
- `lib/views` contains feature screens (login, lock screen, QR scanner, homepage, settings) composed with Flutter’s navigation APIs.
- `lib/models` provides reusable helpers (JWT-backed QR scanner, onboarding state) that keep widgets lean.
- Assets live under `assets/images`, powering both onboarding visuals and the in-app brand.

## Tech Stack
- Flutter (Dart 2.19+)
- Firebase Authentication & Firebase Core
- Local biometrics (`local_auth`)
- WebSockets (`web_socket_channel`)
- QR scanning (`qr_code_scanner`) and JWT decoding (`jwt_decoder`)
- Persistent storage (`shared_preferences`, `sqflite`)

## Getting Started

### Prerequisites
- Flutter SDK installed (`flutter --version` to verify)
- Android Studio or VS Code with Flutter extensions
- An Android emulator or physical device (the sample `google-services.json` covers Android)
- Git for cloning the repository

### Installation
```bash
git clone https://github.com/mshiveshm/Flutter_APP_Signature
cd signature
flutter pub get
```

### Firebase Configuration
1. Create a Firebase project and add an Android app whose package name matches `com.anovenus.signature` (update if you rename the bundle).
2. Enable **Phone Authentication** under *Authentication → Sign-in method*.
3. Download `google-services.json` and place it at `android/app/google-services.json` (replace the placeholder file committed here).
4. Optional: configure reCAPTCHA or SafetyNet for production-grade phone auth.

### Run Locally
```bash
flutter run
```

### Build a Release APK
```bash
flutter build apk --release
```

## Project Structure
```
lib/
  main.dart            # App bootstrap, Firebase init, onboarding routing
  models/              # Onboarding helpers, QR scanner logic, shared utilities
  views/               # UI screens: login, lock screen, homepage, settings, etc.
assets/
  images/              # Branding and onboarding art assets
analysis_options.yaml  # Lint rules (Flutter lints)
pubspec.yaml           # Dependencies, environment, asset declarations
```

## Development Notes
- Run `flutter test` to execute the sample widget tests and add your own coverage.
- Linting is enabled through `analysis_options.yaml`; run `flutter analyze` to catch issues early.
- The WebSocket stream currently points to `wss://ws.blockchain.info/inv` for demo data—swap it for your production event source when integrating with real services.

## License

This project is released under the MIT License. See `LICENSE` for details.
