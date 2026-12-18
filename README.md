# divfire-salary-check — 내 진짜 시급 & 시간 가치 계산기

사업 10호(마이크로 SaaS · 무료 웹툴 2호). 파일 하나(`index.html`)로 끝나는 정적 웹툴입니다. 서버·DB·빌드 도구·외부 라이브러리·외부 요청이 없습니다.

- 라이브: https://divfire-official.github.io/divfire-salary-check/
- 저장소: https://github.com/divfire-official/divfire-salary-check
- 사업 6호 계산기: https://divfire-official.github.io/divfire-calc/

## 탭 구성

| 탭 | 내용 |
|---|---|
| 01 진짜 시급 | 연봉(KRW/USD) · 실수령 추정(공제율 슬라이더/프리셋 또는 연 실수령액 직접 입력) · 주당 근무시간(야근 포함) · 일일 출퇴근 시간(왕복) · 월 직장 관련 지출 → **진짜 내 시급**. 세전 시급 → 실수령 시급 → 진짜 시급 비교 바, 일주일 168시간 구성 바, 4개 지표 |
| 02 소비의 시간 | 지출 금액(+빠른 선택 칩) → "이걸 사려면 내 인생의 OO시간 OO분을 일해야 합니다". 하루 24시간 바, 출근일 환산, 1년 매달/매주 반복 시, 연 실수령 대비 |
| 03 시간 해방 | 월 현금흐름 목표(배당·부업) → 매년 되찾는 출근일·시간, 완전 해방까지의 비율, 1년 260일 출근 지도(그리드), 남은 목표·완전 해방 기준선 |

- 언어: 한국어 / English 토글 (`?lang=en` 지원). 언어별로 입력값을 따로 저장합니다.
- 통화: 각 탭의 금액은 01 탭의 `₩ KRW / $ USD` 전환을 따릅니다.
- 저장: 브라우저 `localStorage` (`divfire-salary-check:v1:*`)에만 저장, 서버 전송 없음.
- 광고·추적·쿠키 없음. 모바일 375px 대응.

## 계산 공식

- 연 실수령액 = 연봉 × (1 − 공제율) 또는 직접 입력한 연 실수령액
- 연 직장 지출 = 월 직장 관련 지출 × 12
- 연 투입 시간 = (주당 근무시간 + 일일 출퇴근 분 × 5 ÷ 60) × 52주
- **진짜 시급 = (연 실수령액 − 연 직장 지출) ÷ 연 투입 시간**
- 세전 시급 = 연봉 ÷ (주당 근무시간 × 52), 실수령 시급 = 연 실수령액 ÷ (주당 근무시간 × 52)
- 소비의 시간 = 지출 금액 ÷ 진짜 시급. 출근일 = 소비의 시간 ÷ (주 투입 시간 ÷ 5)
- 시간 해방 = 월 현금흐름 × 12 ÷ 진짜 시급. 완전 해방 기준 = (연 실수령액 − 연 직장 지출) ÷ 12 (= 이 일을 그만둬도 되는 월 현금흐름). 1년 출근일은 52주 × 5일 = 260일.

가정: 연 52주, 주 5일 출근, 유급휴가 별도 차감 없음. 세금·4대보험은 간이 추정이며 공식 안내가 아닙니다.

## 유입 링크 (CTA)

- 책(영문 Gumroad): https://kailyrich.gumroad.com/l/owner-of-time
- 엑셀 팩(영문 Gumroad): https://kailyrich.gumroad.com/l/retirement-excel-pack
- 사업 6호 은퇴 계산기: https://divfire-official.github.io/divfire-calc/
- 유튜브: KR https://www.youtube.com/@divfire / EN https://www.youtube.com/@DivfireGlobal

## 구조

- `window.DivfireSalary` — 순수 계산 함수(`check`, `costInTime`, `freedom`), DOM 없음
- `I18N = { kr: {...}, en: {...} }` — 모든 문구(동적 문장 포함). 같은 키 114개가 양쪽에 있어야 함
- `CURRENCIES` / `PRESETS` — 통화별 기본값과 빠른 선택 칩
- `LINKS` — CTA 링크
- 색: CSS `:root` 변수 (`--bg`, `--mint`, `--lime`, `--coral` 등)

## 로컬 미리보기

`index.html`을 브라우저로 열면 끝. 별도 서버가 필요 없습니다.
