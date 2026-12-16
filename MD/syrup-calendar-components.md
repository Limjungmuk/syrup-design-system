# Syrup Design System — Calendar 컴포넌트

| 항목 | 값 |
| --- | --- |
| Figma File | [Syrup_Design-System](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13336-43625) |
| Page / Section | Calendar 페이지 · Master `13339:43627` |
| Guidelines | [5개 가이드라인](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13402-7403) |
| Usage | [A–D 예제](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13402-7404) |
| 기준일 | 2026-12-16 |
| 관련 문서 | [Bottom Sheet](syrup-bottom-sheet-components.md) · [List Header](syrup-list-header-components.md) · [디자인 토큰](syrup-design-tokens.md) |

> **날짜나 기간을 선택하고, 날짜별 리워드·칼로리 기록을 확인하는 컴포넌트예요.**

## 구성 한눈에 보기

| 컴포넌트 | 노드 | 구성 |
| --- | --- | --- |
| Calendar | `13395:3519` | Type=Date / Range / Record × Rows=4 / 5 / 6, 9종 |
| Calendar / Week | `13524:3287` | Type=Reward / Calories, 2종 |
| .primitive / Calendar / Date / Basic | `13393:1512` | 기본 날짜·선택·다른 달·기간 연결 상태, 8종 |
| .primitive / Calendar / Record | `13393:1555` | Layout=Month / Week × State 5종, 10종 |
| Bottom Sheet / Body / Calendar | `13427:74376` | 바텀시트 Body에 교체하는 Calendar 본문 |

## Calendar — 월간 컴포넌트

### Properties

| Property | Type | Default | Options / 역할 |
| --- | --- | --- | --- |
| Type | VARIANT | Date | Date: 날짜 하나 / Range: 시작·종료일 / Record: 기록 확인 |
| Rows | VARIANT | 4 | 4 / 5 / 6 · 실제 월의 주 수 |

월간은 캘린더 본문만 포함해요. 월 표시·월 이동·닫기는 Bottom Sheet의 Title을 사용해요. 제목과 월 이동 버튼 묶음 사이, 이전·다음 버튼 사이 간격은 각각 12px(Spacing/300)이에요. 아이콘은 20×20이며 Arrow 묶음은 52×20이에요. 웹에서 월 제목 너비는 같은 해 12월을 기준으로 고정해 월 변경 시 버튼 위치를 유지해요. 실제 달력 계산으로 요일과 날짜를 맞추며, 다른 달 날짜는 OutsideMonth로 구분해요. 선택 불가라는 의미와 혼동하지 않아요.

| Type | 폭 | 4주 높이 | 5주 높이 | 6주 높이 |
| --- | --- | --- | --- | --- |
| Date / Range | 294 | 210 | 258 | 306 |
| Record | 294 | 194 | 238 | 282 |

## Calendar / Week — 주간 컴포넌트

| Type | 노드 | 헤더 | 제목 크기 | 헤더 상하 여백 | 기본 크기 |
| --- | --- | --- | --- | --- | --- |
| Reward | `13524:3204` | 내 복주머니 기록 · 받은 보상 합계 | 17px | 0 | 294×88 |
| Calories | `13395:3691` | 기준 날짜 · 알림 상태 | 19px | 6 | 294×102 |

카드 안의 기록 섹션 제목과 독립적인 조회 기준 날짜의 위계에 맞춘 구성이에요. 여백은 Calendar / Week의 헤더 래퍼에 있으며 List Header 자체의 상하 패딩을 바꾸지 않아요. 두 타입은 같은 Record의 Layout=Week 셀을 공유해요.

날짜·요일 라벨은 Record 밖의 Labels 행에 따로 배치해요. 왼쪽 스와이프는 다음 주, 오른쪽 스와이프는 이전 주로 이동하며, 헤더와 날짜·값·상태를 함께 갱신해요.

## Record — 공유 날짜 셀

| Property | Type | 값 / 역할 |
| --- | --- | --- |
| Layout | VARIANT | Month / Week |
| State | VARIANT | OutsideMonth / Disabled / Recorded / Today / Reward |
| Date | TEXT | 날짜 숫자 |
| Value | TEXT | 보상 금액 또는 섭취 칼로리 |

