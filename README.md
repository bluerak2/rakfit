# 락핏(RAKFIT) 1.0.40 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.40 은 `오늘 먹은 음식` 시트 하단 **`최근 7일 칼로리` 날짜 막대를 누르면 그날 먹은 식단을 확인**할 수 있게 한 릴리스입니다. 기록·저장 키·데이터는 1.0.39 그대로입니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다. 1.0.40 은 **저장 스키마 변경 0**(읽기 전용 확인 화면만 추가)입니다.

## RAKFIT 1.0.40 변경

### 1) 최근 7일 칼로리 — 날짜 막대 탭 → 그날 식단 상세
- 7개 날짜 막대(`12/24 ~ 오늘`)가 모두 **버튼**(`<button>`, 터치 높이 44px 이상, `aria-pressed`)이 되었습니다. 선택한 막대는 테두리·배경으로 강조됩니다.
- **기록이 있는 날**을 누르면 막대 바로 아래 인라인 패널(시트 안, 중첩 시트 없음)이 펼쳐집니다:
  - 헤더: `12/29 (화) 식단 · 2,768 kcal · 단백질 150g` + `[닫기]`
  - 그날 먹은 음식 목록: 음식명 · 양 · kcal · 단백질 · 기존 뱃지(`사진 AI` · `AI 답변` · `직접`) 그대로
  - 막대를 다시 누르거나 `[닫기]`를 누르면 접힙니다. 다른 날짜를 누르면 그 날짜로 바로 바뀝니다.
- **미기록 날(`—`)** 을 누르면 `12/25 기록이 없어요` 한 줄이 표시됩니다.
- **오늘** 막대를 누르면 위쪽 오늘 목록과 중복되지 않도록 `오늘 식단은 위쪽에서 확인·수정할 수 있어요` 안내 한 줄만 보여 줍니다.
- **과거 날짜는 읽기 전용**입니다(수정·삭제 버튼 없음). 기존 `최근 먹은 음식 · 눌러서 다시 추가`와 그대로 공존합니다.
- 시트를 닫거나 새로 열면 선택은 풀립니다(저장 안 함). 기존 7일 평균 kcal·단백질 계산식은 한 글자도 바꾸지 않았습니다.

### 2) 유지되는 것
- v1.0.39: `오늘` 탭 B안 2열 타일 허브 · 완료 1줄 접기 · 상단바 `이번 주 | 다음 주` 통합 · 여백 정상화.
- v1.0.38: `N kcal 남음` / `N kcal 초과` 문구.
- v1.0.37: 오늘 탭 「유산소 더하기」 카드 · 웨이트 기준 주 n회 분리.
- v1.0.36: 스텝밀 `층 | 계단` 토글 · 근육 회복 초록(#22C55E) · 음식 사진 AI 튜토리얼.
- v1.0.35: 위젯 탭 → `오늘` 탭.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.40 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.40
- `sw.js` — 캐시 `rakfit-v1.0.40` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
