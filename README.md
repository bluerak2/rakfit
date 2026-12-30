# 락핏(RAKFIT) 1.0.41 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.41 은 오늘 탭을 더 간략하게 정리한 릴리스입니다. 기록·저장 키·데이터는 1.0.40 그대로입니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다. 1.0.41 은 **저장 스키마 변경 0** 입니다.

## RAKFIT 1.0.41 변경

### 1) 오늘 탭 간략화 — 「다음 주 세팅 · 컨디션」 아코디언 제거
- 오늘 탭 맨 아래의 「다음 주 세팅 · 컨디션 2/4」 아코디언(다음 주 루틴 자동 세팅 카드 · 블록 교체 제안 · 컨디션 저하 버튼)을 **통째로 없앴습니다**.
- 자동 최적화 로직·시트·저장 데이터는 그대로입니다. `다음 주 루틴 자동 세팅` 은 **기록 탭 → 달력** 화면의 같은 버튼에서 열 수 있고, 오늘 탭 상단의 `이번 주 | 다음 주` 미리보기도 그대로입니다.

### 2) 「컨디션 저하」 토글 → 운동 탭 루틴 미리보기 HUD
- `오늘` 탭에서 **루틴 보기**로 들어가면 운동 탭의 「오늘 운동」 미리보기 카드에 `목록` 버튼 왼쪽으로 **⚡ 컨디션 저하** 토글이 있습니다(시작 전에만 표시).
- 켜면 그 자리에서 **종목마다 1세트씩 바로 줄어듭니다**(첫 종목 제외 · 작업 세트 3개 이상만). 미리보기 카드 요약도 `6종목 · 12세트 (종목당 −1)` 로 바뀝니다.
- 끄면 **원래 세트로 되돌아옵니다**. 다시 불러오지 않기 때문에 ×로 지운 종목·추가한 종목·바꾼 무게는 그대로 남고, 켜고 꺼도 세트가 계속 줄지 않습니다.
- 켜짐은 색 채움과 ⚡→✓ 아이콘으로 함께 표시합니다(`aria-pressed`). 이 상태는 앱을 새로 열면 초기화됩니다(저장하지 않음).

### 3) 클로드 검수 지적 반영
- 400~470px 2열 타일(글자 1.2× 포함)에서 물 섭취량이 잘리던 문제: 값은 줄바꿈되고 `/ 2,250ml` 목표는 한 덩어리로 다음 줄에 내려갑니다.
- 상단바 자동 맞춤(`fitTodayTopBar`) 계산에 `.top-bar` 자체 간격(8px)을 더했습니다.
- 오늘 완료 카드를 펼치거나 접을 때 키보드 포커스가 사라지지 않습니다(펼침 → 접기 버튼, 접힘 → 완료 1줄).
- 최근 7일 식단 상세 패널은 같은 `aria-live` 영역을 유지한 채 내용만 갱신합니다.
- 320px 에서 7일 식단 상세 헤더의 구분점(`·`)이 줄 끝에 홀로 남지 않습니다.

### 4) 유지되는 것
- v1.0.40: 최근 7일 칼로리 막대 탭 → 그날 식단 상세(읽기 전용).
- v1.0.39: `오늘` 탭 2열 타일 허브 · 완료 1줄 접기 · 상단바 `이번 주 | 다음 주` 통합 · 여백 정상화.
- v1.0.38: `N kcal 남음` / `N kcal 초과` 문구.
- v1.0.37: 오늘 탭 「유산소 더하기」 카드 · 웨이트 기준 주 n회 분리.
- v1.0.36: 스텝밀 `층 | 계단` 토글 · 근육 회복 초록(#22C55E) · 음식 사진 AI 튜토리얼.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.41 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.41
- `sw.js` — 캐시 `rakfit-v1.0.41` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
