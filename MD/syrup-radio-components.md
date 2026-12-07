# Syrup Design System — Radio 컴포넌트

| 항목 | 값 |
| --- | --- |
| Figma File | [Syrup_Design-System](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System) |
| Page / Section | `Radio` 페이지 → [Radio 섹션 `12703:44`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=12703-44) |
| 섹션 구성 | Radio 1440×1014 · [Guidelines `13027:208`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13027-208) 960×2300 · [Usage `13022:73`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13022-73) 2160×608 |
| 컴포넌트 수 | **1개** (Component Set) |
| 기준일 | 2026-12-07 (Figma 원본 확인 · 웹 문서 반영) |
| 관련 문서 | [syrup-design-tokens.md](syrup-design-tokens.md) · [syrup-ad-components.md](syrup-ad-components.md) · [syrup-alert-components.md](syrup-alert-components.md) · [syrup-badge-components.md](syrup-badge-components.md) · [syrup-banner-components.md](syrup-banner-components.md) · [syrup-border-components.md](syrup-border-components.md) · [syrup-bottom-cta-components.md](syrup-bottom-cta-components.md) · [syrup-bottom-info-components.md](syrup-bottom-info-components.md) · [syrup-bottom-sheet-components.md](syrup-bottom-sheet-components.md) · [syrup-bubble-components.md](syrup-bubble-components.md) · [syrup-button-components.md](syrup-button-components.md) · [syrup-card-components.md](syrup-card-components.md) · [syrup-checkbox-components.md](syrup-checkbox-components.md) · [syrup-chip-components.md](syrup-chip-components.md) · [syrup-dialog-components.md](syrup-dialog-components.md) · [syrup-dim-components.md](syrup-dim-components.md) · [syrup-grid-list-components.md](syrup-grid-list-components.md) · [syrup-grid-scroll-components.md](syrup-grid-scroll-components.md) · [syrup-header-components.md](syrup-header-components.md) · [syrup-icon-button-components.md](syrup-icon-button-components.md) · [syrup-indicator-components.md](syrup-indicator-components.md) · [syrup-keypad-components.md](syrup-keypad-components.md) · [syrup-label-components.md](syrup-label-components.md) · [syrup-list-footer-components.md](syrup-list-footer-components.md) · [syrup-list-header-components.md](syrup-list-header-components.md) · [syrup-list-row-components.md](syrup-list-row-components.md) · [syrup-loader-components.md](syrup-loader-components.md) · [syrup-lottie-components.md](syrup-lottie-components.md) · [syrup-product-grid-components.md](syrup-product-grid-components.md) · [syrup-product-list-components.md](syrup-product-list-components.md) · [syrup-product-scroll-components.md](syrup-product-scroll-components.md) · [syrup-progress-stepper-components.md](syrup-progress-stepper-components.md) · [syrup-result-components.md](syrup-result-components.md) · [syrup-search-field-components.md](syrup-search-field-components.md) · [syrup-stepper-components.md](syrup-stepper-components.md) · [syrup-swipe-components.md](syrup-swipe-components.md) · [syrup-switch-components.md](syrup-switch-components.md) · [syrup-tab-bar-components.md](syrup-tab-bar-components.md) · [syrup-tab-components.md](syrup-tab-components.md) · [syrup-text-button-components.md](syrup-text-button-components.md) · [syrup-text-field-components.md](syrup-text-field-components.md) · [syrup-ticker-components.md](syrup-ticker-components.md) · [syrup-toast-components.md](syrup-toast-components.md) |

> **목록에서 하나만 고를 때 사용하는 단일 선택 컴포넌트예요.**
> 여러 항목을 함께 고를 수 있을 때는 Checkbox를 사용해요.

---

## 목차

