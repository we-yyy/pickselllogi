# 픽셀로지 도매파트너 Front 앱 목업 제작 가이드

버전: vFinal  
용도: Uizard 1차 목업 제작 / Figma Make 2차 보정 / v0 시연 확장  
기반 문서: 픽셀로지 도매파트너 MVP 최종 정의서

---

## 1. 프로젝트 한 줄 정의

픽셀로지 도매파트너 앱은 **관리자 승인형 B2B 모바일 운영 앱**이다.  
도매파트너는 로그인 후 자신의 계약 자금, AI 운용 현황, 입고 공증 상태, 재고 흐름, 일/주 예상 수익률, 주간 정산 가능 금액을 **차트 중심 운영 대시보드**로 확인하고, **주 단위 정산 → 출금 → 캐시 전환 → 즉시 재매입**까지 수행할 수 있어야 한다. 또한 홈 하단과 별도 화면에서 **캐시 포인트로 사용할 수 있는 쿠폰/제휴몰 사용처**를 확인할 수 있어야 한다.

---

## 2. 이번 1차 목업 제작 범위

Uizard 1차 제작 대상 화면은 아래 5개를 기준으로 한다.

1. 일반 로그인
2. 홈
3. 계약 / AI 운용 현황
4. 수익 / 정산
5. 쿠폰 / 제휴몰

이 구성만으로도 아래 핵심 가치가 전달된다.

- 승인형 B2B 로그인 구조
- 수익 차트 중심 홈 대시보드
- 실제 운용형 서비스 구조
- 주 단위 정산 / 출금 / 캐시 전환 / 재매입
- 캐시 사용처와 제휴 혜택

---

## 3. 서비스/UX 핵심 원칙

### 3-1. 앱 성격
- 일반 쇼핑앱이 아니다
- 상품 탐색형이 아니라 **운용 확인형 앱**이다
- 홈은 상품 진열보다 **자금/계약/입고/수익**이 먼저 보여야 한다

### 3-2. 로그인 정책
- 앱 내 회원가입 없음
- 백오피스 관리자 등록형
- 최초 접속은 비밀번호 재설정 로그인
- 이후 일반 로그인
- 로그인 유지 약 7일

### 3-3. 수익 표현 원칙
- 주식 앱처럼 **살아 있는 수익 차트**가 메인
- 오늘 예상 수익률 / 이번 주 예상 수익률 강조
- 정산 가능 시점과 출금 가능 상태가 직관적으로 보여야 함

### 3-4. 캐시/쿠폰 원칙
- 홈 하단에 **쿠폰 사용 가능 업체 아이콘 영역** 노출
- 별도 **쿠폰/제휴몰** 화면 제공
- 하단 탭 추가보다는 홈에서 진입하는 독립 페이지 구조

---

## 4. 브랜드/비주얼 방향

사용자가 전달한 로고 시안을 기준으로 다음 방향을 권장한다.

### 4-1. 로고 사용 가이드
- 메인 워드마크는 **Picksell logi / PICKSELL LOGI** 표기를 유지
- 앱 아이콘이나 스플래시는 **심볼 단독 사용** 가능
- 밝은 배경과 어두운 배경 모두 대응 가능하도록 버전 2종 준비 권장
- 1차 목업에서는 **딥 네이비 + 블루/민트 계열**을 우선 메인 톤으로 사용
- 쿠폰/혜택 영역만 조금 더 밝고 생활 친화적인 색감을 허용

### 4-2. 화면 스타일 키워드
- B2B
- 프리미엄 핀테크
- 운영 대시보드
- 신뢰감
- 직관적 차트
- 미니멀
- 깔끔한 카드형 UI

### 4-3. 권장 컬러 톤
- 메인 배경: 화이트 또는 아주 옅은 그레이
- 주요 포인트: 네이비, 블루, 민트/시안
- 보조 포인트: 쿠폰 영역에만 소프트 옐로 또는 라이트 그린 허용
- 경고/상태: 레드보다 소프트 오렌지, 성공은 민트/그린

### 4-4. 권장 UI 톤
- 홈과 수익 화면은 **핀테크형 카드 + 차트 중심**
- 계약/운용 화면은 **타임라인 + 금액 카드 중심**
- 쿠폰/제휴몰 화면은 **아이콘 그리드 + 쿠폰 카드 중심**

