# Hollow Shift (할로우 시프트)

ZZZ 스타일 어반 네온 액션 웹 게임 (Three.js + Web Audio API + 모듈 분리 구조 + `.glb` 3D 에셋).

- **GitHub Pages (현재 배포)**: https://winterboy7395-bot.github.io/hollow-shift/
- **Google Drive 폴더**: https://drive.google.com/drive/folders/1_Bsamm85IUMSxLBPe7WKDCQDxBGvL6l7
- **변경 이력 문서 (Google Docs)**: https://docs.google.com/document/d/14IG2Kn4ZWfVvUsXJHt32EenNxVyK6d5NBxp1ARiMS8o/edit?usp=drivesdk&ouid=109598061818001882934

## 최신 버전: v2.8 (2026-12-30 저녁 로직 업데이트)
- **최신 전체 패키지 (모듈 + `.glb` 14종)**: [`hollow-shift-v2.8-modular.zip`](https://drive.google.com/file/d/1VsDR4EH8pScwC0qLYoL5qMfEG3JiPjjs/view?usp=drivesdk) (`80,784` bytes)
- **주요 변경 사항 (`data.js`, `game.js`, `lobby.js`)**
  - **공격력 배율(`atkMult`) 버그 수정 (`game.js`)**: `doAttack()`(기본 콤보·회피 반격), `doUltimate()`(궁극기), `switchAgent()`(체인 어택·교체 타격)에도 레벨·돌파 배율(`atkMult`)이 적용되도록 수정.
  - **회피 반격 & 글린트 판정 정교화 (`game.js`, `data.js`)**: 원거리 에이전트(`sora`·`luna`·`mina`) 반격 시 근접 텔레포트 방지(`!def.isRanged`), 전용 효과음 `AudioFX.dodgeCounter()` 및 데시벨 `+140` 보상 추가, 극한 회피 글린트 윈도우(`windupDur * 0.92`, 근접 `8.8`·탄환 `4.5`) 및 콤보 유지(`1.24s`) 튜닝.
  - **메모리 누수 방지 (`game.js`)**: 잔상 지오메트리 공유 캐시(`_afterimageGeos`) 적용 및 `clearEnemiesAndFx()`에서 투사체/슬래시 `geometry`/`material` `dispose()` 호출.
  - **연타 방지 및 버전 표기 (`lobby.js`, `data.js`, `index.html`)**: 모집 버튼 중복 탭 가드(`_isRecruiting`, `180ms`), `BUILD_VERSION = '2.8'`, 버전 배지 `v2.7` → `v2.8`.
- **검증 결과**
  - `node --check` 구문 검사 통과 (`data.js`, `models.js`, `game.js`, `lobby.js` 4/4).
  - `index.html` DOM ID `120`개, 중복 `0`개.

## 이전 버전: v2.7 (2026-12-30 점심 인게임 UI 업데이트)
- [`hollow-shift-v2.7-modular.zip`](https://drive.google.com/file/d/1zjTZBYmXwsCN61YXAYjVfhjsPvG9aXwT/view?usp=drivesdk) (`80,580` bytes)
- `index.html`·`styles.css`: `tabular-nums`, 25% 게이지 세그먼트 눈금, 보스/웨이브 대비, `#status-banner` 사선 다크 리본, 모바일 `480px` 이하 반응형 스케일 최적화.

## 이전 버전: v2.6 (2026-12-30 아침 디자인 업데이트)
- [`hollow-shift-v2.6-modular.zip`](https://drive.google.com/file/d/1puSVtCf-736EnUk3TFek5BR9nAcsizcJ/view?usp=drivesdk) (`79,524` bytes)
- `models.js`: `createAnimeFaceTexture` `256×256` 상향, 에이전트별 입매·눈썹·듀얼 캐치라이트, 네온 이어피스(`earL`/`earR`) 및 벨트 버클(`buckle`) 추가, `.glb` 14종 및 `manifest.json`(`version: "2.6"`) 재생성.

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

> **참고**: 현재 GitHub `main` 브랜치에는 분리 JS/CSS 및 바이너리 `.glb` 에셋이 아직 업로드되어 있지 않으므로, 라이브 GitHub Pages(`v1.2`)가 깨지지 않도록 `README.md`만 동기화했습니다. GitHub Pages를 v2.8로 반영하려면 `hollow-shift-v2.8-modular.zip` 압축을 해제해 저장소 루트에 업로드·커밋해 주세요.

## 이전 버전 아카이브 (Google Drive)
- **v2.5 (저녁 로직 업데이트)**: [`hollow-shift-v2.5-modular.zip`](https://drive.google.com/file/d/1iFe4SrBsrHZ2TMJDq-VnCB47YHbSE3WP/view?usp=drivesdk) (`76,206` bytes)
- **v2.4 (점심 인게임 UI 업데이트)**: [`hollow-shift-v2.4-modular.zip`](https://drive.google.com/file/d/1y-RhaGW2knF4KgVozEPt5_hVejkymuNf/view?usp=drivesdk) (`75,928` bytes)
- **v2.3 (모듈 분리 및 `.glb` 14종 구축)**: [`hollow-shift-v2.3-modular.zip`](https://drive.google.com/file/d/1fNypZw-lURqgo2HnM34d4K6lGbckNN5s/view?usp=drivesdk) (`75,437` bytes) · [`.glb` 에셋 묶음](https://drive.google.com/file/d/1s5ZqQzK772HmUJpR0wg6P4YXGw1_H_Rn/view?usp=drivesdk) (`22,766` bytes)
- **v2.3 (단일 HTML)**: [`hollow-shift-v2.3.html`](https://drive.google.com/file/d/12PsxGCk3NtgAWkf-3SpfDJpV9jsx6YwG/view?usp=drivesdk) (`202,588` bytes)
