# 락핏(RAKFIT) 1.0.32 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.32 는 **갤럭시 제스처 내비게이션 바 대응(Android 네이티브 인셋) · 근육 회복 칩 폰트/여백** 업데이트입니다. 1.0.31 의 기능·데이터·저장 키는 그대로이고, 하단 탭은 기존 풀폭 고정 바를 유지합니다(사용자·클로드 비교 판정).

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다.
- 사진은 저장하지 않습니다(미리보기와 AI 분석 전송용으로만 메모리에 둡니다).

## RAKFIT 1.0.32 변경 — 갤럭시 제스처 바 대응 · 근육 회복 칩

### 1) Android 앱 — 제스처 내비게이션 바 인셋 전달 (웹/PWA는 `env()` 그대로)
- 안드로이드 앱은 제스처 내비게이션 바가 투명할 때 WebView 가 내비 바 뒤까지 그려지는데, Capacitor 6 WebView 의 `env(safe-area-inset-bottom)` 은 0으로 옵니다.
- `MainActivity.getCoveredNavBottomDp()` 가 **실제로 가려지는 하단 높이**(제스처 내비 바 인셋 ∩ WebView 겹침, dp)를 재어 `--native-safe-bottom`(px)으로 웹에 전달합니다.
  - API 30+ `WindowInsets.Type.navigationBars().bottom` · API 23~29 `getSystemWindowInsetBottom()` · API 23 미만 0 · 화면 하단은 API 30+ `getCurrentWindowMetrics()`, 그 아래 `getRealMetrics()` · 3버튼 내비(WebView 가 내비 바 위에서 끝남)는 겹침 0 → 0 · 상한 60dp.
  - 전달 경로: `SetarcTheme.set()` 응답의 `insetBottom` + WebView 레이아웃 변경/윈도우 인셋 변경/`onResume` 마다 `evaluateJavascript` 푸시.
- CSS: `:root { --native-safe-bottom: 0px; --safe-bottom: env(safe-area-inset-bottom, 0px); }` + `@supports (bottom: max(1px, 2px)) { :root { --safe-bottom: max(env(safe-area-inset-bottom, 0px), var(--native-safe-bottom)); } }`
- **하단 탭은 기존 풀폭 고정 바 유지.** 바 높이 `calc(72px + var(--safe-bottom))`·`padding-bottom: var(--safe-bottom)` 이라 인셋이 들어오면 아이콘·라벨이 제스처 알약 위로 올라가고, 알약 뒤는 바의 단색 배경이 됩니다. 본문 `padding-bottom: calc(126px + var(--safe-bottom))`, 세션 액션 바·휴식 타이머 `bottom: calc(84px + var(--safe-bottom))`, AI 기간 선택 바·바텀시트도 `--safe-bottom` 을 그대로 따릅니다.

### 2) 기록 → 근육 회복 14개 칩 — 폰트 한 단계 축소 + 여백 확대
- 5열(3줄) → **4열(4줄)**. 근육명 `12px → 11.5px`(320px 이하 `11px`) · 회복률 `12px → 10.5px`(tabular-nums) · 칩 높이 `32px → 42px`(320px 이하 `44px`) · 패딩 `5px 2px` · 줄간격 2px · 그리드 gap 5px.
- 393px·320px·라이트/다크 6색 테마 공통. 가장 긴 `척추기립근` 도 좌우 여유 확보 · 말줄임/줄바꿈 0. (타입 스케일 최소 12px 의 의도적 예외 — 이 칩 규칙에만.)

### 3) 보존 확인
- `localStorage` 접두사 `setarc_`, `rakfit.apply/v1`, `localStorage['setarc_gemini_key_v1']` 로컬 전용, `applicationId app.setarc.workout`, `versionCode 599`, 서명 키 동일.
- 1.0.31 최근 7일 평균 섭취 열량 · 한 줄 식단 제거 · 1.0.30 「트랙 보드」 리디자인 그대로.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.32 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.32
- `sw.js` — 캐시 `rakfit-v1.0.32` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
