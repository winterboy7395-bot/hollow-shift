# Hollow Shift (할로우 시프트)

ZZZ(Zenless Zone Zero)에서 영감을 받아 제작한 100% 오리지널 3D 어반 액션 RPG 웹 게임입니다.

- **플레이 URL (GitHub Pages)**: https://winterboy7395-bot.github.io/hollow-shift/
- **최신 버전**: `v2.5` 모듈화 빌드 (저녁 전투 로직 · 파티클 풀링 · 효과음 큐 — 2026-12-29)
- **Google Drive 백업**:
  - 최신 전체 모듈 ZIP (`hollow-shift-v2.5-modular.zip`): https://drive.google.com/file/d/1iFe4SrBsrHZ2TMJDq-VnCB47YHbSE3WP/view?usp=drivesdk
  - `.glb` 에셋 번들 (`hollow-shift-v2.3-glb-assets.zip`): https://drive.google.com/file/d/1s5ZqQzK772HmUJpR0wg6P4YXGw1_H_Rn/view?usp=drivesdk

## 모듈화 파일 구조 (v2.5)

- `index.html`: 메인 HTML 셸 및 Three.js r128 + `GLTFLoader` 연동
- `styles.css`: 어반 HUD, 라이브 로비, 모집/편성/임무 모달 및 모바일 반응형/Safe-Area 스타일
- `data.js`: 8인 에이전트 로스터(`AGENT_DEFS`), 임무 정의, `localStorage` 저장, Web Audio 합성기(`AudioFX`)
- `models.js`: 3D 씬/조명/루프탑 아레나, 휴머노이드 캐릭터·적 빌더 및 `GLTFLoader` 로더(`preloadGlbAssets`)
- `game.js`: 전투 루프, 파티클 풀링, 콤보/EX/궁극기/극한 회피, 그로기 체인 어택, 보스 페이즈 2 AI, VFX
- `lobby.js`: 블루아카이브풍 라이브 로비 상호작용, 뽑기(모집), 편성·강화·임무 UI 로직
- `assets/models/manifest.json` 및 14개 binary glTF 2.0 (`.glb`) 파일 (`characters/`, `enemies/`, `props/`, `weapons/`)

## 변경 이력 (Changelog)

### v2.5 — 저녁 정기 업데이트: 파티클 풀링 · 투사체 메모리 정리 · 전투 효과음 큐 (2026-12-29)
- 공유 파티클 지오메트리(`_sharedParticleGeo`)·머티리얼 캐시(`_particleMatCache`) 및 활성 상한(`MAX_PARTICLES = 180`) 적용으로 GC 스터터 제거
- 만료·명중 투사체의 `geometry.dispose()` / `material.dispose()` 호출 추가로 GPU 메모리 누수 방지
- `AudioFX.tagBoost()`(태그 교체 시 `TAG +25%` 플로팅 표시 동반) 및 `AudioFX.enemyKo(heavy)`(엘리트/보스 처치 히트스톱 `0.045~0.08초`) 추가
- 검증: `index.html` DOM ID 120개 중복 0건, 분리 JS 4파일 `node --check` 전원 통과

### v2.4 — 점심 정기 업데이트: 인게임 UI · 가독성 · 세이프 에어리어 최적화 (2026-12-29)
- `.util-btn`·`.hint-chip` 대비 강화, 적 그로기(`.stunned`) 점멸 애니메이션, `.dmg-num`·`.glint-star` 시인성 강화, 모바일 `env(safe-area-inset-*)` 대응

### v2.3 — 아침 디자인 업데이트 + 모듈화 & GLB 에셋 분리 (2026-12-29)
- 3포인트 네온 림 라이팅, 스카이라인 네온 스파이어, 휴머노이드 잔상, 이중 충격파, 6파일 분리 및 14개 `.glb` 모델·`GLTFLoader` 연동
