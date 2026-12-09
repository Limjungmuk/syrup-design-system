# Syrup Design System — Result 컴포넌트

| 항목 | 값 |
| --- | --- |
| Figma File | [Syrup_Design-System](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System) |
| Page / Section | `Result` 페이지 → [Result 섹션 `8461:11952`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=8461-11952) |
| 섹션 크기 | 1440 × 2431 |
| 컴포넌트 수 | **3개** (Master 1 · Child Item 2) |
| Variant 총수 | **25개** (Result 4 · Icon 16 · Image 5) |
| 기준일 | 2026-12-09 (Type=Content / Page·아이콘 선택·가이드라인 6개·대표 예제 9개) |
| 관련 문서 | [syrup-design-tokens.md](syrup-design-tokens.md) · [syrup-ad-components.md](syrup-ad-components.md) · [syrup-alert-components.md](syrup-alert-components.md) · [syrup-badge-components.md](syrup-badge-components.md) · [syrup-banner-components.md](syrup-banner-components.md) · [syrup-border-components.md](syrup-border-components.md) · [syrup-bottom-cta-components.md](syrup-bottom-cta-components.md) · [syrup-bottom-info-components.md](syrup-bottom-info-components.md) · [syrup-bottom-sheet-components.md](syrup-bottom-sheet-components.md) · [syrup-bubble-components.md](syrup-bubble-components.md) · [syrup-button-components.md](syrup-button-components.md) · [syrup-card-components.md](syrup-card-components.md) · [syrup-checkbox-components.md](syrup-checkbox-components.md) · [syrup-chip-components.md](syrup-chip-components.md) · [syrup-dialog-components.md](syrup-dialog-components.md) · [syrup-dim-components.md](syrup-dim-components.md) · [syrup-grid-list-components.md](syrup-grid-list-components.md) · [syrup-grid-scroll-components.md](syrup-grid-scroll-components.md) · [syrup-header-components.md](syrup-header-components.md) · [syrup-icon-button-components.md](syrup-icon-button-components.md) · [syrup-indicator-components.md](syrup-indicator-components.md) · [syrup-keypad-components.md](syrup-keypad-components.md) · [syrup-label-components.md](syrup-label-components.md) · [syrup-list-footer-components.md](syrup-list-footer-components.md) · [syrup-list-header-components.md](syrup-list-header-components.md) · [syrup-list-row-components.md](syrup-list-row-components.md) · [syrup-loader-components.md](syrup-loader-components.md) · [syrup-lottie-components.md](syrup-lottie-components.md) · [syrup-product-grid-components.md](syrup-product-grid-components.md) · [syrup-product-list-components.md](syrup-product-list-components.md) · [syrup-product-scroll-components.md](syrup-product-scroll-components.md) · [syrup-progress-stepper-components.md](syrup-progress-stepper-components.md) · [syrup-radio-components.md](syrup-radio-components.md) · [syrup-search-field-components.md](syrup-search-field-components.md) · [syrup-stepper-components.md](syrup-stepper-components.md) · [syrup-swipe-components.md](syrup-swipe-components.md) · [syrup-switch-components.md](syrup-switch-components.md) · [syrup-tab-components.md](syrup-tab-components.md) · [syrup-tab-bar-components.md](syrup-tab-bar-components.md) · [syrup-text-button-components.md](syrup-text-button-components.md) · [syrup-text-field-components.md](syrup-text-field-components.md) · [syrup-ticker-components.md](syrup-ticker-components.md) · [syrup-toast-components.md](syrup-toast-components.md) |

> 화면 전체 또는 콘텐츠 영역의 상태와 다음 행동을 안내하는 컴포넌트예요.
> Type=Page는 제목과 보조 설명, Type=Content는 안내 문구를 중심으로 구성해요.


---

## 목차

1. 구성 한눈에 보기
2. Result — Master Component
3. Result / Icon
4. Result / Icon / Image
5. 가이드라인
6. Usage — 사용 예제
7. 예제 레이아웃과 AI 사용 기준
8. 점검 필요 사항 — 과거 기록

## 구성 한눈에 보기

Result 마스터와 두 시각 요소 세트로 구성해요. Type=Content의 기존 형태를 유지하고, 화면 전체의 핵심 상태를 제목과 보조 설명으로 안내하는 Type=Page를 추가했어요. 가이드라인 6개와 대표 예제 A–I 9개를 제공해요.

