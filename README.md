# 락핏(RAKFIT) 1.0.12 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.11 에서 종목별 성장·1RM의 종목 선택기를 자체 UI로 개편하고, 앱에 남아 있던 안드로이드 기본 팝업(select·날짜 입력·confirm)을 모두 락핏 디자인으로 바꿨습니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 형식·백업/AI 개선안(`setarc-apply` · `setarc.apply/v1`) 형식은 전과 100% 같습니다.

## RAKFIT 1.0.12 변경 — 종목별 성장 선택기 개편 + OS 기본 팝업 자체 UI 교체
- **종목별 성장 · 1RM 종목 선택기**: 기본 `<select>`를 없애고 52px 선택 버튼(썸네일·종목명·부위·최고 1RM·기록 없음)을 누르면 86vh 하단 시트가 열립니다.
  - 처음 열면 수행 기록이 있는 종목 중 **가장 최근 수행 종목**이 자동 선택됩니다.
  - 상단 고정: 검색(부분일치 + 한글 초성 예: `ㅂㅂㅅㅋ` → 바벨 스쿼트, 주동근·기구명 포함, 입력 시 우측 ✕) → 부위 칩(전체 + 6부위, `기록 있음` 모드에서만 개수 표시) → `기록 있음 | 전체` 토글 + 정렬 칩(`최근순·횟수순·1RM순·이름순`).
  - 목록: 44px 썸네일 + 종목명 + `부위 · N회 · 최고 Nkg`(기록 없음은 `부위 · 기록 없음`), 선택 행은 블루 배경 + 좌측 바 + 체크. 즐겨찾기 최대 5개는 상단 고정.
  - 기록이 하나도 없는 신규 사용자는 토글 없이 전체 목록 + 안내 한 줄로 열립니다.
  - 3대 운동 타일 탭은 기존처럼 바로 그 종목으로 이동합니다.
- **OS 기본 팝업 0건**:
  - `<select>` 5개 → 0개: 성별·단백질 기준·루틴 순서는 인라인 세그먼트/칩, 유산소 종목은 검색·그룹 헤더가 있는 선택 시트.
  - `<input type="date">` 6개 → 0개: 공용 달력 바텀시트(월 이동, 연월 선택, `오늘`·`닫기`, 미래 날짜 비활성).
  - `confirm()` 10곳 → 0개: 공통 확인 시트(파괴적 작업은 빨강 버튼, 취소 기본 포커스, 백업 복원은 요약 박스).
  - `Escape`·안드로이드 뒤로가기로 시트가 닫힙니다. (`<input type="file">` 2개는 OS 파일 선택기가 필수라 예외, `deferredPrompt.prompt()`는 PWA 설치 API)
- 그대로 유지: 저장 형식·`localStorage` 키, 추정 1RM 그래프·히스토리, 다른 탭, 2×2 위젯, 휴식 바, 핵심 23종 AI 3초 루프 영상, 6색 테마·라이트 모드.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.12 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.12
- `sw.js` — 캐시 `rakfit-v1.0.12`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
