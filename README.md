# 락핏(RAKFIT) 1.0.29 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.29 는 **사진 자동 분석 (Gemini) 타임아웃 핫픽스**와 **키 발급 링크 수정**입니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 사진은 저장하지 않습니다(미리보기와 AI 분석 전송용으로만 메모리에 둡니다).

## RAKFIT 1.0.29 변경 — 사진 자동 분석 타임아웃 핫픽스

### 1) 기본 모델을 초고속으로, 실패하면 다음 모델로 자동 폴백
- 이전에는 `gemini-3.8-flash`(느린 기본 thinking) 로 먼저 보내고 **404 일 때만** `gemini-3.5-flash-lite` 로 넘어갔습니다. 그래서 30초 타임아웃·503·429·네트워크 오류가 나면 바로 끝났습니다.
- 이제 순서는 **`gemini-3.5-flash-lite` → `gemini-3.6-flash` → `gemini-3.8-flash`** 입니다. 식사 사진에서 칼로리·단백질 JSON 만 뽑는 작업은 가장 빠른 Flash-Lite 가 속도·무료 한도에서 유리합니다.
- `thinkingConfig.thinkingLevel` 은 모델별 공식 지원값을 씁니다 — `gemini-3.5-flash-lite`·`gemini-3.6-flash` 는 `MINIMAL`(가장 빠름), `gemini-3.8-flash` 는 `LOW`(3.8 Flash 는 MINIMAL 미지원).
- 다음 경우에 다음 모델로 자동 전환합니다: `404`, 타임아웃(`AbortError`), 네트워크 오류, `429`, `5xx`(`500`/`502`/`503`/`504` …).
- `401`/`403`(키 오류)과 `400`(요청 오류)은 다른 모델로 재시도하지 않고 즉시 안내합니다.
- 모델이 `400` 으로 `thinkingConfig` 를 거부하면 같은 모델을 `thinkingConfig` 없이 1회 재시도합니다.

### 2) 타임아웃·진행 문구
- 모델당 **25초**, 전체 **60초** 예산입니다(남은 예산이 8초 미만이면 다음 모델은 건너뜁니다).
- 분석 중 버튼은 `분석 중…` → 다른 모델로 넘어가면 `다른 모델로 재시도 중…` 으로 바뀌고, 버튼 아래에 `분석 중… gemini-3.5-flash-lite (1/3)` 같은 현재 단계를 보여 줍니다.
- 실패하면 오류 상자 끝에 `[마지막: gemini-3.8-flash · HTTP 503 · 12.4초]` 처럼 마지막 모델명·상태·소요 초를 짧게 표시합니다.

### 3) 키 발급 링크 수정
- 고급 설정의 Google AI Studio 링크가 404 였던 `https://aistudio.google.com/apikey` 에서 **`https://aistudio.google.com/api-keys`** 로 고쳤습니다(텍스트·href 모두).

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.29 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.29
- `sw.js` — 캐시 `rakfit-v1.0.29`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
