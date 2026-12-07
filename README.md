# ORBITAL: DEEP SPACE

브라우저에서 실행하는 Three.js 기반 3D 우주 탐사 게임 프로토타입입니다.

## 실행
- `index.html`을 더블클릭하는 대신 로컬 웹 서버로 실행하세요.
- VS Code의 Live Server를 사용하거나 `npx serve .` 실행 후 표시되는 주소를 여세요.
- 인터넷 연결이 필요합니다(Three.js와 폰트는 무료 CDN에서 로드).

## Netlify 배포
1. 압축을 푼 `ORBITAL-DEEP-SPACE` 폴더 안의 파일과 폴더를 그대로 Netlify에 배포합니다.
2. `index.html`이 배포 루트에 있어야 합니다.
3. `src/main.js`가 `src` 폴더 안에 있어야 합니다.
4. Netlify Publish directory는 `.` 입니다.

## 404 경로 문제
HTML은 `<script type="module" src="./src/main.js"></script>`로 불러옵니다.
`/src/main.js`를 사이트 루트에 별도로 만들거나 경로를 임의로 바꾸지 마세요.
배포 결과가 아래처럼 보여야 합니다.
- `/index.html`
- `/style.css`
- `/src/main.js`
- `/src/player.js` 등

## 조작
- WASD: 걷기 / 우주선 조종
- 마우스: 시점 조작(게임 화면 클릭 후)
- E: 상호작용 / 항법
- C: 카메라 전환 안내
- M: 항법 패널(우주 비행 중)
- 왼쪽 클릭: 전투 사격
- ESC: 일시정지

## 현재 구현 범위
격납고 3D 씬, 우주선 접근/탑승, 조종석 시스템 체크리스트, 카운트다운, 우주 비행, 행성 선택 및 표면 착륙, 표면 샘플 수집, 케플러 적 AI와 사격, 기본 전투 체력, localStorage 저장/불러오기 등 핵심 플레이 루프를 포함합니다.

이 버전은 전체 기획의 모든 세부 기능을 완성한 상용 게임이 아니라, Netlify 경로 오류 없이 실행 가능한 플레이 가능한 기반 버전입니다. 도킹, EVA, 기지 건설, 고급 미션/보스/모델/사운드는 후속 개발 대상으로 남아 있습니다.
