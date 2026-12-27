# Security and data handling

**No version of The Vault is supported.** Development ended with [v1.0.1](https://github.com/mtsk-studio/The-Vault/releases/tag/v1.0.1). There are no planned security updates or monitored support channels. Use only fictional entries and disposable files when exploring the app.

## What to know before trying it

- The final APK declares `ACCESS_NETWORK_STATE` but does not request `INTERNET`. The app stores vault data locally.
- The app encrypts selected content fields. Item names, descriptions and other metadata may remain readable in the [local database](app/src/main/java/com/vault/srd/data/Entities.kt).
- Optional settings can delete original files after import or wipe vault contents after repeated failed unlock attempts.
- The optional intruder capture feature uses the camera after failed unlock attempts. Other permissions support biometric unlock, vibration, notifications and background backup tasks. See the [app manifest](app/src/main/AndroidManifest.xml).
- The [published checksum](README.md#final-release) identifies the final APK. It does not establish that the app is safe for sensitive data.

## Reporting concerns

Please keep private data, PINs, recovery phrases, backups and sensitive technical details out of public issues and discussions. This project has no active vulnerability response process.