---

## 5. 추천 AI 툴

### Uizard
가장 먼저 쓰기 좋다. 텍스트 기반으로 여러 모바일 화면을 빠르게 생성하는 데 적합하다.  
공식 가격 기준으로 **Free 플랜이 있고**, 무료 플랜에는 3회 AI 생성, 2개 프로젝트, 일부 템플릿이 포함된다. Pro와 Business는 유료다.

### Figma Make
Uizard에서 나온 화면을 더 정교하게 다듬거나, 흐름을 붙여서 프로토타입처럼 보이게 할 때 좋다.  
공식 가격 페이지 기준으로 **Starter 플랜은 무료**이며, 무료 요금제에도 제한된 AI 크레딧이 포함된다.

### v0
실제 작동 느낌의 간단한 웹앱/모바일 시연까지 하고 싶을 때 유용하다.  
공식 가격 기준으로 **Free 플랜이 있고**, Premium부터 유료다.

---

## 6. 결론: Uizard는 유료인가?

**완전 유료는 아니다.**  
현재 기준으로 **무료 플랜이 있으며**, 무료 플랜만으로도 1차 화면 시안을 몇 개 만들어보는 것은 가능하다. 다만 생성 횟수와 프로젝트 수 제한이 있어, 여러 번 수정하고 비교하려면 Pro가 훨씬 편하다.

### 이번 프로젝트에 대한 현실적인 추천
- **빠른 1차 시안 테스트**: Uizard Free로 시작
- **여러 버전 반복 생성**: Uizard Pro 권장
- **정교한 수정 및 발표용 연결**: Figma Make 병행

---

## 7. Uizard 작업 방식 추천

### Step 1. 한 번에 5화면 생성
먼저 전체 방향을 한 번에 던져서 화면 묶음을 생성한다.

### Step 2. 홈과 수익/정산 화면 보정
픽셀로지 앱의 핵심은 홈과 수익 화면이므로, 이 두 화면을 별도 프롬프트로 다시 생성해 퀄리티를 올린다.

### Step 3. 쿠폰/제휴몰 화면 보정
브랜드 아이콘 그리드와 쿠폰 카드 구조를 따로 보정한다.

### Step 4. Figma로 옮겨서 발표용 정리
영업용 보고 자료나 데모 흐름은 Figma에서 정리하면 완성도가 높다.

---

## 8. 전체 공용 마스터 프롬프트

아래 프롬프트는 Uizard에 한 번에 붙여넣는 기본 버전이다.

```text
Create a premium mobile app mockup for “Picksell Logi”, a B2B wholesale partner operations app.

The app is not a shopping app. It is a financial and operations dashboard for wholesale partners who invest contract funds and monitor AI-driven operations, inbound certification, inventory flow, profit, settlement, cash conversion, and coupon usage.

Visual style:
- premium fintech dashboard
- clean white background with navy, blue, and mint accents
- trustworthy B2B style
- minimal card-based mobile UI
- modern stock-app-like charts
- elegant, structured, professional
- Korean language UI

Key brand direction:
- use the Picksell Logi logo style
- premium but simple
- strong dashboard feel
- modern logistics + finance brand tone

Generate these 5 main mobile screens:
1. Login
2. Home dashboard
3. Contract / AI operations status
4. Profit / Settlement
5. Coupon / Partner Mall

Important product rules:
- no sign-up screen inside app
- admin-created account only
- first access is password reset, but for mockup create standard login screen first
- login persists for about 7 days
- home must focus on profit charts, weekly settlement availability, withdraw, cash conversion, reinvestment
- coupon partner icons must appear on home lower section and on a dedicated coupon page
- use Korean labels and realistic example data
```

---

## 9. 화면별 실제 예시 카피 문구

아래 문구는 목업 화면에 바로 사용할 수 있는 한국어 예시 카피다.

### 9-1. 공통 문체 가이드
- 짧고 직관적일 것
- 숫자와 상태가 먼저 보일 것
- B2B지만 너무 딱딱하지 않게
- 금융 앱처럼 정제된 문장 사용

---

## 10. 화면별 상세 프롬프트 + 실제 예시 문구

