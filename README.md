# Nitaoto for Android

<a name="日本語"></a>

**English** · [日本語](README.ja.md)

**[Download the APK](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.0.0/Nitaoto-1.0.0.apk)** (v1.0.0, 146 MB) · [Installation](#installation) · [Try it in your browser](https://nha6ki.github.io/Nitaoto/)

<a name="english"></a>

Record a sound for up to five seconds. Nitaoto searches **2,594 clips across 1,530 sound types** and suggests up to five matches, one per type. Play your recording and a match in turn, then compare their waveforms and spectrograms.

**Android 9 or later · Works offline after installation · English and Japanese**

Nitaoto follows your device’s language preferences automatically. If Japanese is first on the list, the app uses Japanese. Otherwise, it uses English.

[![Home, Listen and Catalog in the English Android interface](https://nha6ki.github.io/images/projects/nitaoto.png)](https://nha6ki.github.io/projects/nitaoto/)

## Installation

1. Download **Nitaoto-1.0.0.apk** using the link above or find it under **Assets** on the [release page](https://github.com/nha6ki/Nitaoto-Android/releases/tag/v1.0.0).
2. Open the APK. If Android asks for permission to install apps from this source, check that you downloaded the file from this repository before allowing it.
3. After installation, you can turn that permission off again. Some managed devices restrict APK installation.

If you used a test build, its favorites and history do not carry over to the release version.

This repository distributes signed Android releases. The [web repository](https://github.com/nha6ki/Nitaoto) contains the browser version’s source code and evaluation data.

## Three ways to explore sounds

- **Home** — Tap **Start recording** and allow microphone access. Record for 0.5 to 5 seconds. Tap **Stop and search** to finish early. Tap A to hear your recording or the selected excerpt, then B to hear a match. If the app selects the wrong moment, you can search the full recording instead.
- **Listen** — Play both clips and try to identify sound B before revealing its name. **Shuffle B only** keeps A and picks a new sound for B.
- **Catalog** — Search by name, browse categories, or save favorites. Both Catalog and Listen work without microphone access.

Home normally uses the YAMNet audio model to find matches. If the model is unavailable, the app switches to a comparison of frequency and loudness distributions. Listen uses that same comparison for its score. Both scores describe acoustic similarity. Neither tells you the probability that the two sounds came from the same source.

[How I built the Android app](https://nha6ki.github.io/projects/nitaoto/) · [Comparison of nine search methods](https://nha6ki.github.io/projects/nitaoto/evaluation/)

## Privacy and sound credits

The app processes microphone audio on your device. It keeps the recording in memory for playback and comparison, without saving it to a file or uploading it. Clearing the recording, recording again, or switching tabs discards the audio.

[Privacy policy](PRIVACY.md#english) · [Recording credits and licenses](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.0.0/Nitaoto-Credits.html)

## Release details

| Item | Android 1.0.0 |
| --- | --- |
| Package ID | `io.github.nha6ki.nitaoto` |
| Version code | `32` |
| Minimum Android version | Android 9 (API level 28) |

The [APK checksum](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.0.0/Nitaoto-1.0.0.apk.sha256) identifies this specific file. The certificate fingerprint identifies the signing certificate.

**APK SHA-256**

```text
e9a20ffcad2aaf4e827f0bb374cb8e73401339e99f2e5d30d1453c07369057e5
```

**Signing certificate SHA-256**

```text
41810af204d83fe8d5ac742fe461d3e32f2f20f3c82976247dfa16350a5f39e7
```

Please report problems in [Nitaoto Issues](https://github.com/nha6ki/Nitaoto/issues). Include the app version, device model, Android version, and steps to reproduce the issue. Reports are public. Leave out recordings and personal information.
