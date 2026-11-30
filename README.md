<p align="center">
  <img src="docs/branding/cover-v2.png" width="100%" alt="The Vault — discontinued Android hobby project, source only">
</p>

# The Vault


> **Project status: Discontinued — source only.**
>
> The Vault was my first Android hobby project, built for fun and to learn application development. I am sharing it as a record of my early work, not as a maintained product.
>
> No prebuilt APK is provided. If you would like to explore the project, download or clone the source code and build the application yourself using Android Studio and Gradle. This project will not receive future updates, bug fixes, security patches or official support. Do not rely on it for storing real sensitive information.


The Vault is a local-first Android app for storing sensitive information. It focuses on on-device security, discreet access, and encrypted backups while keeping your data offline.

[Explore screenshots](#screenshots) · [Build from source](#build-and-run) · [Security notes](#security-notes) · [MTSK Studio](https://github.com/mtsk-studio)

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

The [v1.0.0 release](https://github.com/mtsk-studio/The-Vault/releases/tag/v1.0.0) contains source code only. No official APK or signed binary is distributed.

For local experimentation, use the current [main branch](https://github.com/mtsk-studio/The-Vault/tree/main), which contains build-configuration corrections made after the historical v1.0.0 snapshot. The historical archive may require build-tool adjustments. Build success is not guaranteed.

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
