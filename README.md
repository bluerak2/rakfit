# 락핏(RAKFIT) 1.0.14 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.14 에서 **루틴 편집 시트 상단**을 컴팩트하게 바꾸고, **성별·단백질 기준 입력칸**의 칩도 좁은 칸에 맞게 정리했습니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 형식·백업/AI 개선안(`setarc-apply` · `setarc.apply/v1`) 형식은 전과 100% 같습니다.

## RAKFIT 1.0.14 변경 — 루틴 편집 상단·입력칸 칩 컴팩트화
- **루틴 편집 시트(`기본 루틴 템플릿 편집` · `새 루틴 만들기`) 상단**
  - `루틴 이름` 입력은 **전폭 1줄**로 복구(이전 v1.0.12~1.0.13에서는 오른쪽 96px 순서 칸에 Day 1~4 칩이 세로로 쌓여 이름 박스가 210px 높이로 늘어났음).
  - `순서`는 라벨 + **가로 1줄 Day 칩 행**으로 컴팩트 배치. 루틴이 많아져도 세로로 비대해지지 않고 **가로 스크롤**(활성 칩이 자동으로 보이게 스크롤).
  - Day 칩 기능 안내 한 줄 힌트 추가: **"Day 1부터 순서대로 오늘·운동 화면에 배치돼요"** — Day N 은 그 루틴이 오늘 화면 cycle rail · 운동 탭 목록에서 갖는 순서이며, 저장 시 루틴 배열 위치를 그 순서로 옮깁니다.
  - 운동 종목 리스트 `max-height` 42vh → 44vh, 상단·여백 축소로 목록이 더 많이 보입니다.
- **유사 회귀 수정** (v1.0.12 `<select>` → 자체 칩 교체 3곳 전수 점검)
  - `성별`(남성/여성) 칩: 좁은 그리드 칸에서 세로 2줄로 쌓여 옆 날짜·나이 박스를 늘리던 것 → 393px에서 1줄(36px 높이).
  - `단백질 기준`: 라벨을 **`단백질 기준 (g/kg)`**으로 단위를 올리고 칩을 `1.3 · 1.4 · 1.6 · 1.8 · 직접`으로 표시 → 393px 1줄, 320px 2줄(이전 393px 2줄·320px 3줄). 툴팁의 `1.3g/kg (가벼움)` 등 설명 유지.
- 그대로 유지: 저장 형식·`localStorage` 키, 체중·체성분 기록 카드(하루 섭취 목표(추정) 박스 포함), Exercise Picker, 2×2 위젯, 휴식 바, 핵심 23종 AI 3초 루프 영상, 6색 테마·라이트 모드.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.14 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.14
- `sw.js` — 캐시 `rakfit-v1.0.14`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
