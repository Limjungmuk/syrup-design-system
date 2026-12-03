# Syrup Design System — Radio 컴포넌트

| 항목 | 값 |
| --- | --- |
| Figma File | [Syrup_Design-System](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System) |
| Page / Section | `Radio` 페이지 → [Radio 섹션 `12703:44`](https://www.figma.com/design/KiAKYEpdiOFwGzFUrqfW77/Syrup_Design-System?node-id=12703-44) |
| 섹션 구성 | Radio 1440×1014 (Guidelines · Usage 보드 **아직 없음**) |
| 컴포넌트 수 | **1개** (Component Set) |
| 기준일 | 2026-12-02 (컴포넌트 신설 · 문서 신규 생성) |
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

**Guidelines · Usage 보드는 아직 만들지 않았습니다.** 다른 컴포넌트 문서가 참조하는 `Guidelines` / `Usage` 섹션 노드가 이 페이지에는 없습니다 → [현재 확인 사항](#현재-확인-사항)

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

**투명도를 쓰는 예외가 없습니다.** Checkbox는 `Line` + `Checked=True` + `Disabled=True`에서만 오렌지를 유지한 채 opacity 30퍼센트를 쓰지만, Radio는 네 조합 모두 **색상 토큰으로만** 상태를 표현합니다. 배경색이 있는 자리에 놓아도 비치지 않습니다.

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

**Figma `Usage` 보드는 아직 없습니다.** 아래는 제품 파일의 첫 사용처를 실측한 것이며, 보드를 만들 때 그대로 쓸 수 있는 근거입니다.

### 제품 실측 (2026-12-02)

제품 파일 **[Syrup_App](https://www.figma.com/design/LekNzN0LrcSKQYdutQFI1i)** 전체에서 `Radio` 인스턴스 **6건**을 전수 조사했습니다. 전부 `⇥ 본인정보 전송요구` 페이지의 두 화면에 있습니다.

| 화면 | 건수 | 조합 |
| --- | --- | --- |
| `MR02_1` (전송 목적·항목 선택 · 기본) | 3 | `M` / `Checked=False` × 3 |
| `MR02_2` (전송 목적·항목 선택 · 기타 사유) | 3 | `M` / `Checked=False` × 2 + **`Checked=True`** × 1 |

| 축 | 쓰이는 값 | 쓰이지 않는 값 |
| --- | --- | --- |
| `Size` | `M` (24) — 6건 | `XS` · `S` · `L` |
| `Checked` | `False` 5 · `True` 1 | — |
| `Disabled` | `False` 6 | `True` |
| variant 조합 | 16종 중 **2종** | 14종 |

**아직 한 화면 쌍에서만 쓰입니다.** 사이즈 램프와 비활성 상태는 제품 사용 근거가 없는 상태입니다. Checkbox가 118건 / 9종을 쓰는 것과 비교할 단계가 아닙니다.

### A. 단일 선택 목록 (현재 유일한 패턴)

「전송 목적」 카드 안에서 **본인확인 · 기관제출 · 기타** 세 줄 중 하나만 고릅니다.

| 항목 | 값 |
| --- | --- |
| 담기는 자리 | `Color/Gray_950` 카드(라운드 12 · padding 16) 안의 세로 목록 |
| 행 구성 | `Radio` + 라벨 텍스트 (가로 오토레이아웃 · gap 10 · 세로 가운데 정렬) |
| 행 간격 | 12 |
| Size | **`M`** (24) |
| 라벨 | `b400_14_regular` · `Color/Gray_100` |

**같은 목록 안에서는 크기와 좌우 위치를 맞춥니다.** 라디오는 항상 왼쪽, 라벨은 오른쪽입니다.

**선택한 항목이 추가 입력을 부르면 그 아래에 둡니다.** `MR02_2`는 「기타」를 고른 상태라 목록 바로 아래에 「기타 사유」 Text Field가 따라붙습니다 — 선택지 사이에 끼워 넣지 않고 **목록이 끝난 다음**에 붙입니다.

### Checkbox와 나누는 기준

| | Radio | Checkbox |
| --- | --- | --- |
| 고르는 개수 | **하나만** | 여러 개 가능 |
| 고르지 않은 상태 | 가능 (아무것도 안 고름) | 가능 |
| 같은 화면 예 | 전송 목적 (`MR02_1`) | 전송 항목 (`MR02_1`) |

`MR02_1`은 **두 컴포넌트가 한 화면에 나란히** 있습니다. 위 카드는 목적 하나를 고르는 Radio, 아래 카드는 항목 여럿을 고르는 Checkbox입니다. 고르는 개수가 다르면 모양도 달라야 한다는 것을 한 화면에서 보여 주는 자리입니다.

---

## Guidelines

**Figma `Guidelines` 보드는 아직 없습니다.** 아래 두 항목은 `MR02` 화면에서 실제로 지키고 있는 규칙이며, 보드를 만들 때 Do / Don't 한 쌍씩으로 세울 후보입니다. 아직 Figma에 대응 노드가 없으므로 **번호는 확정이 아닙니다.**

### 1. (후보) 하나만 고를 수 있을 때만 사용해요

여러 항목을 함께 고를 수 있으면 Checkbox를 사용해요.
같은 목록에서 Radio와 Checkbox를 섞지 않아요.

| | 목록 | 컴포넌트 | 결과 |
| --- | --- | --- | --- |
| **Do** | 전송 목적 (택 1) | `Radio` | 하나만 고를 수 있다는 것이 모양으로 보임 |
| **Don't** | 전송 목적 (택 1) | `Checkbox` | 여러 개 고를 수 있어 보임 |

**모양이 규칙을 알립니다.** 라디오의 둥근 점은 「하나만」, 체크마크는 「여러 개」라는 뜻으로 읽힙니다. 동작과 모양이 어긋나면 사용자가 고르기 전에는 알 수 없습니다.

### 2. (후보) 같은 목록에서는 크기와 위치를 맞춰요

한 목록 안의 Radio는 같은 `Size`를 쓰고, 라벨과의 간격도 같게 맞춰요.
선택에 따라 추가 입력이 생기면 선택지 사이가 아니라 목록 아래에 붙여요.

| 라벨 | 구성 | 뜻 |
| --- | --- | --- |
| **기본** | `M` × 3 · gap 10 · 행 간격 12 | 세 선택지가 같은 무게로 보임 |
| **추가 입력** | 목록 아래에 Text Field | 선택지의 개수가 바뀐 것으로 보이지 않음 |

**추가 입력을 선택지 사이에 끼우면 목록이 끊깁니다.** 「기타」 아래에 입력칸을 넣으면 그다음 선택지가 입력칸의 하위 항목처럼 보입니다. `MR02_2`에서 「기타」가 마지막 선택지인 것은 이 때문입니다.

---

## AI 도구 적용 기준

1. 기존 `Radio` 컴포넌트셋을 재사용합니다. 새로 그리지 않습니다. 컴포넌트셋 키는 `74fd7946d02809e975aafbc76651a3661c090e66`입니다.
2. VARIANT 값은 모두 문자열입니다 — `Size` `XS`/`S`/`M`/`L`, `Checked` `True`/`False`, `Disabled` `False`/`True`. 불리언으로 넘기지 않습니다.
3. **하나만 고르는 목록에만 사용합니다.** 여러 개를 고를 수 있으면 [Checkbox](syrup-checkbox-components.md)를 씁니다. 같은 목록에서 둘을 섞지 않습니다.
4. 한 목록 안에서는 `Size`를 통일합니다. 현재 제품 근거가 있는 값은 **`M`(24)** 하나뿐이며, 다른 사이즈를 쓸 때는 담기는 컴포넌트의 크기를 근거로 정합니다.
5. 라디오는 행의 **왼쪽**, 라벨은 오른쪽입니다. 간격 10, 세로 가운데 정렬입니다. 좌우를 바꾸지 않습니다.
6. 선택 상태는 목록 전체에서 **하나만** `Checked=True`입니다. 두 개 이상을 True로 두지 않습니다.
7. 색을 직접 지정하지 않습니다. 선택은 `Color/Primary_Orange`, 미선택 테두리는 `Color/Gray_700`, 비활성은 `Color/Gray_850`으로 이미 바인딩되어 있습니다.
8. 비활성 표현에 opacity를 쓰지 않습니다. `Disabled=True` variant가 색상 토큰으로 처리합니다. Checkbox `Line`의 투명도 방식을 Radio에 옮기지 않습니다.
9. 안쪽 점 크기(6 / 8 / 10 / 12)를 비율로 다시 계산하지 않습니다. 정수로 고정한 값입니다.
10. 제품 파일에서 `Radio`를 쓰려면 **라이브러리에 게시된 컴포넌트를 import**합니다. 「업데이트」 목록에 보이지 않으면 인스턴스를 한 번 붙여넣어 세트를 파일에 들인 뒤 키로 import합니다 → [현재 확인 사항](#현재-확인-사항)
11. Figma에 `Usage` · `Guidelines` 보드가 없다는 이유로 이 문서의 패턴을 임의로 바꾸지 않습니다. 보드가 생기면 그쪽이 기준입니다.

---

## 현재 확인 사항

2026-12-02 현재 컴포넌트 정의와 제품 첫 사용처를 대조했습니다.

| 항목 | 확인 결과 |
| --- | --- |
| 컴포넌트 정의 | Component Set 1개 · 16 variants · 빈칸 없음 |
| 페이지 위치 | 35번째 · `Progress Stepper`와 `Result` 사이 (알파벳 순) |
| 토큰 바인딩 | **16종 전부 바인딩** · 미바인딩 fill · stroke **0건** |
| 설명(description) | 설정됨 — 「목록에서 하나만 고를 때 사용하는 단일 선택 컴포넌트예요.」 |
| 제품 사용 | **6건** · `MR02_1` · `MR02_2` 두 화면 · 16종 중 2종 |
| `Usage` 보드 | **없음** |
| `Guidelines` 보드 | **없음** |

### 1. Guidelines · Usage 보드가 아직 없습니다

다른 43개 컴포넌트 문서는 Figma의 `Guidelines` · `Usage` 섹션 노드를 가리키지만, Radio 페이지에는 `Title Bar` · `Section Header` · 마스터 프레임만 있습니다.

이 문서의 [Usage](#usage) · [Guidelines](#guidelines)는 **제품 화면에서 실측·정리한 것**이고, 보드를 만들 때의 입력값입니다. 보드가 생기면 노드 ID와 함께 이 문서를 갱신해야 합니다.

### 2. 사이즈 램프와 비활성 상태는 사용 근거가 없습니다

16종을 다 만들었지만 제품이 쓰는 것은 `M` / `Checked` 두 값 조합 **2종**뿐입니다.

| 축 | 상태 |
| --- | --- |
| `Size` | `M`만 사용 · `XS` · `S` · `L`은 **0건** |
| `Disabled` | **0건** |

Checkbox는 네 사이즈를 모두 쓰지만, 그것은 **담는 컴포넌트가 15종**으로 다양하기 때문입니다. Radio는 아직 담기는 자리가 한 종류뿐입니다. 쓰임이 늘기 전까지 사이즈 램프의 적정성은 판단하지 않습니다.

### 3. 라이브러리 게시 후에도 제품 파일에서 바로 보이지 않았습니다

컴포넌트를 만들고 라이브러리를 게시했으나, 제품 파일 `Syrup_App`의 「업데이트」 목록에 나타나지 않아 `importComponentSetByKeyAsync`가 `not found`로 실패했습니다.

**인스턴스를 하나 제품 파일 캔버스에 붙여넣자 컴포넌트셋이 원격 참조로 들어왔고**, 이후 키 import가 정상 동작했습니다. 게시와 소비 파일의 목록 갱신은 별개입니다.

### 4. Checkbox에는 사각 형태가 없습니다 (참고)

`MR02_1`의 「전송 항목」은 기획서상 사각 체크박스지만, Checkbox의 `Variant`는 `Circle` · `Line` 둘뿐이라 `Line`(체크마크만)으로 적용했습니다. Radio의 범위는 아니지만 **같은 화면에서 함께 쓰이는 짝**이라 여기에 적어 둡니다.
