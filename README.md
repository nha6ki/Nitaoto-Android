# Nitaoto for Android

**[Download the APK](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.0.0/Nitaoto-1.0.0.apk)** (v1.0.0, 146 MB) · [Installation](#installation) · [Try it in your browser](https://nha6ki.github.io/Nitaoto/) · [日本語](#日本語)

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

## 日本語

**[Android版をダウンロード](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.0.0/Nitaoto-1.0.0.apk)**（v1.0.0、約146 MB） · [リリース一覧](https://github.com/nha6ki/Nitaoto-Android/releases) · [Web版を試す](https://nha6ki.github.io/Nitaoto/) · [English](#nitaoto-for-android)

身近な音を最長5秒録音すると、**1,530種類・2,594件**の収録音から、似ている音を最大5種類、各1件ずつ提案します。録音と候補を交互に聴いたり、波形やスペクトログラムを見比べたりできます。

**Android 9以降に対応し、インストール後はオフラインで使えます。** 表示言語は端末の設定に連動します。優先言語の先頭が日本語なら日本語、それ以外なら英語で表示します。

<p align="center">
  <img src="home.png" width="31%" alt="ホームの録音画面">
  <img src="listen.png" width="31%" alt="聴き比べでBの音を当てる画面">
  <img src="catalog.png" width="31%" alt="音の一覧でウクレレを検索した画面">
</p>

### インストール

[配布ページ](https://github.com/nha6ki/Nitaoto-Android/releases/tag/v1.0.0)の「Assets」から **Nitaoto-1.0.0.apk** をダウンロードし、開きます。インストールの許可を求められた場合は、配布元を確認してください。今回のために変更した許可は、インストール後に元に戻せます。

端末の管理設定によってはインストールできません。試用版と正式版は別アプリのため、お気に入りや履歴は引き継がれません。APKと署名証明書のSHA-256は[配布情報](#release-details)に掲載しています。

### 使い方と録音の扱い

- **ホーム** — 「録音を始める」でマイクの使用を許可し、0.5〜5秒録音します。「停止して探す」で早めに終了できます。自動で選ばれた区間に目的の音が含まれなければ「全体で探す」をお試しください。
- **聴き比べ** — AとBを聴いて、Bが何の音か当ててみてください。「Bだけシャッフル」でAを固定したまま別の音と比べられます。
- **音の一覧** — 名前や分類で収録音を探し、お気に入りに登録できます。「聴き比べ」と「音の一覧」はマイクの許可なしで使えます。

録音検索には通常、音響モデルのYAMNetを使います。モデルが使えない場合は「聴き比べ」と同じく音域と強弱の分布を比較します。どちらの点数も音の正体を言い当てる確率ではありません。

録音は端末のメモリ内で処理し、ファイルへの保存や外部への送信は行いません。録音を消す、録り直す、結果画面から別のタブに移るといった操作で破棄します。

[プライバシーポリシー](PRIVACY.md#日本語) · [収録音の出典と利用条件](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.0.0/Nitaoto-Credits.html) · [技術資料](https://github.com/nha6ki/Nitaoto/blob/main/TECHNICAL.md) · [方式の比較実験](https://github.com/nha6ki/Nitaoto/blob/main/EVALUATION.md)

不具合は [Nitaoto Issues](https://github.com/nha6ki/Nitaoto/issues) にお寄せください。投稿は公開されるため、録音や個人情報は含めないでください。
