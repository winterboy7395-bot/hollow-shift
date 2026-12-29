# Hollow Shift (할로우 시프트)

ZZZ(Zenless Zone Zero)에서 영감을 받아 제작한 100% 오리지널 3D 어반 액션 RPG 웹 게임입니다.

- **플레이 URL (GitHub Pages)**: https://winterboy7395-bot.github.io/hollow-shift/
- **최신 버전**: `v2.3` 모듈화 빌드 (CSS/JS 분리 + 14개 `.glb` 에셋 매니페스트 — 2026-12-29)
- **Google Drive 백업**:
  - 단일 HTML (`hollow-shift-v2.3.html`): https://drive.google.com/file/d/12PsxGCk3NtgAWkf-3SpfDJpV9jsx6YwG/view?usp=drivesdk
  - `.glb` 에셋 번들 (`hollow-shift-v2.3-glb-assets.zip`): https://drive.google.com/file/d/1s5ZqQzK772HmUJpR0wg6P4YXGw1_H_Rn/view?usp=drivesdk

## 모듈화 파일 구조 (v2.3+)

- `index.html` (~19.9 KB): 메인 HTML 셸 및 Three.js r128 + `GLTFLoader` 연동
- `styles.css` (~54.4 KB): 어반 HUD, 라이브 로비, 모집/편성/임무 모달 및 모바일 반응형 스타일
- `data.js` (~18.9 KB): 8인 에이전트 로스터(`AGENT_DEFS`), 임무 정의, `localStorage` 저장, Web Audio 합성기(`AudioFX`)
- `models.js` (~32.2 KB): 3D 씬/조명/루프탑 아레나, 휴머노이드 캐릭터·적 빌더 및 `GLTFLoader` 로더(`preloadGlbAssets`)
- `game.js` (~63.4 KB): 전투 루프, 콤보/EX/궁극기/극한 회피, 그로기 체인 어택, 보스 페이즈 2 AI, VFX
- `lobby.js` (~15.3 KB): 블루아카이브풍 라이브 로비 상호작용, 뽑기(모집), 편성·강화·임무 UI 로직
- `assets/models/manifest.json` 및 14개 binary glTF 2.0 (`.glb`) 파일:
  - `characters/`: `vex.glb`, `brig.glb`, `sora.glb`, `kai.glb`, `luna.glb`, `hana.glb`, `rex.glb`, `mina.glb`
  - `enemies/`: `skirmisher.glb`, `turret.glb`, `elite.glb`, `boss.glb`
  - `props/`: `rooftop_props.glb`
  - `weapons/`: `weapons_pack.glb`

## 정기 업데이트 예약 트랙 (모듈 구조 기준)

- **아침 — 디자인 업데이트**: `models.js` 및 `assets/models/` `.glb` 파일 기준 3D 조명·분위기·**8인 휴머노이드 캐릭터 디테일(비율·얼굴·표정·헤어·의상·모션)** 개선
- **점심 — 인게임 UI 업데이트**: `index.html`, `styles.css` 기준 어반 HUD·게이지·모바일 썸아크 개선
- **저녁 — 로직 업데이트**: `data.js`, `game.js`, `lobby.js` 기준 전투 로직·밸런스·성능 최적화