# 10-1. 로그인 화면

## 화면 목적
승인된 도매파트너만 접근 가능한 폐쇄형 B2B 로그인 화면

## Uizard용 프롬프트
```text
Create a mobile login screen for Picksell Logi, a premium B2B wholesale partner app.

Requirements:
- Korean UI
- minimalist business style
- white background with navy accents
- centered logo on top
- ID input field
- password input field
- large black or navy login button
- “비밀번호 재설정” text link
- no sign up button
- message that this app is only for approved partners
- premium clean mobile layout
```

## 실제 예시 카피
- 로고 하단 서브카피: `승인된 도매파트너 전용 서비스`
- 아이디 플레이스홀더: `아이디를 입력해 주세요`
- 비밀번호 플레이스홀더: `비밀번호를 입력해 주세요`
- 버튼: `로그인`
- 보조 링크: `비밀번호 재설정`
- 하단 안내: `본 서비스는 승인된 파트너만 이용할 수 있습니다`

## 화면 구성 메모
- 회원가입 버튼 없음
- 아주 단순하고 신뢰감 있게
- 스플래시 느낌과 연결되도록 상단 로고를 크게 배치

---

# 10-2. 홈 화면

## 화면 목적
수익률 차트, 정산 가능 금액, 출금/캐시/재매입, 쿠폰 사용처를 한 번에 보여주는 메인 대시보드

## Uizard용 프롬프트
```text
Create the main home dashboard screen for Picksell Logi, a B2B wholesale partner operations app.

Requirements:
- Korean mobile UI
- premium fintech dashboard design
- top summary card with total operating funds and settlement available amount
- strong stock-style profit chart in the center
- show daily expected profit rate and weekly expected profit rate
- show withdraw available, cash conversion, and reinvest action buttons
- lower section should show coupon partner icons by category like food, cafe, convenience store, mart, shopping
- clean white background, navy and blue accents, some mint highlights
- elegant cards and strong information hierarchy
```

## 실제 예시 카피
- 인사 문구: `이일무 파트너님, 오늘도 수익 흐름이 좋습니다`
- 총 운용 자금: `총 운용 자금`
- 금액 예시: `₩ 48,500,000`
- 주간 정산 가능 금액: `이번 주 정산 가능`
- 금액 예시: `₩ 2,350,000`
- 오늘 예상 수익률: `오늘 예상 수익률 +1.8%`
- 이번 주 예상 수익률: `이번 주 예상 수익률 +6.4%`
- 차트 하단 보조 문구: `정산 가능 시점까지 안정적으로 상승 중`
- 액션 버튼1: `출금하기`
- 액션 버튼2: `캐시 전환`
- 액션 버튼3: `바로 재매입`
- 운영 현황 카드 타이틀: `현재 운용 현황`
- AI 매칭 완료: `AI 매칭 완료 ₩ 18,000,000`
- 입고 공증 완료: `입고 공증 완료 ₩ 12,500,000`
- 판매 진행 금액: `판매 진행 중 ₩ 9,300,000`
- 쿠폰 영역 타이틀: `캐시 사용 가능 업체`
- 쿠폰 영역 서브카피: `지금 보유한 캐시로 바로 사용할 수 있어요`
- 전체 보기: `전체 보기`

## 화면 구성 메모
- 가장 중요한 것은 중앙 차트
- 차트 아래에 정산 가능/출금 가능 상태가 바로 보이게
- 하단 쿠폰 아이콘 영역은 업스톤앱처럼 직관적 그리드 형태

---

# 10-3. 계약 / AI 운용 현황 화면

## 화면 목적
내 자금이 실제로 어느 단계까지 운용되고 있는지 보여주는 진행 현황 화면

## Uizard용 프롬프트
```text
Create a mobile screen for contract and AI operation status in a B2B wholesale partner app.

Requirements:
- Korean UI
- show total contract amount card
- show operation stages in a clean timeline
- stages: AI analysis, product matching complete, waiting inbound, inbound certified, contract confirmed
- show amount by stage
- minimal professional dashboard style
- white background, navy/blue accents
```

