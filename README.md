# 락핏(RAKFIT) 1.0.10 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.9 에서 클로드(claude.ai) 교차검수 의견을 반영해 운동 전략 배지 문구 두 곳을 다듬었습니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 운동 전략 상태 저장 값(boost·protect·steady·baseline, cut·lean 등)과 백업/AI 개선안(`setarc-apply` · `setarc.apply/v1`) 형식은 전과 100% 같습니다. 바뀐 것은 화면에 보이는 라벨 문구뿐입니다.

## RAKFIT 1.0.10 변경 — 운동 전략 배지 문구 2건
- **배지 3번(체중만·증량 순조)**: `천천히 증량` → `증량 순조` — "천천히"가 속도 판정인지 지시인지 모호해서, `감량 순조`와 짝이 맞는 상태 표현으로 바꿨습니다.
- **배지 6번(체성분·골격근 소폭 하락)**: `(목표 라벨) · 근육 감소 관찰` → `근육 소폭 감소` — 긴 목표 라벨(`근력 · 증량 · 심폐 관리` 등)과 붙이면 320px 화면에서 배지 행이 넘쳐서, 짧고 분명한 단독 배지로 바꿨습니다. `근손실 방어`(강한 하락·2회 연속 하락)와 구분됩니다.
- 그대로 유지: `근육 유지·증가`, `감량 순조`, `감량 추세 반영`, `감량 보강 필요`, `근손실 방어`, `체중 급감 · 방어`, 목표 라벨 3종 압축, trendText 꼬리말, 다음 주 자동 조정 태그(`첫 종목 +1세트` 등 — 조정 내역 행에 종목명이 함께 표시), 설명 문장, 배지 한 줄 고정 CSS.
- 그대로 유지: 전략 선택 카드(체성분 자동·체지방 감량 집중·감량·근보존·근비대·근력·증량), 핵심 루틴 23종 AI 3초 루프 영상, 5열 세트 행, 컬러 RIR 바텀시트, 상단 고정 1줄 바, 내 식단, 2×2 홈 위젯, 6색 테마·라이트 모드.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.10 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.10
- `sw.js` — 캐시 `rakfit-v1.0.10`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
