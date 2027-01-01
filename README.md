# Hollow Shift (할로우 시프트)

ZZZ 스타일 어반 네온 액션 웹 게임 (Three.js + Web Audio API + 모듈 분리 구조 + `.glb` 3D 에셋).

- **GitHub Pages (현재 배포)**: https://winterboy7395-bot.github.io/hollow-shift/
- **Google Drive 폴더**: https://drive.google.com/drive/folders/1_Bsamm85IUMSxLBPe7WKDCQDxBGvL6l7
- **변경 이력 문서 (Google Docs)**: https://docs.google.com/document/d/14IG2Kn4ZWfVvUsXJHt32EenNxVyK6d5NBxp1ARiMS8o/edit?usp=drivesdk&ouid=109598061818001882934

## 최신 버전: v2.15 (2027-01-02 아침 디자인 업데이트)
- **최신 전체 패키지 (모듈 + `.glb` 14종)**: [`hollow-shift-v2.15-modular.zip`](https://drive.google.com/file/d/1-P8jy7SK855uEBF1yIiyqZcC2FrQC4kI/view?usp=drivesdk) (`92,788` bytes)
- **주요 변경 사항 (`models.js`, `assets/models/`, `index.html`, `data.js`)**
  - 8인 휴머노이드 전원에게 네온 발목 스트랩(`strapL`/`strapR`) 및 가슴 코어 엠블럼(`coreBadge`) 추가.
  - 적 유닛 발광 포인트 강화: 터렛 상단 바이저 바(`visorBar`), 엘리트 전면 코어 리액터(`reactor`).
  - `.glb` 에셋 14종 재생성 및 `assets/models/manifest.json`(`version: "2.15"`) 동기화.
  - 버전 표기: `BUILD_VERSION = '2.15'`, `index.html` 배지 `v2.14` → `v2.15`.
- **검증 결과**
  - `node --check` 구문 검사 통과 (`data.js`, `models.js`, `game.js`, `lobby.js` 4/4).
  - `.glb` 14종 헤더·버전·바이트 길이 및 `manifest.json` 일치 검증 통과.
  - `index.html` DOM ID `120`개, 중복 `0`개.

## 이전 버전: v2.14 (2027-01-01 저녁 로직 업데이트)
- [`hollow-shift-v2.14-modular.zip`](https://drive.google.com/file/d/1M5DZaM6MrKYIDvETSpAIA2xRyZPfngib/view?usp=drivesdk) (`89,539` bytes)
- 체인 어택 전용 효과음(`AudioFX.chainTrigger()`) 및 에너지 `+12` 페이백, 궁극기 대기 스쿼드 에너지 `+10` 충전, 1~2웨이브 무적 시간 완화(`0.72s`).

## 이전 버전: v2.13 (2027-01-01 점심 인게임 UI 업데이트)
- [`hollow-shift-v2.13-modular.zip`](https://drive.google.com/file/d/1k8cf1qjL9C_RbtEsnFZWVoj0K_G8GIOL/view?usp=drivesdk) (`89,429` bytes)
- 데스크톱 키캡 힌트, 활성 아바타 글로우 링, 보스명·등급 이중 글로우, 모바일 썸아크 컬러 헤일로 및 가로 모드(`max-height: 520px`) 최적화.

## 모듈 파일 및 `.glb` 구조
```
index.html
styles.css
data.js
models.js
game.js
lobby.js
assets/models/
├── manifest.json
├── characters/  (vex, brig, sora, kai, luna, hana, rex, mina .glb)
├── enemies/     (skirmisher, turret, elite, boss .glb)
├── props/       (rooftop_props.glb)
└── weapons/     (weapons_pack.glb)
```

> **참고**: GitHub MCP 텍스트 푸시 제약으로 인해 바이너리 `.glb` 파일 및 대용량 분리 JS/CSS 번들은 위 Google Drive `hollow-shift-v2.15-modular.zip`에 보관되어 있으며, GitHub `main` 브랜치에는 `assets/models/manifest.json`과 `README.md`만 동기화됩니다. GitHub Pages를 v2.15로 반영하려면 ZIP 압축을 해제해 저장소 루트에 업로드·커밋해 주세요.

## 이전 버전 아카이브 (Google Drive)
- **v2.12 (아침 디자인 업데이트)**: [`hollow-shift-v2.12-modular.zip`](https://drive.google.com/file/d/1HjO2XXk8an7uumPOat2Ijny-2n3MwAhD/view?usp=drivesdk) (`89,051` bytes)
- **v2.11 (저녁 로직 업데이트)**: [`hollow-shift-v2.11-modular.zip`](https://drive.google.com/file/d/1cSNPj8Y3dJLGl0PqpD2uX02mHoI4YCW-/view?usp=drivesdk) (`85,930` bytes)
- **v2.10 (점심 인게임 UI 업데이트)**: [`hollow-shift-v2.10-modular.zip`](https://drive.google.com/file/d/1XfwfbzR6tJevkf2h49wyy4WwtqfcyM8r/view?usp=drivesdk) (`85,642` bytes)