## 실제 예시 카피
- 화면 타이틀: `계약 / AI 운용 현황`
- 총 계약 금액: `총 계약 금액`
- 금액 예시: `₩ 50,000,000`
- 섹션 타이틀: `진행 단계`
- 상태1: `AI 분석 중`
- 상태2: `상품 매칭 완료`
- 상태3: `입고 대기`
- 상태4: `입고 공증 완료`
- 상태5: `계약 확정`
- 최근 진행 항목 타이틀: `최근 진행 건`
- 보조 문구: `내 자금이 실제 계약과 입고 단계로 어떻게 이동하는지 확인하세요`

## 화면 구성 메모
- 세로 타임라인이나 단계형 진행 UI 권장
- 카드 숫자보다 단계 이해가 쉬워야 함

---

# 10-4. 수익 / 정산 화면

## 화면 목적
일/주 수익률, 정산 가능 금액, 출금, 캐시 전환, 즉시 재매입을 실행하는 화면

## Uizard용 프롬프트
```text
Create a premium mobile profit and settlement screen for Picksell Logi.

Requirements:
- Korean UI
- fintech style layout
- large daily and weekly profit chart
- cards for expected daily profit, weekly expected profit rate, confirmed profit, settlement available amount
- clear action buttons for weekly settlement request, withdraw, cash conversion, reinvest now
- elegant and structured dashboard with navy, blue, mint accents
```

## 실제 예시 카피
- 화면 타이틀: `수익 / 정산`
- 일 예상 수익: `오늘 예상 수익`
- 금액 예시: `₩ 185,000`
- 일 예상 수익률: `+1.8%`
- 주간 예상 수익: `이번 주 예상 수익`
- 금액 예시: `₩ 2,350,000`
- 주간 예상 수익률: `+6.4%`
- 누적 확정 수익: `누적 확정 수익`
- 금액 예시: `₩ 8,420,000`
- 주간 정산 가능 금액: `주간 정산 가능 금액`
- 금액 예시: `₩ 2,350,000`
- 정산 버튼: `주 단위 정산 신청`
- 출금 버튼: `출금 신청`
- 캐시 버튼: `캐시 전환`
- 재매입 버튼: `즉시 재매입`
- 보조 문구: `정산 완료 후 출금 가능 상태로 전환됩니다`

## 화면 구성 메모
- 홈보다 액션 중심
- 버튼 4개 우선순위가 잘 보여야 함
- 금융 화면처럼 보이되 과도하게 복잡하면 안 됨

---

# 10-5. 쿠폰 / 제휴몰 화면

## 화면 목적
캐시 포인트를 실제 사용할 수 있는 브랜드와 쿠폰을 보여주는 혜택 화면

## Uizard용 프롬프트
```text
Create a coupon and partner mall mobile screen for Picksell Logi.

Requirements:
- Korean UI
- top card showing cash balance
- category tabs for food, cafe, convenience store, mart, shopping, beauty, online mall
- icon grid of partner brands
- recommended coupon cards
- badge labels like 인기, 신규, 사용 가능
- slightly brighter lifestyle feel but still premium and clean
```

## 실제 예시 카피
- 화면 타이틀: `쿠폰 / 제휴몰`
- 캐시 잔액: `보유 캐시`
- 금액 예시: `1,280,000P`
- 서브 문구: `캐시로 바로 교환 가능한 혜택을 확인해 보세요`
- 카테고리: `전체 / 외식 / 카페 / 편의점 / 마트 / 쇼핑 / 생활 / 온라인몰`
- 추천 섹션: `추천 쿠폰`
- 인기 섹션: `인기 사용처`
- 카드 문구 예시1: `스타벅스 아메리카노`
- 카드 문구 예시2: `이마트 금액권`
- 카드 문구 예시3: `배달의민족 상품권`
- 필요 캐시: `필요 캐시 30,000P`
- 사용 가능 배지: `사용 가능`
- 인기 배지: `인기`
- 신규 배지: `신규`
- CTA: `교환하기`

## 화면 구성 메모
- 브랜드 아이콘이 핵심
- 홈보다 더 밝고 친숙해도 되지만 너무 커머스 앱처럼 가면 안 됨

---

## 11. 1차 목업용 화면별 우선순위

### 최우선
- 로그인
- 홈
- 수익 / 정산

### 신뢰 보강
- 계약 / AI 운용 현황

