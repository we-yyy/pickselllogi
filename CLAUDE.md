# VIP 프로젝트 — 픽셀로지 도매파트너 앱

## 디자인 레퍼런스
- **핵심 레퍼런스 앱** (m.sktuniverse.co.kr) 을 핵심 레퍼런스로 사용
- 화이트 기반, 블랙 포인트, 둥근 카드(radius 30px), 볼드 타이틀 + 깔끔한 본문
- 참조 URL:
  - https://m.sktuniverse.co.kr/ (홈/발견)
  - https://m.sktuniverse.co.kr/use (이용 현황)
  - https://m.sktuniverse.co.kr/category (카테고리)
  - https://m.sktuniverse.co.kr/my (마이페이지)
  - https://m.sktuniverse.co.kr/product/detail?prdId=PR00000620 (상품 상세)
  - https://m.sktuniverse.co.kr/search (검색/상품 선택)

## 상세 스펙 문서
- `docs/specs/` 폴더에 플로우별 상세 MD 파일
  - `01.front_flow_login_detailed_v3_revised.md` — 로그인
  - `02.front_flow_home_detailed_v2.md` — 홈 대시보드
  - `03.front_flow_profit_settlement_detailed_v2.md` — 수익/정산
  - `04.front_flow_contract_ai_detailed_v2.md` — 계약/AI 운용
  - `05.front_flow_coupon_mall_detailed_v2.md` — 쿠폰/제휴몰
  - `07.front_flow_inbound_pallet_detailed_v2.md` — 입고/파레트
  - `08.front_flow_inventory_sales_detailed_v2.md` — 재고/판매
  - `09.front_flow_my_detailed_v2.md` — 마이페이지
- `docs/pixellogy_uizard_mockup_final_guide.md` — 통합 목업 가이드

## 디자인 규칙
- 금액 표기: `28,500,000원` (₩ 기호 사용 안 함, 숫자 뒤에 '원')
- 디자인 시스템 상세: `design-system.md` 참고
- 아이콘셋: Phosphor
- 타이틀 폰트: A2Z / 본문 폰트: Pretendard Variable
- 섹션 간 구분: 그레이 배경 전환으로 처리 (thick divider 남발 금지)
- 화면 프레임 gap: 0, 각 섹션이 자체 padding으로 간격 관리
- 카드 섹션 내부 구분: $gray-3 bottom border 1px + padding 16px

## 완성된 화면 (변경 금지 — 수정 시 반드시 유저 확인)
- **Home (c9oMC)**: 기준 화면. 모든 페이지의 간격/구조 레퍼런스.
- **ProfitSettlement (2VS7y)**: 수익/정산
- **ContractAI (bI9V9)**: 계약/AI 운용
- **CouponMall (1JWZZ)**: 쿠폰/제휴몰
- **InboundPallet (S4DjA)**: 입고/파레트
- **InventorySales (C2lJX)**: 재고/판매
- **MyPage (fnVXB)**: 마이페이지
- **Notification (6niKc)**: 알림
- **Notification_Empty (QCeZQ)**: 알림 빈 상태
- **Splash (9uSV4)**: 스플래시
- **Login (Wcw5Z)**: 로그인 (기본 상태)
- **Login - input (GKVh0)**: 로그인 (입력/에러 상태)
- **FirstPassword (ICGzZ)**: 최초 접속 비밀번호 설정
- **ResetPassword (3pLQb)**: 비밀번호 재설정

## 헤더 규칙
- 탭바 페이지 (Home, 수익·정산, 계약, 입고, 마이): 로고 + 벨 아이콘 (백버튼 없음)
- 서브 페이지 (쿠폰·제휴몰, 재고·판매): 백버튼 + 타이틀 + 벨 아이콘
- 알림: 타이틀 + X 닫기 (우측)
- 비밀번호 설정/재설정: 백버튼만 (타이틀/벨 없음)
- 벨 아이콘 우상단 빨간 점(10px): 읽지 않은 알림 표시

## 탭바 활성 규칙
- 쿠폰·제휴몰: 홈 탭 활성
- 재고·판매: 입고 탭 활성

## 디자인 기준
- **Home이 모든 페이지의 기준**. 간격, 패딩, 컴포넌트 사용 방식, 섹션 구조 등은 반드시 Home을 참고하여 동일하게 적용할 것.

---

## 디자인 워크플로우 규칙 (메모리에서 통합)

### 간격 시스템
- padding/gap은 **8의 배수 기본**, 예외적으로 4의 배수까지 허용
- 5의 배수(10, 20 등)나 기타 값(7, 14 등)은 사용 금지
- 단, ListRow 내부 WLPAP padding `[20,0]`은 예외적으로 허용
- 작업 후 `search_all_unique_properties`로 검증할 것

### 섹션 간격 선제 적용
- 간격을 처음부터 디테일하게 잡을 것. 사후 수정 반복 금지
- Phase 1에서 전체 spacing 전략을 확정한 뒤 콘텐츠 작업 시작
- `snapshot_layout`으로 실제 간격 검증 후 다음 Phase로 넘어갈 것

### 카드 내부 컴포넌트 조합
- 관련 있는 컴포넌트(예: timeline + key-value 행)는 하나의 카드 프레임 안에 함께 구성
- 카드 안에서 `$gray-3` border로 섹션 구분

### ListRow 그룹화 규칙
- 연속된 ListRow(yt2xF)는 별도 frame(layout: vertical, gap 없음)으로 그룹화
- 부모 섹션: gap 16, padding 24
- ListRow 인스턴스: padding 0 (외부 여백은 부모가 관리)
- ListRow 내부 WLPAP: padding [20,0]

### 텍스트 링크/아웃라인 버튼 스타일
- $primary 색상, 16px, 가운데 정렬의 텍스트 링크/아웃라인 버튼 라벨은 Pretendard Variable **Medium(500)** 사용
- Bold(700)가 아님에 주의

### 작업 시 주의사항
- 컴포넌트 인스턴스의 간격/스타일을 임의로 바꾸지 말 것
- 인스턴스에서 변경한 내용은 컴포넌트에 반영해야 하는지 유저에게 확인
- 구조 변경(그룹핑, 래퍼 추가) 시 기존 레이아웃을 절대 깨지 않을 것
- 이미지 크기 계산 시 원본 비율을 정확히 계산할 것 (대충 추정 금지)
- 유저가 직접 수정한 내용은 반드시 확인하고 기억할 것
- SVG는 Pencil에서 이미지 fill로 렌더링 안 됨 → PNG 사용
