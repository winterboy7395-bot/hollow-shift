# Hollow Shift (할로우 시프트)

ZZZ 스타일 어반 네온 액션 웹 게임 (Three.js + Web Audio API + 모듈 분리 구조 + `.glb` 3D 에셋).

- **GitHub Pages (현재 배포)**: https://winterboy7395-bot.github.io/hollow-shift/
- **Google Drive 폴더**: https://drive.google.com/drive/folders/1_Bsamm85IUMSxLBPe7WKDCQDxBGvL6l7
- **변경 이력 문서 (Google Docs)**: https://docs.google.com/document/d/14IG2Kn4ZWfVvUsXJHt32EenNxVyK6d5NBxp1ARiMS8o/edit?usp=drivesdk&ouid=109598061818001882934

## 최신 버전: v2.13 (2027-01-01 점심 인게임 UI 업데이트)
- **최신 전체 패키지 (모듈 + `.glb` 14종)**: [`hollow-shift-v2.13-modular.zip`](https://drive.google.com/file/d/1k8cf1qjL9C_RbtEsnFZWVoj0K_G8GIOL/view?usp=drivesdk) (`89,429` bytes)
- **주요 변경 사항 (`index.html`, `styles.css`, `data.js`)**
  - 데스크톱 하단 조작 힌트(`.hint-chip b`) 키캡 스타일링 및 활성 스쿼드 아바타 컬러 글로우 링 추가.
  - `#boss-name` 붉은 네온 그림자, 웨이브 클리어 `.grade-letter` 이중 글로우(골드+시안) 적용.
  - 모바일 `DODGE`·`EX`·`ULT` 색상별 외곽 헤일로 추가 및 가로 모드 스마트폰(`max-height: 520px`) 컴팩트 HUD 레이아웃 최적화.
  - 버전 표기: `BUILD_VERSION = '2.13'`, `index.html` 배지 `v2.12` → `v2.13`.
- **검증 결과**
  - `node --check` 구문 검사 통과 (`data.js`, `models.js`, `game.js`, `lobby.js` 4/4).
  - `index.html` DOM ID `120`개, 중복 `0`개.

## 이전 버전: v2.12 (2027-01-01 아침 디자인 업데이트)
- [`hollow-shift-v2.12-modular.zip`](https://drive.google.com/file/d/1HjO2XXk8an7uumPOat2Ijny-2n3MwAhD/view?usp=drivesdk) (`89,051` bytes)
- 8인 휴머노이드 손목 커프(`cuffL`/`cuffR`)·등판 사이버 팩(`backPack`), 스커미셔 `fin`·보스 `subHalo`, `.glb` 14종 및 `manifest.json`(`version: "2.12"`) 재생성.

## 이전 버전: v2.11 (2026-12-31 저녁 로직 업데이트)
- [`hollow-shift-v2.11-modular.zip`](https://drive.google.com/file/d/1cSNPj8Y3dJLGl0PqpD2uX02mHoI4YCW-/view?usp=drivesdk) (`85,930` bytes)
- 역할별 태그 교체 시너지(`STUN` 에너지 `+12`, `SUPPORT`/`MEDIC` HP `+10` + `healTick()`), HUD/월드 UI DOM 캐싱, 5웨이브+ 무한 스케일링 완화, `blur` 키 끼임 방지.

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

> **참고**: 현재 GitHub `main` 브랜치에는 분리 JS/CSS 및 바이너리 `.glb` 에셋이 아직 업로드되어 있지 않으므로, 라이브 GitHub Pages(`v1.2`)가 깨지지 않도록 `README.md`만 동기화했습니다. GitHub Pages를 v2.13으로 반영하려면 `hollow-shift-v2.13-modular.zip` 압축을 해제해 저장소 루트에 업로드·커밋해 주세요.

## 이전 버전 아카이브 (Google Drive)
- **v2.10 (점심 인게임 UI 업데이트)**: [`hollow-shift-v2.10-modular.zip`](https://drive.google.com/file/d/1XfwfbzR6tJevkf2h49wyy4WwtqfcyM8r/view?usp=drivesdk) (`85,642` bytes)
- **v2.9 (아침 디자인 업데이트)**: [`hollow-shift-v2.9-modular.zip`](https://drive.google.com/file/d/1joNqneODFmM0CEVnBADKukEpsrXZB0t3/view?usp=drivesdk) (`85,230` bytes)
- **v2.8 (저녁 로직 업데이트)**: [`hollow-shift-v2.8-modular.zip`](https://drive.google.com/file/d/1VsDR4EH8pScwC0qLYoL5qMfEG3JiPjjs/view?usp=drivesdk) (`80,784` bytes)
