# 락핏(RAKFIT) 1.0.26 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.26 에서는 **식단(칼로리·단백질) 기록**을 추가했습니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 식단 기록은 `state.dailyLogs[YYYY-MM-DD].mealItems`에 저장되며, 기존 백업/복원·`rakfit.apply/v1`과 호환됩니다. 옛 백업에는 이 필드가 없어도 그대로 복원됩니다.
- 단백질 카드는 기존 `proteinItems`(단백질 기록)와 식단 기록의 단백질을 `getDayProtein()` 하나로 합쳐 표시합니다(이중 합산 없음).

## RAKFIT 1.0.26 변경 — 식단(칼로리·단백질) 기록

### 오늘 탭
- 홈 지표 카드 맨 위에 **먹은 음식** 슬림 카드: `섭취 / 권장 kcal`, 진행 바, `남은 kcal · 운동 보정` 1줄, `+ 추가` 버튼.
- **오늘 권장 kcal** = 주간 평균 목표(기존 `calcDailyCaloriePlan`) + **오늘 운동 보정** = `clamp(오늘 운동 순소모 − 최근 28일 하루 평균 순소모, −300, +400)`.
  - 주간 활동 계수에 이미 운동이 일부 포함돼 있어 이중 계산을 막기 위해, 오늘 운동은 평균 대비 차이만 반영합니다(기록이 14일 미만이면 참고 표시만).
  - 운동 순소모(추정): 유산소 = 앱 추정 소모 − 안정 시 소모, 웨이트 = 순 2.5 MET × 체중 × 시간(시간 없으면 완료 세트 × 2.5분, 최대 90분), 세션당 최대 400 kcal.
  - 안전 하한(남 1,500 · 여 1,200 kcal)은 최종 값에 한 번만 적용합니다.

### 오늘 먹은 음식 시트
- **직접 입력**: 한 줄 자연어(`시래기국밥 1, 공깃밥 1, 깍두기`, `계란 3개 닭가슴살 150g`, `반 공기`, `한 잔`, `150g` 등) → 내장 한국 음식 DB **286종**에서 최장일치로 찾아 칼로리·단백질 계산 → 미리보기(0.5x/1x/1.5x/2x) → 추가. 목록에 없는 음식은 직접 입력(이름·kcal·단백질) 폼.
- **사진 분석**: 사진 첨부(장변 1024px JPEG 리사이즈, 기기에 저장하지 않음) + `음식 이름·메모 (선택)` + `함께 찍힌 2인분 중 내 1인분만 계산`(기본 꺼짐) →
  - `[AI 분석 질문 복사]` → 제미나이·ChatGPT·클로드에 사진과 함께 보내고 → 받은 `rakfit.meal/v1` JSON을 붙여넣어 `[답변 읽기]` → 미리보기 → 추가.
  - **선택형 개인 Gemini API 키**를 고급 설정에 넣으면 `[사진 자동 분석 (Gemini)]` 버튼으로 앱 안에서 바로 분석. 키는 `localStorage['setarc_gemini_key_v1']`에만 저장되고 JSON 백업·공유·`rakfit-apply`에 포함되지 않습니다. 모델: `gemini-3.8-flash`(404면 `gemini-3.5-flash-lite`).
- 오늘 기록 목록: 항목별 수정(수량 −/+, 칼로리·단백질 보정)·삭제(6초 되돌리기), 최근 먹은 음식 1탭 재추가, 최근 7일 막대 요약(기록한 날만 평균).

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.26 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.26
- `sw.js` — 캐시 `rakfit-v1.0.26`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
