# 虹の橋牧場

[English / All languages](README.md)

js13kGames 2026 のテーマ「ユニコーンと虹」を題材にしたインクリメンタルゲーム。光のしずくを集め、光を生み出す設備を購入し、七つの色の帯を順番に修復します。帯を一つ修復するたびに、手動採集量と自動生産量が 25% 増えます。

[ゲームの ZIP](rainbow-bridge-ranch.zip)（4,884 バイト）をダウンロードして展開し、`index.html` を開くと遊べます。ソースコード、グラフィック、効果音はすべて一つの HTML ファイルに収録されています。進行状況は自動保存され、オフライン報酬は最大 2 時間分です。

## 再パッケージ化

ソースのビルドは不要です。PowerShell で `Compress-Archive -LiteralPath index.html -DestinationPath rainbow-bridge-ranch.zip -Force` を実行します。`index.html` が ZIP のルートにあり、全体で 13,312 バイト以下であることを確認してください。[js13kGames 2026 のルール](https://js13kgames.com/2026/rules)を参照してください。

このプロジェクトのオリジナル部分は、[MIT-0](LICENSE-mit-0.md) OR [0BSD](LICENSE-0bsd.md) OR [CC0-1.0](LICENSE-cc0.md) のいずれかを選んで利用できます。
