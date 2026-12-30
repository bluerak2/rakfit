# 락핏(RAKFIT) 1.0.34 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.34 는 **오늘 탭 「이번 주」 7일 스트립 B안(날짜 원 + 세트 수)** 업데이트입니다. 1.0.33 의 기능·데이터·저장 키는 그대로입니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다.

## RAKFIT 1.0.34 변경 — 오늘 탭 「이번 주」 7일 스트립 B안 (날짜 원 + 세트 수 · 클로드 1순위)

### 1) 바뀐 것
- v1.0.33 의 `16×24px` 세로 캡슐 막대와 「일 27」 한 덩어리 라벨을 없애고, 칸마다 **요일(또는 오늘) / 날짜 원 / 세트 수** 3줄로 바꿨습니다.
  - 요일: 12px · 500 · `--ink-3`. 오늘 칸은 `수` 대신 **`오늘`**(700 · `--volt-text`).
  - 날짜 원: Barlow Condensed 700 · 16px(≤359px 14px) · 지름 **32px**(도형 영역 38px, ≤359px 30px / 36px).
  - 세트: `18세트` 12px · 600 · `--ink-2` · tabular-nums. 하루 여러 번 운동하면 `effSets` 합산, **유산소만 한 날은 `유산소`**(세트 0 + cardioMin > 0), 세트 0인 다른 기록은 채움 원만.
  - 채움 원 판정은 `주 N회`를 세는 조건과 같습니다(그날 운동 기록 1건 이상).
- 상태
  - **완료한 날**: `--volt` 채움 원 + 날짜 글자 반전 (다크 `var(--bg)` · 라이트 `#ffffff` — 다크 Cobalt 대비 6.6:1 / 라이트 5.8:1 AA). 다크 빨강 포인트(`--volt #DC2626`)만 `--bg` 글자가 3.88:1 로 AA 미달이라 흰 글자(4.83:1)를 씁니다.
  - **오늘**: `--volt-text` 2px 링 (`--volt-border` 대신). 기록이 있으면 채움 원 + 1px 띄운 바깥 2px 링, 아직 없으면 빈 링만.
  - **지난 미기록**: 도형 없이 날짜만 `--ink-2`. **미래**: 도형 없이 날짜만 `--ink-3`.
  - **「휴」 표기는 쓰지 않습니다** — 휴식일 데이터가 없어 기록 누락일을 쉰 날로 단정하지 않습니다.
- 접근성·보존: 카드 전체 버튼(`role="button"` · `tabindex="0"` · Enter/Space → 기록 달력), 헤더(`이번 주 N회 N세트 …… N/13 부위 적정 도달`), 1px 구분선 유지. `aria-label` 에 `오늘` · `유산소` · `오늘 아직 기록 없음` 을 넣었습니다. ID(`#bento-week-cnt` · `#bento-week-sets` · `#bento-mav-note` · `#bento-mini-bars`)와 데이터 계산은 그대로이고 `versionCode 601` 입니다.
- 그림자 0 원칙 유지: 오늘 완료 바깥 링은 `box-shadow` 대신 슬롯 `border + padding` 으로 그립니다.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.34 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.34
- `sw.js` — 캐시 `rakfit-v1.0.34` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