| 이름 | 원본 | Variant 축 | Variant 수 |
| --- | --- | --- | --- |
| Result | `8461:12025` | `Type=Content / Page` × `Visual=Icon / Image` | 4 |
| Result / Icon | `13177:37600` | `Type=Loading / Check / Warning / Search` × `Size=S / M` × `Style=Filled / Outlined` | 16 |
| Result / Icon / Image | `8464:12451` | `Service=Challenge / Live / Favorite / Now-Empty / Now-Gold` | 5 |

현재 원본의 Variant 총수는 25개예요. 과거 인스턴스 건수와 토큰 점검은 아래 과거 기록으로 구분하며, 현재 사용 범위를 뜻하지 않아요.

## 1. Result — Master Component

**Node** `8461:12025` · Component Set · **4 variants**

### Properties

| Property | Type | Default | Options / 역할 |
| --- | --- | --- | --- |
| `Type` | VARIANT | `Content` | `Content` · `Page` — 안내 범위 선택 |
| `Visual` | VARIANT | `Icon` | `Icon` · `Image` — 시각 요소 종류 선택 |
| `Icon` | BOOLEAN | `true` | 아이콘 또는 서비스 이미지 표시 여부 |
| `Description` | BOOLEAN | `true` | Content의 안내 문구 또는 Page의 보조 설명 표시 여부 |
| `Button` | BOOLEAN | `true` | Result 내부 버튼 표시 여부 |
| `Title` | TEXT | 제목을 입력해 주세요 | Page 제목 문구 |
| `Description Text` | TEXT | 보조 설명을 입력해 주세요 | Page 보조 설명 문구 |

`Title`·`Description Text`는 Page의 문구 속성이에요. Content는 기존 `Description` 레이어의 안내 문구를 수정해요. `Title=False`나 `Image=False` 같은 속성을 새로 만들지 않아요. `Visual=Image`에서도 `Icon=False`로 시각 요소를 숨겨요.

### 기본 규격

| Variant | 기본 크기 | 시각 요소 | 문구 |
| --- | --- | --- | --- |
| `Type=Content, Visual=Icon` | 360 × 237 | Icon S · 52 × 52 | 안내 15 Regular / 19 |
| `Type=Content, Visual=Image` | 360 × 305 | Image · 120 × 120 | 안내 15 Regular / 19 |
| `Type=Page, Visual=Icon` | 360 × 191 | Icon M · 56 × 56 | 제목 25 Bold / 31 · 보조 설명 14 Regular / 18 |
| `Type=Page, Visual=Image` | 360 × 255 | Image · 120 × 120 | 제목 25 Bold / 31 · 보조 설명 14 Regular / 18 |

표의 높이는 기본 한 줄 문구와 내부 버튼을 모두 표시한 마스터 기준이에요. 내용 길이, 표시 속성, 사용 영역에 따라 높이가 달라지며 고정 높이로 강제하지 않아요. Page의 내부 버튼을 숨긴 기본 높이는 Icon 137, Image 201이에요.

### Type별 구조와 여백

| 항목 | Content | Page |
| --- | --- | --- |
| 용도 | 목록·조회 결과·카드 등 콘텐츠 영역 상태 | 화면 전체의 핵심 상태 |
| 바깥 상하 패딩 | 기본 50 / 50 | 기본 0 / 0 |
| Content 좌우 패딩 | 기본 16 / 16 | 기본 0 / 0 |
| 시각 요소와 문구 간격 | 12 | 24 |
| 제목과 보조 설명 간격 | 제목 없음 | 8 |
| Content와 내부 버튼 간격 | 16 | 16 |

Content의 안내는 `b300_15_regular`, Page의 제목은 `t300_25_bold`, 보조 설명은 `b400_14_regular`을 사용해요. 텍스트와 문구를 담는 프레임은 가로 Fill·세로 Hug, 가운데 정렬을 유지하고 텍스트는 `textAutoResize=HEIGHT`로 자동 줄바꿈해요. Content의 마스터 폭 360에서 문구 폭은 328이에요.