| Layout | 규격 | 표현 |
| --- | --- | --- |
| Month | 38×38 · 원형 | 날짜와 값을 셀 안에 표시 |
| Week | 36×36 · 라운드 16 | 값·오늘·날짜·복주머니 표시, 라벨은 외부 |

Recorded는 실제 기록, Disabled는 기록이 없는 날짜, Today는 오늘, Reward는 받을 수 있는 보상이에요. OutsideMonth는 다른 달 날짜를 구분해요. 기록 없음과 실제 값 0은 구분하고, 기록이 없다고 숫자 0을 넣지 않아요.

날짜 셀의 금액만 1,000금 미만은 그대로, 1,000금부터 천·만 단위로 표시해요. 예: 200금 / 2천금 / 1.2천금 / 1만금. 단위 아래 값은 소수로 표시해 실제 금액을 유지해요. 헤더 합계와 안내 문장에서는 1,400금처럼 전체 금액을 표시해요. 칼로리는 금액 축약 규칙을 적용하지 않고 kcal 단위를 화면에서 안내해요.

## 가이드라인

### 1. 날짜를 선택할 때와 기록을 확인할 때 구분해서 사용해요

기본형은 날짜 하나나 기간을 선택할 때 사용해요. 기록형은 날짜별 리워드나 칼로리 등의 값을 확인할 때 사용해요.

[Figma 가이드라인 1](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13402-8105)

### 2. 날짜 하나는 Date, 기간은 Range를 사용해요

예약일·조회일처럼 날짜 하나를 고를 때는 Date를 사용해요. 조회기간·이용기간처럼 시작일과 종료일을 정할 때는 Range를 사용해요.

[Figma 가이드라인 2](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13402-8124)

### 3. 월간·주간과 기록 용도에 맞게 사용해요

월간 기록은 Calendar의 Type=Record, 주간 기록은 Calendar / Week를 사용해요. 주간 리워드는 Type=Reward로 기록 제목 17px·보상 합계·헤더 상하 여백 0을, 칼로리는 Type=Calories로 기준 날짜 19px·알림 상태·상하 여백 6을 사용해요. 카드 안의 제목과 독립적인 기준 날짜의 위계에 맞춘 구성이에요. 두 타입은 같은 Record의 Layout=Week 셀을 공유하고 날짜·요일 라벨은 셀 밖에 배치해요. 주간은 왼쪽 스와이프로 다음 주, 오른쪽 스와이프로 이전 주로 이동해요. 식단 기록의 주간은 오늘이 속한 주까지만 이동하고, 이번 주에서는 이전 주로만 넘겨요.

[Figma 가이드라인 3](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13488-3732)

### 4. 보상과 기록 상태를 구분해요

받은 보상은 Recorded로 금액을, 받을 수 있는 보상은 Reward로 표시해요. 기록 상태는 기록 있음(Recorded)·기록 없음(Disabled)·오늘(Today)을 구분해요. 기록이 없는 날은 날짜만 표시하며 실제 값 0과 구분해요. 날짜 셀의 보상 금액은 1,000금 미만이면 그대로, 1,000금부터는 천·만 단위로 줄여 표시해요(200금·2천금·1.2천금·1만금). 단위 아래 값은 소수로 표시해 실제 금액을 유지해요. 헤더 합계와 안내 문장에서는 1,400금처럼 전체 금액을 표시해요.

[Figma 가이드라인 4](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13402-8159)

### 5. 주 수가 달라져도 바텀시트 하단을 유지해요

월간 달력은 바텀시트의 Body에 Calendar 컴포넌트를 넣어 사용해요. 상단의 월 표시와 이전·다음 달 이동 버튼은 바텀시트의 Title을 사용해요. 제목과 버튼 묶음 사이, 두 이동 버튼 사이 간격은 각각 12px로 유지해요. 캘린더는 너비 Fill·높이 Hug로 설정해 4·5·6주에 맞춰 높이가 바뀌도록 해요. 바텀시트는 화면 하단에 고정해 위쪽으로 늘어나며, 최대 높이를 넘으면 본문을 스크롤해요. 조회 가능한 기간이 정해져 있으면 범위 밖 이동 버튼을 비활성화해요. 식단 기록은 오늘이 속한 달까지만 조회하고, 이번 달에서는 다음 달 버튼을 비활성화해요.

[Figma 가이드라인 5](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13475-3816)

