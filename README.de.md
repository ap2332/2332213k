# Regenbogenbrücken-Ranch

[English / All languages](README.md)

Ein Inkrementalspiel zum js13kGames-2026-Thema „Einhörner und Regenbögen“. Sammle Lichttropfen, kaufe lichtproduzierende Anlagen und stelle die sieben Farbbänder der Reihe nach wieder her. Jedes Band erhöht die manuelle Sammlung und die automatische Produktion um 25 %.

Lade das [Spiel als ZIP](rainbow-bridge-ranch.zip) (4.884 Byte) herunter, entpacke es und öffne `index.html`, um zu spielen. Quellcode, Grafik und Ton stecken in einer einzigen HTML-Datei. Der Spielstand wird automatisch gespeichert; Offline-Erträge sind auf zwei Stunden begrenzt.

## Neu packen

Der Quellcode benötigt keinen Build-Schritt. Führe in PowerShell `Compress-Archive -LiteralPath index.html -DestinationPath rainbow-bridge-ranch.zip -Force` aus. Achte darauf, dass `index.html` im Stammverzeichnis der ZIP-Datei liegt und das Archiv höchstens 13.312 Byte groß ist. Siehe die [Regeln von js13kGames 2026](https://js13kgames.com/2026/rules).

Die eigenen Projektinhalte stehen wahlweise unter [MIT-0](LICENSE-mit-0.md) OR [0BSD](LICENSE-0bsd.md) OR [CC0-1.0](LICENSE-cc0.md).
