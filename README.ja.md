# Nitaoto（Android版）

[English](README.md) · **日本語**

**[Android版をダウンロード](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.0.0/Nitaoto-1.0.0.apk)**（v1.0.0、約146 MB） · [リリース一覧](https://github.com/nha6ki/Nitaoto-Android/releases) · [Web版を試す](https://nha6ki.github.io/Nitaoto/)

身近な音を最長5秒録音すると、**1,530種類・2,594件**の収録音から、似ている音を最大5種類、各1件ずつ提案します。録音と候補を交互に聴いたり、波形やスペクトログラムを見比べたりできます。

**Android 9以降に対応し、インストール後はオフラインで使えます。** 表示言語は端末の設定に連動します。優先言語の先頭が日本語なら日本語、それ以外なら英語で表示します。

<p align="center">
  <img src="home.png" width="31%" alt="ホームの録音画面">
  <img src="listen.png" width="31%" alt="聴き比べでBの音を当てる画面">
  <img src="catalog.png" width="31%" alt="音の一覧でウクレレを検索した画面">
</p>

## インストール

[配布ページ](https://github.com/nha6ki/Nitaoto-Android/releases/tag/v1.0.0)の「Assets」から **Nitaoto-1.0.0.apk** をダウンロードし、開きます。インストールの許可を求められた場合は、配布元を確認してください。今回のために変更した許可は、インストール後に元に戻せます。

端末の管理設定によってはインストールできません。試用版と正式版は別アプリのため、お気に入りや履歴は引き継がれません。APKと署名証明書のSHA-256は[配布情報](#配布情報)に掲載しています。

## 使い方

- **ホーム** — 「録音を始める」でマイクの使用を許可し、0.5〜5秒録音します。「停止して探す」で早めに終了できます。自動で選ばれた区間に目的の音が含まれなければ「全体で探す」をお試しください。
- **聴き比べ** — AとBを聴いて、Bが何の音か当ててみてください。「Bだけシャッフル」でAを固定したまま別の音と比べられます。
- **音の一覧** — 名前や分類で収録音を探し、お気に入りに登録できます。「聴き比べ」と「音の一覧」はマイクの許可なしで使えます。

録音検索には通常、音響モデルのYAMNetを使います。モデルが使えない場合は「聴き比べ」と同じく音域と強弱の分布を比較します。どちらの点数も音の正体を言い当てる確率ではありません。

## プライバシーと収録音の出典

録音は端末のメモリ内で処理し、ファイルへの保存や外部への送信は行いません。録音を消す、録り直す、結果画面から別のタブに移るといった操作で破棄します。

[プライバシーポリシー](PRIVACY.md#日本語) · [収録音の出典と利用条件](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.0.0/Nitaoto-Credits.html) · [技術資料](https://github.com/nha6ki/Nitaoto/blob/main/TECHNICAL.md#日本語) · [方式の比較実験](https://github.com/nha6ki/Nitaoto/blob/main/EVALUATION.md#日本語)

## 配布情報

| 項目 | Android版 1.0.0 |
| --- | --- |
| パッケージID | `io.github.nha6ki.nitaoto` |
| バージョンコード | `32` |
| 対応OS | Android 9（APIレベル28）以降 |

[APKのSHA-256](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.0.0/Nitaoto-1.0.0.apk.sha256)は配布ファイルの照合に、署名証明書のフィンガープリントは署名に使われた証明書の確認に使います。

**APKのSHA-256**

```text
e9a20ffcad2aaf4e827f0bb374cb8e73401339e99f2e5d30d1453c07369057e5
```

**署名証明書のSHA-256**

```text
41810af204d83fe8d5ac742fe461d3e32f2f20f3c82976247dfa16350a5f39e7
```

不具合は [Nitaoto Issues](https://github.com/nha6ki/Nitaoto/issues) にお寄せください。投稿は公開されるため、録音や個人情報は含めないでください。
