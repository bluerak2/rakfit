# 락핏(RAKFIT) 1.0.35 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.35 는 **홈 화면 위젯을 누르면 '운동' 화면이 아니라 '오늘' 탭이 열리도록** 고친 업데이트입니다. 1.0.34 의 기능·데이터·저장 키는 그대로입니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다.

## RAKFIT 1.0.35 변경 — 위젯 탭 → '오늘' 탭

### 1) 바뀐 것
- 홈 화면 2×2 위젯을 누르면 앱이 **'운동' 탭이 아니라 '오늘' 탭**으로 열립니다.
  - Android `SetarcWidgetProvider` 의 PendingIntent action: `open_train` → **`open_today`** (`EXTRA_ACTION`).
  - 웹 `handleWidgetLaunch(a)`: `open_today` 와 v1.0.34 이하 위젯의 **`open_train`** 을 모두 받아 `switchTab('today')` 로 '오늘' 탭만 엽니다.
  - **콜드 스타트**(앱 종료 상태에서 위젯 탭 — `MainActivity.onCreate` → `captureLaunch` → `getLaunchAction`) 와 **웜 스타트**(백그라운드에 있던 앱에서 위젯 탭 — `MainActivity.onNewIntent` → `widgetLaunch` 이벤트) 모두 '오늘' 탭으로 전환합니다.
  - **진행 중인 운동 세션·휴식 타이머·기록 데이터는 보존**합니다. 예전에는 `previewRoutine(rtId)` 를 불러 세션이 있으면 "진행 중인 운동이 있습니다. 불러오면 지금 운동은 사라집니다" 확인 시트까지 떴지만, 이제는 루틴을 불러오지 않고 화면만 '오늘' 탭으로 바꿉니다.
- 위젯 표시(제목·세트·주간 캡슐·수분·단백질)와 `update()` 페이로드(`v: 602`)는 그대로입니다.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.35 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.35
- `sw.js` — 캐시 `rakfit-v1.0.35` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
