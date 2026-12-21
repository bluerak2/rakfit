# 락핏(RAKFIT) 1.0.11 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.10 에서 무게·횟수 조정 패널이 다른 세트를 눌러도 열려 있던 문제를 고쳤습니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 형식·백업/AI 개선안(`setarc-apply` · `setarc.apply/v1`) 형식은 전과 100% 같습니다.

## RAKFIT 1.0.11 변경 — 무게·횟수 조정 패널 자동 닫힘
- 한 세트의 무게·횟수 조정 패널(`-5/+5` · `-1/+1`)이 열려 있을 때:
  - 다른 세트의 `✓`(완료)를 누르면 이전 조정 패널이 자동으로 닫힙니다. 같은 세트의 `✓`도 마찬가지입니다.
  - 다른 세트의 RIR 배지·삭제(×)·세트 번호(W)·세트 행 여백을 누르면 닫힙니다.
  - 다른 세트의 무게·횟수 버튼을 누르면 이전 패널은 닫히고 누른 새 세트의 조정 패널만 열립니다.
  - 세트 추가·웜업 추가·이전 기록 복사·종목 교체/추가/삭제·운동 전략 적용 시에도 닫힙니다.
- 그대로 유지: `-5/+5` · `-1/+1` · 숫자 직접 입력과 포커스 유지, 스크롤, 휴식 타이머 바, 컬러 RIR 바텀시트, 상단 고정 1줄 바, 핵심 루틴 23종 AI 3초 루프 영상, 내 식단, 2×2 홈 위젯, 6색 테마·라이트 모드.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.11 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.11
- `sw.js` — 캐시 `rakfit-v1.0.11`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
