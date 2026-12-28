# 락핏(RAKFIT) 1.0.28 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.28 에서는 **식단 사진 분석의 사진 촬영 버튼 추가**와 **사진 불러오기 오류 수정**을 반영했습니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 사진은 저장하지 않습니다(미리보기와 AI 분석 전송용으로만 메모리에 둡니다).

## RAKFIT 1.0.28 변경 — 식단 사진 촬영 · 불러오기 오류 수정

### 1) `사진 촬영 | 사진 첨부` 2열 버튼
- `오늘 먹은 음식 → 사진 분석` 에서 `사진 촬영` 버튼으로 바로 카메라를 열 수 있습니다(`<input type="file" accept="image/*" capture="environment">`).
- `사진 첨부` 는 기존처럼 갤러리·파일에서 고릅니다. 두 버튼 모두 같은 파이프라인(장변 1024 JPEG · 미리보기 · 2인분 1인분 체크 · 메모 · Gemini 분석 · 질문 복사)을 탑니다.
- 사진을 고른 뒤에는 그리드 아래 `사진 빼기` 한 줄이 나옵니다.
- 안드로이드 앱(APK)은 `@capacitor/camera` 로 카메라·갤러리를 처리합니다(EXIF 회전 보정된 품질 92 JPEG 를 받아, 웹과 같은 캔버스 파이프라인으로 장변 1024 로 부드럽게 축소 — 갤러리 저장 안 함).

### 2) "사진을 불러오지 못했어요" 오류 수정
- 이전에는 원본 사진(수 MB)을 `FileReader.readAsDataURL` 의 `data:` URL 로 만들어 `img.src` 에 넣어 디코드했는데, 실기기(안드로이드 WebView)에서 `img.onerror` 가 났습니다.
- 이제 원본 바이트를 먼저 읽어(`arrayBuffer`, 실패 시 `FileReader`)
  1. 빈 파일인지 확인하고
  2. 파일 앞부분(magic byte)으로 형식을 판별한 뒤
  3. `createImageBitmap(blob, {imageOrientation:'from-image'})` → `blob:` URL 이미지 → (1.5MB 이하만) `data:` URL 이미지 순으로 디코드합니다.
- 브라우저가 디코드하지 못하는 **HEIC/HEIF** 사진은 웹에서 안내 문구를 보여 줍니다(안드로이드 앱은 플랫폼 디코더로 처리).
- 실패하면 토스트와 시트에 형식·용량·단계 진단(`예: HEIC 3.2MB · read · bitmap · blob`)을 표시해 원인을 바로 알 수 있습니다. 새 사진 선택이 실패해도 기존 사진은 유지됩니다.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.28 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.28
- `sw.js` — 캐시 `rakfit-v1.0.28`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
