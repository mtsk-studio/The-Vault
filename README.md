<p align="center">
  <img src="docs/branding/cover-v4.png" width="100%" alt="The Vault — discontinued Android hobby project">
</p>

# The Vault


> **Project status: Discontinued.**
>
> The Vault was my first Android hobby project, built for fun and to learn application development. I am sharing it as a record of my early work, not as a maintained product.
>
> A signed APK is available in the [final release](https://github.com/mtsk-studio/The-Vault/releases/tag/v1.0.1) for demonstration and historical preservation. This project will not receive future updates, bug fixes, security patches or official support. Do not rely on it for storing real sensitive information.


The Vault is a local-first Android app for storing sensitive information. It focuses on on-device security, discreet access, and encrypted backups while keeping your data offline.

[Download APK](https://github.com/mtsk-studio/The-Vault/releases/latest) · [Explore screenshots](#screenshots) · [Build from source](#build-and-run) · [Security notes](#security-notes) · [MTSK Studio](https://github.com/mtsk-studio)

## Highlights
- Multi-vault organization with folders and tags
- Encrypted content fields (AES-GCM) with per-vault keys stored in Android Keystore
- Biometric unlock and strict biometric mode per vault
- Decoy vault and panic PIN support
- Stealth app icon disguises
- Intruder selfie capture after failed unlock attempts
- Auto-lock, lockout protection, and inactivity timeout
- Secure clipboard clearing for copied secrets
- Offline encrypted backups (`.vltbck`) with recovery phrase support

## Screenshots
<p align="center">
  <img src="docs/screenshots/01.jpg" width="22%" alt="The Vault application screenshot 1" />
  <img src="docs/screenshots/02.jpg" width="22%" alt="The Vault application screenshot 2" />
  <img src="docs/screenshots/03.jpg" width="22%" alt="The Vault application screenshot 3" />
  <img src="docs/screenshots/04.jpg" width="22%" alt="The Vault application screenshot 4" />
</p>

## Tech Stack
- Kotlin + Jetpack Compose
- Room (local database)
- AndroidX Security Crypto
- Koin (dependency injection)
- WorkManager
- CameraX (intruder capture)
- BouncyCastle + Zstd (backup crypto and compression)

## Requirements
- Android Studio (latest stable)
- JDK 17 (Gradle runtime; app targets Java 11)
- Android SDK 34
- Device or emulator with API 26+

## Build And Run
1. Clone the repo.
2. Open the project in Android Studio and sync Gradle.
3. Build a debug APK.

```bash
./gradlew assembleDebug
```

4. Install on a device or emulator.

```bash
./gradlew installDebug
```

## Releases

The [final v1.0.1 release](https://github.com/mtsk-studio/The-Vault/releases/tag/v1.0.1) includes a signed Android APK for demonstration purposes. The project remains discontinued and unsupported.

The original [v1.0.0 historical snapshot](https://github.com/mtsk-studio/The-Vault/releases/tag/v1.0.0) remains available.

## Permissions
- Camera: intruder capture when enabled
- Biometric: unlock and strict biometric mode
- Notifications and foreground service: long-running backup tasks
- Vibrate: UI feedback

## Security Notes
- The app stores data on-device and does not request network permissions.
- Sensitive fields are encrypted before storage. Metadata like item names or descriptions may remain plaintext.
- Files are stored in app-private storage and deleted with a best-effort secure wipe.
- Backups are encrypted and include integrity checks. Store recovery phrases securely.

## Contributing
This project is no longer maintained; contributions and feature requests are not actively reviewed.

## License
All rights reserved. See `LICENSE`.