Page는 일반 화면 제목을 강조하기 위한 유형이 아니에요. 완료·거절·중단 등 핵심 상태를 전달할 때 사용하고, 자세한 사유나 추가 정보는 별도 영역에 배치할 수 있어요. 화면 전체의 주요 행동은 별도 Bottom CTA로 제공하며 같은 행동을 Result 내부와 하단에 중복하지 않아요.

## 2. Result / Icon

**Node** `13177:37600` · Component Set · **16 variants**

| Property | Options | 역할 |
| --- | --- | --- |
| `Type` | `Loading` · `Check` · `Warning` · `Search` | 진행·완료·문제·결과 없음 등 안내에 맞는 기호 |
| `Size` | `S` · `M` | S 52 × 52 · M 56 × 56 |
| `Style` | `Filled` · `Outlined` | 채움형 · 테두리형 |

Content 마스터는 S, Page 마스터는 M을 사용해요. 기호와 스타일은 하위 Result / Icon 인스턴스에서 선택해요. 이 하위 `Type`은 Result 루트의 `Type=Content / Page`와 별개예요. 아이콘의 원형 배경·테두리·정렬과 원본 인스턴스 연결을 유지해요.

## 3. `Result / Icon / Image`

**Node** `8464:12451` · Component Set · **5 variants** · 모두 **120 × 120**

| Property | Type | Options |
| --- | --- | --- |
| `Service` | VARIANT | `Challenge` · `Live` · `Favorite` · `Now-Empty` · `Now-Gold` |

> `Service`는 2026-10-12에 `Property 1`에서 개명했습니다 ✅

| Variant | 구조 | 크기 | 비고 |
| --- | --- | --- | --- |
| `Challenge` | `Image` | 103.73 × 103.73 | — |
| `Live` | `Image` + `Badge` | 120 × 120, 31.86 × 27.39 | `Badge`가 우상단(x 81.77, y 19.12)에 겹침 |
| `Favorite` | `Image` | 80 × 102 | — |
| `Now-Empty` | `Illustration` ▸ `Image 1`·`Image 2` | 90 × 90 | 배경 `Color/Third_Pastel_Yellow` · 숨겨진 1장 삭제됨 ✅ |
| `Now-Gold` | `Illustration` ▸ `Image` | 90 × 90 | 배경 `Color/Third_Pastel_Yellow` · 이미지 94 × 142가 프레임 밖으로 넘침 (의도) |

서비스·상태별 이미지 5종이에요. 빈 상태뿐 아니라 완료나 다음 동작 안내에도 사용해요. 앞 3개는 이미지를 바로 올렸고, 뒤 2개는 `Color/Third_Pastel_Yellow` 배경 프레임 위에 이미지를 얹은 2단 구조입니다.

