# Rancho del Puente Arcoíris

[English / All languages](README.md)

Un juego incremental inspirado en «Unicornios y arcoíris», el tema de js13kGames 2026. Recoge gotas de luz, compra instalaciones que produzcan luz y restaura en orden las siete franjas de color. Cada franja aumenta un 25 % la recolección manual y la producción automática.

Descarga el [ZIP del juego](rainbow-bridge-ranch.zip) (4 884 bytes), descomprímelo y abre `index.html` para jugar. El código fuente, los gráficos y el sonido están en un solo archivo HTML. La partida se guarda automáticamente y las ganancias sin conexión se limitan a dos horas.

## Volver a empaquetar

No es necesario compilar el código fuente. Ejecuta `Compress-Archive -LiteralPath index.html -DestinationPath rainbow-bridge-ranch.zip -Force` en PowerShell. Comprueba que `index.html` esté en la raíz del ZIP y que el archivo no supere los 13 312 bytes. Consulta las [reglas de js13kGames 2026](https://js13kgames.com/2026/rules).

El material original del proyecto se ofrece bajo [MIT-0](LICENSE-mit-0.md) OR [0BSD](LICENSE-0bsd.md) OR [CC0-1.0](LICENSE-cc0.md), a tu elección.
