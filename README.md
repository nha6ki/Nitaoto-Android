# Nitaoto for Android

<a name="日本語"></a>

**English** · [日本語](README.ja.md)

**[Download the APK](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.1.0/Nitaoto-1.1.0.apk)** (v1.1.0, 151 MB) · [ZIP with recording credits](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.1.0/Nitaoto-1.1.0.zip) (120 MB) · [Installation](#installation) · [Try it in your browser](https://nha6ki.github.io/Nitaoto/)

<a name="english"></a>

Record a sound for up to five seconds. Nitaoto searches **2,594 clips across 1,530 sound types** and suggests up to five matches, one per type. Play your recording and a match in turn, then compare their waveforms and spectrograms.

**Android 9 or later · Works offline after installation · English and Japanese**

Nitaoto follows your device’s language preferences automatically. If Japanese is first on the list, the app uses Japanese. Otherwise, it uses English.

[![Nitaoto v1.1.0 for Android showing Home, the Listen spectrograms and the illustrated Catalog](https://nha6ki.github.io/images/projects/nitaoto.png?v=1.1.0)](https://nha6ki.github.io/projects/nitaoto/)

## Installation

1. Download **Nitaoto-1.1.0.apk** using the link above or find it under **Assets** on the [release page](https://github.com/nha6ki/Nitaoto-Android/releases/tag/v1.1.0).
2. Open the APK. If Android asks for permission to install apps from this source, check that you downloaded the file from this repository before allowing it.
3. After installation, you can turn that permission off again. Some managed devices restrict APK installation.

To update from v1.0.0, open the new APK and choose **Update**. Keep the existing app installed to retain your favorites and listening history. Nitaoto Preview is a separate app with its own settings.

This repository distributes signed Android releases. The [web repository](https://github.com/nha6ki/Nitaoto) contains the browser version’s source code and evaluation data.

## Three ways to explore sounds

- **Home** — Record for 0.5 to 5 seconds. The app searches the full recording first. If a sound stands out, tap **Search this excerpt** to compare just that section. Tap **Back to full recording** to restore the original results. If a search fails, you can listen to the recording again, retry or delete it.
- **Listen** — Play A and B, then reveal B’s name. **Shuffle B only** keeps A and cycles through eight similar sounds. You can also shuffle both sounds or go back to the previous pair.
- **Catalog** — Search by name, category, creator or recording ID. Choose **Find similar sounds** to compare a recording with the top three matches. Listen and Catalog work without microphone access.

All three screens use YAMNet to compare sound features. The score is cosine similarity multiplied by 100 and displayed to one decimal place. It does not give the probability that two sounds came from the same source.

[How I built the Android app](https://nha6ki.github.io/projects/nitaoto/) · [Search evaluation](https://nha6ki.github.io/projects/nitaoto/evaluation/)

## Privacy and sound credits

The app processes microphone audio on your device. It keeps the recording in memory for playback and comparison, without saving it to a file or uploading it. Clearing the recording, recording again, or switching tabs discards the audio.

History stores the IDs of up to 30 catalog clips you played to the end on Home or in Catalog. Playing a clip in Listen does not add it to History. You can turn off history or clear it without losing your favorites.

[Privacy policy](PRIVACY.md#english) · [Recording credits and licenses](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.1.0/Nitaoto-Credits.html)

## Release details

| Item | Android 1.1.0 |
| --- | --- |
| Package ID | `io.github.nha6ki.nitaoto` |
| Version code | `33` |
| Minimum Android version | Android 9 (API level 28) |

The [SHA-256 checksum for the APK](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.1.0/SHA256SUMS.txt) identifies this specific file. The certificate fingerprint identifies the signing certificate.

**APK SHA-256**

```text
475916eca1fa8b76224f4bac9bd5f6c1bbca06ca65021dacc2bc06452b85297f
```

**Signing certificate SHA-256**

```text
41810af204d83fe8d5ac742fe461d3e32f2f20f3c82976247dfa16350a5f39e7
```

Please report problems in [Nitaoto Issues](https://github.com/nha6ki/Nitaoto/issues). Include the app version, device model, Android version, and steps to reproduce the issue. Reports are public. Leave out recordings and personal information.
