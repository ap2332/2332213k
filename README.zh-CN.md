# 虹桥牧场

[English / All languages](README.md)

一款以 js13kGames 2026“独角兽与彩虹”为主题的放置增量游戏。收集光滴、购买产光设施，依次修复七道色带。每道色带使手动采集和自动产量增加 25%。

下载 [游戏 ZIP](rainbow-bridge-ranch.zip)（4,884 字节），解压后打开 `index.html` 即可游玩。源代码、画面和音效均在同一个 HTML 文件中。游戏自动保存，离线收益上限为两小时。

## 重新打包

源代码无需构建。在 PowerShell 中运行 `Compress-Archive -LiteralPath index.html -DestinationPath rainbow-bridge-ranch.zip -Force`。确保 `index.html` 位于 ZIP 根目录，且压缩包总大小不超过 13,312 字节。参阅 [js13kGames 2026 规则](https://js13kgames.com/2026/rules)。

本项目的原创内容提供三种许可，你可以任选其一：[MIT-0](LICENSE-mit-0.md) OR [0BSD](LICENSE-0bsd.md) OR [CC0-1.0](LICENSE-cc0.md)。
