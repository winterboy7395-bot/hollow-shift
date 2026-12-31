# Hollow Shift (할로우 시프트)

ZZZ 스타일 어반 네온 액션 웹 게임 (Three.js + Web Audio API + 모듈 분리 구조 + `.glb` 3D 에셋).

- **GitHub Pages (현재 배포)**: https://winterboy7395-bot.github.io/hollow-shift/
- **Google Drive 폴더**: https://drive.google.com/drive/folders/1_Bsamm85IUMSxLBPe7WKDCQDxBGvL6l7
- **변경 이력 문서 (Google Docs)**: https://docs.google.com/document/d/14IG2Kn4ZWfVvUsXJHt32EenNxVyK6d5NBxp1ARiMS8o/edit?usp=drivesdk&ouid=109598061818001882934

## 최신 버전: v2.10 (2026-12-31 점심 인게임 UI 업데이트)
- **최신 전체 패키지 (모듈 + `.glb` 14종)**: [`hollow-shift-v2.10-modular.zip`](https://drive.google.com/file/d/1XfwfbzR6tJevkf2h49wyy4WwtqfcyM8r/view?usp=drivesdk) (`85,642` bytes)
- **주요 변경 사항 (`index.html`, `styles.css`)**
  - 대기 스쿼드 카드 `scale(0.97)` 계층화, 활성 카드 하단 컬러 하이라이트 라인, 충전 중 데시벨 시안 좌측 레일, 보스 Daze 음각 테두리 추가.
  - 체인 어택 타이틀 네온 언더라인 및 `.chain-card-key` 알약형 단축키 배지 강화.
  - 모바일 썸아크 버튼 인너 베벨, 프레스 피드백(`scale(0.89)`), `#btn-t-atk` 시안 아우터 헤일로 링 추가.
  - `prefers-reduced-motion: reduce` 접근성 대응 추가 및 버전 배지 `v2.9` → `v2.10`.
- **검증 결과**
  - `node --check` 구문 검사 통과 (`data.js`, `models.js`, `game.js`, `lobby.js` 4/4).
  - `index.html` DOM ID `120`개, 중복 `0`개.

## 이전 버전: v2.9 (2026-12-31 아침 디자인 업데이트)
- [`hollow-shift-v2.9-modular.zip`](https://drive.google.com/file/d/1joNqneODFmM0CEVnBADKukEpsrXZB0t3/view?usp=drivesdk) (`85,230` bytes)
- 8인 휴머노이드 전원에게 무릎 보호대(`kneeL`/`kneeR`), 어깨 택티컬 패드(`padL`/`padR`), 네온 초커(`choker`) 추가 및 `.glb` 14종 / `manifest.json`(`version: "2.9"`) 재생성.

## 이전 버전: v2.8 (2026-12-30 저녁 로직 업데이트)
- [`hollow-shift-v2.8-modular.zip`](https://drive.google.com/file/d/1VsDR4EH8pScwC0qLYoL5qMfEG3JiPjjs/view?usp=drivesdk) (`80,784` bytes)
- `atkMult` 배율 누락 수정, 원거리 반격 텔레포트 방지(`!def.isRanged`), `AudioFX.dodgeCounter()`, 공유 잔상 지오메트리(`_afterimageGeos`), `clearEnemiesAndFx()` GPU 리소스 해제, 모집 연타 방지(`_isRecruiting`).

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

> **참고**: 현재 GitHub `main` 브랜치에는 분리 JS/CSS 및 바이너리 `.glb` 에셋이 아직 업로드되어 있지 않으므로, 라이브 GitHub Pages(`v1.2`)가 깨지지 않도록 `README.md`만 동기화했습니다. GitHub Pages를 v2.10으로 반영하려면 `hollow-shift-v2.10-modular.zip` 압축을 해제해 저장소 루트에 업로드·커밋해 주세요.

## 이전 버전 아카이브 (Google Drive)
- **v2.7 (점심 인게임 UI 업데이트)**: [`hollow-shift-v2.7-modular.zip`](https://drive.google.com/file/d/1zjTZBYmXwsCN61YXAYjVfhjsPvG9aXwT/view?usp=drivesdk) (`80,580` bytes)
- **v2.6 (아침 디자인 업데이트)**: [`hollow-shift-v2.6-modular.zip`](https://drive.google.com/file/d/1puSVtCf-736EnUk3TFek5BR9nAcsizcJ/view?usp=drivesdk) (`79,524` bytes)
- **v2.5 (저녁 로직 업데이트)**: [`hollow-shift-v2.5-modular.zip`](https://drive.google.com/file/d/1iFe4SrBsrHZ2TMJDq-VnCB47YHbSE3WP/view?usp=drivesdk) (`76,206` bytes)