### 혜택 확장
- 쿠폰 / 제휴몰

---

## 12. Uizard에 바로 붙여넣을 최종 프롬프트 세트

### A. 5개 화면 한번에 생성
```text
Create 5 connected mobile app screens for Picksell Logi, a Korean B2B wholesale partner operations app.

This is not a shopping app. It is a premium mobile dashboard for wholesale partners to monitor operating funds, AI-driven contract operations, inbound certification, profit charts, weekly settlement, cash conversion, reinvestment, and coupon partners.

Visual style:
- premium fintech app
- white background
- navy, blue, and mint color accents
- clean Korean mobile UI
- elegant cards
- stock-app-like profit charts
- trustworthy B2B dashboard
- use Picksell Logi brand tone

Create these screens:
1. Login screen with logo, ID, password, login button, password reset link, no sign-up
2. Home dashboard with total operating funds, weekly settlement available amount, daily and weekly profit charts, withdraw/cash/reinvest buttons, lower coupon partner icon section
3. Contract / AI operation status screen with timeline steps and amounts
4. Profit / Settlement screen with profit charts, settlement available amount, withdraw, cash conversion, reinvestment actions
5. Coupon / Partner Mall screen with cash balance card, category tabs, brand icon grid, coupon cards, badges like 인기 신규 사용 가능

All labels should be in Korean and use realistic example numbers.
```

### B. 홈 화면만 다시 생성
```text
Create a premium Korean mobile home dashboard for Picksell Logi.
Show total operating funds, weekly settlement available amount, strong line chart for expected profit rates, daily expected profit rate, weekly expected profit rate, withdraw button, cash conversion button, reinvest now button, and a lower section with coupon partner icons by category. Use a white background with navy, blue, and mint accents. Make it look like a stock app mixed with a B2B operations dashboard.
```

### C. 수익 / 정산 화면만 다시 생성
```text
Create a Korean mobile profit and settlement screen for a premium B2B operations app. Show daily expected profit, daily expected profit rate, weekly expected profit, weekly expected profit rate, confirmed profit, weekly settlement available amount, and action buttons for weekly settlement request, withdraw, cash conversion, and reinvestment. Use elegant fintech dashboard styling.
```

### D. 쿠폰 / 제휴몰 화면만 다시 생성
```text
Create a Korean mobile coupon and partner mall screen for Picksell Logi. Show cash balance at the top, category tabs, a grid of partner brand icons, recommended coupon cards, and badges like 인기, 신규, 사용 가능. The style should be clean and premium, slightly brighter than the finance dashboard but still consistent with the brand.
```

---

## 13. 생성 후 체크리스트

### 필수 확인
- 회원가입 버튼이 들어가면 안 됨
- 홈에서 차트가 가장 먼저 보여야 함
- 홈 하단에 쿠폰 사용 가능 업체 아이콘이 보여야 함
- 수익/정산 화면에 출금, 캐시 전환, 재매입 버튼이 모두 있어야 함
- 쿠폰 화면에 카테고리 탭과 아이콘 그리드가 있어야 함
- 전체 톤이 일반 쇼핑앱보다 더 신뢰형 B2B 느낌이어야 함

### 수정 권장
- 차트가 약하면 홈을 다시 생성
- 쿠폰 화면이 너무 캐주얼하면 톤을 더 프리미엄하게 수정
- 로그인 화면에 회원가입 링크가 생기면 제거

---

## 14. 발표용 시연 흐름

영업파트너에게 보여줄 때는 아래 흐름이 가장 자연스럽다.

1. 로그인  
2. 홈에서 총 운용 자금과 수익률 차트 확인  
3. 수익 / 정산 화면에서 출금/캐시/재매입 설명  
4. 계약 / AI 운용 현황에서 실제 운영 구조 설명  
5. 쿠폰 / 제휴몰 화면에서 캐시 활용처 제시

---

## 15. 마지막 추천

이번 1차는 **Uizard로 빠르게 여러 시안을 본 뒤**,  
가장 괜찮은 결과를 기준으로 **Figma에서 정리**하는 방식이 가장 효율적이다.

무료로도 시작은 가능하지만, 반복 생성과 비교를 많이 하려면 유료 플랜이 훨씬 편하다.
