# 락핏(RAKFIT) 1.0.17 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.17 에서 **자동 루틴 추천의 증량 판단(이중 점진)** 을 정리했습니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 형식·백업/AI 개선안(`setarc-apply` · `setarc.apply/v1`) 형식은 전과 100% 같습니다.

## RAKFIT 1.0.17 변경 — 자동 루틴 추천 이중 점진 증량 개편
- **공통 증량 판단 `decideProgression()`**: 종목군별 반복 범위(복합 6~10 · 고립 10~15 · 기타 8~12회)를 공통 상수로 두고, 직전 본세트 **전부가 상한에 도달**하고 **RIR 조건**을 채운 뒤 **e1RM으로 증량 후 예상 반복이 하한 이상**일 때만 `+step kg`(횟수는 하한으로 리셋)합니다. 조건이 안 되면 같은 무게로 반복을 +1회 쌓거나(상단 최대 +5회까지 확장) 무게를 유지합니다.
  - 작은 중량(예: 10kg)에서 2.5kg 점프가 과하게 무거워지는 경우(예상 반복이 하한 미만)에는 증량 대신 반복 적립을 제안합니다.
  - 고립 종목은 처방 RIR 1과 판정 기준(목표 RIR 1)을 맞춰, 처방대로 수행하면 같은 무게로 +1회 → 상한 도달 시 증량으로 진행됩니다.
- **세션 중 증량 넛지 정렬**: `+step kg 도전` 칩도 같은 판단(`decideProgression`) 결과가 '증량'일 때만 뜨고, 적용하면 무게와 횟수를 함께 바꿉니다.
- **다음 주 최적화 정렬**: 같은 주에 같은 종목의 증량과 세트 +1을 동시에 적용하지 않습니다.
- **근거 시트 보강**: ACSM 2026(Currier 2026) · Plotkin 2022 · Moesgaard 2022 · Del Vecchio 2019 4편 추가(총 27편), ACSM 2026 문구를 정확한 표현으로 교정.
- 그대로 유지: 주기화·드랍세트 등 세트 구성은 도입하지 않음, 매 세트 실패까지 강제하지 않음, 기록 빈도 유지, 6색 테마·라이트 모드, 저장 형식·`localStorage` 키.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.17 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.17
- `sw.js` — 캐시 `rakfit-v1.0.17`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
