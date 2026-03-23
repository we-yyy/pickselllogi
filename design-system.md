# Design System Specification
버전: v1.0
용도: 모바일 앱 디자인 시스템 (Pencil 기반)

---

## 1. 컬러

### Primary
| 이름 | 변수 | Hex | 용도 |
|------|------|-----|------|
| Primary | `$primary` | #00127B | 메인 포인트, 배지, 강조 |
| Primary Light | `$primary-light` | rgba(0,18,123,0.05) | 연한 배지 배경 |
| Sub | `$sub` | #22D3EE | 보조 포인트, 테스트 후 확정 |

### Neutral
| 이름 | 변수 | Hex | 용도 |
|------|------|-----|------|
| Black | `$black` | #000000 | 텍스트, Primary 버튼 배경 |
| Gray-0 | `$gray-0` | #EEEEEE | 비활성 배경, 보더 |
| Gray-1 | `$gray-1` | #A0A0A0 | 보조 텍스트, 캡션 |
| Gray-2 | `$gray-2` | #CBCBCB | 비활성 텍스트, 약한 보더 |
| Gray-3 | `$gray-3` | #F6F6F6 | 배경, 구분선, Flat 카드 |
| White | `$white` | #FFFFFF | 기본 배경 |

### Status
| 이름 | 변수 | Hex | 용도 |
|------|------|-----|------|
| Success | `$success` | #10B981 | 완료, 성공 |
| Error | `$error` | #EF4444 | 에러, 실패 |
| Warning | `$warning` | #F59E0B | 경고, 주의 |

---

## 2. 타이포그래피

### 폰트
- **타이틀용**: A2Z (Hero, Page Title)
- **본문용**: Pretendard Variable (Section Title 이하 전부)

### 스케일
| 역할 | 폰트 | 사이즈 | 웨이트 | 용도 |
|------|------|--------|--------|------|
| Hero Title | A2Z | 28px | 700 | 스플래시, 메인 타이틀 |
| Page Title | A2Z | 24px | 700 | 페이지 제목 |
| Section Title | Pretendard Variable | 18px | 700 | 섹션 제목, 카드 내 제목 |
| Body | Pretendard Variable | 16px | 400 | 본문, 설명 |
| Button | Pretendard Variable | 16px | 700 | 버튼 라벨 |
| Caption | Pretendard Variable | 14px | 500 | 보조 텍스트, 날짜, 상태 |
| Micro | Pretendard Variable | 10px | 500 | 배지, 탭 라벨 |

---

## 3. 간격 위계

핵심 원칙: **관련 요소는 가깝게, 다른 그룹은 멀게 (근접성 원칙)**

| 값 | 변수 | 언제 쓰는가 |
|----|------|-------------|
| 4px | `$spacing-tight` | 같은 그룹 내 밀착 (라벨↔hex, 컴포넌트↔상태라벨) |
| 8px | `$spacing-text` | 텍스트 기본 간격 (같은 그룹 내) |
| 10px | `$spacing-card-gap` | 카드 간 간격 |
| 16px | — | 같은 타입의 변형 간 구분 (Default↔Disabled) |
| 20px | `$spacing-section` | 섹션 타이틀↔콘텐츠 |
| 24px | `$spacing-page` | 좌우 패딩, 카드 내부 패딩 |
| 60px | — | 대 섹션 간 간격 (디자인 시스템 프레임 내) |

### 적용 규칙
- 컴포넌트 + 그 상태 라벨 → **4px**
- 라벨 + 값(같은 의미 그룹) → **4px**
- 타이틀 → 해당 콘텐츠 → **8px**
- 변형 간 (Default → Disabled) → **16px**
- 카드 내부 라벨+값 그룹 → 보조 텍스트 → **16px**

---

## 4. 라운드

| 값 | 변수 | 용도 |
|----|------|------|
| 30px | `$radius-card` | 카드 (Elevated, Flat, Outlined 통일) |
| 35px | `$radius-button` | 버튼 |
| 30px | `$radius-input` | 입력 필드 (일반) |
| 18px | `$radius-input-sm` | 입력 필드 (작은) |
| 20px | `$radius-thumb` | 썸네일 |
| 4px | `$radius-badge-sm` | 배지 (작은) |
| 12px | `$radius-badge-pill` | 배지 (pill) |

---

## 5. 그림자

**규칙: 1종만 사용, 7% 불투명도로 통일**

| 용도 | 값 |
|------|-----|
| 공통 | `0 4px 15px rgba(0,0,0,0.07)` |

---

## 6. 컴포넌트

### 6-1. 버튼

**Primary**
- 배경: `$black` / 텍스트: `$white`, 14px Bold
- 패딩: 16px 20px / 라운드: 35px
- 비활성: 배경 `$gray-0`, 텍스트 `$gray-1`

