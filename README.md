# 락핏(RAKFIT) 1.0.30 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.30 은 사용자가 승인한 **「트랙 보드」(1안) 전면 리디자인**입니다. 기능·데이터·저장 키·동기화는 1.0.29 와 100% 같고, 화면 디자인 시스템만 새로 바꿨습니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다.
- 사진은 저장하지 않습니다(미리보기와 AI 분석 전송용으로만 메모리에 둡니다).

## RAKFIT 1.0.30 변경 — 「트랙 보드」 전면 리디자인 (1안)

### 1) 선행 대비(AA) 결함 수정
- 라이트 달력 운동 강도 셀(v2) 흰 글자 1.74:1 · 다크 3.22:1 → **불투명 색 단계**로 바꿔 모든 단계 글자 대비 **AA(≥4.5:1)**.
- 라이트 빨간 배지·빨간 버튼 2.13:1(라이트에서도 `--red-text` 가 `#f28488` 로 남던 토큰 덮임 버그) → 라이트 위험 텍스트 **`#B4232C`**.
- 10px 요일 배지(4.14~4.31:1) → **12px** + 대비 확보.

### 2) 컬러 토큰 (다크 기본 · 라이트 대응 · 6색 포인트 테마 호환)
- 다크: `--bg #101216` · `--surface-1 #181B21` · `--surface-2 #222731` · `--text #F2F4F7` · `--text-sub #A7AFBD` · `--accent #5C99FA` · `--ok #4FC48A` · `--warn #E8B44C` · `--danger #FF8A8F` · `--on-accent #0A1630`
- 라이트: `--bg #F5F7FA` · `--surface-1 #FFFFFF` · `--surface-2 #E9EDF3` · `--text #14171D` · `--text-sub #515A69` · `--accent #1D5FD0` · `--ok #137A4B` · `--warn #8A5A00` · `--danger #B4232C` · `--on-accent #FFFFFF`
- 설정의 6색 포인트(블루·에메랄드·오렌지·핑크·레드·옐로)는 그대로 쓸 수 있고, 각 색도 새 표면·텍스트 토큰 위에서 AA 를 맞췄습니다. 위젯도 색 토큰만 새 값으로 맞추고 시스템 폰트를 유지합니다.

### 3) 폰트 2종 로컬 번들 (CDN 미의존)
- 본문 **Wanted Sans Variable**(한글 11,172자, OFL, `fonts/WantedSansVariable.woff2`), 핵심 숫자 전용 **Barlow Condensed 600·700**(OFL, `fonts/BarlowCondensed-600.woff2`·`700`). 한글에는 적용하지 않습니다(한글은 자동으로 Wanted Sans).
- base64 인라인 없음 — 별도 `fonts/*.woff2` 파일로 배포, 서비스 워커 **사전 캐시**(`ASSETS`) + **APK assets 번들**, 라이선스 `fonts/OFL-WantedSans.txt`·`fonts/OFL-BarlowCondensed.txt` 동봉.

### 4) 타입 스케일 · 구조
- `font-size` 67종 소수점 난립 → **12 / 14 / 16 / 20 / 28 / 40px** 중심(최소 12px, 홈 루틴 제목만 24px 예외). `word-break: keep-all`, 제목 `text-wrap: balance`.
- **그림자 0** · 표면 3단계 명도 · 라운드 **12px** 중심 · 카드 안 카드 중첩 제거(오늘 화면 9건 → 0).
- **오늘 탭**: 밑줄형 주간 트랙(Day 1~N, 요일 배지·추천 로직 그대로) → 루틴 카드(핵심 숫자 40px · 실제 세트 수 눈금 막대 · 52px `루틴 보기 →` · `이번 주 건너뛰기` · 근거 43편 푸터) → 식사 보드(먹은 음식·단백질·물 3줄, 내부 카드 없음) → 이번 주 페이스 → 다음 주 세팅.
- **운동·기록·프로필·모달·시트**: 같은 토큰·폰트·그림자 0·터치 타겟 44px·달력 AA 대비. 하단 탭은 플랫 바(72px+safe).
- Android 홈 위젯은 색 토큰만 맞추고 시스템 폰트 유지(`@RemoteView` 규칙 준수).

### 5) 보존 확인
- `localStorage` 접두사 `setarc_`, `rakfit.apply/v1`(구 `setarc.apply/v1` 호환), `localStorage['setarc_gemini_key_v1']` 로컬 전용, `applicationId app.setarc.workout`, `versionCode 597`, 서명 키 동일.
- 동적 추천 요일(v1.0.27)·스텝밀 정수(v1.0.25)·홈트 41종(v1.0.23)·3티어 회복(v1.0.22)·식단 286종+사진 촬영(v1.0.28)+Gemini 3단 폴백(v1.0.29) 그대로.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.30 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.30
- `sw.js` — 캐시 `rakfit-v1.0.30` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