## Usage

### A. 날짜 하나를 선택해요

예약일·조회 기준일처럼 하나의 날짜를 지정할 때 사용해요. 선택된 날짜는 채운 원으로 표시해요.

[Figma 예제](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13402-7405)

### B. 시작일과 종료일을 선택해요

연속된 기간을 지정할 때 사용해요. 양 끝 날짜를 강조하고, 사이 날짜는 연결된 배경으로 표시해요.

[Figma 예제](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13402-7578)

### C. 날짜별 리워드를 확인해요

주간은 Calendar / Week의 Type=Reward를 사용해요. 제목은 ‘내 복주머니 기록’ 17px, 우측은 받은 보상의 합계이며 헤더 상하 여백은 0이에요. 날짜 셀의 금액만 1,000금부터 천·만 단위로 줄여 표시하고(200금·2천금·1.2천금·1만금), 헤더 합계와 안내 문장은 1,400금처럼 전체 금액을 표시해요. 전체 기록은 월간으로 보여주고, 주간은 왼쪽 스와이프로 다음 주·오른쪽 스와이프로 이전 주로 이동해요.

[Figma 예제](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13402-7751)

### D. 날짜별 칼로리를 확인해요

주간은 Calendar / Week의 Type=Calories를 사용해요. 헤더에는 기준 날짜 19px, 우측에는 알림 설정 상태를 표시하고 헤더 상하 여백은 6이에요. 리워드와 같은 Record 셀의 Value를 바꿔 섭취 칼로리(kcal)를 표시하며, 기록 없음과 실제 0kcal를 구분해요. 주간은 왼쪽 스와이프로 다음 주·오른쪽 스와이프로 이전 주로 이동해요. 월간 바텀시트는 오늘이 속한 달까지만 이동할 수 있어요. 이번 달에서는 다음 달 버튼을 비활성화하고, 과거 달에서는 다시 활성화해요. 비활성 화살표는 Gray_600이며 클릭·키보드 실행을 막고 기본 커서를 유지해요. 주간은 오늘이 속한 주까지만 이동할 수 있어요. 이번 주에서는 이전 주로만 이동하고, 과거 주에서 앞으로 돌아올 때도 이번 주에서 멈춰요.

[Figma 예제](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13402-7928)

## Bottom Sheet 조합

Body INSTANCE_SWAP에 Bottom Sheet / Body / Calendar를 선택해요. 본문 기본 폭은 340, Padding은 10 / 24 / 0 / 24이고 내부 Calendar는 너비 Fill(292), 높이 Hug를 사용해요. 월 제목·이전/다음 달 버튼·닫기는 시트의 Title을 사용해 중복 헤더를 만들지 않아요. 4·5·6주에 맞춰 본문 높이가 달라져도 시트 하단은 유지하고 위쪽으로 늘어나요. 최대 높이를 넘으면 본문만 스크롤해요. 버튼이 없을 때는 시트 내부 하단 여백 16을 유지해요.

## 웹 상단 시연

목록 커버와 상세 상단은 Web / Preview 원본 13427:77218의 기간 선택 바텀시트를 기준으로 해요. 목록은 해당 원본을 WebP로 내보내 사용해요.
상세 상단은 브라우저의 실제 오늘 날짜가 속한 달을 표시하고, 오늘부터 7일(오늘 포함, 종료일=오늘+6일)을 기본 선택해요. 첫 클릭은 시작일, 두 번째 클릭은 종료일이에요. 시작일보다 앞선 종료일을 선택하면 앞뒤를 정렬해 유효한 기간으로 표시하고, 기간 선택 후 다시 클릭하면 새 시작일을 설정해요. 날짜·요일과 월의 4·5·6주는 실제 달력으로 계산해요. Figma 원본 예제의 고정 날짜를 덮어쓰지 않아요.

## 적용 기준

- 월간의 달력 본문과 바텀시트 헤더를 중복 생성하지 않아요.
- Record 셀을 Reward·Calories별로 복제하지 않아요.
- 주간 날짜 라벨은 셀 밖에서 관리해요.
- 주간·월간 예제의 날짜·값·상태는 같은 기록을 기준으로 맞춰요.
- Date의 Today 속성은 현재 별도 표시와 연결되어 있지 않으므로 오늘 표시가 있다고 안내하지 않아요.