**Secondary**
- 배경: `$white` / 보더: 1px `$gray-0`
- 텍스트: `$black`, 14px Bold
- 패딩: 7px 14px / 라운드: 30px

**Text Link**
- 배경 없음 / 텍스트: `$black`, 12px Bold, 밑줄
- 비활성: 텍스트 `$gray-1`, 밑줄 `$gray-1`

### 6-2. 카드

**Elevated** — 그림자 카드
- 배경: `$white` / 그림자: 0 4px 15px rgba(0,0,0,0.1)
- 라운드: 30px / 패딩: 24px
- 내부: 라벨+값 그룹(gap:4) → 보조 텍스트(gap:16)

**Flat** — 배경 카드
- 배경: `$gray-3` / 그림자 없음
- 라운드: 30px / 패딩: 20px

**Outlined** — 보더 카드
- 배경: `$white` / 보더: 1px `$gray-0`
- 선택 시: 보더 2px `$black` + 그림자
- 라운드: 30px / 패딩: 20px

### 6-3. 배지

| 타입 | 배경 | 텍스트 | 라운드 |
|------|------|--------|--------|
| Black | `$black` | `$white` | 4px |
| Gray | rgba(0,0,0,0.03) | rgba(0,0,0,0.5) | 4px |
| Blue | `$primary` | `$white` | 4px |
| Blue Light | `$primary-light` | `$primary` | 4px |
| Pill | `$primary` | `$white` | 30px (완전 둥근) |

공통: 10px Medium, 패딩 3px 5px

### 6-4. 입력 필드

**기본**: 배경 `$gray-3`, 보더 2px transparent, 라운드 30px, 패딩 24px
**포커스**: 배경 `$white`, 보더 2px `$black`, 그림자 추가
**에러**: 보더 2px `$error`, 그림자 추가, 에러 텍스트 `$error` 12px

### 6-5. 헤더

- 높이: 64px / 패딩: 18px
- 좌: 뒤로가기 아이콘 24px
- 중앙: 타이틀 Pretendard 16px Medium
- 우: 액션 아이콘 24px, 간격 12px

### 6-6. 하단 탭

- 배경: rgba(255,255,255,0.8) + blur(20px)
- 5개 탭: 홈 / 계약 / 입고 / 수익·정산 / 마이
- 아이콘: Phosphor, 24px
- 라벨: 10px Bold
- 활성: opacity 1 / 비활성: opacity 0.3

### 6-7. List Row

- 패딩: 20px 24px
- 좌: 타이틀(14px Bold) + 서브(12px Medium, gray-1), gap 4px
- 우: 화살표 아이콘 (caret-right, 18px, gray-2)
- 하단: 1px 구분선 (`$gray-3`)

### 6-8. 카드 내부 리스트 (KeyValue)

카드 안에 KeyValue 행이 들어갈 때의 패딩 규칙:

| 위치 | 컴포넌트 | 패딩 | 구분선 |
|------|---------|------|--------|
| 첫 번째 행 | `ListRow/KeyValue/First` | `[0, 24, 16, 24]` | bottom 1px `$gray-3` |
| 중간 행 | `ListRow/KeyValue` | `[16, 24]` | bottom 1px `$gray-3` |
| 마지막 행 | `ListRow/KeyValue/Last` | `[16, 24, 0, 24]` | 없음 |

- 카드 자체 padding: 24px
- 첫 번째 행은 위 패딩 없음 (카드 padding이 대신함)
- 마지막 행은 아래 패딩 없음 (카드 padding이 대신함)
- 마지막 행은 구분선 없음
- 리스트 아래 버튼(전체보기 등)이 있을 경우: 버튼과의 간격 24px

### 6-9. 구분선

- Thin: 1px `$gray-3`
- Thick: 10px `$gray-3`

### 6-9. 토스트

- 배경: rgba(0,0,0,0.75) + blur(15px)
- 텍스트: `$white`, 14px Bold
- 라운드: 20px / 패딩: 12px 40px

---

## 7. 표기 규칙

- **금액**: `28,500,000원` (₩ 기호 사용 안 함, 숫자 뒤에 '원')
- **아이콘셋**: Phosphor

---

## 8. 다른 프로젝트에서 재사용 시

바꿀 것:
1. 컬러 변수 (Primary, Sub, Status 컬러)
2. 폰트 (A2Z → 원하는 타이틀 폰트, Pretendard → 원하는 본문 폰트)
3. 라운드 체계 (프로젝트 톤에 따라 조절 — 둥근 톤이면 현재 유지, 날카로운 톤이면 전체 축소)
4. 탭 구성 (이름, 아이콘, 개수)

유지할 것:
- 간격 위계 체계 (4/8/16/20/24px)
- 그림자 체계
- 컴포넌트 구조와 상태 정의
- 근접성 원칙 기반 간격 규칙