레이어명은 전부 정리했습니다 ✅ → [점검 5](#5-레이어명-정리---완료-16건). `Now-Empty`의 숨겨진 레이어도 삭제됐습니다 → [점검 9](#9-숨겨진-레이어와-프레임-넘침--처리-완료).


---

## 가이드라인

### 1. 안내 범위에 맞는 Type을 선택해요

화면 전체의 핵심 상태는 Type=Page, 목록·조회 결과 등 콘텐츠 영역의 상태는 Type=Content를 사용해요.
일반 화면 제목을 강조하려는 목적으로 Page를 사용하지 않아요.

[Figma 가이드라인 1](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13204-1036)

### 2. 제목과 보조 설명의 역할을 나눠요

Page의 제목은 현재 상태를, 보조 설명은 다음 행동이나 확인에 필요한 정보를 안내해요.
보조 설명이 필요 없으면 Description=False로 숨기고, 자세한 내용은 별도 영역에서 설명해요.

[Figma 가이드라인 2](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13204-1069)

### 3. 상태에 맞는 문구로 안내해요

표시할 내용이 없는 상태와 이용을 모두 마친 상태를 구분해 안내해요. 이용 완료를 단순한 빈 상태처럼 표현하지 않고, 다시 이용할 수 있는 시점이 있으면 함께 알려줘요.

[Figma 가이드라인 3](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=11672-1794)

### 4. 안내 목적에 맞는 시각 요소를 사용해요

일반적인 상태 안내는 Visual=Icon, 서비스 맥락을 함께 보여줄 때는 Visual=Image를 사용해요.
간단한 안내는 Icon=False로 문구만 표시할 수 있어요. 배경에 맞춰 읽기 쉬운 문구 색상을 사용해요.

[Figma 가이드라인 4](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=11672-1847)

### 5. 바로 실행할 수 있는 동작이 있을 때 버튼을 사용해요

재시도처럼 사용자가 바로 실행할 동작이 있으면 Button=True로 표시해요. 단순 안내만 필요하면 Button=False로 숨기고, 버튼에는 실행할 동작을 구체적으로 적어요.

[Figma 가이드라인 5](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=11672-1898)

### 6. 사용하는 영역에 맞춰 크기와 여백을 조정해요

Result의 폭과 높이는 전체 화면이나 목록·카드 등 사용 영역에 맞춰 조정해요.
상하 여백도 영역에 맞게 조정하고, 안내 문구와 버튼이 잘리지 않도록 필요한 높이를 확보해요. 제목과 설명은 가로 Fill·세로 Hug로 줄바꿈을 허용해요.

[Figma 가이드라인 6](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13222-598)

---

## Usage — 사용 예제

새로 추가한 Page 예제를 앞에 두고 Content·서비스 상태 예제로 이어져요. 전체 화면을 복제하지 않고 관련 Result와 필요한 CTA·배지·배경만 보여줘요. 같은 레이아웃을 사용하더라도 목적이나 사용 시점이 다른 사례는 유지해요.

| 순서 / 예제 | 구성 | 설명 |
| --- | --- | --- |
| [A. 상태와 다음 행동 안내 · Page](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13204-940) | `Type=Page`, `Visual=Icon`, 내부 `Button=False` · 별도 Bottom CTA | 현재 상태를 제목으로, 필요한 정보를 보조 설명으로 안내해요. 화면의 주요 행동은 별도 CTA로 제공해요. |
| [B. 거절·중단 안내 · Page](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13204-972) | `Type=Page`, `Description=False`, 내부 `Button=False` · 별도 Bottom CTA | 계속 진행할 수 없는 상태와 필요한 다음 행동을 안내해요. 자세한 사유는 별도 영역에서 설명할 수 있어요. |
| [C. 결과 없음 · Content](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13204-1004) | `Type=Content`, `Visual=Icon`, `Button=False` | 표시할 내용이 없는 상태를 안내해요. 다시 확인할 방법이 있으면 문구에 함께 담아요. |
| [D. 불러오기 실패와 재시도 · Content](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13204-1020) | `Type=Content`, `Visual=Icon`, `Button=True` | 내용을 확인하지 못한 상태를 결과 없음과 구분해요. 바로 재시도할 수 있을 때 내부 버튼을 제공해요. |
| [E. 문구만 사용하는 경우](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13222-546) | `Type=Content`, `Icon=False`, `Button=False` | 간단한 상태 안내는 아이콘과 버튼 없이 문구만 표시할 수 있어요. |
| [F. 서비스 콘텐츠 준비 중](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=11672-2112) | `Type=Content`, `Visual=Image`, `Service=Challenge` | 서비스의 상태나 맥락을 이미지와 문구로 함께 안내해요. |
| [G. 오늘의 콘텐츠를 모두 확인한 경우](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13222-559) | `Type=Content`, `Visual=Image`, `Service=Now-Empty` | 이용을 마친 상태를 단순한 빈 상태와 구분하고, 다음 이용 시점을 안내해요. |
| [H. 리워드 받기 완료](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13222-572) | `Type=Content`, `Visual=Image`, `Service=Now-Gold` · 지급 금액 배지 | 지급 완료 상태와 지급 금액을 함께 안내해요. 배지와 문구의 금액은 실제 결과와 일치시켜요. |
| [I. 광고 재생 전 안내](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13222-585) | `Type=Content`, `Visual=Image`, `Service=Now-Gold` | 다음 동작이 시작되기 전에 무엇이 일어날지 안내해요. 문구의 대기 시간은 실제 동작과 일치시켜요. |

### 패턴 구분

- A·B는 화면의 핵심 상태를 안내하는 Page예요. A는 제목과 보조 설명, B는 제목을 중심으로 구성하고 필요한 주요 행동은 별도 CTA로 제공해요.
- C는 확인한 결과가 없는 상태, D는 내용을 불러오지 못한 상태예요. 실패를 결과 없음으로 안내하지 않으며 바로 실행할 재시도가 있을 때 내부 버튼을 사용해요.
- E는 간단한 문구 안내, F는 서비스 콘텐츠 준비, G는 이용 완료, H는 리워드 지급 완료, I는 다음 동작의 시작 전 안내예요. 서로 다른 Variant 추가를 뜻하지 않아요.
- G는 아직 내역이 없는 상태와 구분하고 다음 이용 시점을 안내해요. H의 배지와 문구 금액은 실제 지급 결과에 맞춰 함께 변경하며, I의 대기 시간은 실제 동작과 일치시켜요. 예제의 3금·3초를 공통 규격으로 고정하지 않아요.
- 어두운 배경에는 읽기 쉬운 밝은 문구를 사용해요. 배경에 따른 문구 색상 원칙은 G·H·I에 공통으로 적용해요.

## 예제 레이아웃과 AI 사용 기준

- Result는 원본 컴포넌트 인스턴스로 사용해요. Type 변경 후 Title·Description·아이콘·내부 버튼 상태를 확인하고 문구 오버라이드를 유지해요.
- 예제에는 Result와 직접 관련된 구성만 남겨요. 상단 내비게이션·조회 필터·관련 없는 정보 카드를 함께 복제하지 않아요. 필요한 CTA·지급 금액 배지·서비스 이미지는 유지해요.
- 슬롯은 추가 패딩 없이 좌측·상단·세로 Hug로 배치해요. Result 내부의 가운데 정렬과 자체 여백은 별개로 유지해요. 배경이나 보조 요소를 묶을 때만 필요한 프레임을 사용해요.
- 제목·설명과 부모 문구 프레임은 가로 Fill·세로 Hug를 유지해요. 긴 문구를 위해 높이가 늘어날 수 있어야 하며 가로 Hug나 고정 높이로 줄바꿈을 막지 않아요.
- 마스터의 폭·높이·상하 패딩을 모든 사용처의 고정 규격으로 사용하지 않아요. 영역과 내용에 맞춰 조정하고 안내 문구·버튼이 잘리지 않게 해요.
- 가이드라인은 공통 원칙을 설명하고, 예제는 실제 사용 맥락을 보여줘요. 가이드라인 3은 내용 없음과 이용 완료, 5는 실행할 동작 유무와 버튼 표시를 비교해요. 실패·재시도 비교는 가이드라인 5에서만 설명해요.

---

## 점검 필요 사항

> 아래는 2026-10-12의 과거 점검 기록이에요. 현재의 Type=Content / Page, Result / Icon 세트와 사용 기준은 위 본문을 따라요. 과거 `.primitive / Result / Icon / Empty`의 규격·제안·인스턴스 건수를 현재 컴포넌트의 확정 규칙으로 사용하지 않아요. 파일 전체의 토큰·스타일·인스턴스 건수는 이번에 재집계하지 않았어요.

### 1. `Property 1` 2건 — ✅ 완료

| 컴포넌트 | 변경 전 | 변경 후 | 근거 |
| --- | --- | --- | --- |
| `Result` `8461:12025` | `Property 1` | **`Visual`** | 1단 시각 요소의 종류 (`Icon` · `Image`) |
| `Result / Icon / Image` `8464:12451` | `Property 1` | **`Service`** | 서비스 구분 (`Challenge` 등 5종) |

variant 이름도 `Visual=Icon` · `Service=Challenge` 형태로 따라 바뀌었습니다. 파일 전체 `Property 1` 집계에서 2건이 빠집니다.

### 2. `Icon` 이름이 두 가지로 쓰임 — ✅ 해소

```
변경 전   Property 1 = Icon | Image   ← 시각 요소의 종류
          Icon       = BOOLEAN         ← 그 요소의 표시 여부

변경 후   Visual     = Icon | Image
          Icon       = BOOLEAN
```

같은 컴포넌트 안에서 `Icon`이 서로 다른 두 가지를 가리켰습니다. `Visual=Image`일 때 `Icon` BOOLEAN은 아이콘이 아니라 **이미지**를 끄고 켜는데, 속성 패널에 `Icon`이 두 번 보여 혼동을 불렀습니다. [점검 1](#1-property-1-2건---완료)의 개명으로 해소됐습니다.

`Description` BOOLEAN이 제어하는 레이어명도 `Text` → **`Description`**으로 맞췄습니다 ✅

다만 **`Icon` BOOLEAN이라는 이름 자체는 그대로**입니다. `Visual=Image`에서도 `Icon`이 이미지를 제어하므로, 엄밀히는 `Show Visual` 같은 이름이 정확합니다. 영향이 작아 판단에 맡깁니다.

### 3. `Empty`라는 이름과 느낌표 아이콘

`.primitive / Result / Icon / Empty`가 그리는 것은 **느낌표(!)**입니다. 세로 막대 + 점 구조가 그렇습니다.

| 해석 | 적절한 이름 |
| --- | --- |
| 빈 상태를 뜻하는 아이콘 | `Empty` (현행 유지) |
| 경고·안내를 뜻하는 기호 | `Caution` · `Notice` |

느낌표는 통상 **주의**를 뜻하므로, 빈 상태 전용이라면 모양 쪽을 바꾸는 선택지도 있습니다. 어느 쪽이 의도인지 확인이 필요합니다.

또한 `Result / Icon / Image`의 variant에도 **`Now-Empty`**가 있어, 같은 페이지에서 `Empty`가 두 층위로 쓰입니다.

### 4. 원형 라운드 — ⚠️ 정정

**이 항목의 앞선 기록은 틀렸습니다.**

`.primitive / Result / Icon / Empty`의 라운드를 "배경이 없어 화면에 드러나지 않는다"고 판단해 0으로 제거했는데, 실제로는 **모양이 원에서 사각형으로 바뀌었습니다.** 사용자가 `Corner radius/circle`(100)로 되돌렸습니다.

| 속성 | 값 | 실제 역할 |
| --- | --- | --- |
| **테두리** | **`Color/Gray_700` 1px** | **원을 그리는 선** |
| 라운드 | `Corner radius/circle` | **그 선을 원형으로 만듦** |
| Padding | 0 | 가운데 정렬로 대체됨 |
| Gap | 0 | 자식이 1개라 영향 없음 |

> **교훈 — "배경이 없으니 라운드는 무효"는 성립하지 않습니다.**
>
> 라운드는 배경뿐 아니라 **테두리·클리핑·그림자**의 모서리도 결정합니다. 이 컴포넌트는 배경 없이 **테두리만으로** 원을 그리고 있었습니다.
>
> 스캔 결과에 테두리가 드러나지 않았는데, 그 상태로 "보이는 결과가 바뀌지 않는다"고 단정한 것이 문제였습니다. **모양에 영향을 줄 수 있는 값을 지울 때는 fill·stroke·effect·clipsContent를 모두 확인**해야 합니다.
>
> 이 문서의 다른 "무손실" 판단과 [Progress Stepper](syrup-progress-stepper-components.md)의 `라운드 23 → circle` 건도 같은 기준으로 다시 볼 필요가 있습니다. 다만 Progress Stepper 쪽은 **40 × 40 도형의 radius 23 → 100**이라 둘 다 원이 되는 변경이어서 결과가 같습니다.

### 4-1. 인스턴스에 Gap 재정의가 남음

| 노드 | Padding | Gap |
| --- | --- | --- |
| 원본 `.primitive / Result / Icon / Empty` | 0 | **0** |
| `Result` ▸ `Content` 안의 인스턴스 | 0 | **10** |

원본의 Gap을 0으로 바꾸면서 인스턴스에 **10이 재정의로 남았습니다.** Padding과 정렬은 따라왔지만 Gap만 어긋나 있습니다.

자식이 1개라 **화면에는 영향이 없습니다.** 인스턴스에서 Gap을 0으로 맞추거나 재정의를 초기화하면 해소됩니다.

### 5. 레이어명 정리 — ✅ 완료 (16건)

| 변경 전 | 변경 후 | 위치 | 건수 | 근거 |
| --- | --- | --- | --- | --- |
| `Icon+Text` | `Content` | `Result` | 2 | `+` 결합 표기 제거 |
| `Text` | `Description` | `Result` | 2 | `Description` BOOLEAN과 일치 |
| `Component 3` | `Illustration` | `Image` ▸ `Now-*` | 2 | **FRAME인데 이름이 `Component`** |
| `IT_td05200000619 1` | `Image` | `Image` ▸ `Challenge` | 1 | 작업용 에셋 파일명 |
| `image 3` | `Image` | `Image` ▸ `Live` | 1 | 기본 이름 |
| `image 4` | `Badge` | `Image` ▸ `Live` | 1 | 우상단 31.86 × 27.39 겹침 요소 |
| `image 3241` | `Image` | `Image` ▸ `Favorite` | 1 | 기본 이름 |
| `image 3260` | `Image` | `Image` ▸ `Now-Gold` | 1 | 기본 이름 |
| `image 3346·3347·3348` | `Image 1·2·3` | `Image` ▸ `Now-Empty` | 3 | 겹쳐 쌓인 3장 |
| `Rectangle 218` | `Bar` | `Empty` ▸ `Union` | 1 | 느낌표 세로 막대 |
| `Oval 190` | `Dot` | `Empty` ▸ `Union` | 1 | 느낌표 아래 점 |

[Progress Stepper](syrup-progress-stepper-components.md)에서 쓴 기준(공백 구분 · 대문자 시작 · 역할을 드러내는 이름)을 그대로 적용했습니다.

### 6. Padding 50 미바인딩

| 값 | 건수 | 위치 | 대응 토큰 | 상태 |
| --- | --- | --- | --- | --- |
| 50 | 4 | `Result` 두 variant의 상하 | **없음** (최대 `Spacing/900`=36) | 판단 필요 |
| ~~14~~ | ~~2~~ | ~~`Empty` 상하~~ | — | ✅ 가운데 정렬로 대체 |
| ~~23~~ | ~~2~~ | ~~`Empty` 좌우~~ | — | ✅ 가운데 정렬로 대체 |

`Empty`의 14 / 23은 **오토레이아웃 CENTER 정렬로 바뀌며 사라졌습니다.** 수치로 위치를 잡던 것을 정렬로 대체한 방식이라, 토큰 없는 값을 늘리지 않으면서 같은 결과를 얻습니다.

남은 것은 `Result`의 Padding 50 네 건입니다. Spacing 스케일이 `50`(2)부터 `900`(36)까지라 **50px를 담을 토큰이 없습니다.** 빈 상태는 화면 가운데에 여백을 크게 두는 요소라 50이 과한 값은 아닙니다.

| 선택지 | 내용 |
| --- | --- |
| A | 현행 유지 — 빈 상태 전용 여백으로 두고 미바인딩 허용 |
| B | `Spacing` 스케일에 큰 값(40 · 48 · 50) 추가 |
| C | 48 등으로 낮춰 기존 스케일에 흡수 |

### 7. 인스턴스 1건 — 사용처가 매우 좁음

| 구분 | 인스턴스 |
| --- | --- |
| `Result` | **1** ([Card](syrup-card-components.md) ▸ `Card / Invite / Code`) |
| `.primitive / … / Empty` | 1 (Result 페이지 내부) |
| `.primitive / … / Image` | 1 (Result 페이지 내부) |

당시에는 Card 한 곳에서만 집계됐지만, 현재 Section 1과 Usage에는 다양한 빈 상태·오류·완료 안내 사례가 추가됐어요. 과거 1건 집계를 현재 사용 범위로 해석하지 않아요.

| 가능성 | 확인 방법 |
| --- | --- |
| 각 화면이 빈 상태를 직접 그려 씀 | 다른 페이지에서 비슷한 레이아웃 탐색 |
| 제품 화면 파일이 따로 있음 | 이 파일 밖의 사용 현황 확인 |
| 아직 확산 전인 신규 컴포넌트 | 도입 계획 확인 |

서비스 이미지의 과거 사용 건수도 최신 사용 현황이 아니에요. 현재 Usage에서는 Challenge·Now-Empty와 서비스별 결과 이미지를 사용해요.

> **이 수치는 이 Figma 파일 기준**입니다. 다른 파일·디태치·코드 사용은 포함되지 않습니다.

### 8. Card에서 마스터보다 작게 축소됨

| 구분 | 크기 |
| --- | --- |
| 마스터 `Visual=Icon` | 360 × 235 |
| Card의 인스턴스 | **276 × 126** |

높이 **109 차이**는 하위 요소가 꺼졌거나 Padding 50이 재정의된 결과입니다. 폭 276은 Card 내부 폭에 맞춘 것으로 보입니다.

빈 상태를 카드 안에 넣는 용도가 자주 생긴다면 **좁은 폭 전용 variant**를 두는 쪽이 재정의를 줄입니다. 지금은 1건뿐이라 당장 필요하지는 않습니다.

### 9. 숨겨진 레이어와 프레임 넘침 — 처리 완료

레이어명을 정리하며 `Result / Icon / Image` 내부에서 두 가지를 찾았고, 둘 다 정리됐습니다.

| Variant | 레이어 | 내용 | 결과 |
| --- | --- | --- | --- |
| `Now-Empty` | `Image 1` (이전 `image 3346`) 106 × 81 | `visible: false` — 교체 전 버전 잔존 | **삭제 완료** ✅ |
| `Now-Gold` | `Image` (이전 `image 3260`) 94 × 142 | `Illustration` 90 × 90을 넘침 (x −3, y −8) | **의도 — 유지** |

`Now-Empty`는 이제 `Image 1`(106 × 76) · `Image 2`(108 × 74) 두 장만 남았습니다.

### 9-1. `Image 2` · `Image 3` 번호 재정렬 — ✅ 완료

`Image 1`이 삭제되면서 **`Image 2`부터 시작하는 번호**가 됐습니다.

| 변경 전 | 변경 후 |
| --- | --- |
| `Image 2` (106 × 76) | **`Image 1`** |
| `Image 3` (108 × 74) | **`Image 2`** |

`Image 1` 삭제로 2부터 시작하던 번호를 당겨 맞추었습니다.

---

## 정리 우선순위

### ✅ 완료 (2026-10-12)

레이어명·속성명 **20건**을 처리했습니다. 라운드 제거 1건은 모양을 바꿔 되돌렸습니다([점검 4](#4-원형-라운드---정정)).

| # | 항목 | 결과 |
| --- | --- | --- |
| 1 | 레이어명 정리 ([5](#5-레이어명-정리---완료-16건)) | **16건** |
| 1-1 | `Image` 번호 재정렬 ([9-1](#9-1-image-2--image-3-번호-재정렬---완료)) | 2건 |
| 2 | `Property 1` → `Visual` · `Service` ([1](#1-property-1-2건---완료)) | 2건 |
| 3 | `Text` → `Description` ([2](#2-icon-이름이-두-가지로-쓰임---해소)) | 레이어명 2건 (위 16건에 포함) |
| 4 | `Empty` Gap 제거 ([4-1](#4-1-인스턴스에-gap-재정의가-남음)) | 1건 · 인스턴스 재정의 발생 |
| — | ~~`Empty` 라운드 제거~~ | **철회** — 원→사각형 변형 |

정리 후 기본 이름 **0건**, `Property 1` **0건**입니다. 사용자가 `Corner radius/circle` 복원과 `Now-Empty` 숨김 레이어 삭제를 직접 처리했습니다.

### 남은 과제

| 순위 | 항목 | 성격 | 비용 |
| --- | --- | --- | --- |
| 1 | `Empty` 인스턴스 Gap 재정의 ([4-1](#4-1-인스턴스에-gap-재정의가-남음)) | 값 일치 · 화면 영향 없음 | 낮음 |
| 2 | `Empty` 이름 vs 느낌표 모양 ([3](#3-empty라는-이름과-느낌표-아이콘)) | 판단 필요 | 낮음 |
| 3 | `Icon` BOOLEAN 이름 ([2](#2-icon-이름이-두-가지로-쓰임---해소)) | 판단 필요 | 낮음 |
| 4 | Padding 50 토큰화 여부 ([6](#6-padding-50-미바인딩)) | 판단 필요 | 중간 |
| 5 | Image variant 4종의 사용 계획 ([7](#7-인스턴스-1건--사용처가-매우-좁음)) | 확인 필요 | — |
| 6 | 좁은 폭 variant 신설 ([8](#8-card에서-마스터보다-작게-축소됨)) | 구조 추가 | 중간 |

토큰 측면은 이미 깨끗해서, 남은 과제가 전부 **네이밍 판단과 사용 현황 확인**입니다.
