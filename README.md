# 락핏(RAKFIT) 1.0.18 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.18 에서는 운동 전 **스트레칭 완료 체크가 앱을 다시 열면 풀리던 저장 버그**를 고쳤습니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 형식·백업/AI 개선안(`setarc-apply` · `setarc.apply/v1`) 형식은 전과 같습니다.

## RAKFIT 1.0.18 변경 — 스트레칭 완료 저장 수정
- **원인**: 앱이 저장 데이터를 불러올 때(`loadState()`) 최상위 상태 키 중 `stretchDone`(오늘 스트레칭 완료 체크)과 `stretchDismissed`(오늘 안내 닫힘) 두 키만 복원하지 않아, 다음 저장 때 빈 값으로 덮여 사라졌습니다. 그래서 체크해도 앱을 다시 열거나 새로고침·백그라운드 복귀하면 풀려 있었습니다.
- **수정**: 두 키를 복원하고(손상된 값은 빈 값으로 폴백, `stretchDone` 은 최근 30일만 유지) IndexedDB 자동 백업 복원·JSON 백업 복원·신규 사용자 초기화 경로에도 같은 정리를 적용했습니다.
- **함께 수정**: 스트레칭 카드의 완료 체크·닫기 버튼이 카드가 그려질 때의 루틴 key 를 직접 넘기도록 바꿔, 다른 루틴 기준 key 로 저장될 수 있는 어긋남을 없앴습니다.
- 그대로 유지: 저장 키(`setarc_app_v1` 등)·백업 형식·루틴·기록·테마.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.18 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.18
- `sw.js` — 캐시 `rakfit-v1.0.18`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
