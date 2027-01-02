# Hollow Shift (할로우 시프트)

ZZZ 스타일 어반 네온 액션 웹 게임 **Hollow Shift** 저장소입니다.

- **라이브 데모 (GitHub Pages, v1.2)**: https://winterboy7395-bot.github.io/hollow-shift/
- **Google Drive 프로젝트 폴더**: https://drive.google.com/drive/folders/1_Bsamm85IUMSxLBPe7WKDCQDxBGvL6l7
- **기획·조작 가이드 & 변경 이력 (Google Docs)**: https://docs.google.com/document/d/14IG2Kn4ZWfVvUsXJHt32EenNxVyK6d5NBxp1ARiMS8o/edit?usp=drivesdk&ouid=109598061818001882934

> **참고**: GitHub `main` 브랜치는 현재 기존 라이브 GitHub Pages(`v1.2`)를 유지하고 있으며, 최신 분리 모듈(`index.html`, `styles.css`, `data.js`, `models.js`, `game.js`, `lobby.js`) 및 바이너리 `.glb` 에셋은 Google Drive의 최신 ZIP 아카이브에 보관되어 있습니다. 최신 빌드를 GitHub Pages에 반영하려면 아래 ZIP 파일의 압축을 풀어 저장소에 업로드해 주세요.

## 최신 빌드

