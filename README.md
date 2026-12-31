# Hollow Shift (할로우 시프트)

ZZZ 스타일 어반 네온 액션 웹 게임 (Three.js + Web Audio API + 모듈 분리 구조 + `.glb` 3D 에셋).

- **GitHub Pages (현재 배포)**: https://winterboy7395-bot.github.io/hollow-shift/
- **Google Drive 폴더**: https://drive.google.com/drive/folders/1_Bsamm85IUMSxLBPe7WKDCQDxBGvL6l7
- **변경 이력 문서 (Google Docs)**: https://docs.google.com/document/d/14IG2Kn4ZWfVvUsXJHt32EenNxVyK6d5NBxp1ARiMS8o/edit?usp=drivesdk&ouid=109598061818001882934

## 최신 버전: v2.11 (2026-12-31 저녁 로직 업데이트)
- **최신 전체 패키지 (모듈 + `.glb` 14종)**: [`hollow-shift-v2.11-modular.zip`](https://drive.google.com/file/d/1cSNPj8Y3dJLGl0PqpD2uX02mHoI4YCW-/view?usp=drivesdk) (`85,930` bytes)
- **주요 변경 사항 (`data.js`, `game.js`, `index.html`)**
  - **역할별 태그 교체 시너지**: `STUN` 교체 시 에너지 `+12`, `SUPPORT`/`MEDIC` 교체 시 HP `+10` 및 전용 효과음 `AudioFX.healTick()` 추가.
  - **DOM 참조 캐싱 최적화**: `renderSquadHUD()`·`createEnemyBar()` 시점에 게이지 노드를 캐시해 매 프레임 `querySelector` 오버헤드 제거.
  - **무한 웨이브 밸런싱 & 키 끼임 방지**: 5웨이브 이상 스케일링 완화(`1.66 + (wave - 4) * 0.16`), `window` `blur` 시 `keys.clear()` 처리.
  - 버전 표기: `BUILD_VERSION = '2.11'`, `index.html` 배지 `v2.10` → `v2.11`.
- **검증 결과**
  - `node --check` 구문 검사 통과 (`data.js`, `models.js`, `game.js`, `lobby.js` 4/4).
  - `index.html` DOM ID `120`개, 중복 `0`개.

## 이전 버전: v2.10 (2026-12-31 점심 인게임 UI 업데이트)
- [`hollow-shift-v2.10-modular.zip`](https://drive.google.com/file/d/1XfwfbzR6tJevkf2h49wyy4WwtqfcyM8r/view?usp=drivesdk) (`85,642` bytes)
- 대기/활성 스쿼드 카드 계층화, 데시벨 시안 레일, 보스 Daze 음각 테두리, 체인 어택 단축키 배지, 모바일 썸아크 인너 베벨/헤일로 링, `prefers-reduced-motion` 지원.

## 이전 버전: v2.9 (2026-12-31 아침 디자인 업데이트)
- [`hollow-shift-v2.9-modular.zip`](https://drive.google.com/file/d/1joNqneODFmM0CEVnBADKukEpsrXZB0t3/view?usp=drivesdk) (`85,230` bytes)
- 8인 휴머노이드 전원에게 무릎 보호대(`kneeL`/`kneeR`), 어깨 택티컬 패드(`padL`/`padR`), 네온 초커(`choker`) 추가 및 `.glb` 14종 / `manifest.json`(`version: "2.9"`) 재생성.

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

> **참고**: 현재 GitHub `main` 브랜치에는 분리 JS/CSS 및 바이너리 `.glb` 에셋이 아직 업로드되어 있지 않으므로, 라이브 GitHub Pages(`v1.2`)가 깨지지 않도록 `README.md`만 동기화했습니다. GitHub Pages를 v2.11로 반영하려면 `hollow-shift-v2.11-modular.zip` 압축을 해제해 저장소 루트에 업로드·커밋해 주세요.

## 이전 버전 아카이브 (Google Drive)
- **v2.8 (저녁 로직 업데이트)**: [`hollow-shift-v2.8-modular.zip`](https://drive.google.com/file/d/1VsDR4EH8pScwC0qLYoL5qMfEG3JiPjjs/view?usp=drivesdk) (`80,784` bytes)
- **v2.7 (점심 인게임 UI 업데이트)**: [`hollow-shift-v2.7-modular.zip`](https://drive.google.com/file/d/1zjTZBYmXwsCN61YXAYjVfhjsPvG9aXwT/view?usp=drivesdk) (`80,580` bytes)
- **v2.6 (아침 디자인 업데이트)**: [`hollow-shift-v2.6-modular.zip`](https://drive.google.com/file/d/1puSVtCf-736EnUk3TFek5BR9nAcsizcJ/view?usp=drivesdk) (`79,524` bytes)
