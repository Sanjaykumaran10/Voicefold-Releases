# Voicefold privacy policy

**Voicefold 2.4.x and 2.5 · Policy for direct-download and app-store editions**

Voicefold is an Android notebook for typed and recorded notes. Only the direct-download edition has Internet permission, used for optional release checks. It has no accounts, ads, analytics SDKs, remote crash reporting or automatic cloud sync. The developer does not receive your recordings, notes or usage history through the app.

## Distribution editions

The Google Play and Uptodown editions do not include the GitHub update checker and have no Android Internet permission. Updates are managed by the respective store. Opening the privacy policy opens your browser; exporting via a document provider is a user-initiated action governed by that provider. The direct-download edition retains optional GitHub release checks described below. Across editions, the app provides offline notes and transcription, app lock and backup. Features may vary by version.

## Optional update checks (direct-download edition only)

In App updates, choose Check now or enable automatic checks (off by default, at most once daily when opening the app). The request is sent over HTTPS to the public GitHub releases API with a generic Voicefold user agent. GitHub receives normal request metadata, including your IP address. Voicefold does not send note content, audio, transcripts, account credentials or device identifiers. The app opens the official release page only at your request. Offline features work without checks. See [GitHub privacy](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## On your phone

- Microphone access is used for recordings you start. A foreground service keeps capture running when you switch apps or lock the screen. Use Save or Discard to stop it. Optional notifications show recording status and a Save control.
- Audio, written notes, folder names, timestamps, transcripts, preferences and imported speech models live in app-private storage. The search database also contains transcript text. Voicefold uses Android's app sandbox. Optional app lock stores a salted password verifier. Newer editions protect it with AES-256-GCM using an Android Keystore key, and upgrade existing 2.4.1 verifiers after a successful password unlock when Keystore is available; before migration they remain in app-private storage. The key and password verifier are not transferred or backed up. Android biometrics are available only if explicitly enabled. It gates app access, but does not encrypt local audio or the database.
- In version 2.5, screen capture protection is on by default. It uses Android secure-window controls to block ordinary screenshots, recording and non-secure displays of Voicefold. You may turn it off in Settings for unlocked notes; lock and password screens remain protected. Protection depends on the device and does not prevent external photography, overlays, or access on a compromised phone. It does not encrypt recordings.
- Speech recognition runs locally. Live preview can write temporary audio before producing a recording. Interrupted recordings may be recovered into Inbox on the next launch.
- The app requests exclusion from Android automatic backup and device transfer. Keep a separate private backup before changing devices.

## Copies outside Voicefold

When you export or back up, Android lets you choose the file location. Individual exports and ordinary ZIP backups are unencrypted. If you enable password protection for full backups, the complete ZIP contents are encrypted on the device; the password is not stored. A storage provider you select may upload them under its own policy. Copying text places it on the system clipboard. Downloads of optional models happen in your browser.

When you choose a backup for restore, Voicefold stages a copy (decrypted locally if needed) in private cache to show a preview. It removes that copy after cancellation, completion or a handled failure. Leftover staging files are cleared when the database helper starts in a new process.

## Control and deletion

Use the note menu to delete a note and its associated local audio and text. Uninstalling or clearing app data removes the app's private data. Delete exported files and backups separately. Android settings let you revoke microphone and notification permissions. Before asking for microphone permission, Voicefold explains the purpose and offers a Not now option; typed notes remain available. Only record people with appropriate permission.

## Contact

Use the [project issues page](https://github.com/Sanjaykumaran10/Voicefold-Releases/issues) for general questions. It is public. Do not include personal notes, audio, credentials or backup files. For sensitive reports, read the [security policy](SECURITY.md).
