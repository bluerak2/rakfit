# 락핏(RAKFIT) 1.0.46 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.46 은 AI 식사 사진 자동 분석(Gemini)이 `HTTP 503 · 30.5초`로 자주 실패하던 문제를 개선한 릴리스입니다. 기록·저장 키·데이터는 1.0.45 그대로입니다(저장 스키마 변경 0 · 기존 사용자 기록 자동 변경 0).

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다.
- 1.0.46 은 **저장 스키마 변경이 없습니다**.

## RAKFIT 1.0.46 변경 — 사진 자동 분석(Gemini) 503 폴백·재시도 개선

### 1) 모델 체인 — 2027-01-02 공식 문서에서 확인한 실존 GA 모델 5종
`generateContent` + 이미지 입력 + `responseSchema` + 무료 등급을 지원하는 모델만 사용합니다(가상·종료 모델 없음).
1. `gemini-3.5-flash-lite` (`MINIMAL` — 최고속·최저비용, 기본 MINIMAL)
2. `gemini-3.6-flash` (`MINIMAL` — 이전 세대 Flash 폴백)
3. `gemini-3.8-flash` (`LOW` — MINIMAL 미지원이라 LOW)
4. `gemini-helium` (`MINIMAL` — Gemini 4 기본 범용·4-hydrogen 후속, MINIMAL 지원, 무료 등급)
5. `gemini-4-hydrogen` (`LOW` — Gemini 4 고속 범용, MINIMAL 미지원이라 LOW, 무료 등급)

### 2) 재시도·폴백·타임아웃
- `404`(모델 없음)는 **즉시 다음 모델**로 넘어갑니다(재시도·대기 없음).
- `500·502·503·504` 등 5xx 는 응답이 **5초 안에 온 경우**에만 **짧은 백오프(1.1초) 후 같은 모델을 1회 재시도**하고, 그래도 실패하면 다음 모델로 넘어갑니다. 늦게 온 5xx 는 예산을 아껴 바로 다음 모델로 넘어갑니다.
- `429`(한도 초과)는 같은 모델을 다시 부르지 않고 바로 다음 모델로 넘어갑니다.
- 타임아웃·네트워크 오류는 같은 모델 재시도 없이 다음 모델로 넘어갑니다.
- `400` 이 `thinkingConfig` 거부이면 **같은 모델을 thinkingConfig 없이 1회 재시도**하고, `401·403·400` 은 다른 모델로 넘어가지 않고 안내합니다.
- 타임아웃 튜닝: **모델당 16초 · 전체 40초 · 최소 시도 6초** (이전 25초·60초 — 30~60초 허공 대기 방지).

### 3) 진단 메시지 개선
- 실패 시 `[마지막: gemini-3.8-flash · HTTP 503 · 30.5초]` 대신 **시도한 모델별 상태 요약**을 보여 줍니다:
  `[시도: 3.5-lite:503×2 → 3.6:503×2 → 3.8:503×2 → helium:503×2 → 4-hydrogen:503×2 · 18.2초]`
  (`×2` 는 같은 모델을 두 번 모두 같은 상태로 시도, 상태가 다르면 `503→시간초과`, `시간초과`·`네트워크` 도 표시. thinkingConfig 거부 기록·404 폴백은 주원인에서 제외. 개인정보·API 키는 표시하지 않음)
- 5xx 중 일부 모델만 404 인 경우 실제 주원인(5xx 등)을 기준으로 안내합니다.

### 4) 진행 표시
- 버튼: `분석 중… (2/5)` 처럼 **몇 번째 모델을 시도 중인지** 표시(같은 모델 재시도 중에는 `다시 시도 중… (1/5)`).
- 버튼 아래 안내 줄: 현재 모델명과 재시도 사유(`잠시 후 다시 시도 중…`, `같은 모델 다시 시도 중…`, `다른 모델로 재시도 중…`, `thinking 설정 없이 다시 시도 중…`).

### 5) 유지되는 것
- 1.0.45: 식사 AI 분석 「메모 섭취량 우선」 — 프롬프트·`basis`·UI·힌트·미리보기 그대로.
- 1.0.44: 데드리프트·바벨로우 SFR 검토 반영 · 1.0.43: AI 리포트 최근 7일 식단·허리둘레 · 1.0.42: UX TOP 5.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.46 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.46
- `sw.js` — 캐시 `rakfit-v1.0.46` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
