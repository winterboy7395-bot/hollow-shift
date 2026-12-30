# Hollow Shift (할로우 시프트)

ZZZ 스타일 어반 네온 액션 웹 게임 (Three.js + Web Audio API + 모듈 분리 구조 + `.glb` 3D 에셋).

- **GitHub Pages (현재 배포)**: https://winterboy7395-bot.github.io/hollow-shift/
- **Google Drive 폴더**: https://drive.google.com/drive/folders/1_Bsamm85IUMSxLBPe7WKDCQDxBGvL6l7
- **변경 이력 문서 (Google Docs)**: https://docs.google.com/document/d/14IG2Kn4ZWfVvUsXJHt32EenNxVyK6d5NBxp1ARiMS8o/edit?usp=drivesdk&ouid=109598061818001882934

## 최신 버전: v2.7 (2026-12-30 점심 인게임 UI 업데이트)
- **최신 전체 패키지 (모듈 + `.glb` 14종)**: [`hollow-shift-v2.7-modular.zip`](https://drive.google.com/file/d/1zjTZBYmXwsCN61YXAYjVfhjsPvG9aXwT/view?usp=drivesdk) (`80,580` bytes)
- **주요 변경 사항 (`index.html`, `styles.css`)**
  - 점수·콤보·데시벨·보스 HP·적 수 카운터에 `tabular-nums` 적용(고속 갱신 시 흔들림 제거) 및 `.wave-pill`·`#boss-hud`·`#score-box` 대비·사선 패턴 강화.
  - 스쿼드 HP/보스 HP/데시벨 바에 25% 세그먼트 눈금 오버레이 추가 및 활성 스쿼드 카드 키 뱃지 가독성 개선.
  - `#status-banner`(극한 회피·그로기 브레이크) 사선 다크 리본 백킹, `#chain-overlay` 방사형 비네트·타이머 발광, `.grade-card` 사선 광택·구분선 및 `focus-visible` 포커스 링 추가.
  - 모바일 터치 버튼(`ATK`/`DODGE`/`EX`/`ULT`/`SWAP`) `aria-label` 추가, 조이스틱 가이드 링·터치 글로우 및 `480px` 이하 반응형 스케일 최적화.
  - `index.html`: 버전 라벨 `v2.6` → `v2.7`.
- **검증 결과**
  - `node --check` 구문 검사 통과 (`data.js`, `models.js`, `game.js`, `lobby.js` 4/4).
  - `index.html` DOM ID `120`개, 중복 `0`개.

## 이전 버전: v2.6 (2026-12-30 아침 디자인 업데이트)
- [`hollow-shift-v2.6-modular.zip`](https://drive.google.com/file/d/1puSVtCf-736EnUk3TFek5BR9nAcsizcJ/view?usp=drivesdk) (`79,524` bytes)
- `models.js`: `createAnimeFaceTexture` `256×256` 상향, 에이전트별 입매·눈썹·듀얼 캐치라이트·앞머리 그림자 디테일 개선.
- 8인 휴머노이드 전원에 네온 사이버 이어피스(`earL`/`earR`) 및 허리 벨트 버클(`buckle`) 추가, `.glb` 14종 및 `assets/models/manifest.json`(`version: "2.6"`) 재생성.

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

> **참고**: 현재 GitHub `main` 브랜치에는 분리 JS 파일과 바이너리 `.glb` 에셋이 아직 업로드되어 있지 않으므로, 라이브 GitHub Pages(`v1.2`)가 깨지지 않도록 `index.html`/`styles.css` 단독 덮어쓰기 대신 `README.md`와 `assets/models/manifest.json`만 동기화했습니다. GitHub Pages를 v2.7로 반영하려면 `hollow-shift-v2.7-modular.zip` 압축을 해제해 저장소 루트에 업로드·커밋해 주세요.

## 이전 버전 아카이브 (Google Drive)
- **v2.5 (저녁 로직 업데이트)**: [`hollow-shift-v2.5-modular.zip`](https://drive.google.com/file/d/1iFe4SrBsrHZ2TMJDq-VnCB47YHbSE3WP/view?usp=drivesdk) (`76,206` bytes)
- **v2.4 (점심 인게임 UI 업데이트)**: [`hollow-shift-v2.4-modular.zip`](https://drive.google.com/file/d/1y-RhaGW2knF4KgVozEPt5_hVejkymuNf/view?usp=drivesdk) (`75,928` bytes)
- **v2.3 (모듈 분리 및 `.glb` 14종 구축)**: [`hollow-shift-v2.3-modular.zip`](https://drive.google.com/file/d/1fNypZw-lURqgo2HnM34d4K6lGbckNN5s/view?usp=drivesdk) (`75,437` bytes) · [`.glb` 에셋 묶음](https://drive.google.com/file/d/1s5ZqQzK772HmUJpR0wg6P4YXGw1_H_Rn/view?usp=drivesdk) (`22,766` bytes)
- **v2.3 (단일 HTML)**: [`hollow-shift-v2.3.html`](https://drive.google.com/file/d/12PsxGCk3NtgAWkf-3SpfDJpV9jsx6YwG/view?usp=drivesdk) (`202,588` bytes)
