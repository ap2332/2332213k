# 무지개다리 목장

[English / All languages](README.md)

js13kGames 2026의 주제인 ‘유니콘과 무지개’를 바탕으로 한 증분 게임입니다. 빛방울을 모으고 빛을 생산하는 시설을 구입해 일곱 색 띠를 순서대로 복원하세요. 띠 하나를 복원할 때마다 수동 수집량과 자동 생산량이 25% 증가합니다.

[게임 ZIP](rainbow-bridge-ranch.zip)(4,884바이트)을 내려받아 압축을 풀고 `index.html`를 열면 플레이할 수 있습니다. 소스 코드, 그래픽, 효과음은 모두 하나의 HTML 파일에 있습니다. 진행 상황은 자동으로 저장되며 오프라인 보상은 최대 두 시간분입니다.

## 다시 패키징

소스는 빌드할 필요가 없습니다. PowerShell에서 `Compress-Archive -LiteralPath index.html -DestinationPath rainbow-bridge-ranch.zip -Force`를 실행하세요. `index.html`가 ZIP의 루트에 있고 전체 크기가 13,312바이트를 넘지 않는지 확인하세요. [js13kGames 2026 규칙](https://js13kgames.com/2026/rules)을 참고하세요.

프로젝트의 자체 제작 부분에는 [MIT-0](LICENSE-mit-0.md) OR [0BSD](LICENSE-0bsd.md) OR [CC0-1.0](LICENSE-cc0.md) 중 하나를 선택해 적용할 수 있습니다.
