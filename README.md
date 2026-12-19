# 락핏(RAKFIT) 1.0.5 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.4(락핏 리브랜딩) 위에 핵심 루틴 23종 AI 3초 루프 영상을 통합했으며 기록·루틴·설정이 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 백업/복원 형식과 AI 개선안(`setarc-apply` · `setarc.apply/v1`) 프로토콜은 이전과 100% 호환됩니다. 새로 내보내는 백업 파일 이름만 `RAKFIT_backup_YYYY-MM-DD.json` · `RAKFIT_log_YYYY-MM-DD.csv` · `RAKFIT_리포트_...`로 바뀝니다.

## RAKFIT 1.0.5 특징
- **핵심 루틴 23종 AI 3초 루프 영상**: 종목 클릭 라이트박스와 상세 히어로에서만 12프레임 WebP(504×504, 250ms×12 = 3.0초/루프)를 재생. 목록·카드는 기존 96px 정지 썸네일(`EX_ART_THUMB_MAP`) 유지, 나머지 218종은 기존 2프레임 레드 WebP(`EX_ART_MAP`) 폴백. base64 인라인(단일 파일 PWA · 추가 네트워크 요청 0 · 오프라인 동작)
- 브랜드: 헤더 `RAKFIT`, 앱·매니페스트·위젯 이름 `락핏`
- `한 줄 식단` **내 식단**: 오전(운동 전 · 4가지 조합 회전: 프로틴+바나나 / 그릭요거트+바나나 / 프로틴+그릭요거트 / 그릭요거트+견과+바나나) · 운동 후 28g(프로틴+크레아틴+하루견과) · 점심 39g(밥+닭가슴살 150g) 고정 + 간식(선택 회전: 커클랜드 프로틴바·삶은계란 2개·그릭요거트·하루견과) + 저녁은 하루 목표에서 고정 합계를 뺀 나머지를 집밥·알리오올리오·호주산 양념소불고기 200g+밥·참치캔+밥·달걀+그릭요거트에 달걀·참치캔·그릭요거트로 자동 매칭 (목표 단백질이 바뀌면 즉시 재계산)
- 2×2 홈 위젯: 안쪽 여백 18dp/16dp · 세로 중앙 정렬 · 제목 25sp · 본문 15sp · 22dp 라운드 · 은은한 테두리 · 위젯 라벨 `락핏`
- 241종 운동 일러스트(2프레임 WebP)+96px 썸네일 자극부위 `레드 #EF4444 계열`(배경 다크 차콜 #14161A 유지 · 1.0.2)
- 4탭: 오늘 / 운동 / 기록 / 프로필
- 다크 차콜 기본 + 포인트 컬러 6종(블루 기본·에메랄드·오렌지·핑크·레드·옐로) · 라이트 모드 · WCAG AA 대비
- 운동 탭 초기 화면에서 바로 자유 운동(웨이트 자유 운동 / 유산소만 하기)

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.5 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.5
- `sw.js` — 캐시 `rakfit-v1.0.5`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
