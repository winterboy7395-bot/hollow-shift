# Hollow Shift (할로우 시프트)

ZZZ 스타일 어반 네온 액션 웹 게임 (Three.js + Web Audio API + 모듈 분리 구조 + `.glb` 3D 에셋).

- **GitHub Pages (현재 배포)**: https://winterboy7395-bot.github.io/hollow-shift/
- **Google Drive 폴더**: https://drive.google.com/drive/folders/1_Bsamm85IUMSxLBPe7WKDCQDxBGvL6l7
- **변경 이력 문서 (Google Docs)**: https://docs.google.com/document/d/14IG2Kn4ZWfVvUsXJHt32EenNxVyK6d5NBxp1ARiMS8o/edit?usp=drivesdk&ouid=109598061818001882934

## 최신 버전: v2.6 (2026-12-30 아침 디자인 업데이트)
- **최신 전체 패키지 (모듈 + `.glb` 14종)**: [`hollow-shift-v2.6-modular.zip`](https://drive.google.com/file/d/1puSVtCf-736EnUk3TFek5BR9nAcsizcJ/view?usp=drivesdk) (`79,524` bytes)
- **주요 변경 사항**
  - `models.js`: `createAnimeFaceTexture(def)` 해상도를 `128×128` → **`256×256`**으로 상향. 앞머리 아래 이마 그림자 그라데이션, 홍채 방사/선형 그라데이션, 듀얼 캐치라이트, 볼드 속눈썹, 표정별 눈썹 각도, 코 디테일 및 에이전트별 입매(vex·kai 씨익, luna 차분함, sora·hana·mina·brig·rex 미소) 개선.
  - `models.js` & `assets/models/characters/*.glb`: 8인 휴머노이드 에이전트 전원에 네온 사이버 이어피스(`earL`/`earR`, `x = ±0.305`)와 허리 벨트 버클(`buckle`) 디테일 추가.
  - `.glb` 에셋 14종 재생성 및 `assets/models/manifest.json` (`version: "2.6"`) 동기화.
  - `index.html`: 버전 라벨 `v2.5` → `v2.6`.
- **검증 결과**
  - `node --check` 구문 검사 통과 (`data.js`, `models.js`, `game.js`, `lobby.js` 4/4).
  - `.glb` 14종 헤더/버전/바이트 길이 검증 통과.
  - `index.html` DOM ID `120`개, 중복 `0`개.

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

> **참고**: GitHub MCP 텍스트 푸시 제약으로 인해 바이너리 `.glb` 파일 및 대용량 분리 JS/CSS 번들은 위 Google Drive `hollow-shift-v2.6-modular.zip`에 보관되어 있으며, GitHub `main` 브랜치에는 `assets/models/manifest.json`과 `README.md`만 동기화됩니다. GitHub Pages를 v2.6으로 반영하려면 ZIP 압축을 해제해 저장소 루트에 업로드·커밋해 주세요.

## 이전 버전 아카이브 (Google Drive)
- **v2.5 (저녁 로직 업데이트)**: [`hollow-shift-v2.5-modular.zip`](https://drive.google.com/file/d/1iFe4SrBsrHZ2TMJDq-VnCB47YHbSE3WP/view?usp=drivesdk) (`76,206` bytes)
- **v2.4 (점심 인게임 UI 업데이트)**: [`hollow-shift-v2.4-modular.zip`](https://drive.google.com/file/d/1y-RhaGW2knF4KgVozEPt5_hVejkymuNf/view?usp=drivesdk) (`75,928` bytes)
- **v2.3 (모듈 분리 및 `.glb` 14종 구축)**: [`hollow-shift-v2.3-modular.zip`](https://drive.google.com/file/d/1fNypZw-lURqgo2HnM34d4K6lGbckNN5s/view?usp=drivesdk) (`75,437` bytes) · [`.glb` 에셋 묶음](https://drive.google.com/file/d/1s5ZqQzK772HmUJpR0wg6P4YXGw1_H_Rn/view?usp=drivesdk) (`22,766` bytes)
- **v2.3 (단일 HTML)**: [`hollow-shift-v2.3.html`](https://drive.google.com/file/d/12PsxGCk3NtgAWkf-3SpfDJpV9jsx6YwG/view?usp=drivesdk) (`202,588` bytes)
