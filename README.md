# Hollow Shift (할로우 시프트)

젠레스 존 제로(ZZZ) 스타일의 어반 레트로-퓨처리스틱 3D 태그 액션 RPG 웹 게임 프로토타입입니다. (100% 오리지널 캐릭터·명칭·에셋)

- **라이브 플레이 (GitHub Pages):** https://winterboy7395-bot.github.io/hollow-shift/
- **Google Drive 폴더:** https://drive.google.com/drive/folders/1_Bsamm85IUMSxLBPe7WKDCQDxBGvL6l7

## 오리지널 3인 스쿼드
| 에이전트 | 역할 | 컬러 | 무기 | 핵심 스킬 |
| :--- | :--- | :--- | :--- | :--- |
| **VEX (벡스)** | STRIKER (타격) | `#00f0ff` | 쌍검 사이버 카타나 | 고속 4단 콤보 · EX `Phase Rend` · 궁극기 `Zero-Cut Overdrive` |
| **BRIG (브리그)** | STUN (격파) | `#ffe119` | 유압 파일 해머 | 고효율 그로기(Daze) 3단 콤보 · EX `Seismic Drive` · 궁극기 `Tectonic Breaker` |
| **SORA (소라)** | SUPPORT (지원) | `#ff2a6d` | 트윈 레일 드론 & 펄스 라이플 | 원거리 3연사 · EX `Prism Barrage`(아군 회복) · 궁극기 `Nova Convergence` |

## 핵심 전투 루프
- **3인 태그 교체 & Switch-In Attack:** 전투 중 즉시 스쿼드 교체 시 등장 공격 발동
- **극한 회피(Perfect Dodge) & 스냅 반격:** 적 공격 직전 황금/적색 섬광(Glint) 타이밍에 회피 시 슬로우 모션, 속도선, 카메라 줌인, 무적, 에너지/데시벨 보너스 및 근접 타겟 스냅 반격(Dodge Counter) 발동
- **Daze(그로기) & 체인 어택(Chain Attack):** 적의 노란 Daze 게이지 100% 돌파 시 스턴 브레이크(`BREAK!`) 및 대기 스쿼드원 체인 어택 선택
- **스타일 랭크 & 데시벨 궁극기:** 콤보·극한 회피·궁극기 연동 `D`~`SS` 스타일 랭크 배지, `3000 dB` 달성 시 광역 피니셔 발동
- **4웨이브 + 무한 모드:** 스커미셔 → 원거리 터렛 → 중장갑 엘리트 → 보스 `HOLLOW CORE: OBELISK` (웨이브 클리어 시 `S`/`A`/`B` 등급 산출)

## 조작법 (PC & 모바일)
| 동작 | PC | 모바일 (터치) |
| :--- | :--- | :--- |
| 이동 | `WASD` / 방향키 | 좌측 가상 조이스틱 |
| 기본 콤보 | `좌클릭` / `J` | `ATK` 버튼 |
| EX 특수 스킬 | `우클릭` / `F` | `EX` 버튼 |
| 회피 / 극한 회피 | `Space` / `Shift` | `DODGE` 버튼 |
| 에이전트 교체 | `E` / `Q` / `Tab` / `1`~`3` | `SWAP` 버튼 또는 좌상단 카드 |
| 궁극기 (3000 dB) | `R` | `ULT` 버튼 |
| 일시정지 / 음소거 | `P`·`Esc` / `M` | 우상단 유틸 버튼 |

## 변경 이력 (Changelog)
- **2026-12-28 (v1.1 — 1차 폴리싱 업데이트):** 옥상 AC/안테나 프롭 및 펄싱 비콘 추가, 회피 잔상(Afterimage) 고스트, 이중 레이어 슬래시 아크(화이트 코어 + 네온), 실시간 스타일 랭크(`D`~`SS`) 및 속도선(`speedlines`) 오버레이, 체인 어택 카드 펄스 글로우, 공격/회피 입력 버퍼링, 극한 회피 반격 스냅 대시, `localStorage` 최고 콤보·최단 클리어 기록 추가.
- **2026-12-28 (v1.0):** 최초 프로토타입 공개 (`index.html`, `.nojekyll`, `README.md` 배포). `check_web_app.py`, `node --check`, DOM ID 중복 체크, WebGL 렌더링 검증 완료.
