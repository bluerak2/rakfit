# 락핏(RAKFIT) 1.0.45 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.45 는 식사 AI 분석이 메모에 적은 **실제 섭취량**을 사진 양보다 우선하도록 고친 릴리스입니다. 기록·저장 키·데이터는 1.0.44 그대로입니다(저장 스키마 변경 0 · 기존 사용자 기록 자동 변경 0).

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다.
- 1.0.45 는 **저장 스키마 변경이 없습니다**. AI 분석 결과의 적용 기준(`basis`)은 미리보기에만 보여 주고 저장 기록 형식은 그대로입니다.

## RAKFIT 1.0.45 변경 — 식사 AI 분석 「메모 섭취량 우선」

### 1) 메모에 실제 섭취량이 있으면 메모가 최우선
- 예전 프롬프트는 메모와 관계없이 `사진에 보이는 음식 전체 양을 기준으로` 계산하도록 되어 있었습니다.
- 이제 메모에 `7숟가락`, `반만`, `1/3`, `조금`, `약간`, `안 먹음`, `빼고`, `국물만`, `2조각`, `몇 입`, `한 잔`, `200g` 같은 **섭취량·남긴 양·일부 섭취 표현**이 있으면:
  - `참고 메모에 적힌 실제 섭취량을 최우선 기준으로 삼아 계산`합니다.
  - 사진은 **음식 종류와 1인분·조리 형태를 파악하는 데만** 참고합니다.
  - 메모에 언급되지 않은 반찬·음식은 **먹지 않은 것으로 보고 제외**합니다.
  - 사진 양과 메모가 다르면 **메모를 우선**하고, `amount`에는 메모의 섭취량을 적습니다.
  - 사진이 첨부되지 않았거나 확인되지 않아도 **메모만으로 추정**하며, 사진 누락을 이유로 거절하지 않습니다.
- **AI 분석 질문 복사**(다른 AI에 붙여넣기)와 **사진 자동 분석(Gemini API)** 이 같은 프롬프트를 함께 씁니다.

### 2) 메모가 비어 있거나 음식명만 있을 때
- 메모가 비어 있거나 `시래기국밥`·식당명처럼 **단순 음식명만** 있으면 기존처럼 `사진에 보이는 음식 전체 양`(또는 `함께 찍힌 2인분 중 내 1인분만 계산` 체크 시 내 1인분) 기준으로 계산합니다.

### 3) 적용 기준(basis) 표시
- AI 응답의 `basis`를 `메모 섭취량` / `일부` / `전체` / `1인분` 중 실제 적용한 값으로 받고, 답변 미리보기에 **`적용 기준 · 메모 섭취량`** 처럼 표시합니다. 기존처럼 `basis`가 없거나 다른 문자열이어도 그대로 읽습니다(하위호환).
- 메모 입력칸 아래에 섭취량을 적은 경우 **`메모에 적은 실제 섭취량을 기준으로 계산해요 · 사진은 음식 종류를 알아보는 데만 써요`** 안내가 표시됩니다.

### 4) 유지되는 것
- 1.0.44: 데드리프트·바벨로우 SFR 검토 반영.
- 1.0.43: AI 리포트 「최근 7일 식단」 · 「허리둘레 (배꼽 기준)」 기록·그래프·토글 · 오늘 탭 타일 여백.
- 1.0.42: UX/UI TOP 5 · 근육 회복 2단계 노랑.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.45 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.45
- `sw.js` — 캐시 `rakfit-v1.0.45` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
