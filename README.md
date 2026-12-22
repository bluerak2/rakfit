# 락핏(RAKFIT) 1.0.15 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.15 에서 **루마니안 데드리프트 계열 일러스트의 자극부위 표시**를 바로잡았습니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 형식·백업/AI 개선안(`setarc-apply` · `setarc.apply/v1`) 형식은 전과 100% 같습니다.

## RAKFIT 1.0.15 변경 — 루마니안 데드리프트 계열 자극부위 교정
- **덤벨 루마니안 데드리프트** (근육 매핑: 햄스트링·엉덩이)
  - 기존 일러스트는 정면 시점에 어깨(삼각근)와 앞허벅지(대퇴사두)가 빨갛게 강조돼 부위 안내가 틀렸음.
  - 후면 3/4 시점으로 교체 — **둔근·햄스트링**(과 척추기립근)만 레드, 어깨·앞허벅지·등 상부는 무채색. 서기(1프레임) ↔ 힌지(2프레임) 2프레임 애니메이션과 96px 썸네일 모두 새 그림.
- **바벨 루마니안 데드리프트** — 라이트박스 영상(후면 3/4, 정확)과 달리 목록 썸네일·정적 2프레임 아트는 정면에 어깨·앞허벅지가 빨갰음 → 영상 프레임에서 뽑은 후면 3/4 2프레임·썸네일로 교체.
- **싱글 레그 루마니안 데드리프트** — 힌지 프레임의 어깨·등 상부 레드를 제거해 햄스트링·둔근만 강조.
- 그대로 유지: 핵심 23종 AI 3초 루프 영상, 6색 테마·라이트 모드, 루틴 편집 상단 컴팩트화, 저장 형식·`localStorage` 키.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.15 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.15
- `sw.js` — 캐시 `rakfit-v1.0.15`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
