# Hollow Shift (할로우 시프트)

ZZZ 스타일 어반 네온 액션 웹 게임 (Three.js + Web Audio API + 모듈 분리 구조 + `.glb` 3D 에셋).

- **GitHub Pages (현재 배포)**: https://winterboy7395-bot.github.io/hollow-shift/
- **Google Drive 폴더**: https://drive.google.com/drive/folders/1_Bsamm85IUMSxLBPe7WKDCQDxBGvL6l7
- **변경 이력 문서 (Google Docs)**: https://docs.google.com/document/d/14IG2Kn4ZWfVvUsXJHt32EenNxVyK6d5NBxp1ARiMS8o/edit?usp=drivesdk&ouid=109598061818001882934

## 최신 버전: v2.12 (2027-01-01 아침 디자인 업데이트)
- **최신 전체 패키지 (모듈 + `.glb` 14종)**: [`hollow-shift-v2.12-modular.zip`](https://drive.google.com/file/d/1HjO2XXk8an7uumPOat2Ijny-2n3MwAhD/view?usp=drivesdk) (`89,051` bytes)
- **주요 변경 사항 (`models.js`, `assets/models/`, `index.html`, `data.js`)**
  - 8인 휴머노이드 전원에게 네온 손목 커프(`cuffL`/`cuffR`)와 등판 사이버 팩(`backPack`)·발광 스트립(`packStrip`) 추가.
  - 적 유닛 실루엣 강화: 스커미셔 후면 발광 핀(`fin`), 보스 하단 보조 헤일로 링(`subHalo`).
  - `.glb` 에셋 14종 재생성 및 `assets/models/manifest.json`(`version: "2.12"`) 동기화.
  - 버전 표기: `BUILD_VERSION = '2.12'`, `index.html` 배지 `v2.11` → `v2.12`.
- **검증 결과**
  - `node --check` 구문 검사 통과 (`data.js`, `models.js`, `game.js`, `lobby.js` 4/4).
  - `.glb` 14종 헤더·버전·바이트 길이 및 `manifest.json` 일치 검증 통과.
  - `index.html` DOM ID `120`개, 중복 `0`개.

## 이전 버전: v2.11 (2026-12-31 저녁 로직 업데이트)
- [`hollow-shift-v2.11-modular.zip`](https://drive.google.com/file/d/1cSNPj8Y3dJLGl0PqpD2uX02mHoI4YCW-/view?usp=drivesdk) (`85,930` bytes)
- 역할별 태그 교체 시너지(`STUN` 에너지 `+12`, `SUPPORT`/`MEDIC` HP `+10` + `healTick()`), HUD/월드 UI DOM 캐싱, 5웨이브+ 무한 스케일링 완화, `blur` 키 끼임 방지.

## 이전 버전: v2.10 (2026-12-31 점심 인게임 UI 업데이트)
- [`hollow-shift-v2.10-modular.zip`](https://drive.google.com/file/d/1XfwfbzR6tJevkf2h49wyy4WwtqfcyM8r/view?usp=drivesdk) (`85,642` bytes)
- 대기/활성 스쿼드 카드 계층화, 데시벨 시안 레일, 보스 Daze 음각 테두리, 체인 어택 단축키 배지, 모바일 썸아크 인너 베벨/헤일로 링, `prefers-reduced-motion` 지원.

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

> **참고**: GitHub MCP 텍스트 푸시 제약으로 인해 바이너리 `.glb` 파일 및 대용량 분리 JS/CSS 번들은 위 Google Drive `hollow-shift-v2.12-modular.zip`에 보관되어 있으며, GitHub `main` 브랜치에는 `assets/models/manifest.json`과 `README.md`만 동기화됩니다. GitHub Pages를 v2.12로 반영하려면 ZIP 압축을 해제해 저장소 루트에 업로드·커밋해 주세요.

## 이전 버전 아카이브 (Google Drive)
- **v2.9 (아침 디자인 업데이트)**: [`hollow-shift-v2.9-modular.zip`](https://drive.google.com/file/d/1joNqneODFmM0CEVnBADKukEpsrXZB0t3/view?usp=drivesdk) (`85,230` bytes)
- **v2.8 (저녁 로직 업데이트)**: [`hollow-shift-v2.8-modular.zip`](https://drive.google.com/file/d/1VsDR4EH8pScwC0qLYoL5qMfEG3JiPjjs/view?usp=drivesdk) (`80,784` bytes)
- **v2.7 (점심 인게임 UI 업데이트)**: [`hollow-shift-v2.7-modular.zip`](https://drive.google.com/file/d/1zjTZBYmXwsCN61YXAYjVfhjsPvG9aXwT/view?usp=drivesdk) (`80,580` bytes)
