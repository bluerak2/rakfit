# 락핏(RAKFIT) 1.0.20 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.20 에서는 `오늘` 탭 맨 위 **Day 칩**에 **완료한 요일**과 아직 하지 않은 Day 의 **추천 요일**이 1글자 배지로 표시됩니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 형식·백업/AI 개선안(`setarc-apply` · `setarc.apply/v1`) 형식은 전과 같습니다.

## RAKFIT 1.0.20 변경 — Day 칩 완료 요일 · 추천 요일
- **칩 모양(2줄 유지)**: 1번째 줄 `Day N` 오른쪽에 1글자 요일 배지(`월`…), 2번째 줄은 루틴 이름 그대로.
  - 완료한 Day → 그 루틴을 끝낸 날의 요일(teal 배지) + `✓`
  - 아직 안 한 Day → 추천 요일 배지(다음 추천 Day 는 volt, 그 뒤는 중립색)
- **추천 요일 규칙**: 그 루틴의 주동근 중 유효 세트 2 이상인 근육만 보고, 그날 저녁 19:00 기준 잔여 피로가 **30% 미만**이면 훈련 가능으로 봅니다. `오늘 추천` 순서대로 하루에 하나씩 배치하고, 앞서 배정한 루틴의 부하도 가상으로 더해 계산합니다. **짧은 분할의 연속 운동 상한**(4개 이하 3일 · 5개 5일 · 6개 6일)을 넘기면 그날은 휴식일로 건너뜁니다. 오늘 이미 운동했으면 내일부터, 안 했으면 오늘을 포함합니다.
- **카드 한 줄**: 칩을 누르면 아래 카드에 `Day 4 · 금요일 추천 · 3일 연속 후 휴식` / `Day 1 · 월요일 완료` 처럼 이유가 한 줄로 표시됩니다.
- **표시하지 않는 경우**: 기록이 없거나, 이번 주 남은 날에 자리가 없거나(일요일 등) 요일을 알 수 없는 완료(자동 채움)는 배지를 생략합니다. `다음 주` 탭에는 요일을 표시하지 않습니다.
- 그대로 유지: 저장 키(`setarc_app_v1` 등)·백업 형식·루틴·기록·테마.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.20 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.20
- `sw.js` — 캐시 `rakfit-v1.0.20`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