1. [구성 한눈에 보기](#구성-한눈에-보기)
2. [Radio — Master Component](#1-radio--master-component)
3. [Checked와 Disabled 조합](#2-checked와-disabled-조합)
4. [설계 규칙 요약](#설계-규칙-요약)
5. [Usage](#usage)
6. [Guidelines](#guidelines)
7. [AI 도구 적용 기준](#ai-도구-적용-기준)
8. [현재 확인 사항](#현재-확인-사항)

---

## 구성 한눈에 보기

**컴포넌트셋 하나**로만 구성되어 있습니다. Child Item 섹션이 없습니다 — [Checkbox](syrup-checkbox-components.md#구성-한눈에-보기)와 같은 구조입니다.

페이지는 파일의 **35번째**이며, 알파벳 순서에 따라 `Progress Stepper`와 `Result` 사이에 있습니다.

| 보드 위치 | 섹션 | 내용 |
| --- | --- | --- |
| y 0 | Title Bar | 1440 × 434 |
| y 434 | Section Header | 1440 × 140 · 「Master Component」 |
| y 574 | 마스터 프레임 | 1440 × 440 · `Radio` 컴포넌트셋 1개 |

| # | 이름 | 타입 | Variant 축 | 크기 |
| --- | --- | --- | --- | --- |
| 1 | `Radio` | Component Set | `Size` × `Checked` × `Disabled` (**16종**) | 16~30 정사각 |

**Guidelines · Usage 보드가 2026-12-07에 생겼습니다.** 다른 컴포넌트 문서와 같은 구조이며, 각각 `Guidelines`(5항목) · `Usage`(5패턴) 섹션 노드를 가집니다.

| 섹션 | 노드 | 크기 | 내용 |
| --- | --- | --- | --- |
| `Radio` | [`12703:44`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=12703-44) | 1440×1014 | Title Bar · Section Header · 마스터 |
| `Guidelines` | [`13027:208`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13027-208) | 960×2300 | Do / Don't 5쌍 |
| `Usage` | [`13022:73`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13022-73) | 2160×608 | 패턴 5개 (A~E) |

---

## 1. Radio — Master Component

**Node** [`12703:43`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=12703-43) · Component Set · **16 variants** · 230 × 220

**Key** `74fd7946d02809e975aafbc76651a3661c090e66`

### Properties

| Property | Type | Default | Options |
| --- | --- | --- | --- |
| `Size` | VARIANT | `XS` | `XS` · `S` · `M` · `L` |
| `Checked` | VARIANT | `True` | `True` · `False` |
| `Disabled` | VARIANT | `False` | `False` · `True` |

### Variant 매트릭스

4 × 2 × 2 = **16조합이 모두 존재합니다.** 빈칸이 없습니다.

**`Variant` 축이 없습니다.** Checkbox는 `Circle` · `Line` 두 형태를 갖지만, 라디오는 **박스 없는 형태가 성립하지 않습니다.** 단일 선택은 「고른 하나」와 「고르지 않은 나머지」가 같은 줄에서 함께 보여야 하는데, 체크마크만 찍는 `Line` 방식은 미선택 항목에 자리를 남기지 않습니다. 그래서 32종이 아니라 16종입니다.

### Size 램프

| Size | 바깥 원 (`Oval`) | 안쪽 점 (`Dot`) | 점 / 원 비율 |
| --- | --- | --- | --- |
| `XS` | 16 × 16 | 6 × 6 | 0.375 |
| `S` | 20 × 20 | 8 × 8 | 0.400 |
| `M` | 24 × 24 | 10 × 10 | 0.417 |
| `L` | 30 × 30 | 12 × 12 | 0.400 |

**바깥 원의 네 크기는 [Checkbox](syrup-checkbox-components.md#size-램프)와 같습니다** — 16 / 20 / 24 / 30. 같은 목록에서 두 컴포넌트를 섞어 써도 줄 높이가 어긋나지 않습니다.

**점 크기는 비율이 아니라 정수로 잡았습니다.** 비율이 0.375~0.417로 조금씩 다른 것은 점 지름을 짝수로 떨어뜨렸기 때문입니다. 비율을 고정하면 `XS`에서 6.4, `L`에서 12.5 같은 값이 나와 원의 가장자리가 흐려집니다.

**테두리는 전 사이즈 `1`로 고정**이며 `strokeAlign`은 `INSIDE`입니다. 크기가 커져도 두꺼워지지 않습니다 — Checkbox와 같은 규칙입니다.

모든 variant는 **오토레이아웃 없이 고정 크기**입니다.

### 보드 레이아웃

컴포넌트셋 보드 자체는 가로 오토레이아웃(`WRAP`)이며 gap 20 · 줄 간격 20 · padding 20 / 40입니다. 문서 보드 표기용이고 인스턴스 동작과는 무관합니다.

---

## 2. Checked와 Disabled 조합

레이어는 `Oval`(바깥 원) + `Dot`(안쪽 점) 둘뿐입니다.

| Checked | Disabled | `Oval` | `Dot` |
| --- | --- | --- | --- |
| `True` | `False` | fill `Color/Primary_Orange` | `Color/Gray_White` |
| `True` | `True` | fill `Color/Gray_850` | `Color/Gray_White` |
| `False` | `False` | stroke `Color/Gray_700` (1 · INSIDE) | — (레이어 없음) |
| `False` | `True` | stroke `Color/Gray_850` (1 · INSIDE) | — |

- 선택 상태는 **면으로 채우고**, 미선택 상태는 **테두리만** 그립니다.
- 미선택일 때 `Dot` 레이어 자체가 존재하지 않습니다 — [Checkbox `Variant=Circle`](syrup-checkbox-components.md#2-variantcircle)과 같은 방식입니다.
- 선택된 점은 항상 `Color/Gray_White`입니다. 비활성이어도 점 색은 바뀌지 않고, **바깥 원만** 주황에서 `Color/Gray_850`으로 갑니다.

**투명도를 쓰는 예외가 없습니다.** Checkbox는 `Line` + `Checked=True` + `Disabled=True`에서만 오렌지를 유지한 채 opacity 30퍼센트를 쓰지만, Radio는 네 조합 모두 **색상 토큰으로만** 상태를 표현합니다. 미선택 원의 내부는 투명하며, 비활성 상태도 별도의 opacity 없이 토큰 색상으로 표시합니다.

---

## 설계 규칙 요약

| 항목 | 값 |
| --- | --- |
| 크기 | XS 16 · S 20 · M 24 · L 30 (정사각) |
| 안쪽 점 | 6 · 8 · 10 · 12 (정수 고정) |
| 테두리 두께 | 1 (전 사이즈 고정 · `INSIDE` · 미선택만) |
| 선택 | `Color/Primary_Orange` |
| 미선택 | `Color/Gray_700` |
| 비활성 | `Color/Gray_850` (선택 · 미선택 모두) |
| 점 색 | `Color/Gray_White` (비활성에서도 동일) |
| 레이아웃 | 오토레이아웃 없음, 고정 크기 |
| 투명도 예외 | **없음** |

---

## Usage

**Node** [`13022:73`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13022-73) · 2160 × 608 · 패턴 **5개**

당근 [Seed Design `Radio`](https://seed-design.io/components/radio)의 가이드를 참고해 패턴을 세웠습니다. **A·D만 제품에 실재하고, B·C·E는 아직 쓰이지 않은 예상 케이스입니다.**

| # | 노드 | 패턴 | 상태 |
| --- | --- | --- | --- |
| A | [`13022:74`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13022-74) | 전송 목적 선택 | **제품 실사용** (`MR02_1` · `MR02_2`) |
| B | [`13022:116`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13022-116) | 기본값을 골라 둔 목록 | 예상 |
| C | [`13022:158`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13022-158) | 설명이 붙은 선택지 | 예상 |
| D | [`13022:212`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13022-212) | 고른 뒤 입력이 따라오는 목록 | **제품 실사용** (`MR02_2`) |
| E | [`13022:264`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13022-264) | 고를 수 없는 선택지가 있는 목록 | 예상 |

### 공통 규격

보드의 다섯 패턴이 모두 같은 치수를 씁니다. 제품 `MR02` 화면에서 실측한 값입니다.

| 항목 | 값 |
| --- | --- |
| 화면 폭 | 312 (360 화면의 좌우 24 여백을 뺀 콘텐츠 폭) |
| 카드 | `Color/Gray_White` · 보더 `Color/Gray_850` 1 · 라운드 `Corner radius/300`(12) · padding `Spacing/500`(20) · gap `Spacing/400`(16) |
| 카드 제목 | `t800_17_bold` · `Color/Gray_100` |
| 목록 | 세로 · 행 간격 `Spacing/300`(12) |
| 행 | 가로 · gap `Spacing/250`(10) · 세로 가운데 정렬 |
| Radio | **`Size=S`**(20) |
| 라벨 | `b400_14_regular` · `Color/Gray_100` |
| 설명이 붙는 행 | 세로 가운데 정렬 대신 `MIN` · 라벨+설명을 `내용` 프레임으로 묶고 내부 간격 `Spacing/100`(4) |
| 설명 행 라벨 | `t1060_13_bold` · `Color/Gray_100` |
| 설명 | `b500_13_regular` · `Color/Gray_400` |

### A. 전송 목적 선택 — 제품 실사용

카드 안에서 **본인확인 · 기관제출 · 기타** 셋 중 하나를 고릅니다. 라디오는 항상 왼쪽, 라벨은 오른쪽입니다.

### B. 기본값을 골라 둔 목록

가장 많이 고르는 선택지를 미리 `Checked=True`로 둡니다. Seed의 「기본 선택 제공하기」에 해당합니다. 비어 있는 채로 두면 사용자가 고를 일이 한 번 더 늘어납니다.

### C. 설명이 붙은 선택지

선택지 이름만으로 차이를 알기 어려울 때 아래에 한 줄 설명을 붙입니다. **이때만 행의 세로 정렬이 `MIN`입니다** — 라디오를 첫 줄에 맞춰 위로 붙입니다. 나머지 패턴은 전부 가운데 정렬입니다.

### D. 고른 뒤 입력이 따라오는 목록 — 제품 실사용

「기타」를 고르면 사유 입력칸이 따라붙습니다. **선택지 사이가 아니라 목록이 끝난 다음**에 놓습니다. 목록과 입력 사이 간격은 `Spacing/600`(24)으로, 목록 안 행 간격(12)의 두 배를 줘서 두 덩어리를 나눕니다.

### E. 고를 수 없는 선택지가 있는 목록

조건을 아직 못 갖춘 선택지는 **목록에서 빼지 않고** `Disabled=True`로 남깁니다. 왜 못 고르는지 `b500_13_regular` 설명으로 알립니다. 라벨은 `t1060_13_bold`로 올리고, 라벨·설명 색을 모두 `Color/Gray_400`으로 내립니다.

### 제품 실측 (2026-12-07)

제품 파일 **[Syrup_App](https://www.figma.com/design/LekNzN0LrcSKQYdutQFI1i)** 전체의 `Radio` 인스턴스 **6건**입니다.

| 화면 | 건수 | 조합 |
| --- | --- | --- |
| `MR02_1` (전송 목적·항목 선택 · 기본) | 3 | `S` / `Checked=False` × 3 |
| `MR02_2` (전송 목적·항목 선택 · 기타 사유) | 3 | `S` / `Checked=False` × 2 + `Checked=True` × 1 |

| 축 | 쓰이는 값 | 쓰이지 않는 값 |
| --- | --- | --- |
| `Size` | **`S`**(20) — 6건 | `XS` · `M` · `L` |
| `Checked` | `False` 5 · `True` 1 | — |
| `Disabled` | `False` 6 | `True` |
| variant 조합 | 16종 중 **2종** | 14종 |

**2026-12-04에 `M`(24)에서 `S`(20)로 일괄 변경되었습니다.** 같은 화면의 Checkbox와 크기를 맞추기 위한 변경이며, 이전 문서의 `M` 표기는 이 날짜로 무효입니다.

### Checkbox · Chip과 나누는 기준

Seed의 비교표를 Syrup 컴포넌트에 맞춰 옮긴 것입니다.

| | Radio | Checkbox | Chip |
| --- | --- | --- | --- |
| 고르는 개수 | **하나만** | 여러 개 | 하나 또는 여러 개 |
| 담기는 내용 | 문장까지 가능 | 문장까지 가능 | 단어 정도의 짧은 말 |
| 쓰는 목적 | 폼 입력 · 제출 | 포함 / 제외 · 동의 | 거르기 · 분류 |
| 쌓는 방향 | 세로 | 세로 | 가로 |
| 알맞은 개수 | **2~6개** | 제한 없음 (2~10 권장) | 제한 없음 (2~10 권장) |
| Syrup 사용 예 | 전송 목적 (`MR02_1`) | 전송 항목 (`MR02_1`) | — |

`MR02_1`은 **Radio와 Checkbox가 한 화면에 나란히** 있습니다. 위 카드는 목적 하나를 고르는 Radio, 아래 카드는 항목 여럿을 고르는 Checkbox입니다.

---

## Guidelines

**Node** [`13027:208`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13027-208) · 960 × 2300 · **5항목** · 각 항목 Do / Don't 한 쌍

당근 [Seed Design `Radio`](https://seed-design.io/components/radio)의 Guidelines 5개 항목을 Syrup 컴포넌트와 문구 규칙에 맞춰 옮겼습니다.

| # | 노드 | 제목 | Seed 대응 |
| --- | --- | --- | --- |
| 1 | [`13027:209`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13027-209) | 하나만 고를 수 있을 때 사용해요 | 하나만 선택 가능할 때 사용하기 |
| 2 | [`13027:294`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13027-294) | 기본값을 미리 골라 둬요 | 기본 선택 제공하기 |
| 3 | [`13027:378`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13027-378) | 세로로 쌓아요 | 가로로 나열하지 않기 |
| 4 | [`13027:463`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13027-463) | 라벨까지 선택 영역에 넣어요 | Radio touch target |
| 5 | [`13027:534`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=13027-534) | 선택지가 많으면 다른 방법을 써요 | 옵션 개수에 따라 적절한 컴포넌트 사용하기 |

### 1. 하나만 고를 수 있을 때 사용해요

목록에서 하나만 고를 수 있으면 Radio를 써요.
여러 개를 함께 고를 수 있으면 Checkbox를 써요.

| | 보드 구성 |
| --- | --- |
| **Do** | 「전송 목적」 택 1 목록에 `Radio` |
| **Don't** | 같은 목록에 `Checkbox`(`Variant=Circle`) |

**모양이 규칙을 알립니다.** 둥근 점은 「하나만」, 체크마크는 「여러 개」로 읽힙니다. 동작과 모양이 어긋나면 눌러 보기 전에는 알 수 없습니다.

### 2. 기본값을 미리 골라 둬요

가장 많이 고르는 선택지를 기본으로 골라 둬요.
아무것도 고르지 않은 채로 두면 고를 일이 한 번 더 늘어나요.

| | 보드 구성 |
| --- | --- |
| **Do** | 「받는 방법」 중 `앱에서 받기`가 `Checked=True` |
| **Don't** | 세 선택지 모두 `Checked=False` |

**단, 고르는 행위 자체가 뜻을 갖는 자리에서는 비워 둡니다.** 동의·약관처럼 사용자가 직접 골랐다는 사실이 필요한 곳에는 기본값을 넣지 않습니다.

### 3. 세로로 쌓아요

선택지는 세로로 쌓는 것이 기본이에요.
가로로 늘어놓으면 라벨이 길어질 때 어느 라디오의 것인지 헷갈려요.

| | 보드 구성 |
| --- | --- |
| **Do** | 세로 목록 · 행 간격 `Spacing/300`(12) |
| **Don't** | 가로 한 줄 · gap `Spacing/250`(10) |

**가로로 둘 수밖에 없으면 간격을 충분히 벌립니다.** 라디오와 자기 라벨 사이보다 항목과 항목 사이가 더 넓어야 묶음이 읽힙니다.

### 4. 라벨까지 선택 영역에 넣어요

동그라미만이 아니라 라벨을 포함한 행 전체가 눌려야 해요.
목록 행으로 쓸 때는 행 전체가 선택 영역이에요.

| | 보드 구성 |
| --- | --- |
| **Do** | 행 전체에 `Color/Gray_950` 음영 (padding 8 · 라운드 `Corner radius/200`) |
| **Don't** | 동그라미 둘레에만 음영 |

보드의 음영은 **선택 영역을 보여 주기 위한 표시**입니다. 실제 화면에 깔리는 배경이 아닙니다.

### 5. 선택지가 많으면 다른 방법을 써요

선택지가 2~6개일 때 Radio가 알맞아요.
그보다 많으면 Bottom Sheet에서 고르게 해요.

| | 보드 구성 |
| --- | --- |
| **Do** | 「출금 계좌」 3개 목록 |
| **Don't** | 「출생연도」 8개 목록 |

**선택지가 늘어날 수 있는 값은 처음부터 Radio로 두지 않습니다.** 출생연도·국가처럼 목록이 길거나 늘어나는 값은 [Bottom Sheet](syrup-bottom-sheet-components.md)에서 고르게 하고, 화면에는 고른 값만 둡니다.

---

## AI 도구 적용 기준

1. 기존 `Radio` 컴포넌트셋을 재사용합니다. 새로 그리지 않습니다. 컴포넌트셋 키는 `74fd7946d02809e975aafbc76651a3661c090e66`입니다.
2. VARIANT 값은 모두 문자열입니다 — `Size` `XS`/`S`/`M`/`L`, `Checked` `True`/`False`, `Disabled` `False`/`True`. 불리언으로 넘기지 않습니다.
3. **하나만 고르는 목록에만 사용합니다.** 여러 개를 고를 수 있으면 [Checkbox](syrup-checkbox-components.md)를 씁니다. 같은 목록에서 둘을 섞지 않습니다.
4. 한 목록 안에서는 `Size`를 통일합니다. 현재 제품 근거가 있는 값은 **`S`(20)** 하나뿐이며, 같은 화면의 Checkbox와 같은 값입니다. 다른 사이즈를 쓸 때는 담기는 컴포넌트의 크기를 근거로 정합니다.
5. 라디오는 행의 **왼쪽**, 라벨은 오른쪽입니다. 간격 10, 세로 가운데 정렬입니다. 좌우를 바꾸지 않습니다.
6. 선택 상태는 목록 전체에서 **하나만** `Checked=True`입니다. 두 개 이상을 True로 두지 않습니다.
7. 색을 직접 지정하지 않습니다. 선택은 `Color/Primary_Orange`, 미선택 테두리는 `Color/Gray_700`, 비활성은 `Color/Gray_850`으로 이미 바인딩되어 있습니다.
8. 비활성 표현에 opacity를 쓰지 않습니다. `Disabled=True` variant가 색상 토큰으로 처리합니다. Checkbox `Line`의 투명도 방식을 Radio에 옮기지 않습니다.
9. 안쪽 점 크기(6 / 8 / 10 / 12)를 비율로 다시 계산하지 않습니다. 정수로 고정한 값입니다.
10. 제품 파일에서 `Radio`를 쓰려면 **라이브러리에 게시된 컴포넌트를 import**합니다. 「업데이트」 목록에 보이지 않으면 인스턴스를 한 번 붙여넣어 세트를 파일에 들인 뒤 키로 import합니다 → [현재 확인 사항](#현재-확인-사항)
11. `Usage`(5패턴) · `Guidelines`(5항목) 보드가 기준입니다. 보드와 이 문서가 어긋나면 **보드를 따릅니다.**
12. Usage B · C · E는 **아직 제품에 없는 예상 케이스**입니다. 실제 화면을 만들 때는 그대로 베끼지 말고 해당 화면의 맥락으로 다시 판단합니다.
13. 선택지가 7개 이상이면 Radio를 쓰지 않습니다. [Bottom Sheet](syrup-bottom-sheet-components.md)에서 고르게 하고 화면에는 고른 값만 둡니다.

---

## 현재 확인 사항

2026-12-07 현재 컴포넌트 정의 · 보드 · 제품 사용처를 대조했습니다.

| 항목 | 확인 결과 |
| --- | --- |
| 컴포넌트 정의 | Component Set 1개 · 16 variants · 빈칸 없음 |
| 페이지 위치 | 35번째 · `Progress Stepper`와 `Result` 사이 (알파벳 순) |
| 토큰 바인딩 | **16종 전부 바인딩** · 미바인딩 fill · stroke **0건** |
| 설명(description) | 설정됨 — 「목록에서 하나만 고를 때 사용하는 단일 선택 컴포넌트예요.」 |
| 제품 사용 | **6건** · `MR02_1` · `MR02_2` 두 화면 · 16종 중 2종 |
| `Usage` 보드 | **5패턴** (A · D 실사용 · B · C · E 예상) |
| `Guidelines` 보드 | **5항목** · Do / Don't 각 1쌍 |

### 1. Usage 5패턴 중 3개는 아직 제품에 없습니다

보드는 당근 [Seed Design](https://seed-design.io/components/radio)의 가이드를 근거로 세웠습니다. 제품 근거가 있는 것은 **A(전송 목적 선택)와 D(고른 뒤 입력이 따라오는 목록)** 둘뿐입니다.

| 패턴 | 근거 |
| --- | --- |
| A · D | `MR02_1` · `MR02_2` 실측 |
| B · C · E | **Seed 가이드 기반 예상** — 제품 사용 0건 |

B·C·E는 **쓰임이 생기면 실제 화면으로 교체해야 합니다.** 지금은 「이렇게 쓰면 된다」가 아니라 「이런 자리에 쓰일 것으로 본다」는 뜻입니다.

### 2. 사이즈 램프와 비활성 상태는 사용 근거가 없습니다

16종을 다 만들었지만 제품이 쓰는 것은 `S` / `Checked` 두 값 조합 **2종**뿐입니다.

| 축 | 상태 |
| --- | --- |
| `Size` | `S`만 사용 · `XS` · `M` · `L`은 **0건** |
| `Disabled` | **0건** |

Checkbox는 네 사이즈를 모두 쓰지만, 그것은 **담는 컴포넌트가 15종**으로 다양하기 때문입니다. Radio는 아직 담기는 자리가 한 종류뿐입니다. 쓰임이 늘기 전까지 사이즈 램프의 적정성은 판단하지 않습니다.

### 3. 라이브러리 게시 후에도 제품 파일에서 바로 보이지 않았습니다

컴포넌트를 만들고 라이브러리를 게시했으나, 제품 파일 `Syrup_App`의 「업데이트」 목록에 나타나지 않아 `importComponentSetByKeyAsync`가 `not found`로 실패했습니다.

**인스턴스를 하나 제품 파일 캔버스에 붙여넣자 컴포넌트셋이 원격 참조로 들어왔고**, 이후 키 import가 정상 동작했습니다. 게시와 소비 파일의 목록 갱신은 별개입니다.

### 4. Checkbox에는 사각 형태가 없습니다 (참고)

`MR02_1`의 「전송 항목」은 기획서상 사각 체크박스지만, Checkbox의 `Variant`는 `Circle` · `Line` 둘뿐이라 `Line`(체크마크만)으로 적용했습니다. Radio의 범위는 아니지만 **같은 화면에서 함께 쓰이는 짝**이라 여기에 적어 둡니다.

## 웹 문서와 상단 시연

- [Radio 상세 페이지](https://syrup-flow-design-system.vertical-ux-9590.chatgpt.site/components/radio)에 Properties, Guidelines 5개, Usage 5개와 원본 MD 다운로드를 제공합니다.
- 컴포넌트 목록 커버는 Figma `13023:34850`의 `Web / Preview / Radio` 원본을 사용합니다.
- 상단은 `Size=L` 원본 SVG로 선택·미선택 상태를 2초마다 전환합니다. 직접 클릭하거나 키보드로 조작하면 자동 전환을 멈춥니다. 일시정지·재생과 모션 줄이기를 지원하며, 화면 밖이나 숨겨진 탭에서는 전환하지 않습니다.
- 시연의 상태 전환 버튼은 모양을 비교하는 도구입니다. 실제 폼은 같은 `name`을 가진 네이티브 `input type="radio"`로 구성하며, 라벨을 눌러도 선택되고 한 그룹에서 하나만 선택되게 합니다.
