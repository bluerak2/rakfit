# 락핏(RAKFIT) 1.0.24 — 웹(PWA)

**락핏(RAKFIT)** 공식 웹 앱입니다. 1.0.24 에서는 **주간 유산소 자동 조정**과 **다음 주 루틴 추천 근거 고도화**, **주 4일 요일 리듬(일·월·수·목)**, **AI 개선안 `rakfit-apply`** 가 추가되었습니다. 기록·루틴·설정은 그대로 이어집니다.

- 웹 앱: https://bluerak2.github.io/rakfit/
- 개인정보처리방침: https://bluerak2.github.io/rakfit/privacy.html
- 이용약관: https://bluerak2.github.io/rakfit/terms.html
- 안드로이드 APK: https://github.com/bluerak2/setarc-app/releases (앱 ID `app.setarc.workout` 그대로 — 기존 설치 위에 덮어쓰기 업데이트)
- 이전 주소(`/setarc-web/` 등)는 새 주소로 자동 이동합니다.

## 데이터 이어 쓰기
- 같은 도메인(`bluerak2.github.io`)이라 브라우저 `localStorage`(`setarc_app_v1` 등)와 IndexedDB(`setarc_backup_idb`)가 그대로 공유됩니다. 별도 백업 없이 기록·루틴·설정이 이어집니다.
- 저장 형식·백업 형식은 전과 같습니다. 새 설정(`cardioAuto` · `cardioTarget` · `trainingDays` · `bodyPartTargets` · `sessionCap`)은 선택 필드라 옛 백업·기록은 그대로 읽힙니다.

## RAKFIT 1.0.24 변경 ① — 주간 유산소 자동 조정
- **왜 예전엔 적었나**: `cardioPlan` 이 전략별 고정값(감량·근보존: 상체 후 20분·하체 후 15분)이라 주 4일 계획 합이 70분이었고, 주간 목표(감량 150~250분)와 연결되어 있지 않았습니다. 다음 주 최적화도 종목·무게·세트만 바꿨고, AI 개선안의 `cardio_target` 은 표시 전용이었습니다.
- **자동 조정(옵트인)**: 설정의 `자동 조정 ON` 또는 AI 개선안의 `cardio_target` 이 있을 때만 작동합니다. 꺼져 있으면 1.0.23 값 그대로입니다.
  - 주간 목표: 명시 목표 1순위(참고 범위 병기) → 없으면 전략·체성분 자동 목표(감량집중 180·감량·근보존 150·균형 100·린매스 75·근력 70분, 체지방 높으면 가산).
  - 세션 배분: 상체일 웨이트 후 최대 30분, 하체일 최대 20분(저충격 우선). 남는 분은 비운동일 걷기 15~45분으로 제안합니다.
  - 주간 상향 상한: 최근 2주 실제 평균 + clamp(평균×20%, 10, 30)분. 기록이 없으면 자료 부족으로 기본 목표만 적용합니다.
  - 근손실 방어(`protect`)면 상향 금지·세션당 −5분, 섭취 점검 안내를 함께 표시합니다.
  - 근거: Bull 2020(WHO 주 150~300분) · Wilson 2012(유산소 빈도·시간·러닝 간섭) · Schumann 2022(병행훈련 허용·세션 분리) · Tanaka 2001(HRmax 추정 오차).
- **심박 초과 안내**: 목표는 70~75% HRmax(대화 가능한 중강도) 하나이고 MAF 180-age는 접힌 상한 참고선입니다. 최근 14일 실측 심박이 상한+5 이상 2회면 프리셋 강도를 1단계(3회 이상 2단계, 최대 2단계) 낮춥니다. 1회면 센서 확인 안내만 합니다.
- **보이는 곳**: 세션 유산소 카드의 주간 목표·이번 주 합계·이유 한 줄, 설정 › 유산소 목표 심박의 `자동 조정 ON/OFF`·명시 목표 초기화, 다음 주 최적화 시트의 `유산소 계획` 줄, 다음 주 미리보기 카드의 `유산소 N분`.

## RAKFIT 1.0.24 변경 ② — 다음 주 루틴 추천 근거 고도화
- 루틴별 `cardioMin`(상체일/하체일)을 다음 주 루틴에 저장해 세션 프리셋 기본값으로 씁니다.
- 이번 주 수행률 <75% 또는 평균 RIR이 목표−0.8 이하이면서 RIR 0 세션이 2회 이상이면 증량·세트 추가를 보류합니다.
- `body_part_target`·`session_cap` 이 설정되어 있으면 부위별 하한/상한·세션 세트 상한에 반영합니다(상한은 추가를 막는 용도로만, 기존 종목은 줄이지 않음).
- 다음 주 최적화에 `이유`(전략·회복·유산소·부족/과부하·요일)를 함께 표시합니다.

## RAKFIT 1.0.24 변경 ③ — 주 4일 요일 리듬(일·월·수·목)
- `training_days` 로 요일을 지정하면 Day 1..N 을 그 요일에 고정 배정합니다(사용자 요일 우선). 지난 요일은 이번 주 미배정, 리듬이 없으면 기존 회복 기반 추천 그대로입니다.
- 일요일로 시작하는 리듬이면 주 시작 요일을 일요일로 맞춥니다.

## RAKFIT 1.0.24 변경 ④ — AI 개선안 `rakfit-apply` / `rakfit.apply/v1`
- 리포트가 지시하는 블록이 ```rakfit-apply · `rakfit.apply/v1` 로 바뀌었습니다. 예전 ```setarc-apply · `setarc.apply/v1` 도 계속 인식합니다(신규 우선).
- 실제 적용 확대: `cardio_target(weeklyMinutes, sessionsPerWeek, afterWorkoutMinutes, legDayMinutes, days, nonWorkoutDays, hrRef)` · `training_days(days)` · `body_part_target(part, weeklySets)` · `session_cap(maxWorkSets, weightMinutes, cardioAfterMinutes, maxTotalMinutes)` · `goal.fourWeekTargetKg`.
- 적용 전 → 후 미리보기, 선택 적용, 1회 되돌리기(스냅샷)는 그대로입니다.

## 구성
- `index.html` — 락핏(RAKFIT) 1.0.24 (단일 파일 PWA)
- `manifest.json` — name/short_name 락핏, version 1.0.24
- `sw.js` — 캐시 `rakfit-v1.0.24`
- `privacy.html` · `terms.html` — 개인정보처리방침·이용약관
- 아이콘 PNG

## 라이선스 메모
- 근거 논문은 PubMed 공개 메타데이터(제목·저자·연도·저널·PMID·DOI·링크)만 표시합니다.
- Capacitor (MIT License) · Pretendard 글꼴은 기기 기본 글꼴로 대체됩니다.
