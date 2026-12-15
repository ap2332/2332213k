# Rainbow Bridge Ranch

[繁體中文（台灣）](README.zh-TW.md) · [简体中文（中国）](README.zh-CN.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Italiano](README.it.md) · [العربية](README.ar.md) · [Bahasa Indonesia](README.id.md) · [Tiếng Việt](README.vi.md) · [Türkçe](README.tr.md)

An incremental game for the js13kGames 2026 theme, “Unicorns and Rainbows.” Collect light drops, buy light-producing facilities, and restore the seven color bands in order. Each band increases manual collection and automatic production by 25%.

Download the [game ZIP](rainbow-bridge-ranch.zip) (4,884 bytes), extract it, and open `index.html` to play. The source code, visuals, and sounds are all in one HTML file. Progress saves automatically, and offline earnings are capped at two hours.

## Repackaging

The source needs no build step. Run `Compress-Archive -LiteralPath index.html -DestinationPath rainbow-bridge-ranch.zip -Force` in PowerShell. Make sure `index.html` is at the root of the ZIP and the archive is no larger than 13,312 bytes. See the [js13kGames 2026 rules](https://js13kgames.com/2026/rules).

The original project material is licensed under your choice of [MIT-0](LICENSE-mit-0.md) OR [0BSD](LICENSE-0bsd.md) OR [CC0-1.0](LICENSE-cc0.md).

These licensing options apply only to original material that https://github.com/ap2332 has the right to license. Third-party code, data, assets, and notices retain their existing terms.
