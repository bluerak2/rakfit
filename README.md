# 락핏(RAKFIT) 1.0.31 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.31 은 **최근 7일 평균 섭취 열량 · 일별 칼로리(누락일 제외)** 업데이트입니다. 1.0.30 의 「트랙 보드」 디자인과 기능·데이터·저장 키는 그대로이고, 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다.
- 사진은 저장하지 않습니다(미리보기와 AI 분석 전송용으로만 메모리에 둡니다).

## RAKFIT 1.0.31 변경 — 최근 7일 평균 섭취 열량 · 일별 칼로리 (누락일 제외)

### 1) 계산
- 기간: **오늘 포함 최근 7일**(오늘−6일 ~ 오늘). 각 날의 식단 총 kcal 은 기존 '최근 7일 막대'와 같은 소스(`getDayMealTotals` → `getMealLast7Days`).
- **입력이 아예 누락된 날(식단 기록 0건이거나 합계 kcal ≤ 0인 날)은 평균 분모에서 완전히 제외**.
  - 예: 7일 중 4일만 기록하고 합계 7,200 kcal → 평균 `1,800 kcal`, `기록 4일`.
  - 7일 모두 기록 없음 → `—` / `기록 없음` (0 나누기 없음, NaN 금지).
- 평균은 기록한 날만으로 계산한 반올림 정수 kcal · 평균 단백질도 같은 기준.

### 2) 오늘 탭 '먹은 음식' 카드
- 한 줄 보조 줄 추가: `최근 7일 평균 1,640 kcal · 기록 4일 (오늘 포함)` — 오늘이 평균에 들어가면 `(오늘 포함)`, 오늘을 기록하지 않았으면 표시 없음, 기록이 없으면 `최근 7일 기록 없음`.
- 393px · 320px 모두 잘림·줄바꿈·가로 넘침 없음.

### 3) '오늘 먹은 음식' 바텀시트 — 최근 7일 칼로리 섹션
- 기존의 접힌 `최근 7일 섭취` 를 **항상 보이는 `최근 7일 칼로리` 섹션**으로 바꿈.
- 헤더: `기록 4일 · 미기록 3일 제외` · 요약: `평균 섭취 1,640 kcal` + `오늘 포함` / `오늘 미기록` 배지 + `기록한 날 평균 · 평균 단백질 78g`.
- 7일 막대: 각 칸에 **kcal 숫자**(미기록은 `—` · 흐린 막대) · 막대 · **날짜(월/일, 오늘은 `오늘`)**. 오늘 칸은 강조색 테두리.
- 숫자는 Barlow Condensed(tabular-nums), 본문은 Wanted Sans — 1.0.30 「트랙 보드」 토큰·6색 테마·라이트/다크 WCAG AA 대비 유지.

### 4) '한 줄 식단' 기능 제거 (2026-12-29 사용자 요청)
- `오늘` 탭 식사 보드 맨 아래의 `한 줄 식단 오전 25 · 후 28 · 점심 39 · 저녁 34 ›` 줄과 `한 줄 식단` 시트(끼니별 단백질 배분·내 식단·+ 기록)를 통째로 없앴습니다. 관련 함수·상수·CSS·`mealSplit` 기본값/마이그레이션도 정리했습니다.
- **유지**: 단백질 카드의 `+ 추가`(직접 추가, `proteinItems`) · `getDayProtein()` 합산(식사 기록 + 직접 추가) · `먹은 음식` 칼로리·단백질 계산 · 물·체성분·권장 kcal.
- **데이터 호환**: 예전 `한 줄 식단 · 아침` 같은 `proteinItems` 기록은 그대로 남아 단백질 합계에 포함되고 단백질 시트의 `오늘 먹은 내역`에 표시됩니다. 옛 백업의 `prefs.mealSplit`·`mealSplitChosen` 같은 키가 있어도 정상 로드됩니다.

### 5) 보존 확인
- `localStorage` 접두사 `setarc_`, `rakfit.apply/v1`(구 `setarc.apply/v1` 호환), `localStorage['setarc_gemini_key_v1']` 로컬 전용, `applicationId app.setarc.workout`, `versionCode 598`, 서명 키 동일.
- 1.0.30 「트랙 보드」 리디자인 · 1.0.29 Gemini 3단 폴백 · 1.0.28 사진 촬영 · 1.0.26 식단 286종 그대로.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.31 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.31
- `sw.js` — 캐시 `rakfit-v1.0.31` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
