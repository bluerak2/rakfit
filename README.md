# 락핏(RAKFIT) 1.0.38 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.38 은 **칼로리 잔여 문구를 `N kcal 남음` 으로 통일**한 문구 패치입니다. 1.0.37 의 기능·데이터·저장 키는 그대로입니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다. 1.0.38 은 **저장 스키마 변경 0**(문구만 변경)입니다.

## RAKFIT 1.0.38 변경 — 1가지 (문구 통일)

### 1) kcal 잔여 문구 `N kcal 남음`
- `오늘 먹은 음식` 시트 상단 요약: `남은 625 kcal` → **`625 kcal 남음`**
- `오늘` 탭 먹은 음식 슬림 카드 보조 줄: `남은 1,090 kcal` → **`1,090 kcal 남음`**
- 권장량을 넘긴 날은 기존과 같이 **`N kcal 초과`** (`1,285 kcal 초과` 등).
- 그 외 화면·코드에 같은 `남은 N kcal` / `초과 N kcal` 문구가 더 있는지 전수 검색해 이 두 곳만 해당됨을 확인했습니다.
- 레이아웃·높이·스타일·기능·저장 스키마는 v1.0.37 그대로입니다.

### 2) 유지되는 것
- v1.0.37: 오늘 탭 「유산소 더하기」 카드(원탭 시작) · 웨이트 기준 주 n회 분리 · 자동 목표 주 시작 시점 고정.
- v1.0.36: 스텝밀 `층 | 계단` 토글(계단→층수 환산) · 근육 회복 초록(#22C55E) · 오늘 탭 한 화면 수납 · 음식 사진 AI 사용법 튜토리얼.
- v1.0.35: 위젯 탭 → `오늘` 탭.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.38 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.38
- `sw.js` — 캐시 `rakfit-v1.0.38` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
