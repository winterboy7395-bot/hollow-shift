# Hollow Shift (할로우 시프트)

ZZZ(Zenless Zone Zero)에서 영감을 받아 제작한 100% 오리지널 3D 어반 액션 RPG 웹 게임입니다.

- **플레이 URL (GitHub Pages)**: https://winterboy7395-bot.github.io/hollow-shift/
- **최신 버전**: `v2.4` 모듈화 빌드 (점심 인게임 UI · 가독성 · 세이프 에어리어 최적화 — 2026-12-29)
- **Google Drive 백업**:
  - 최신 전체 모듈 ZIP (`hollow-shift-v2.4-modular.zip`): https://drive.google.com/file/d/1y-RhaGW2knF4KgVozEPt5_hVejkymuNf/view?usp=drivesdk
  - `.glb` 에셋 번들 (`hollow-shift-v2.3-glb-assets.zip`): https://drive.google.com/file/d/1s5ZqQzK772HmUJpR0wg6P4YXGw1_H_Rn/view?usp=drivesdk

## 모듈화 파일 구조 (v2.4)

- `index.html` (~19.9 KB): 메인 HTML 셸 및 Three.js r128 + `GLTFLoader` 연동
- `styles.css` (~56.4 KB): 어반 HUD, 라이브 로비, 모집/편성/임무 모달 및 모바일 반응형/Safe-Area 스타일
- `data.js` (~18.9 KB): 8인 에이전트 로스터(`AGENT_DEFS`), 임무 정의, `localStorage` 저장, Web Audio 합성기(`AudioFX`)
- `models.js` (~32.2 KB): 3D 씬/조명/루프탑 아레나, 휴머노이드 캐릭터·적 빌더 및 `GLTFLoader` 로더(`preloadGlbAssets`)
- `game.js` (~63.4 KB): 전투 루프, 콤보/EX/궁극기/극한 회피, 그로기 체인 어택, 보스 페이즈 2 AI, VFX
- `lobby.js` (~15.3 KB): 블루아카이브풍 라이브 로비 상호작용, 뽑기(모집), 편성·강화·임무 UI 로직
- `assets/models/manifest.json` 및 14개 binary glTF 2.0 (`.glb`) 파일 (`characters/`, `enemies/`, `props/`, `weapons/`)

## 변경 이력 (Changelog)

### v2.4 — 점심 정기 업데이트: 인게임 UI · 가독성 · 세이프 에어리어 최적화 (2026-12-29)
- `.util-btn` 글래스/시안 호버 테두리 및 `.hint-chip` 하단 옐로 키캡 액센트 라인 보강
- 적 플로팅 HP·Daze 바 대비 강화 및 그로기 상태(`.stunned`) 점멸 애니메이션(`stunnedBarFlash`) 추가
- `.dmg-num.crit`·`.break`·`.heal` 네온 섀도우 및 극한 회피 `.glint-star` 이중 드롭 섀도우 강화
- `#hud`, `#joystick-zone`, `.touch-arc`에 `env(safe-area-inset-*)` 적용으로 노치/펀치홀 모바일 기기 대응
- 검증: `index.html` DOM ID 120개 중복 0건, 분리 JS 4파일 `node --check` 전원 통과

### v2.3 모듈화 아키텍처 & GLB 에셋 분리 (2026-12-29)
- 단일 HTML을 6개 파일로 분리하고 14개 binary `.glb` 모델 및 `GLTFLoader` + 절차적 폴백 연동

### v2.3 — 아침 정기 업데이트: 3D 네온 조명 · 휴머노이드 잔상 · 이중 충격파 (2026-12-29)
- 3포인트 네온 림 라이팅, 원경 스카이라인 네온 스파이어 4기, 휴머노이드 회피 잔상, 이중 충격파 VFX 추가
