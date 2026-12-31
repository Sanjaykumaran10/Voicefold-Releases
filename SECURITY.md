# Voicefold security

## Current release

Version 2.4.1 is the stable direct-download release. Back up your library before updating. Open **Privacy & data** in the home menu for permissions, storage and deletion details. Keep your backups private and import only ones you trust. Full-backup encryption and app lock are optional, off by default and independent. Neither password can be recovered. The screen lock is not encryption of local data.

## Report a concern

Use **Security → Report a vulnerability** on GitHub if available for this repository. If that option is absent, open a public issue titled “Private security contact requested” with no incident details and wait for a private channel. Never attach real recordings, notes, credentials, private keys or complete backups. In a private report, include the app version, Android version, an example using synthetic data and the behavior you expected.

## Verify a release

Use the [project releases](https://github.com/Sanjaykumaran10/Voicefold-Releases/releases). Compare the SHA-256 of the downloaded APK to the digest published with that asset. You can inspect its signing certificate with Android SDK Build Tools.

```sh
apksigner verify --print-certs Voicefold-2.4.1.apk
```

The expected signing certificate SHA-256 for the 2.0, 2.1 beta, 2.2 beta, 2.3 beta 2.3 stable and 2.4.1 stable releases is `54099400aacd6af8ef29a4a98da403d66df14a66a980dadda05930d5690af83e`. Never uninstall a working copy just to get around a signing mismatch.

## Update checks

The app requests a fixed HTTPS GitHub API endpoint on demand or at most daily when enabled. It bounds response size and time, rejects redirects and malformed tags, ignores draft releases, and requires an uploaded APK with the expected name and canonical download URL. It opens the fixed official release page after user approval; it never attempts to install packages itself. Android validates the installed package and signing certificate. A compromised GitHub account could display misleading release metadata, so preserve the signing key separately and never uninstall to bypass a mismatch.

## Optional backup protection and app lock

- Encrypted full backups use AES-256-GCM, unique per-record nonces, a random per-file salt and PBKDF2-HMAC-SHA256 (600,000 iterations). Restore authenticates the complete archive before review or merge. Passwords are not stored; no recovery key is available.
- App lock uses a salted password verifier with failed-attempt delays. The user may also enable Android biometrics on supported devices. Android 8 uses password/PIN only. The app lock is a screen gate, not a local data vault.
- The developer ran 14 local backup-encryption checks, including wrong passwords, tampering, truncation and unexpected trailing data. The app owner tested the security controls and redesigned lock screen on their phone. Independent security review and broader device testing have not been performed.

## How this build handles data

- The recording service is internal. Internet access is limited by app logic to optional release checks. No broad file access permission is requested.
- The preparation script checks downloaded source and model hashes. Imported models must match supported files. The app rechecks the SHA-256 when it loads an imported model into the native engine.
- Restore checks archive limits, record IDs, parent references and the audio manifest. It reads a private snapshot and prompts before it merges. It verifies the CRC of the index and each newly restored recording. Existing notes are skipped. These checks catch damage and format errors. They do not establish who created the archive.
- This public distribution repository contains official APK releases and documentation, not the private application source or signing credentials.

Voicefold has not undergone an independent security audit. See the [privacy policy](PRIVACY_POLICY.md) and [restore limits](USER_GUIDE.md#backup-limits).
