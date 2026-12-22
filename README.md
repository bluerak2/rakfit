# 락핏(RAKFIT) 1.0.16 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.16 에서 **굿모닝 일러스트의 자극부위 표시**를 바로잡았습니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 형식·백업/AI 개선안(`setarc-apply` · `setarc.apply/v1`) 형식은 전과 100% 같습니다.

## RAKFIT 1.0.16 변경 — 굿모닝 일러스트 자극부위 교정
- **굿모닝** (근육 매핑: 주동근 햄스트링·척추기립근, 협응 엉덩이)
  - 기존 일러스트는 정면 시점에 앞허벅지(대퇴사두)가 빨갛게 강조돼 부위 안내가 틀렸음.
  - 후면 3/4 시점으로 교체 — **둔근·햄스트링**(주동근)과 **옅은 척추기립근**(협응)만 레드, 어깨·등 상부·머리·앞허벅지는 무채색. 서기(1프레임) ↔ 힌지(2프레임) 2프레임 애니메이션과 96px 썸네일 모두 새 그림.
  - 바벨은 뒤통수·승모 위(하이바 등 메는 자세)에 얹은 구도.
- 그대로 유지: 핵심 23종 AI 3초 루프 영상, 루마니안 데드리프트 계열 교정(1.0.15), 6색 테마·라이트 모드, 저장 형식·`localStorage` 키.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.16 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.16
- `sw.js` — 캐시 `rakfit-v1.0.16`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
