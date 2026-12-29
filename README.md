# ナマズさんのキャットフィッシュ麻雀

悪い牌を切ろうとすると、オオナマズに止められる麻雀アプリです。Windows用、無料です。

- くわしい紹介と遊び方：https://vt-namazusan.com/tech/windows/catfish-mahjong/
- ダウンロード：[Releases](../../releases/latest)

## どんなアプリ？

CPU3人を相手に四人打ちの東風戦を打つ、ひとり用の麻雀アプリです。

- 悪い手を選ぶと、牌が河に出る前に「それは悪手です！」と止めてくれる
- 守ったほうがよさそうな場面で「ここでオリ！」と教えてくれる
- 終わった局を、いっしょに見直せる
- 間違えた場面が「何切る？」の宿題になって返ってくる

対局、警告、オリの表示、見直し、宿題は、インターネットにつながなくても使えます。AIに理由を聞くときだけ、OpenAIのAPIキーが必要です（使ったぶんの料金がかかります）。

## 遊び方

1. [Releases](../../releases/latest) から `catfish-mahjong-2.0.0-win64.zip` をダウンロードします。
2. zipを右クリックして「すべて展開」を選びます。
3. 出てきたフォルダの「ナマズさんのキャットフィッシュ麻雀.exe」を開きます。

Windows 11（64ビット）で動作を確認しています。画面の表示に Microsoft Edge WebView2 を使います（ふつうはWindowsに入っています）。電子署名を付けていないため、はじめて開くときに「WindowsによってPCが保護されました」と出ることがあります。

## ソースコード

ソース一式は、[Releases](../../releases/latest) の `catfish-mahjong-2.0.0-source.zip` に入っています。作り直す手順は、その中の `README.md` にあります。GitHubが自動で付ける「Source code」のzipには、この説明文とライセンスしか入っていません。

## ライセンス・作者表記

ナマズさんのキャットフィッシュ麻雀 © 2026 ナマズさん

自作部分は [GNU AGPL v3](LICENSE) またはそれ以降の版（AGPL-3.0-or-later）で公開しています。無保証です。

- [Mortal](https://github.com/Equim-chan/Mortal) © 2021–2022 Equim（AGPL-3.0-or-later）
- 四人用モデル：Yuchen1457/mortal-582500（AGPL-3.0）。ONNX形式に変換して使っています
- [電脳麻将](https://github.com/kobalab)

外部の素材・ライブラリには、それぞれの条件が適用されます。表記と条文の一覧は、配布zipの `licenses.txt` と、アプリの「設定」の「素材・ライブラリの表記」にあります。
