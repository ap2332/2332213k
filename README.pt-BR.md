# Rancho da Ponte Arco-Íris

[English / All languages](README.md)

Um jogo incremental inspirado em “Unicórnios e Arco-Íris”, tema da js13kGames 2026. Colete gotas de luz, compre instalações que produzam luz e restaure as sete faixas de cores na ordem. Cada faixa aumenta em 25% a coleta manual e a produção automática.

Baixe o [ZIP do jogo](rainbow-bridge-ranch.zip) (4.884 bytes), extraia o conteúdo e abra `index.html` para jogar. O código-fonte, os gráficos e os sons ficam em um único arquivo HTML. O progresso é salvo automaticamente e os ganhos offline se limitam a duas horas.

## Reempacotamento

O código-fonte não precisa ser compilado. Execute `Compress-Archive -LiteralPath index.html -DestinationPath rainbow-bridge-ranch.zip -Force` no PowerShell. Confirme que `index.html` está na raiz do ZIP e que o arquivo não excede 13.312 bytes. Consulte as [regras da js13kGames 2026](https://js13kgames.com/2026/rules).

O material original do projeto está disponível sob [MIT-0](LICENSE-mit-0.md) OR [0BSD](LICENSE-0bsd.md) OR [CC0-1.0](LICENSE-cc0.md), à sua escolha.
