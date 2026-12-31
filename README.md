# 락핏(RAKFIT) 1.0.44 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.44 는 사용자가 보낸 유튜브 쇼츠 「바벨로우 B-, 데드리프트 D티어인 이유」의 SFR(자극 대비 피로) 주장을 제미나이 · ChatGPT 검토 후 최소 반영한 릴리스입니다. 기록·저장 키·데이터는 1.0.43 그대로입니다(저장 스키마 변경 0 · 기존 사용자 루틴·과거 기록 자동 변경 0).

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다.
- 1.0.44 는 **저장 스키마 변경이 없습니다**. 기존 `상체 A` 루틴에 `바벨 로우`가 있어도, 과거 기록의 운동 이름이 있어도 앱 업데이트가 자동으로 바꾸지 않습니다.

## RAKFIT 1.0.44 변경

### 1) 컨벤셔널 데드리프트 — 「후면 사슬·전신 스트렝스」 종목으로 안내
- 컨벤셔널 데드리프트는 **B티어 · 효율 16.5 그대로** 두고, 종목 수행 포인트와 5대 운동 안내 문구에 **`등 근비대 핵심 종목이 아니라 후면 사슬·전신 스트렝스 목적의 종목`** 이라는 한 줄을 추가했습니다.
- **등 각도(광배·승모) 보강 후보에서 제외**했습니다 — 광배·승모의 신장·수축 자극보다 등척성 버티기 비중이 커서, 부족한 등 운동량을 채우는 종목으로 추천하지 않습니다.
- 하체의 `바벨 루마니안 데드리프트(RDL)` 는 햄스트링·둔근 타깃의 S티어 그대로입니다.

### 2) 바벨 로우 — 대체 안내와 허리 피로 넛지
- 기구 대체 1순위에 **`시티드 케이블 로우`** 를 먼저 두고, 대체 권장 동작에는 **`체스트 서포티드 티바 로우` · `시티드 케이블 로우`** 를 우선으로 보여 줍니다.
- 종목 수행 포인트와 대체 팁에 **`등보다 허리 피로가 먼저 오면 체스트 서포티드 티바 로우나 시티드 케이블 로우로 교체해 보세요`** 한 줄을 추가했습니다(벨트 착용 안내 대체).
- 바벨 로우의 B티어 · 효율 16.0 과 체스트 서포티드 티바 로우(S · 20.5) · 시티드 케이블 로우(S · 20.0) 점수는 그대로입니다.

### 3) 기존 사용자 데이터 보호
- 자동 루틴 재생성(`맞춤 루틴 다시 추천받기`)을 사용자가 직접 누를 때만 새 추천이 적용됩니다.
- 기존 `상체 A` 루틴의 `바벨 로우`, 과거 운동 기록의 운동 이름은 **자동으로 바꾸지 않습니다**.

### 4) 유지되는 것
- 1.0.43: AI 리포트 「최근 7일 식단」 · 「허리둘레 (배꼽 기준)」 기록·그래프·토글 · 오늘 탭 타일 여백 · 짧은 화면 AI 시트.
- 1.0.42: UX/UI TOP 5 · 근육 회복 2단계 노랑.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.44 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.44
- `sw.js` — 캐시 `rakfit-v1.0.44` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
