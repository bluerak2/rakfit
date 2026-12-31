# 락핏(RAKFIT) 1.0.42 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.42 는 UX/UI TOP 5 를 반영한 릴리스입니다. 기록·저장 키·데이터는 1.0.41 그대로입니다(저장 스키마 변경 0).

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다. 1.0.42 는 **저장 스키마 변경 0** 입니다.

## RAKFIT 1.0.42 변경 (UX/UI TOP 5)

### 1) 하단 고정 버튼·독 여백 & `--safe-bottom`
- 루틴 미리보기 목록 끝 여백을 "버튼 높이(54px) + 12px + 독 높이(72px) + `var(--safe-bottom)` + 12px" 로 계산합니다. 제스처 내비게이션 바 안전 여백이 커져도 마지막 종목 카드가 고정 `자유 운동 / 루틴 시작` 버튼에 가리지 않습니다.
- 고정 버튼 뒤에 아래로 갈수록 배경색(`--bg`)이 되는 그라데이션을 깔아 목록이 버튼 밑으로 자연스럽게 이어집니다.
- 독은 `padding-bottom: var(--safe-bottom)`, 고정 버튼은 `bottom: calc(84px + var(--safe-bottom))`(독 72px + 12px) 그대로입니다. Android 앱은 네이티브 `WindowInsets.navigationBars()` 하단값을 `--native-safe-bottom` 으로 주입하고 CSS 가 `max(env(safe-area-inset-bottom), var(--native-safe-bottom))` 로 합칩니다(v1.0.32/41 그대로).

### 2) 작은 터치 타깃 44px
- 「최근 먹은 음식」 칩: `min-height: 36px → 44px`(칩 간격 8px).
- 스트레칭 카드의 완료 `✓` 원과 옆 `×` 버튼: 각각 `44×44px`(간격 10px).
- `×` 는 바로 닫히므로 토스트에 **「되돌리기」** 가 붙습니다(5초 · 누르면 스트레칭 카드 복원).

### 3) 최근 7일 평균에서 오늘 제외
- 기본 평균을 **「지난 기록일 평균(오늘 제외)」** 으로 바꿨습니다. 덜 먹은 오늘이 평균을 깎지 않습니다.
- 오늘 막대는 기록이 있으면 **「진행 중」** 으로 표시하고, 오늘 막대 상세 헤더도 `오늘 (12/30 수) · 진행 중` 입니다.
- 지난 기록일이 하나도 없고 오늘만 기록이 있으면 오늘 기록으로 대신합니다(`오늘 기록 기준`).
- 오늘 탭 먹은 음식 카드 줄: `최근 7일 평균 1,800 kcal · 기록 3일 (오늘 제외)` / 320px 축약 `7일 평균 1,800 kcal · 3일(오늘 제외)` / 대체 시 `최근 7일 평균 1,420 kcal · 오늘 기록 기준`.
- 시트 헤드: `지난 기록일 평균 1,800 kcal [오늘 제외]` · `기록 3일 · 미기록 3일 제외`(지난 6일 기준) · `평균 단백질 …g`.
- 계산 방법 안내 문구도 같은 규칙으로 고쳤습니다.

### 4) 컨디션 저하 피드백
- 세션 고정 버튼(또는 휴식 타이머)이 보이면 토스트가 그 위로 올라가 `오늘 운동` 제목을 덮지 않습니다. 고정 버튼이 없을 때는 기존처럼 화면 위쪽입니다.
- 컨디션 저하로 세트가 줄어든 종목은 `2세트 (−1) × 30kg × 10회` 처럼 감소량을 함께 표시합니다(시작 전 미리보기에서만 · 시작 후에는 실제 세트만 표시).

### 5) 「7/13 부위 적정 도달」 문구
- 오늘 탭 이번 주 카드의 `7/13 부위 적정 도달 ›` 를 **`적정 부위 7/13 ›`** 로 바꿨습니다(7월 13일로 읽히지 않게).
- 글자 14px, 터치 높이 44px(카드 전체가 기록 탭 달력으로 가는 버튼), 읽어주기 문구도 `적정 부위 7/13` 으로 맞췄습니다.

### 6) 유지되는 것
- v1.0.41: 오늘 탭 「다음 주 세팅 · 컨디션」 아코디언 제거 · 「컨디션 저하」 토글을 운동 탭 미리보기 HUD `[목록]` 왼쪽으로 이동 · 클로드 지적 5건.
- v1.0.40: 최근 7일 칼로리 날짜 막대 탭 → 그날 식단 상세.
- v1.0.39: 오늘 탭 2열 타일 허브 · 완료 1줄 접기 · 상단바 `이번 주 | 다음 주` 통합.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.42 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.42
- `sw.js` — 캐시 `rakfit-v1.0.42` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
