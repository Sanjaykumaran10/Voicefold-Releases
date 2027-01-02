# Voicefold 2.5.1 user guide

Voicefold records and organizes audio and written notes locally. It bundles multilingual Whisper Base and works offline. There is no account or transcription quota.

## Upgrade

Back up your current notes first. Install the supplied signed APK over an earlier signed Voicefold version and select **Update**. Keep the existing app installed. If Android refuses the update, keep your old installation and its data until you have verified a backup. The packaged APK and the source project have the same package ID. A locally signed debug build will use a different signing key.

## Appearance and screen capture privacy

Open Settings using the sliders icon to switch between light and dark themes. Screen capture protection is enabled by default; turn it off in Settings when you want to take screenshots or record the screen, then turn it back on to protect your notes. Theme changes stay in the app.

## Organize

- Open any folder, then tap **New folder**. Each level can contain both folders and notes. You can reuse the same name in different branches.
- Back takes you up one level. Tap the path at the top to jump to a parent or Home.
- In the three-dot menu, choose **Move folder** to move an entire branch. You cannot move a folder into one of its own descendants. A note has its own **Move to folder** command.
- Deleting a folder sends its direct notes to the default folder (initially Inbox) and promotes child folders by one level. The default folder stays at the top level. Deleting an individual note removes its recording and transcript.
- Recording from Home puts a quick note in the default folder. Recording within a folder saves there.

## Speech and search

Tap the mode just above **Write** and **Record**, or open **Offline transcription** from the sliders menu. Select the spoken language before recording if automatic detection is unreliable. Auto-detect, English, Tamil and Hindi are available. Tamil speech can produce Tamil script. Mixed Tamil and English may require corrections.

- **After saving** is the default. Record, pause, resume and tap **Save**. The audio saves first. The phone then transcribes in a background thread. Pending work resumes on the next launch if Android stops the process.
- **Live preview** shows a provisional excerpt from the most recent audio. Allow several seconds of speech plus time for the phone to process it. Longer recordings are transcribed from the complete saved audio after you tap **Save**. A preview can change or lag. If the live microphone path is unavailable, the app attempts normal recording with transcription after saving.
- **Audio only** skips automatic transcription. Tap the three dots beside any existing recording and select **Transcribe** to add text later. A successful **Transcribe again** replaces earlier transcript edits.
- During recording the app uses a foreground microphone service. For a notification with a Save action on Android 13 or later, select **Show recording notifications** from the home menu. Save before force-closing the app or turning the phone off.
- Search on Home checks folder names, note titles, written notes and transcripts. Folder search includes subfolders. A highlighted phrase links to its approximate segment. Open the note and tap a timestamp to play from that segment.
- Tap the pencil on a transcript to correct it. Preserve its line breaks to keep the associated timestamps. The separate note field is for your own comments.
- Compare a short recorded sentence with its playback duration and transcript before relying on it. Protect the original recording and check important details such as dates, names and amounts.

## Audio files and backups

A successful transcription creates a UTF-8 text file beside the audio in app-private storage. Text is indexed in the notes database for offline search. Each pair has a unique ID. For a copy outside Voicefold, choose **Export → Audio + transcript** to save a ZIP containing a matching audio and text file. Individual audio and text exports are also available. New audio normally uses M4A. In Live preview Voicefold temporarily writes 16 kHz mono PCM and keeps the WAV if AAC conversion fails. Allow roughly 115 MB of temporary space per hour of live recording in addition to the final audio.

Open the sliders menu and choose **Back up all folders**. The backup archive contains a JSON Lines index with folder paths represented by parent IDs, notes, transcript text and timings, along with the audio files. Keep it in a private location. With **Password-protect full backups** off (default), the ZIP is unencrypted. Enable the setting to choose and confirm a unique passphrase and save an encrypted `.vfb` backup. Keep your password safe: it cannot be recovered. Make a fresh backup after pending transcripts complete.

**Restore from backup** accepts version 1 and version 2 ZIP backups as well as encrypted `.vfb` files. Enter the original backup password when prompted. Import merges folders and skips existing note IDs. Edits on the destination device are preserved. Clearing app data or uninstalling deletes the private copies. There is no cloud sync.

## App lock

Open the sliders menu → **App lock**. Enable **Password / PIN app lock** to set a password or PIN. You can independently enable enrolled biometrics on supported Android 9+ devices. The lock screen has a Show/Hide control for the password. Confirm your password to turn the app lock off. The lock is off by default and does not encrypt on-device recordings. The backup password and app lock password are separate.

## Offline models

The included model is [ggml-base-q5_1.bin](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-base-q5_1.bin) (59,707,625 bytes). Voicefold reads it directly from the APK. Audio is never sent to a model provider. The native decoder uses [whisper.cpp v1.7.6](https://github.com/ggml-org/whisper.cpp/releases/tag/v1.7.6). License texts are bundled in the app assets.

To try another size, download an optional multilingual [Tiny](https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-tiny-q5_1.bin) or [Small](https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-small-q5_1.bin) file separately. Go to **Offline transcription → Whisper → Import a model** and select the downloaded file. Only the recognized upstream Tiny and Small multilingual Q5_1 files are accepted. The app verifies each against a pinned SHA-256 value. The bundled Base model stays available.

For downloads and support, see the [project README](README.md).

## Backup limits

From the home menu, open **Back up all folders**. Check the warning and choose a private location. After a successful backup, the menu shows the last save time recorded by this version. That time cannot tell you if the file is still available.

Choose **Restore from backup** and select the original Voicefold ZIP or encrypted `.vfb` backup. Review the counts before tapping **Restore**. **Cancel** removes the temporary copy. A repeated import skips existing note IDs even when a note has since been edited.

| Check | Maximum |
| --- | --- |
| Notes and folders combined | 50,000 per backup |
| Audio entries | 20,000 |
| Single recording | 2 GiB |
| Expanded archive contents | 3.5 GiB |
| Index | 32 MiB |
| Single index line | 4,194,304 characters |

These limits apply to backups. They do not limit the number of notes you can keep in the app. Leave room for the temporary ZIP, restored media, database growth and at least 64 MiB of spare storage. Repacking the archive with a different tool, adding a ZIP comment or adding unrelated files can make the backup unreadable. If a backup fails, discard the incomplete copy and retain your original notes. Export individual notes separately if your library exceeds these limits.

## App updates

In the direct GitHub edition, open **App updates** from the settings menu and tap **Check now**. Enable automatic checks if you want an in-app prompt when a newer version is published. Checks are disabled by default and run at most once a day during an app opening. Follow the official release page in your browser and install the signed APK over Voicefold after backing up. You can use the core app without connecting to the Internet.

The App updates dialog shows whether automatic checks are on and the time of the last check attempt. The offline Uptodown edition has no in-app updater or Internet permission. Update it through the store or install the signed offline edition from the official release page.
