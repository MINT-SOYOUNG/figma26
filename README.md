# Figma 디자인 토큰

Figma 변수(Variables)에서 내보낸 디자인 토큰을 W3C 디자인 토큰 형식(`$type` / `$value`)으로 정리한 파일입니다.
색상·타이포그래피·간격·모서리·그림자까지 **127개 토큰**을 3개 토큰 세트로 나눠 두었고,
`$metadata.tokenSetOrder`(`global` → `Light` → `Dark`)에 적용 순서가 기록되어 있습니다.

## 토큰 세트

| 세트 | 역할 |
|---|---|
| `global` | 프리미티브 — 색상 스케일, 서체, 크기, 간격, 모서리, 그림자 |
| `Light` | 라이트 모드 시맨틱 색상 (Primary · Secondary · Content · Background) |
| `Dark` | 다크 모드 시맨틱 색상 (Light와 같은 구조) |

## 토큰 구성

| 종류 | 수 | 내용 |
|---|---|---|
| `color` | 56 | Pri · Sec · Error · Gray 100~900 스케일, White/Black, 단축 별칭 |
| `spacing` | 20 | `BaseSpacing` 4를 기준으로 ×2~×20 (8 ~ 80) |
| `typography` | 12 | headline · title · label · body 각 Large/Medium/Small 조합 |
| `fontSizes` | 13 | Headline 3 · Title 3 · Label 3 · Body 3 + 기본 16 |
| `boxShadow` | 9 | 1 · 2 · 4 · 6 · 8 · 10 · 12 · 16 · 24 (각 3겹 dropShadow) |
| `borderRadius` | 8 | `Base` 4를 기준으로 ×2~×8 (8 ~ 32) |
| `lineHeights` | 3 | 135% · 140% · 150% |
| `fontWeights` | 3 | Bold · Medium · Regular |
| `fontFamilies` | 2 | 한글 Noto Sans KR · 영문 Roboto |
| `sizing` | 1 | `Scale` 1.25 — 타입 스케일 배율 |

## 색상

| 스케일 | 100 | 500 | 900 |
|---|---|---|---|
| Pri (앰버) | `#ffeecc` | `#ffa800` | `#332200` |
| Sec (시안) | `#d1f6f6` | `#1ad1d1` | `#052a2a` |
| Error (레드) | `#ffcccc` | `#ff0000` | `#330000` |
| Gray | `#f7f7f7` | `#d9d9d9` | `#2b2b2b` |

자주 쓰는 값은 단축 별칭으로도 두었습니다 — `Pri_500` `#ffa800` · `Pri_200` `#ffdc99` ·
`Sec_500` `#1ad1d1` · `Sec_200` `#a3eded` · `White` `#ffffff` · `Black` `#000000` ·
`Err_light` `#ff0000` · `Err_dark` `#ff5252`.

## 타이포그래피

기본 16px에 `Scale` 1.25를 곱해 단계를 만듭니다(계산값).

| 스타일 | Small | Medium | Large |
|---|---|---|---|
| Headline | 20 | 25 | 31.25 |
| Title | 16 | 20 | 25 |
| Label | 12.8 | 16 | 20 |
| Body | 12.8 | 16 | 20 |

조합 토큰은 역할별로 서체·굵기·행간을 묶어 두었습니다.

| 조합 | 서체 | 굵기 | 행간 |
|---|---|---|---|
| `headline` · `title` | Noto Sans KR | Bold | 150% |
| `label` | Noto Sans KR | Medium | 140% |
| `body` | Noto Sans KR | Regular | 135% |

## 모드별 시맨틱 색상

| 토큰 | Light | Dark |
|---|---|---|
| Primary | `Pri_500` `#ffa800` | `Pri_200` `#ffdc99` |
| Secondary | `Sec_500` `#1ad1d1` | `#a3eded` |
| Content / Primary | `Black` | `White` |
| Content / Secondary | Gray 800 `#575757` | Gray 700 `#828282` |
| Content / Tertiary | Gray 500 `#d9d9d9` | Gray 600 `#aeaeae` |
| Background | `White` | `Black` |

## 사용할 때

- Figma Variables나 Tokens Studio에서 임포트해 쓰는 형식입니다. `$metadata.tokenSetOrder` 순서대로 세트를 겹쳐 모드별 값을 얻습니다.
- 색상 이름이 `Sec` 그룹 스케일(`Sec.200`)과 단축 키(`Sec_200`) 두 가지로 함께 들어 있어, 참조 문자열도 `{Pri_500}`과 `{Sec.200}`처럼 섞여 있습니다. 임포트 도구가 두 표기를 모두 해석하는지 먼저 확인하는 편이 안전합니다.
- `$themes`는 빈 배열이라 모드 전환은 테마 목록이 아니라 토큰 세트 순서로 처리합니다.
