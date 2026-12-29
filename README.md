# 락핏(RAKFIT) 1.0.33 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.33 은 **오늘 탭 「이번 주」 7일 도트·날짜 가독성 개편** 업데이트입니다. 1.0.32 의 기능·데이터·저장 키는 그대로입니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 키(`setarc_` 접두사 · `rakfit.apply/v1` · `setarc_gemini_key_v1`)와 `applicationId app.setarc.workout` 은 바뀌지 않았습니다.

## RAKFIT 1.0.33 변경 — 오늘 탭 「이번 주」 7일 도트·날짜 가독성 개편 (클로드 협의 C안)

### 1) 문제
- 「이번 주」 카드 우측의 7일 막대+날짜가 100px 안에 눌려 있어 393px에서 칸 9.7px vs 두 자리 날짜 10.3px — 날짜 간 여백 3.4px, 트랙 간 1.7px(320px은 2.3px / 0.5px)로 `2728293031`처럼 붙어 보였습니다.
- `.mini-b-col{flex:1}`(flex-basis 0%)이 `.mini-b-track{height:34px}`를 덮어 트랙 렌더 높이가 17px로 줄어 막대가 거의 동그랗게 뭉쳤고, 요일 정보가 없었습니다.

### 2) 바뀐 것 (C안 — 헤더 1줄 + 풀폭 7칸 스트립)
- **헤더 1줄**: `이번 주` + `1회` + `20 세트`(Barlow Condensed 28px, tabular-nums) …… 우측 `6/13 부위 적정 도달`(`margin-left:auto`, `flex-wrap`). 카드 패딩 `6px 2px 2px`.
- **구분선** 1px `var(--border)` 아래 **풀폭 7칸**(`display:grid; grid-template-columns:repeat(7, minmax(0,1fr)); gap:4px`).
  - 각 칸: 위 `「일 27」`(요일 Wanted Sans 12px/500/`--ink-3` + 날짜 Barlow Condensed 12px/700/`--ink-2`, tabular-nums) / 아래 **막대 16×24px**(`flex:0 0 24px`, radius 5px, padding 1px).
  - **오늘**: 요일·날짜 `--volt-text` 700 + 트랙 링(1.5px `--volt-border`, padding 0). **파란 채움(`--volt`)은 운동 기록이 있는 날(`hit`)에만** — 기록 있으면 최소 6px, 없으면 0.
  - 요일은 실제 날짜의 `getDayKor(iso)`(getDay)로 만들어 주 시작일 설정(`prefs.weekStart`)과 무관하게 맞습니다.
- **실측**: 393px → 칸 49.3px · 라벨 간 여백 약 31px, 320px → 칸 38.8px · 약 20px. 카드 높이 81.3 → 97.8px(+16.5px). 320px 최악값(5회·128세트·13/13 부위 적정 도달)에서도 헤더 한 줄 안 넘침.
- **접근성**: 카드 `role="button" tabindex="0"` + Enter/Space 동작, `aria-label` 하나에 주간 요약과 날짜별 기록(예: `화 29 오늘 20세트`), 내부 스트립은 `aria-hidden="true"`. 카드 전체가 눌림(터치 44px↑), 날짜별 개별 버튼 없음.
- **보존**: `#bento-week-cnt` · `#bento-week-sets` · `#bento-mav-note` · `#bento-mini-bars` ID와 데이터 계산·하단 바·네이티브 인셋·근육 회복 칩은 그대로. `versionCode 600`.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.33 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.33
- `sw.js` — 캐시 `rakfit-v1.0.33` (폰트 3종 사전 캐시 포함)
- `fonts/` — Wanted Sans Variable · Barlow Condensed 600·700 woff2 + OFL 고지
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- Wanted Sans (© The Wanted Sans Project Authors, SIL Open Font License 1.1)
- Barlow Condensed (© The Barlow Project Authors, SIL Open Font License 1.1)
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- 내장 음식 DB의 영양값은 식약처 식품영양성분 DB·통용 1인분 기준을 참고한 평균 추정값입니다.
- Capacitor (MIT License)
