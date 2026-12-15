# 虹橋牧場

[English / All languages](README.md)

一款以 js13kGames 2026「獨角獸與彩虹」為題的增量遊戲。收集光滴、購買產光設施，依序修復七道色帶。每道色帶讓採集與自動產量增加 25%。

下載 [遊戲 ZIP](rainbow-bridge-ranch.zip)（4,884 bytes），解壓縮後開啟 `index.html` 即可遊玩。原始碼、畫面和音效都在同一個 HTML 檔。遊戲自動儲存，離線收益上限為兩小時。

## 重新打包

原始碼毋需建置。在 PowerShell 執行 `Compress-Archive -LiteralPath index.html -DestinationPath rainbow-bridge-ranch.zip -Force`。確認 ZIP 根目錄有 `index.html`，且總大小不超過 13,312 bytes。參考 [js13kGames 2026 規則](https://js13kgames.com/2026/rules)。

本專案的原創內容採三種授權，可擇一使用：[MIT-0](LICENSE-mit-0.md) OR [0BSD](LICENSE-0bsd.md) OR [CC0-1.0](LICENSE-cc0.md)。
