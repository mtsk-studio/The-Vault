<a href="https://github.com/mtsk-studio">
  <img src="https://raw.githubusercontent.com/mtsk-studio/mtsk-studio/main/assets/the-vault-cover-v4.png" width="100%" alt="01 / MTSK Studio — The Vault · Android privacy vault">
</a>

# The Vault

The Vault was my first working Android app. I made it for fun while learning Kotlin and Jetpack Compose. It organizes notes, passwords, photos, files and contacts in separate vaults on one device.

> [!WARNING]
> **Discontinued · Final version 1.0.1**
>
> I keep this project here as a record of where I started. There are no further updates, security patches or support. If you explore the app, use sample data only.

[Final release](https://github.com/mtsk-studio/The-Vault/releases/tag/v1.0.1) · [Screenshots](#screenshots) · [Build notes](#build-notes) · [Security notes](SECURITY.md)

## Screenshots

| Dashboard | Access settings | Privacy controls | Backup options |
| :---: | :---: | :---: | :---: |
| [![Five color-coded vaults](docs/screenshots/01.jpg)](docs/screenshots/01.jpg) | [![Icon colors, decoy PIN and inactivity lock](docs/screenshots/02.jpg)](docs/screenshots/02.jpg) | [![Import, camera and clipboard controls](docs/screenshots/03.jpg)](docs/screenshots/03.jpg) | [![Fingerprint unlock, auto-wipe and backup options](docs/screenshots/04.jpg)](docs/screenshots/04.jpg) |

## What I built

- **Organization.** Each vault has its own PIN. Folders, tags and search help you find saved items.
- **Access controls.** The app supports biometric unlock, an inactivity lock, a decoy vault and alternate launcher icons.
- **Privacy settings.** You can clear copied text on a timer, randomize the PIN keypad or enable camera capture after failed unlock attempts.
- **Offline backups.** The app exports encrypted `.vltbck` files and includes a restore flow with recovery phrases.

## Final release

[The Vault v1.0.1](https://github.com/mtsk-studio/The-Vault/releases/tag/v1.0.1) includes the signed demonstration APK for Android 8.0 (API 26) or later. The [original v1.0.0 snapshot](https://github.com/mtsk-studio/The-Vault/tree/v1.0.0) preserves the first version of the source.

<details>
<summary>APK details and SHA-256 checksum</summary>

| Field | Value |
| --- | --- |
| File | [The-Vault-1.0.1.apk](https://github.com/mtsk-studio/The-Vault/releases/download/v1.0.1/The-Vault-1.0.1.apk) |
| Application ID | `com.vault.srd` |
| Version code | `2` |
| Size | 8,352,659 bytes |

SHA-256 of the published APK

```text
ff74202d7176a8a317ad9a80761d81f8505315bb99046135ee990f461dc0b871
```

Version 1.0.1 uses a new signing certificate. Android may reject an in-place update over a differently signed build.

</details>

## Build notes

The [Android app](app/src/main/java/com/vault/srd) uses Kotlin, Jetpack Compose, Room, Koin, WorkManager and CameraX. The [build configuration](app/build.gradle.kts) targets Android API 34 and Java 11 bytecode.

<details>
<summary>Build a debug APK from the final source</summary>

Use JDK 17 for Gradle, Android SDK Platform 34 and the included Gradle 8.11.1 wrapper. From the repository root, run the command for your platform.

**macOS or Linux**

```sh
./gradlew assembleDebug
```

**Windows PowerShell**

```powershell
.\gradlew.bat assembleDebug
```

The debug APK is in `app/build/outputs/apk/debug/`. The original assembly task also copies APKs into the working directory and the parent of the project directory. Use a separate working folder to keep these copies together.

**Optional checks on the final source**

- `testDebugUnitTest` skips both PIN tests. The original [SecurityManagerTest](app/src/test/java/com/vault/srd/security/SecurityManagerTest.kt) class uses `@Ignore` because of a mocking issue.
- `lintDebug` reported five `ProduceStateDoesNotAssignValue` errors and 105 warnings in a local check with JDK 21. All five flagged blocks contain a `value` assignment. The original source is preserved without suppressing these findings.

</details>

## Project status and license

[Release history](CHANGELOG.md) · [Maintenance and contributions](CONTRIBUTING.md)

All rights reserved. See the [license](LICENSE).
