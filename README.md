# Hollow Shift (할로우 시프트)

ZZZ 스타일 어반 네온 액션 웹 게임 (Three.js + Web Audio API + 모듈 분리 구조 + `.glb` 3D 에셋).

- **GitHub Pages (현재 배포)**: https://winterboy7395-bot.github.io/hollow-shift/
- **Google Drive 폴더**: https://drive.google.com/drive/folders/1_Bsamm85IUMSxLBPe7WKDCQDxBGvL6l7
- **변경 이력 문서 (Google Docs)**: https://docs.google.com/document/d/14IG2Kn4ZWfVvUsXJHt32EenNxVyK6d5NBxp1ARiMS8o/edit?usp=drivesdk&ouid=109598061818001882934

## 최신 버전: v2.9 (2026-12-31 아침 디자인 업데이트)
- **최신 전체 패키지 (모듈 + `.glb` 14종)**: [`hollow-shift-v2.9-modular.zip`](https://drive.google.com/file/d/1joNqneODFmM0CEVnBADKukEpsrXZB0t3/view?usp=drivesdk) (`85,230` bytes)
- **주요 변경 사항 (`models.js`, `assets/models/`, `index.html`)**
  - 8인 휴머노이드 에이전트 전원에게 무릎 보호대(`kneeL`/`kneeR`), 어깨 택티컬 패드(`padL`/`padR`), 네온 초커(`choker`) 추가 및 머리카락 광택(`roughness: 0.42`, `metalness: 0.16`) 개선.
  - 어반 루프탑 야간 배경/안개 톤(`0x080b18`, 밀도 `0.0145`)과 바닥 반사감(`roughness: 0.46`, `metalness: 0.42`) 조정.
  - `.glb` 에셋 14종 재생성 및 `assets/models/manifest.json`(`version: "2.9"`) 동기화.
  - `index.html`: 버전 라벨 `v2.8` → `v2.9`.
- **검증 결과**
  - `node --check` 구문 검사 통과 (`data.js`, `models.js`, `game.js`, `lobby.js` 4/4).
  - `.glb` 14종 헤더·버전·바이트 길이 및 `manifest.json` 일치 검증 통과.
  - `index.html` DOM ID `120`개, 중복 `0`개.

## 이전 버전: v2.8 (2026-12-30 저녁 로직 업데이트)
- [`hollow-shift-v2.8-modular.zip`](https://drive.google.com/file/d/1VsDR4EH8pScwC0qLYoL5qMfEG3JiPjjs/view?usp=drivesdk) (`80,784` bytes)
- `atkMult` 배율 누락 수정(`doAttack`/`doUltimate`/`switchAgent`), 원거리 반격 텔레포트 방지(`!def.isRanged`), `AudioFX.dodgeCounter()`, 공유 잔상 지오메트리(`_afterimageGeos`), `clearEnemiesAndFx()` GPU 리소스 해제, 모집 연타 방지(`_isRecruiting`).

## 이전 버전: v2.7 (2026-12-30 점심 인게임 UI 업데이트)
- [`hollow-shift-v2.7-modular.zip`](https://drive.google.com/file/d/1zjTZBYmXwsCN61YXAYjVfhjsPvG9aXwT/view?usp=drivesdk) (`80,580` bytes)
- `tabular-nums`, 25% 게이지 세그먼트 눈금, 보스/웨이브 대비, `#status-banner` 사선 다크 리본, 모바일 `480px` 이하 반응형 스케일 최적화.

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

> **참고**: GitHub MCP 텍스트 푸시 제약으로 인해 바이너리 `.glb` 파일 및 대용량 분리 JS/CSS 번들은 위 Google Drive `hollow-shift-v2.9-modular.zip`에 보관되어 있으며, GitHub `main` 브랜치에는 `assets/models/manifest.json`과 `README.md`만 동기화됩니다. GitHub Pages를 v2.9로 반영하려면 ZIP 압축을 해제해 저장소 루트에 업로드·커밋해 주세요.

## 이전 버전 아카이브 (Google Drive)
- **v2.6 (아침 디자인 업데이트)**: [`hollow-shift-v2.6-modular.zip`](https://drive.google.com/file/d/1puSVtCf-736EnUk3TFek5BR9nAcsizcJ/view?usp=drivesdk) (`79,524` bytes)
- **v2.5 (저녁 로직 업데이트)**: [`hollow-shift-v2.5-modular.zip`](https://drive.google.com/file/d/1iFe4SrBsrHZ2TMJDq-VnCB47YHbSE3WP/view?usp=drivesdk) (`76,206` bytes)
- **v2.4 (점심 인게임 UI 업데이트)**: [`hollow-shift-v2.4-modular.zip`](https://drive.google.com/file/d/1y-RhaGW2knF4KgVozEPt5_hVejkymuNf/view?usp=drivesdk) (`75,928` bytes)
- **v2.3 (모듈 분리 및 `.glb` 14종 구축)**: [`hollow-shift-v2.3-modular.zip`](https://drive.google.com/file/d/1fNypZw-lURqgo2HnM34d4K6lGbckNN5s/view?usp=drivesdk) (`75,437` bytes)