- **v2.17 (2027-01-02 저녁 로직 업데이트)**: [hollow-shift-v2.17-modular.zip](https://drive.google.com/file/d/13uatUfVkBywn57D87wGOG4mMWOuoGufU/view?usp=drivesdk) (93,189 bytes)

## 변경 이력 (Changelog)

### v2.17 (2027-01-02 저녁 로직 업데이트)
- **버전 동기화**: `index.html` (`#ver-badge`, `.start-ver`) 및 `data.js` (`BUILD_VERSION`) → `v2.17`
- **Web Audio 노이즈 버퍼 캐싱 (`data.js`)**: `AudioFX._noiseBuf`/`_getNoiseBuffer()`로 0.5초 노이즈 버퍼 재사용 및 게인 램프 적용(연속 타격 시 반복 버퍼 할당 제거)
- **모바일 조이스틱 고착 버그 수정 (`game.js`)**: `resetTouchJoy()` 공용 헬퍼로 `touchend`, `touchcancel`, `window blur` 시 조이스틱 상태 초기화
- **입력 버퍼 보호 & 극한 회피 반격 윈도우 개선 (`game.js`)**: `state.inputBuffer` 소비 전체에 `!state.chain.active` 가드 적용, `dodgeCounterReady` `2.0s` → `2.2s`
- **검증**: `HTML_IDS_OK=120 DUPES=0`, `node --check` 4/4 통과
- **다운로드**: [hollow-shift-v2.17-modular.zip](https://drive.google.com/file/d/13uatUfVkBywn57D87wGOG4mMWOuoGufU/view?usp=drivesdk)

### v2.16 (2027-01-02 점심 인게임 UI 업데이트)
- **버전 동기화**: `index.html` (`#ver-badge`, `.start-ver`) 및 `data.js` (`BUILD_VERSION`) → `v2.16`
- **모달·스탯 박스 어반 챔퍼드 스타일 통일**: `.modal-card` 상단 옐로우 3px 강조선, `.stat-box` 상단 시안 2px 레일, `.stat-box .val` `tabular-nums`
- **콤보/등급 시인성 개선**: `.grade-sub` 고대비(`#e6edf8`, 자간 `0.1em`, 굵기 `700`), `.combo-sub` 어두운 텍스트 그림자
- **모바일 컨트롤·상단 바 최적화**: `#joystick-knob::after` 시안 글로우 화이트 센터 핍, `@media (max-width: 720px)`에서 `.hud-util-row`·`.util-btn`·`#score-box`·`#score-val` 컴팩트 조정
- **다운로드**: [hollow-shift-v2.16-modular.zip](https://drive.google.com/file/d/1BYBoU64coe7riQUox6oScwvdsTz1K2zF/view?usp=drivesdk) (93,067 bytes)

### v2.15 (2027-01-02 아침 디자인 업데이트)
- 8인 에이전트 `strapL`/`strapR`, `coreBadge`, 터렛 `visorBar`, 엘리트 `reactor` 추가, `.glb` 14종 재생성 및 `manifest.json` (`2.15`) 갱신
- **다운로드**: [hollow-shift-v2.15-modular.zip](https://drive.google.com/file/d/1-P8jy7SK855uEBF1yIiyqZcC2FrQC4kI/view?usp=drivesdk) (92,788 bytes)

### v2.14 (2027-01-01 저녁 로직 업데이트)
- `AudioFX.chainTrigger()` SFX 및 `CHAIN +12 EN` 페이백, 궁극기 대기 에너지 `+10`, 웨이브 1~2 무적 시간 `0.72s` 조정
- **다운로드**: [hollow-shift-v2.14-modular.zip](https://drive.google.com/file/d/1M5DZaM6MrKYIDvETSpAIA2xRyZPfngib/view?usp=drivesdk) (89,539 bytes)

### v2.13 (2027-01-01 점심 인게임 UI 업데이트)
- `.hint-chip b` 키캡 스타일, 활성 아바타 글로우 링, `#boss-name` 레드 네온 섀도우, `.grade-letter` 듀얼 글로우, `DODGE`/`EX`/`ULT` 컬러 할로, 모바일 가로모드 `@media (max-height: 520px)`
- **다운로드**: [hollow-shift-v2.13-modular.zip](https://drive.google.com/file/d/1k8cf1qjL9C_RbtEsnFZWVoj0K_G8GIOL/view?usp=drivesdk) (89,429 bytes)

### v2.12 (2027-01-01 아침 디자인 업데이트)
- 8인 에이전트 `cuffL`/`cuffR`, `backPack`/`packStrip`, 스커미셔 `fin`, 보스 `subHalo` 추가, `.glb` 14종 재생성 및 `manifest.json` (`2.12`) 갱신
- **다운로드**: [hollow-shift-v2.12-modular.zip](https://drive.google.com/file/d/1HjO2XXk8an7uumPOat2Ijny-2n3MwAhD/view?usp=drivesdk) (89,051 bytes)

### v2.11 (2026-12-31 저녁 로직 업데이트)
- 역할별 태그 시너지(`STUN` +12 EN, `SUPPORT`/`MEDIC` +10 HP + `AudioFX.healTick()`), HUD/WorldUI DOM 참조 캐싱, 엔드리스 웨이브 스케일링(`1.66 + (wave - 4) * 0.16`), `window` `blur` 시 `keys.clear()`
- **다운로드**: [hollow-shift-v2.11-modular.zip](https://drive.google.com/file/d/1cSNPj8Y3dJLGl0PqpD2uX02mHoI4YCW-/view?usp=drivesdk) (85,930 bytes)

### v2.10 (2026-12-31 점심 인게임 UI 업데이트)
- 대기 스쿼드 카드 `scale(0.97)`, 활성 하단 하이라이트 라인, 충전 중 데시벨 시안 레일, 보스 Daze 리세스 보더, `.chain-card-key` 필 배지, 모바일 엄지 아크 베벨 + `#btn-t-atk` 할로, `prefers-reduced-motion`
- **다운로드**: [hollow-shift-v2.10-modular.zip](https://drive.google.com/file/d/1XfwfbzR6tJevkf2h49wyy4WwtqfcyM8r/view?usp=drivesdk) (85,642 bytes)

### v2.9 (2026-12-31 아침 디자인 업데이트)
- 8인 에이전트 `kneeL`/`kneeR`, `padL`/`padR`, `choker`, 헤어 쉰, 트와일라잇 포그(`0x080b18`), 바닥 반사감 개선, `.glb` 14종 재생성 및 `manifest.json` (`2.9`) 갱신
- **다운로드**: [hollow-shift-v2.9-modular.zip](https://drive.google.com/file/d/1joNqneODFmM0CEVnBADKukEpsrXZB0t3/view?usp=drivesdk) (85,230 bytes)

### v2.8 (2026-12-30 저녁 로직 업데이트)
- `doAttack`/`doUltimate`/`switchAgent` 내 `atkMult` 스케일링 수정, `!def.isRanged` 회피 반격 텔레포트 가드, `AudioFX.dodgeCounter()`, `_afterimageGeos` 공유 캐시, `clearEnemiesAndFx()` 정리, `_isRecruiting` 중복 탭 가드
- **다운로드**: [hollow-shift-v2.8-modular.zip](https://drive.google.com/file/d/1VsDR4EH8pScwC0qLYoL5qMfEG3JiPjjs/view?usp=drivesdk) (80,784 bytes)

### v2.7 (2026-12-30 점심 인게임 UI 업데이트)
- `tabular-nums`, 25% 게이지 틱, 보스/웨이브 대비, `#status-banner` 리본, `#chain-overlay` 비네트, 모바일 `480px` 스케일링
- **다운로드**: [hollow-shift-v2.7-modular.zip](https://drive.google.com/file/d/1zjTZBYmXwsCN61YXAYjVfhjsPvG9aXwT/view?usp=drivesdk) (80,580 bytes)

### v2.6
- **다운로드**: [hollow-shift-v2.6-modular.zip](https://drive.google.com/file/d/1puSVtCf-736EnUk3TFek5BR9nAcsizcJ/view?usp=drivesdk) (79,524 bytes)
