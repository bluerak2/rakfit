# 락핏(RAKFIT) 1.0.36 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.36 은 **스텝밀 계단→층수 자동 환산 · 근육 회복 초록색 · 오늘 탭 한 화면 수납 · 음식 사진 AI 사용법 튜토리얼** 업데이트입니다. 1.0.35 의 기능·데이터·저장 키는 그대로입니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다. 기존 기록의 스텝밀 `총 층수(층)` 값과 백업 JSON 스키마도 그대로입니다(마이그레이션 없음).

## RAKFIT 1.0.36 변경 — 4가지

### 1) 스텝밀(천국의 계단) — 계단 수를 입력하면 층수로 자동 환산 (1층 = 16계단)
- 운동 중 유산소 카드(일반 운동 · 유산소만 하기 모두)의 보조 지표 입력칸 아래에 **`층 | 계단`** 단위 토글이 생겼습니다.
- **`계단`** 모드에서 계단 수(예: `720`)를 입력하면 `Math.max(0, Math.round(계단 ÷ 16))` 로 바로 환산해 **45층** 으로 저장하고, 입력칸에는 입력 중인 계단 수가 그대로 보이며 옆에 `→ 45층 (1층=16계단 기준)` 미리보기가 실시간으로 표시됩니다.
- **`층`** 모드(기본)는 1.0.35 와 100% 동일합니다. `층`↔`계단` 을 오가도 값이 줄지 않고(100계단 → 6층 → 100계단), 마지막으로 고른 단위는 이 기기에만 기억합니다(`setarc_cardio_m2_unit_v1`, 백업·state 스키마 제외).
- 내부 저장값(`cardio.incline` = 총 층수) · 기본값 45층 · 시간별 자동 보정(분당 3층) · 칼로리 식(기준 분당 3층 · 0.7~1.35배) · 기존 기록 표기(`N층`) · 백업 JSON 은 바뀌지 않았습니다.
- 다른 유산소 기구(트레드밀·사이클·로잉·일립티컬 등)와 속도 레벨 정수 보정은 그대로입니다.

### 2) 근육 회복 히트맵 — '거의 회복(훈련 가능)' 색을 청록 → 초록으로
- 근육 회복 2단계(잔여 피로 25% 이하 · 훈련 가능)의 히트맵 색을 `#2dd4bf`(청록) → **`#22C55E`(초록)** 으로 바꿨습니다. 범례 동그라미 · 오늘 탭 미니 히트맵 · 근육 회복 칩 점 · 상태 배지 · 회복률 숫자까지 같은 색입니다.
- 라이트 테마의 배지·숫자 글자는 대비(AA)를 위해 `#166534` 를 씁니다.
- 앱의 `emerald` 포인트 테마(6색)는 바뀌지 않았습니다.

### 3) 오늘 탭 한 화면 수납 — 먹은 음식·단백질·물 카드 압축
- 먹은 음식/단백질/물 보드의 위아래 여백을 줄이고, 진행 바를 4px 로, 보조 줄 줄간격을 16px 로 압축했습니다.
- 오늘 완료 카드 패딩·히트맵 미리보기(100→78px)·볼륨 숫자(40→28px)·헤더(56→44px)·Day 칩(56→44px)·카드 사이 간격(10→6px)을 함께 다듬어, **393×852(제스처 바 인셋 포함 393×820)에서 RAKFIT 헤더부터 「이번 주」 `N세트` 라벨까지 스크롤 없이** 한눈에 들어옵니다.
- 버튼 터치 높이 44px·글자 크기 12px 이상은 그대로입니다.

### 4) 음식 사진 AI 처음 쓰는 사람용 튜토리얼
- `오늘 먹은 음식 → 사진 분석` 탭에 **`? 처음이세요? 사진 AI 사용법 보기`** 버튼, API 키 입력 영역에 **`? API 키 발급 방법 보기`** 링크를 추가했습니다.
- 눌러서 여는 사용법 시트: ① API 키가 뭔가요? ② API 없이 공짜로 쓰는 법(질문 복사 → 제미나이·ChatGPT에 사진+질문 붙여넣기 → 답변 붙여넣기 → 답변 읽기) ③ 앱 안 자동 분석용 무료 Gemini API 키 발급 3단계(`aistudio.google.com/api-keys` → `Create API key` → 내 기기에 저장, 무료 한도 내 0원) ④ 자주 생기는 오류 팁("오류 503").
- 사용법을 열고 닫아도 사진·메모·답변 입력값은 그대로 유지됩니다.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.36 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.36
- `sw.js` — 캐시 `rakfit-v1.0.36` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
