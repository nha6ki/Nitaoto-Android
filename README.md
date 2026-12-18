# Nitaoto for Android

**この音、何に似てる？**　身近な音を最長5秒録音すると、1,530種類の中から似ている音を最大5種類提案します。録音と候補を交互に再生して、どこが似ているか聴き比べてみてください。

[**Android版をダウンロード（APK・約146 MB）**](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.0.0/Nitaoto-1.0.0.apk)　·　[リリース一覧](https://github.com/nha6ki/Nitaoto-Android/releases)　·　[Web版](https://nha6ki.github.io/Nitaoto/)　·　[English](#english)

**Android 9以降 · 日本語 / English（自動切り替え）· オフライン対応**

表示言語は端末の設定に合わせて自動で切り替わります。端末で日本語を最優先に設定している場合は日本語、それ以外の場合は英語で表示されます。

<p>
  <img src="home.png" width="31%" alt="ホームで録音を始める">
  <img src="listen.png" width="31%" alt="聴き比べで音の正体を当てる">
  <img src="catalog.png" width="31%" alt="音の一覧でウクレレを検索する">
</p>

*日本語版の画面例（テスト環境で撮影）*

## 楽しみ方

- **録音して探す**　「録音を始める」をタップし、マイクの使用を許可します。録音は0.5〜5秒です。5秒経つか「停止して探す」を押すと、似ている音が表示されます。意図した音が自動で選ばれた区間から外れたら「全体で探す」を試してください。
- **聴き比べる**　AとBを聴いて、Bの正体を当ててみましょう。波形やスペクトログラムでも違いを確かめられます。
- **音の一覧から探す**　2,594件の収録音を名前や分類から探して、お気に入りに登録できます。

モデルと収録音をアプリに同梱しているため、インストール後はオフラインで検索できます。録音の解析は端末内で完結します。録音をファイルに保存したり、外部に送ったりすることはありません。「聴き比べ」と「音の一覧」はマイクの許可なしで使えます。

[プライバシーポリシー](PRIVACY.md)　·　[収録音の出典と利用条件（HTML）](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.0.0/Nitaoto-Credits.html)

## インストール

このリポジトリはAndroid版の配布専用です。正式版のAPKをGitHub Releasesで公開しています。

1. Android端末で[配布ページ](https://github.com/nha6ki/Nitaoto-Android/releases/tag/v1.0.0)を開き、Assetsから **Nitaoto-1.0.0.apk** をダウンロードします。
2. ダウンロードしたAPKを開きます。この配布元からのインストール許可を求められた場合は、配布元を確認して操作してください。
3. インストール後、今回のために変更した許可は元に戻せます。

端末の設定や管理ポリシーなどにより、インストールできない場合があります。試用版と正式版は別のアプリで、お気に入りや履歴は引き継がれません。

## 検索の仕組み

ホームでは通常、YAMNetで録音の特徴を取り出し、収録音の特徴と比べます。似た候補が一つの種類に偏らないよう、種類ごとに最も近い1件を残します。「聴き比べ」の点数は音域と強弱の分布がどれだけ重なるかを示します。どちらも音の正体を当てる確率ではありません。

Web版とAndroid版は、1,530種類・2,594件の収録音と検索の基本方式を共有しています。処理の詳細と方式選定の根拠は、Web版のリポジトリにまとめています。

- [録音から候補表示までの技術資料](https://github.com/nha6ki/Nitaoto/blob/main/TECHNICAL.md)
- [検索方式の比較実験と再集計の手順](https://github.com/nha6ki/Nitaoto/blob/main/EVALUATION.md)

## English

**Automatic language selection** — Nitaoto follows your device’s language settings. If Japanese is first in your preferred languages, the app displays Japanese. Otherwise, it displays English.

Record a sound for up to five seconds. Nitaoto searches 2,594 clips across 1,530 sound types and returns up to five matches, one per type. Listen to each match alongside your recording, then compare their waveforms and spectrograms. You can also browse and compare clips without granting microphone access.

The app works offline after installation. It processes microphone audio in memory on your device and never saves or uploads your recording. The recording search normally compares YAMNet features. The listening game scores the overlap in frequency and loudness distributions. Neither score gives the probability of identifying a sound correctly.

On Android 9 or later, open the [release page](https://github.com/nha6ki/Nitaoto-Android/releases/tag/v1.0.0), download **Nitaoto-1.0.0.apk** under Assets and open it to install. Some devices restrict installation from outside app stores.

[Privacy policy](PRIVACY.md#english) · [Sound credits and licenses](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.0.0/Nitaoto-Credits.html) · [Web version](https://nha6ki.github.io/Nitaoto/)

[Technical notes](https://github.com/nha6ki/Nitaoto/blob/main/TECHNICAL.md) and [evaluation results](https://github.com/nha6ki/Nitaoto/blob/main/EVALUATION.md) are available in Japanese. This repository distributes Android releases.

## 配布情報 / Release details

APKファイルのSHA-256はダウンロードしたファイルの照合に、署名証明書のSHA-256は署名者の確認に使います。両者は異なる値です。

Use the APK checksum to check the downloaded file and the certificate fingerprint to check the signing identity.

- Version　`1.0.0` (versionCode `32`)
- Package ID　`io.github.nha6ki.nitaoto`
- Signing certificate SHA-256　`41810af204d83fe8d5ac742fe461d3e32f2f20f3c82976247dfa16350a5f39e7`
- APK SHA-256　`e9a20ffcad2aaf4e827f0bb374cb8e73401339e99f2e5d30d1453c07369057e5`
- [SHA-256 checksum file](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.0.0/Nitaoto-1.0.0.apk.sha256)

不具合の報告は [Nitaoto Issues](https://github.com/nha6ki/Nitaoto/issues) へ。投稿は公開されます。録音や個人情報は含めないでください。

Please report problems through [Nitaoto Issues](https://github.com/nha6ki/Nitaoto/issues). Reports are public. Please leave out recordings and personal information.
