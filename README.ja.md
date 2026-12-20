# Nitaoto（Android版）

[English](README.md) · **日本語**

**[Android版をダウンロード](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.1.0/Nitaoto-1.1.0.apk)**（v1.1.0、約151 MB） · [出典一覧付きZIP](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.1.0/Nitaoto-1.1.0.zip)（約120 MB） · [リリース一覧](https://github.com/nha6ki/Nitaoto-Android/releases) · [Web版を試す](https://nha6ki.github.io/Nitaoto/)

身近な音を最長5秒録音すると、**1,530種類・2,594件**の収録音から、似ている音を最大5種類、各1件ずつ提案します。録音と候補を交互に聴いたり、波形やスペクトログラムを見比べたりできます。

**Android 9以降に対応し、インストール後はオフラインで使えます。** 表示言語は端末の設定に連動します。優先言語の先頭が日本語なら日本語、それ以外なら英語で表示します。

<p align="center">
  <img src="home.png?v=1.1.0" width="31%" alt="Android版v1.1.0のホームと録音開始ボタン">
  <img src="listen.png?v=1.1.0" width="31%" alt="聴き比べで類似度91.0点と2つの音のスペクトログラムを表示した画面">
  <img src="catalog.png?v=1.1.0" width="31%" alt="音の一覧で雨や風などの音をイラスト付きで選べる画面">
</p>

## インストール

[配布ページ](https://github.com/nha6ki/Nitaoto-Android/releases/tag/v1.1.0)の「Assets」から **Nitaoto-1.1.0.apk** をダウンロードし、開きます。インストールの許可を求められた場合は、配布元を確認してください。今回のために変更した許可は、インストール後に元に戻せます。

v1.0.0から更新する場合は、アンインストールせずに新しいAPKを開き、「更新」を選ぶと、お気に入りと履歴を引き継げます。

端末の管理設定によってはインストールできません。試用版と正式版は別アプリのため、お気に入りや履歴は引き継がれません。APKと署名証明書のSHA-256は[配布情報](#配布情報)に掲載しています。

## 使い方

- **ホーム** — 0.5〜5秒録音すると、まず録音全体で検索します。目立つ音があるときは「目立つ部分で探す」でその区間だけを比較できます。「録音全体に戻す」で元の結果に戻れます。検索に失敗した場合は、同じ録音を試聴・再検索・消去できます。
- **聴き比べ** — AとBを聴いてから「Bの正体を見る」で音の名前を確認できます。「Bだけシャッフル」でAを固定したまま、似ている上位8種類を一巡できます。ペアの入れ替えや前の組への復元もできます。
- **音の一覧** — 名前・分類・録音者・録音IDで収録音を探せます。「似た音を探す」で上位3種類の音と比較できます。「聴き比べ」と「音の一覧」はマイクの許可なしで使えます。

どの画面でも、YAMNetで抽出した音の特徴を比べ、コサイン類似度を100倍した値を小数第1位まで表示します。点数は、二つの音が同じ音源から出た確率を示すものではありません。

## プライバシーと収録音の出典

録音は端末のメモリ内で処理し、ファイルへの保存や外部への送信は行いません。録音を消す、録り直す、結果画面から別のタブに移るといった操作で破棄します。

探索履歴には「ホーム」と「音の一覧」で最後まで再生した収録音のIDが最大30件残ります。「聴き比べ」での再生は履歴に残りません。履歴の記録をオフにしたり、お気に入りを残したまま履歴を消去したりできます。

[プライバシーポリシー](PRIVACY.md#日本語) · [収録音の出典と利用条件](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.1.0/Nitaoto-Credits.html) · [技術資料](https://github.com/nha6ki/Nitaoto/blob/main/TECHNICAL.ja.md) · [方式の比較実験](https://github.com/nha6ki/Nitaoto/blob/main/EVALUATION.ja.md)

## 配布情報

| 項目 | Android版 1.1.0 |
| --- | --- |
| パッケージID | `io.github.nha6ki.nitaoto` |
| バージョンコード | `33` |
| 対応OS | Android 9（APIレベル28）以降 |

[APKのSHA-256](https://github.com/nha6ki/Nitaoto-Android/releases/download/v1.1.0/SHA256SUMS.txt)は配布ファイルの照合に、署名証明書のフィンガープリントは署名に使われた証明書の確認に使います。

**APKのSHA-256**

```text
475916eca1fa8b76224f4bac9bd5f6c1bbca06ca65021dacc2bc06452b85297f
```

**署名証明書のSHA-256**

```text
41810af204d83fe8d5ac742fe461d3e32f2f20f3c82976247dfa16350a5f39e7
```

不具合は [Nitaoto Issues](https://github.com/nha6ki/Nitaoto/issues) にお寄せください。投稿は公開されるため、録音や個人情報は含めないでください。
