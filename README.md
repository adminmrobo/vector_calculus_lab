**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ∇ 특별편 — 화살표 하나로 보는 미분·적분과 다섯 현장

'좌표축 위의 그릇' 시리즈의 독립 특별편입니다. ∇(나블라) 하나로 그래디언트·발산·회전·라플라시안을 읽고, 적분하면 세 정리가 되며, 머신러닝·딥러닝·렌더링·공장·생선 선별대가 모두 이 화살표 위에서 움직인다는 것을 비전공자용 연구실 해설로 보여 줍니다.

- 공개 주소: https://adminmrobo.github.io/vector_calculus_lab/
- 글 · 안상선 ((주)M-Robo 대표) · [소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 구성 (8편 · 방 26개)

| 파일 | 편 | 방 |
|---|---|---|
| [index.html](index.html) | 목차 · 읽는 길 | — |
| [00_orientation.html](00_orientation.html) | 0편 오리엔테이션 (건너뛰어도 됨) | A·B |
| [01_differential.html](01_differential.html) | ①편 미분 쪽 — ∇ 네 형제 | 1~6 |
| [02_integral.html](02_integral.html) | ②편 적분 쪽 — 세 정리 (심화) | 7~9 + 두 항등식 |
| [03_machine_learning.html](03_machine_learning.html) | ③편 머신러닝 | 10~12 |
| [04_deep_learning.html](04_deep_learning.html) | ④편 딥러닝 | 13~15 |
| [05_rendering.html](05_rendering.html) | ⑤편 렌더링 | 16~18 |
| [06_factory.html](06_factory.html) | ⑥편 공장 최적화 (공정의 시간·비용) | 19~21 |
| [07_fish_market.html](07_fish_market.html) | ⑦편 생선 분류 최적화 (모델의 정확도·시간·비용) | 22~26 |

**빠른 길:** 0편 → ①편(방 1~5) → ⑦편. 방 6과 ②편은 심화입니다.

## 수업 배치 (90분 × 3차시)

| 차시 | 내용 |
|---|---|
| 1차시 | 0편 · ①편 |
| 2차시 | ③편 · ④편 · ⑤편 |
| 3차시 | ⑥편 · ⑦편 + 대결 |
| 자습·과제 | ②편 적분 쪽 |

## 원자료

인포그래픽 7장 — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, Grok 생성). 그림은 붙여 넣지 않고 다시 그렸으며, 원자료끼리의 기호 차이는 각 편에 "바꿉니다"로 밝혔습니다. 모든 실험 데이터는 설명용 모형·가상 수치입니다.

## 만들기

페이지는 `tools/build.py`가 문구 데이터(`tools/content/*.py`)를 끼워 자립형 HTML로 만듭니다(외부 요청은 글꼴 하나).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — 쉬운 말 보강: 방마다 박사의 현장 질문, 수식 앞 "말로 먼저", 식 조각 읽는 법, 손계산 보강, 편마다 AI 판단 코너 (문구만 고칠 때 이 파일)
- `tools/content/easy.py` — 연구실 확장 2차: 조수 수식 상자의 「숫자로 한 번 해 보기」를 방마다 번호 단계 3개로(식 없이 숫자와 말로, 모두 다시 계산), 원래 식으로 푼 숫자는 「식으로 보기」 접기 안으로
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — 디자인, 공용 모듈, 실험 패널 26종
- `docs/PLAN_v2.1.md` — 기획안(페르소나 평가 반영)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 표지 9장 지시문

캐릭터 그림: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="en"></a>

# ∇ Special Edition — Derivatives, Integrals, and Five Real-World Cases Seen Through One Arrow

This is an independent special edition of the "Bowls on the Coordinate Axes" series. Using a single ∇ (nabla), it reads gradient, divergence, curl, and Laplacian; integrated, they become three theorems. In a lab-style explanation for non-specialists, it shows how machine learning, deep learning, rendering, factory operations, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Files | Part | Room |
|---|---|---|
| [index.html](index.en.html) | Contents · Reading path | — |
| [00_orientation.html](00_orientation.en.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.en.html) | Part ① The derivative side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.en.html) | Part ② The integral side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.en.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.en.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.en.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.en.html) | Part ⑥ Factory optimization (time and cost of a process) | 19~21 |
| [07_fish_market.html](07_fish_market.en.html) | Part ⑦ Fish sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast track:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (3 sessions × 90 minutes)

| Session | Content |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Parts ③ · ④ · ⑤ |
| Session 3 | Parts ⑥ · ⑦ + Showdown |
| Self-study and homework | Part ② integral side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences between the source materials are noted in each part as "changed." All experimental data are illustrative models or hypothetical values.

## How it is built

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into a self-contained HTML file (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: a Doctor's on-site question per room, "in words first" before each formula, how to read formula pieces, manual calculation enhancements, and an AI judgment corner per part (edit this file only for wording changes).
- `tools/content/easy.py` — Lab expansion, round 2: in the Assistant's formula box, "Try it with numbers" is given as three numbered steps per room (no formulas, only numbers and words, all recalculated); the numbers from the original formula appear in a collapsed "See it as a formula" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, and 26 experiment panels.
- `docs/PLAN_v2.1.md` — planning document (incorporates persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — prompts for nine cover images.

Character images: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="zh"></a>

# ∇ Special Edition — Differentiation and Integration Seen Through One Arrow, and Five Real-World Cases

This is a standalone special edition of the 'Bowls on Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl, and Laplacian; integrating them yields the three theorems; and it shows, in a lab guide for non-specialists, how machine learning, deep learning, rendering, factory processes, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.zh.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| 文件 | parts | 房间 |
|---|---|---|
| [index.html](index.zh.html) | Table of contents · Reading paths | — |
| [00_orientation.html](00_orientation.zh.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.zh.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.zh.html) | Part ② Integration side — the three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.zh.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.zh.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.zh.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.zh.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.zh.html) | Part ⑦ Fish-sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast path:** Part 0 → Part ①(rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | 内容 |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + match |
| Self-study · homework | Part ② integration side |

## Source materials

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notational differences between the source materials are noted in each part as "we convert." All experimental data are illustrative models and hypothetical values.

## Build

Pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language reinforcement: per room, the professor's on-site question, "in words first" before formulas, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file for wording changes only).
- `tools/content/easy.py` — lab expansion, second pass: the assistant's formula boxes get a "try it with numbers" section of three numbered steps per room (no formulas, only numbers and words, all recomputed); the results from the original formulas go into a collapsible "see with formulas" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels.
- `docs/PLAN_v2.1.md` — the plan document (reflecting persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — nine cover image prompts.

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ja"></a>

# ∇ 特別編 — 矢印ひとつで見る微分・積分と五つの現場

「座標軸の上の器」シリーズの独立した特別編です。∇（ナブラ）ひとつで勾配・発散・回転・ラプラシアンを読み、積分すると三つの定理になること、そして機械学習・深層学習・レンダリング・工場・魚の選別台がすべてこの矢印の上で動いていることを、非専攻者向けの研究室解説で示します。

- 公開アドレス: https://adminmrobo.github.io/vector_calculus_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（8編 · 部屋26）

| ファイル | 編 | 部屋 |
|---|---|---|
| [index.html](index.ja.html) | 目次 · 読み方 | — |
| [00_orientation.html](00_orientation.ja.html) | 0編 オリエンテーション（飛ばしてもよい） | A·B |
| [01_differential.html](01_differential.ja.html) | ①編 微分の側 — ∇ 四兄弟 | 1~6 |
| [02_integral.html](02_integral.ja.html) | ②編 積分の側 — 三つの定理（応用） | 7～9 + 二つの恒等式 |
| [03_machine_learning.html](03_machine_learning.ja.html) | ③編 機械学習 | 10~12 |
| [04_deep_learning.html](04_deep_learning.ja.html) | ④編 深層学習 | 13~15 |
| [05_rendering.html](05_rendering.ja.html) | ⑤編 レンダリング | 16~18 |
| [06_factory.html](06_factory.ja.html) | ⑥編 工場の最適化（工程の時間・費用） | 19~21 |
| [07_fish_market.html](07_fish_market.ja.html) | ⑦編 魚の分類の最適化（モデルの正解率・時間・費用） | 22~26 |

**早い道:** 0編 → ①編（部屋1～5）→ ⑦編。部屋6と②編は応用です。

## 授業の配置（90分 × 3コマ）

| 回 | 内容 |
|---|---|
| 1回目 | 0編 · ①編 |
| 2回目 | ③編 · ④編 · ⑤編 |
| 3回目 | ⑥編 · ⑦編 + 対決 |
| 自習・課題 | ②編 積分の側 |

## 原資料

インフォグラフィック7枚 — Vector Differential Operator · Del Operator (@askwhyvalley)、Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium)、Gradient in Different Coordinate Systems (@matheorems)、Gradient, Divergence & Curl (Quantum Physics、Grok生成)。図は貼り付けず描き直しました。原資料どうしの記号の違いは、各編で「変えました」と明記しています。すべての実験データは説明用のモデル・仮想の数値です。

## 作り方

ページは `tools/build.py` が文言データ（`tools/content/*.py`）を組み込み、自己完結の HTML を作ります（外部リクエストはフォント1つだけ）。

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — やさしい言葉の補強: 部屋ごとに博士の現場の質問、数式の前の「ことばで先に」、式の断片の読み方、手計算の補強、編ごとの AI 判断コーナー（文言だけ直すときはこのファイル）
- `tools/content/easy.py` — 研究室の拡張2次: 助手の数式箱の「数字で一度やってみる」を部屋ごとに番号つきの3ステップに（式なしで数字と言葉で、すべて計算し直し）、元の式で解いた数字は「式で見る」の折りたたみの中へ
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — デザイン、共通モジュール、実験パネル26種
- `docs/PLAN_v2.1.md` — 企画案（ペルソナ評価を反映）
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 表紙9枚の指示文

キャラクター画像: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="uz"></a>

# ∇ maxsus qism — bitta strelka bilan differensial va integral hamda beshta amaliy holat

"Koordinata o'qlaridagi idish" seriyasining mustaqil maxsus qismi. ∇ (nabla) yordamida gradiyent, divergensiya, rotor va Laplasiyan o'qiladi; integrallash uchta teoremaga olib keladi. Mashinaviy o'qitish, chuqur o'qitish, render, zavod va baliq saralash ham shu o'q ustida harakat qilishini texnik bo'lmagan o'quvchi uchun laboratoriya sharhi shaklida ko'rsatadi.

- Ochiq manzil: https://adminmrobo.github.io/vector_calculus_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Tanishtirish](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriyani koreyscha asl nusxa va 6 ta chet tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovi yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nashrga o'tiladi. Tarjima manzili bilan kirilsa, u to'g'ridan-to'g'ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til nashri fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (8 qism · 26 xona)

| Fayllar | qism | xona |
|---|---|---|
| [index.html](index.uz.html) | Mundarija · o'qish yo'li | — |
| [00_orientation.html](00_orientation.uz.html) | 0-qism kirish (o'tkazib yuborish mumkin) | A·B |
| [01_differential.html](01_differential.uz.html) | ①-qism differensial tomoni — ∇ to'rt aka-uka | 1~6 |
| [02_integral.html](02_integral.uz.html) | ②-qism integral tomoni — uchta teorema (chuqurlashtirilgan) | 7–9 + ikki o'ziga xoslik |
| [03_machine_learning.html](03_machine_learning.uz.html) | ③-qism mashinaviy o'qitish | 10~12 |
| [04_deep_learning.html](04_deep_learning.uz.html) | ④-qism chuqur o'qitish | 13~15 |
| [05_rendering.html](05_rendering.uz.html) | ⑤-qism render | 16~18 |
| [06_factory.html](06_factory.uz.html) | ⑥-qism zavod optimallashtirish (jarayon vaqti va xarajati) | 19~21 |
| [07_fish_market.html](07_fish_market.uz.html) | ⑦-qism baliq saralash optimallashtirish (model aniqligi, vaqti va xarajati) | 22~26 |

**Tezkor yo'l:** 0-qism → ①-qism (xona 1–5) → ⑦-qism. 6-xona va ②-qism chuqurlashtirilgan qismlar.

## Dars rejasi (90 daqiqa × 3 seans)

| Seans | Mazmun |
|---|---|
| 1-seans | 0-qism · ①-qism |
| 2-seans | ③-qism · ④-qism · ⑤-qism |
| 3-seans | ⑥-qism · ⑦-qism + bahs |
| Mustaqil ish · uy vazifasi | ②-qism integral tomoni |

## Manba materiallar

7 ta infografika — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, Grok yaratgan). Rasmlar nusxalanmasdan qayta chizildi; manba belgilaridagi farqlar har bir qismda "o'zgartirdik" deb ko'rsatilgan. Barcha tajriba ma'lumotlari tushuntirish uchun model va sun'iy raqamlardir.

## Yaratish

Sahifalar `tools/build.py` orqali matn ma'lumotlari (`tools/content/*.py`) bilan o'rnatilib, mustaqil HTML qilinadi (tashqi so'rov — bitta shrift).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — oson tilda to'ldirish: har bir xonada doktorning amaliy savoli, formuladan oldin "avval so'z bilan", formula bo'laklarini o'qish, qo'lda hisoblash to'ldiruvi, har bir qismda AI hukm burchagi (faqat matnni tahrirlash uchun shu fayl)
- `tools/content/easy.py` — laboratoriya kengaytmasi 2-bosqich: yordamchi formula qutisidagi "Raqam bilan bir marta ko'rib chiqish" har bir xonada 3 ta raqamli bosqichga bo'lingan (formulasiz, raqam va so'z bilan, hammasi qayta hisoblangan), asl formula bilan yechilgan raqamlar "Formula bilan ko'rish" yig'iladigan bo'limida
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — dizayn, umumiy modul, 26 ta tajriba paneli
- `docs/PLAN_v2.1.md` — reja (persona baholari hisobga olingan)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — muqova uchun 9 ta yo'riqnoma

Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ru"></a>

# ∇ Спецвыпуск — дифференцирование и интегрирование на одной стрелке и пять реальных примеров

Самостоятельный спецвыпуск серии «Чаши на осях координат». На одном символе ∇ (набла) разбираем градиент, дивергенцию, ротор и лапласиан, при интегрировании получаем три теоремы, а затем показываем, что машинное обучение, глубокое обучение, рендеринг, фабрика и сортировка рыбы — всё это движется по одним и тем же стрелкам. Объяснение для непрофессионалов в духе исследовательской лаборатории.

- Публичный адрес: https://adminmrobo.github.io/vector_calculus_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (8 частей · 26 комнат)

| Файлы | частей | Комната |
|---|---|---|
| [index.html](index.ru.html) | Оглавление · маршрут чтения | — |
| [00_orientation.html](00_orientation.ru.html) | Часть 0. Ориентация (можно пропустить) | A·B |
| [01_differential.html](01_differential.ru.html) | Часть ①. Дифференцирование — четыре брата ∇ | 1~6 |
| [02_integral.html](02_integral.ru.html) | Часть ②. Интегрирование — три теоремы (углублённо) | 7–9 + два тождества |
| [03_machine_learning.html](03_machine_learning.ru.html) | Часть ③. Машинное обучение | 10~12 |
| [04_deep_learning.html](04_deep_learning.ru.html) | Часть ④. Глубокое обучение | 13~15 |
| [05_rendering.html](05_rendering.ru.html) | Часть ⑤. Рендеринг | 16~18 |
| [06_factory.html](06_factory.ru.html) | Часть ⑥. Оптимизация фабрики (время и стоимость процесса) | 19~21 |
| [07_fish_market.html](07_fish_market.ru.html) | Часть ⑦. Оптимизация сортировки рыбы (точность, время и стоимость модели) | 22~26 |

**Быстрый путь:** часть 0 → часть ① (комнаты 1–5) → часть ⑦. Комната 6 и часть ② — углублённый материал.

## Расписание занятий (3 занятия по 90 минут)

| Занятие | Содержание |
|---|---|
| Занятие 1 | Часть 0 · часть ① |
| Занятие 2 | Части ③ · ④ · ⑤ |
| Занятие 3 | Части ⑥ · ⑦ + поединок |
| Самостоятельная работа и домашнее задание | Часть ② — интегральная сторона |

## Исходные материалы

7 инфографик — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, сгенерировано Grok). Рисунки перерисованы, а различия обозначений между исходниками отмечены в каждой части словом «заменяем». Все экспериментальные данные — учебные модели и условные значения.

## Сборка

Страницы собирает `tools/build.py`, подставляя текстовые данные (`tools/content/*.py`) в самодостаточный HTML (внешний запрос только к одному шрифту).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — упрощённые пояснения: в каждой комнате вопрос доктора из лаборатории, «сначала словами» перед формулой, как читать части формулы, дополнительные ручные расчёты, в каждой части раздел «Суждение ИИ» (для правки текста — этот файл)
- `tools/content/easy.py` — расширение лаборатории, часть 2: в каждой комнате в блоке формулы ассистента «Попробуйте с числами» — три пронумерованных шага (без формул, на числах и словах, все пересчитаны заново), а решение по исходной формуле — в сворачиваемом блоке «Смотреть через формулу»
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — дизайн, общие модули, 26 экспериментальных панелей
- `docs/PLAN_v2.1.md` — план проекта (с учётом оценок персонажей)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — описания для 9 обложек

Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="vi"></a>

# ∇ Special Edition — Differentiation and integration seen through a single arrow, and five real-world sites

This is an independent special edition of the 'Bowls on the Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl and the Laplacian; integrating them yields three theorems; and it shows, in a lab commentary for non-specialists, how machine learning, deep learning, rendering, factories, and fish sorting all move along this arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.vi.html
- Written by Ahn Sangsun (CEO, M-Robo) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Auto-switch: when you first enter a Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as is.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Tệp | Part | Room |
|---|---|---|
| [index.html](index.vi.html) | Contents · reading path | — |
| [00_orientation.html](00_orientation.vi.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.vi.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.vi.html) | Part ② Integration side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.vi.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.vi.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.vi.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.vi.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.vi.html) | Part ⑦ Fish-sorting optimization (model accuracy, time and cost) | 22~26 |

**Fast route:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | Nội dung |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + showdown |
| Self-study and homework | Part ② integration side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences among the source materials are noted as "we change it" in each part. All experimental data are illustrative models and hypothetical values.

## Building

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (external requests are limited to one font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: for each room the doctor's field question, "in words first" before the formula, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file when changing wording only)
- `tools/content/easy.py` — lab expansion round 2: the assistant's formula box "Try it once with numbers" becomes three numbered steps per room (in numbers and words without formulas, all recalculated), with the numbers from the original formulas placed inside a "See it as a formula" collapsible section
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels
- `docs/PLAN_v2.1.md` — planning document (reflecting persona evaluations)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 9 cover image prompts

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ∇ Special Edition — Derivatives, Integrals, and Five Real-World Cases Seen Through One Arrow

This is an independent special edition of the "Bowls on the Coordinate Axes" series. Using a single ∇ (nabla), it reads gradient, divergence, curl, and Laplacian; integrated, they become three theorems. In a lab-style explanation for non-specialists, it shows how machine learning, deep learning, rendering, factory operations, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Files | Part | Room |
|---|---|---|
| [index.html](index.en.html) | Contents · Reading path | — |
| [00_orientation.html](00_orientation.en.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.en.html) | Part ① The derivative side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.en.html) | Part ② The integral side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.en.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.en.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.en.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.en.html) | Part ⑥ Factory optimization (time and cost of a process) | 19~21 |
| [07_fish_market.html](07_fish_market.en.html) | Part ⑦ Fish sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast track:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (3 sessions × 90 minutes)

| Session | Content |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Parts ③ · ④ · ⑤ |
| Session 3 | Parts ⑥ · ⑦ + Showdown |
| Self-study and homework | Part ② integral side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences between the source materials are noted in each part as "changed." All experimental data are illustrative models or hypothetical values.

## How it is built

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into a self-contained HTML file (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: a Doctor's on-site question per room, "in words first" before each formula, how to read formula pieces, manual calculation enhancements, and an AI judgment corner per part (edit this file only for wording changes).
- `tools/content/easy.py` — Lab expansion, round 2: in the Assistant's formula box, "Try it with numbers" is given as three numbered steps per room (no formulas, only numbers and words, all recalculated); the numbers from the original formula appear in a collapsed "See it as a formula" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, and 26 experiment panels.
- `docs/PLAN_v2.1.md` — planning document (incorporates persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — prompts for nine cover images.

Character images: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="en"></a>

# ∇ Special Edition — Derivatives, Integrals, and Five Real-World Cases Seen Through One Arrow

This is an independent special edition of the "Bowls on the Coordinate Axes" series. Using a single ∇ (nabla), it reads gradient, divergence, curl, and Laplacian; integrated, they become three theorems. In a lab-style explanation for non-specialists, it shows how machine learning, deep learning, rendering, factory operations, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Files | Part | Room |
|---|---|---|
| [index.html](index.en.html) | Contents · Reading path | — |
| [00_orientation.html](00_orientation.en.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.en.html) | Part ① The derivative side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.en.html) | Part ② The integral side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.en.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.en.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.en.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.en.html) | Part ⑥ Factory optimization (time and cost of a process) | 19~21 |
| [07_fish_market.html](07_fish_market.en.html) | Part ⑦ Fish sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast track:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (3 sessions × 90 minutes)

| Session | Content |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Parts ③ · ④ · ⑤ |
| Session 3 | Parts ⑥ · ⑦ + Showdown |
| Self-study and homework | Part ② integral side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences between the source materials are noted in each part as "changed." All experimental data are illustrative models or hypothetical values.

## How it is built

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into a self-contained HTML file (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: a Doctor's on-site question per room, "in words first" before each formula, how to read formula pieces, manual calculation enhancements, and an AI judgment corner per part (edit this file only for wording changes).
- `tools/content/easy.py` — Lab expansion, round 2: in the Assistant's formula box, "Try it with numbers" is given as three numbered steps per room (no formulas, only numbers and words, all recalculated); the numbers from the original formula appear in a collapsed "See it as a formula" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, and 26 experiment panels.
- `docs/PLAN_v2.1.md` — planning document (incorporates persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — prompts for nine cover images.

Character images: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="zh"></a>

# ∇ Special Edition — Differentiation and Integration Seen Through One Arrow, and Five Real-World Cases

This is a standalone special edition of the 'Bowls on Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl, and Laplacian; integrating them yields the three theorems; and it shows, in a lab guide for non-specialists, how machine learning, deep learning, rendering, factory processes, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.zh.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| 文件 | parts | 房间 |
|---|---|---|
| [index.html](index.zh.html) | Table of contents · Reading paths | — |
| [00_orientation.html](00_orientation.zh.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.zh.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.zh.html) | Part ② Integration side — the three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.zh.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.zh.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.zh.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.zh.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.zh.html) | Part ⑦ Fish-sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast path:** Part 0 → Part ①(rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | 内容 |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + match |
| Self-study · homework | Part ② integration side |

## Source materials

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notational differences between the source materials are noted in each part as "we convert." All experimental data are illustrative models and hypothetical values.

## Build

Pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language reinforcement: per room, the professor's on-site question, "in words first" before formulas, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file for wording changes only).
- `tools/content/easy.py` — lab expansion, second pass: the assistant's formula boxes get a "try it with numbers" section of three numbered steps per room (no formulas, only numbers and words, all recomputed); the results from the original formulas go into a collapsible "see with formulas" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels.
- `docs/PLAN_v2.1.md` — the plan document (reflecting persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — nine cover image prompts.

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ja"></a>

# ∇ 特別編 — 矢印ひとつで見る微分・積分と五つの現場

「座標軸の上の器」シリーズの独立した特別編です。∇（ナブラ）ひとつで勾配・発散・回転・ラプラシアンを読み、積分すると三つの定理になること、そして機械学習・深層学習・レンダリング・工場・魚の選別台がすべてこの矢印の上で動いていることを、非専攻者向けの研究室解説で示します。

- 公開アドレス: https://adminmrobo.github.io/vector_calculus_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（8編 · 部屋26）

| ファイル | 編 | 部屋 |
|---|---|---|
| [index.html](index.ja.html) | 目次 · 読み方 | — |
| [00_orientation.html](00_orientation.ja.html) | 0編 オリエンテーション（飛ばしてもよい） | A·B |
| [01_differential.html](01_differential.ja.html) | ①編 微分の側 — ∇ 四兄弟 | 1~6 |
| [02_integral.html](02_integral.ja.html) | ②編 積分の側 — 三つの定理（応用） | 7～9 + 二つの恒等式 |
| [03_machine_learning.html](03_machine_learning.ja.html) | ③編 機械学習 | 10~12 |
| [04_deep_learning.html](04_deep_learning.ja.html) | ④編 深層学習 | 13~15 |
| [05_rendering.html](05_rendering.ja.html) | ⑤編 レンダリング | 16~18 |
| [06_factory.html](06_factory.ja.html) | ⑥編 工場の最適化（工程の時間・費用） | 19~21 |
| [07_fish_market.html](07_fish_market.ja.html) | ⑦編 魚の分類の最適化（モデルの正解率・時間・費用） | 22~26 |

**早い道:** 0編 → ①編（部屋1～5）→ ⑦編。部屋6と②編は応用です。

## 授業の配置（90分 × 3コマ）

| 回 | 内容 |
|---|---|
| 1回目 | 0編 · ①編 |
| 2回目 | ③編 · ④編 · ⑤編 |
| 3回目 | ⑥編 · ⑦編 + 対決 |
| 自習・課題 | ②編 積分の側 |

## 原資料

インフォグラフィック7枚 — Vector Differential Operator · Del Operator (@askwhyvalley)、Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium)、Gradient in Different Coordinate Systems (@matheorems)、Gradient, Divergence & Curl (Quantum Physics、Grok生成)。図は貼り付けず描き直しました。原資料どうしの記号の違いは、各編で「変えました」と明記しています。すべての実験データは説明用のモデル・仮想の数値です。

## 作り方

ページは `tools/build.py` が文言データ（`tools/content/*.py`）を組み込み、自己完結の HTML を作ります（外部リクエストはフォント1つだけ）。

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — やさしい言葉の補強: 部屋ごとに博士の現場の質問、数式の前の「ことばで先に」、式の断片の読み方、手計算の補強、編ごとの AI 判断コーナー（文言だけ直すときはこのファイル）
- `tools/content/easy.py` — 研究室の拡張2次: 助手の数式箱の「数字で一度やってみる」を部屋ごとに番号つきの3ステップに（式なしで数字と言葉で、すべて計算し直し）、元の式で解いた数字は「式で見る」の折りたたみの中へ
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — デザイン、共通モジュール、実験パネル26種
- `docs/PLAN_v2.1.md` — 企画案（ペルソナ評価を反映）
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 表紙9枚の指示文

キャラクター画像: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="uz"></a>

# ∇ maxsus qism — bitta strelka bilan differensial va integral hamda beshta amaliy holat

"Koordinata o'qlaridagi idish" seriyasining mustaqil maxsus qismi. ∇ (nabla) yordamida gradiyent, divergensiya, rotor va Laplasiyan o'qiladi; integrallash uchta teoremaga olib keladi. Mashinaviy o'qitish, chuqur o'qitish, render, zavod va baliq saralash ham shu o'q ustida harakat qilishini texnik bo'lmagan o'quvchi uchun laboratoriya sharhi shaklida ko'rsatadi.

- Ochiq manzil: https://adminmrobo.github.io/vector_calculus_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Tanishtirish](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriyani koreyscha asl nusxa va 6 ta chet tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovi yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nashrga o'tiladi. Tarjima manzili bilan kirilsa, u to'g'ridan-to'g'ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til nashri fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (8 qism · 26 xona)

| Fayllar | qism | xona |
|---|---|---|
| [index.html](index.uz.html) | Mundarija · o'qish yo'li | — |
| [00_orientation.html](00_orientation.uz.html) | 0-qism kirish (o'tkazib yuborish mumkin) | A·B |
| [01_differential.html](01_differential.uz.html) | ①-qism differensial tomoni — ∇ to'rt aka-uka | 1~6 |
| [02_integral.html](02_integral.uz.html) | ②-qism integral tomoni — uchta teorema (chuqurlashtirilgan) | 7–9 + ikki o'ziga xoslik |
| [03_machine_learning.html](03_machine_learning.uz.html) | ③-qism mashinaviy o'qitish | 10~12 |
| [04_deep_learning.html](04_deep_learning.uz.html) | ④-qism chuqur o'qitish | 13~15 |
| [05_rendering.html](05_rendering.uz.html) | ⑤-qism render | 16~18 |
| [06_factory.html](06_factory.uz.html) | ⑥-qism zavod optimallashtirish (jarayon vaqti va xarajati) | 19~21 |
| [07_fish_market.html](07_fish_market.uz.html) | ⑦-qism baliq saralash optimallashtirish (model aniqligi, vaqti va xarajati) | 22~26 |

**Tezkor yo'l:** 0-qism → ①-qism (xona 1–5) → ⑦-qism. 6-xona va ②-qism chuqurlashtirilgan qismlar.

## Dars rejasi (90 daqiqa × 3 seans)

| Seans | Mazmun |
|---|---|
| 1-seans | 0-qism · ①-qism |
| 2-seans | ③-qism · ④-qism · ⑤-qism |
| 3-seans | ⑥-qism · ⑦-qism + bahs |
| Mustaqil ish · uy vazifasi | ②-qism integral tomoni |

## Manba materiallar

7 ta infografika — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, Grok yaratgan). Rasmlar nusxalanmasdan qayta chizildi; manba belgilaridagi farqlar har bir qismda "o'zgartirdik" deb ko'rsatilgan. Barcha tajriba ma'lumotlari tushuntirish uchun model va sun'iy raqamlardir.

## Yaratish

Sahifalar `tools/build.py` orqali matn ma'lumotlari (`tools/content/*.py`) bilan o'rnatilib, mustaqil HTML qilinadi (tashqi so'rov — bitta shrift).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — oson tilda to'ldirish: har bir xonada doktorning amaliy savoli, formuladan oldin "avval so'z bilan", formula bo'laklarini o'qish, qo'lda hisoblash to'ldiruvi, har bir qismda AI hukm burchagi (faqat matnni tahrirlash uchun shu fayl)
- `tools/content/easy.py` — laboratoriya kengaytmasi 2-bosqich: yordamchi formula qutisidagi "Raqam bilan bir marta ko'rib chiqish" har bir xonada 3 ta raqamli bosqichga bo'lingan (formulasiz, raqam va so'z bilan, hammasi qayta hisoblangan), asl formula bilan yechilgan raqamlar "Formula bilan ko'rish" yig'iladigan bo'limida
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — dizayn, umumiy modul, 26 ta tajriba paneli
- `docs/PLAN_v2.1.md` — reja (persona baholari hisobga olingan)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — muqova uchun 9 ta yo'riqnoma

Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ru"></a>

# ∇ Спецвыпуск — дифференцирование и интегрирование на одной стрелке и пять реальных примеров

Самостоятельный спецвыпуск серии «Чаши на осях координат». На одном символе ∇ (набла) разбираем градиент, дивергенцию, ротор и лапласиан, при интегрировании получаем три теоремы, а затем показываем, что машинное обучение, глубокое обучение, рендеринг, фабрика и сортировка рыбы — всё это движется по одним и тем же стрелкам. Объяснение для непрофессионалов в духе исследовательской лаборатории.

- Публичный адрес: https://adminmrobo.github.io/vector_calculus_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (8 частей · 26 комнат)

| Файлы | частей | Комната |
|---|---|---|
| [index.html](index.ru.html) | Оглавление · маршрут чтения | — |
| [00_orientation.html](00_orientation.ru.html) | Часть 0. Ориентация (можно пропустить) | A·B |
| [01_differential.html](01_differential.ru.html) | Часть ①. Дифференцирование — четыре брата ∇ | 1~6 |
| [02_integral.html](02_integral.ru.html) | Часть ②. Интегрирование — три теоремы (углублённо) | 7–9 + два тождества |
| [03_machine_learning.html](03_machine_learning.ru.html) | Часть ③. Машинное обучение | 10~12 |
| [04_deep_learning.html](04_deep_learning.ru.html) | Часть ④. Глубокое обучение | 13~15 |
| [05_rendering.html](05_rendering.ru.html) | Часть ⑤. Рендеринг | 16~18 |
| [06_factory.html](06_factory.ru.html) | Часть ⑥. Оптимизация фабрики (время и стоимость процесса) | 19~21 |
| [07_fish_market.html](07_fish_market.ru.html) | Часть ⑦. Оптимизация сортировки рыбы (точность, время и стоимость модели) | 22~26 |

**Быстрый путь:** часть 0 → часть ① (комнаты 1–5) → часть ⑦. Комната 6 и часть ② — углублённый материал.

## Расписание занятий (3 занятия по 90 минут)

| Занятие | Содержание |
|---|---|
| Занятие 1 | Часть 0 · часть ① |
| Занятие 2 | Части ③ · ④ · ⑤ |
| Занятие 3 | Части ⑥ · ⑦ + поединок |
| Самостоятельная работа и домашнее задание | Часть ② — интегральная сторона |

## Исходные материалы

7 инфографик — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, сгенерировано Grok). Рисунки перерисованы, а различия обозначений между исходниками отмечены в каждой части словом «заменяем». Все экспериментальные данные — учебные модели и условные значения.

## Сборка

Страницы собирает `tools/build.py`, подставляя текстовые данные (`tools/content/*.py`) в самодостаточный HTML (внешний запрос только к одному шрифту).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — упрощённые пояснения: в каждой комнате вопрос доктора из лаборатории, «сначала словами» перед формулой, как читать части формулы, дополнительные ручные расчёты, в каждой части раздел «Суждение ИИ» (для правки текста — этот файл)
- `tools/content/easy.py` — расширение лаборатории, часть 2: в каждой комнате в блоке формулы ассистента «Попробуйте с числами» — три пронумерованных шага (без формул, на числах и словах, все пересчитаны заново), а решение по исходной формуле — в сворачиваемом блоке «Смотреть через формулу»
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — дизайн, общие модули, 26 экспериментальных панелей
- `docs/PLAN_v2.1.md` — план проекта (с учётом оценок персонажей)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — описания для 9 обложек

Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="vi"></a>

# ∇ Special Edition — Differentiation and integration seen through a single arrow, and five real-world sites

This is an independent special edition of the 'Bowls on the Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl and the Laplacian; integrating them yields three theorems; and it shows, in a lab commentary for non-specialists, how machine learning, deep learning, rendering, factories, and fish sorting all move along this arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.vi.html
- Written by Ahn Sangsun (CEO, M-Robo) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Auto-switch: when you first enter a Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as is.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Tệp | Part | Room |
|---|---|---|
| [index.html](index.vi.html) | Contents · reading path | — |
| [00_orientation.html](00_orientation.vi.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.vi.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.vi.html) | Part ② Integration side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.vi.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.vi.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.vi.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.vi.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.vi.html) | Part ⑦ Fish-sorting optimization (model accuracy, time and cost) | 22~26 |

**Fast route:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | Nội dung |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + showdown |
| Self-study and homework | Part ② integration side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences among the source materials are noted as "we change it" in each part. All experimental data are illustrative models and hypothetical values.

## Building

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (external requests are limited to one font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: for each room the doctor's field question, "in words first" before the formula, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file when changing wording only)
- `tools/content/easy.py` — lab expansion round 2: the assistant's formula box "Try it once with numbers" becomes three numbered steps per room (in numbers and words without formulas, all recalculated), with the numbers from the original formulas placed inside a "See it as a formula" collapsible section
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels
- `docs/PLAN_v2.1.md` — planning document (reflecting persona evaluations)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 9 cover image prompts

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ∇ Special Edition — Differentiation and Integration Seen Through One Arrow, and Five Real-World Cases

This is a standalone special edition of the 'Bowls on Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl, and Laplacian; integrating them yields the three theorems; and it shows, in a lab guide for non-specialists, how machine learning, deep learning, rendering, factory processes, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.zh.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| 文件 | parts | 房间 |
|---|---|---|
| [index.html](index.zh.html) | Table of contents · Reading paths | — |
| [00_orientation.html](00_orientation.zh.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.zh.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.zh.html) | Part ② Integration side — the three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.zh.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.zh.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.zh.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.zh.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.zh.html) | Part ⑦ Fish-sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast path:** Part 0 → Part ①(rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | 内容 |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + match |
| Self-study · homework | Part ② integration side |

## Source materials

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notational differences between the source materials are noted in each part as "we convert." All experimental data are illustrative models and hypothetical values.

## Build

Pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language reinforcement: per room, the professor's on-site question, "in words first" before formulas, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file for wording changes only).
- `tools/content/easy.py` — lab expansion, second pass: the assistant's formula boxes get a "try it with numbers" section of three numbered steps per room (no formulas, only numbers and words, all recomputed); the results from the original formulas go into a collapsible "see with formulas" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels.
- `docs/PLAN_v2.1.md` — the plan document (reflecting persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — nine cover image prompts.

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="en"></a>

# ∇ Special Edition — Derivatives, Integrals, and Five Real-World Cases Seen Through One Arrow

This is an independent special edition of the "Bowls on the Coordinate Axes" series. Using a single ∇ (nabla), it reads gradient, divergence, curl, and Laplacian; integrated, they become three theorems. In a lab-style explanation for non-specialists, it shows how machine learning, deep learning, rendering, factory operations, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Files | Part | Room |
|---|---|---|
| [index.html](index.en.html) | Contents · Reading path | — |
| [00_orientation.html](00_orientation.en.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.en.html) | Part ① The derivative side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.en.html) | Part ② The integral side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.en.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.en.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.en.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.en.html) | Part ⑥ Factory optimization (time and cost of a process) | 19~21 |
| [07_fish_market.html](07_fish_market.en.html) | Part ⑦ Fish sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast track:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (3 sessions × 90 minutes)

| Session | Content |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Parts ③ · ④ · ⑤ |
| Session 3 | Parts ⑥ · ⑦ + Showdown |
| Self-study and homework | Part ② integral side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences between the source materials are noted in each part as "changed." All experimental data are illustrative models or hypothetical values.

## How it is built

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into a self-contained HTML file (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: a Doctor's on-site question per room, "in words first" before each formula, how to read formula pieces, manual calculation enhancements, and an AI judgment corner per part (edit this file only for wording changes).
- `tools/content/easy.py` — Lab expansion, round 2: in the Assistant's formula box, "Try it with numbers" is given as three numbered steps per room (no formulas, only numbers and words, all recalculated); the numbers from the original formula appear in a collapsed "See it as a formula" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, and 26 experiment panels.
- `docs/PLAN_v2.1.md` — planning document (incorporates persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — prompts for nine cover images.

Character images: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="zh"></a>

# ∇ Special Edition — Differentiation and Integration Seen Through One Arrow, and Five Real-World Cases

This is a standalone special edition of the 'Bowls on Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl, and Laplacian; integrating them yields the three theorems; and it shows, in a lab guide for non-specialists, how machine learning, deep learning, rendering, factory processes, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.zh.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| 文件 | parts | 房间 |
|---|---|---|
| [index.html](index.zh.html) | Table of contents · Reading paths | — |
| [00_orientation.html](00_orientation.zh.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.zh.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.zh.html) | Part ② Integration side — the three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.zh.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.zh.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.zh.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.zh.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.zh.html) | Part ⑦ Fish-sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast path:** Part 0 → Part ①(rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | 内容 |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + match |
| Self-study · homework | Part ② integration side |

## Source materials

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notational differences between the source materials are noted in each part as "we convert." All experimental data are illustrative models and hypothetical values.

## Build

Pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language reinforcement: per room, the professor's on-site question, "in words first" before formulas, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file for wording changes only).
- `tools/content/easy.py` — lab expansion, second pass: the assistant's formula boxes get a "try it with numbers" section of three numbered steps per room (no formulas, only numbers and words, all recomputed); the results from the original formulas go into a collapsible "see with formulas" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels.
- `docs/PLAN_v2.1.md` — the plan document (reflecting persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — nine cover image prompts.

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ja"></a>

# ∇ 特別編 — 矢印ひとつで見る微分・積分と五つの現場

「座標軸の上の器」シリーズの独立した特別編です。∇（ナブラ）ひとつで勾配・発散・回転・ラプラシアンを読み、積分すると三つの定理になること、そして機械学習・深層学習・レンダリング・工場・魚の選別台がすべてこの矢印の上で動いていることを、非専攻者向けの研究室解説で示します。

- 公開アドレス: https://adminmrobo.github.io/vector_calculus_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（8編 · 部屋26）

| ファイル | 編 | 部屋 |
|---|---|---|
| [index.html](index.ja.html) | 目次 · 読み方 | — |
| [00_orientation.html](00_orientation.ja.html) | 0編 オリエンテーション（飛ばしてもよい） | A·B |
| [01_differential.html](01_differential.ja.html) | ①編 微分の側 — ∇ 四兄弟 | 1~6 |
| [02_integral.html](02_integral.ja.html) | ②編 積分の側 — 三つの定理（応用） | 7～9 + 二つの恒等式 |
| [03_machine_learning.html](03_machine_learning.ja.html) | ③編 機械学習 | 10~12 |
| [04_deep_learning.html](04_deep_learning.ja.html) | ④編 深層学習 | 13~15 |
| [05_rendering.html](05_rendering.ja.html) | ⑤編 レンダリング | 16~18 |
| [06_factory.html](06_factory.ja.html) | ⑥編 工場の最適化（工程の時間・費用） | 19~21 |
| [07_fish_market.html](07_fish_market.ja.html) | ⑦編 魚の分類の最適化（モデルの正解率・時間・費用） | 22~26 |

**早い道:** 0編 → ①編（部屋1～5）→ ⑦編。部屋6と②編は応用です。

## 授業の配置（90分 × 3コマ）

| 回 | 内容 |
|---|---|
| 1回目 | 0編 · ①編 |
| 2回目 | ③編 · ④編 · ⑤編 |
| 3回目 | ⑥編 · ⑦編 + 対決 |
| 自習・課題 | ②編 積分の側 |

## 原資料

インフォグラフィック7枚 — Vector Differential Operator · Del Operator (@askwhyvalley)、Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium)、Gradient in Different Coordinate Systems (@matheorems)、Gradient, Divergence & Curl (Quantum Physics、Grok生成)。図は貼り付けず描き直しました。原資料どうしの記号の違いは、各編で「変えました」と明記しています。すべての実験データは説明用のモデル・仮想の数値です。

## 作り方

ページは `tools/build.py` が文言データ（`tools/content/*.py`）を組み込み、自己完結の HTML を作ります（外部リクエストはフォント1つだけ）。

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — やさしい言葉の補強: 部屋ごとに博士の現場の質問、数式の前の「ことばで先に」、式の断片の読み方、手計算の補強、編ごとの AI 判断コーナー（文言だけ直すときはこのファイル）
- `tools/content/easy.py` — 研究室の拡張2次: 助手の数式箱の「数字で一度やってみる」を部屋ごとに番号つきの3ステップに（式なしで数字と言葉で、すべて計算し直し）、元の式で解いた数字は「式で見る」の折りたたみの中へ
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — デザイン、共通モジュール、実験パネル26種
- `docs/PLAN_v2.1.md` — 企画案（ペルソナ評価を反映）
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 表紙9枚の指示文

キャラクター画像: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="uz"></a>

# ∇ maxsus qism — bitta strelka bilan differensial va integral hamda beshta amaliy holat

"Koordinata o'qlaridagi idish" seriyasining mustaqil maxsus qismi. ∇ (nabla) yordamida gradiyent, divergensiya, rotor va Laplasiyan o'qiladi; integrallash uchta teoremaga olib keladi. Mashinaviy o'qitish, chuqur o'qitish, render, zavod va baliq saralash ham shu o'q ustida harakat qilishini texnik bo'lmagan o'quvchi uchun laboratoriya sharhi shaklida ko'rsatadi.

- Ochiq manzil: https://adminmrobo.github.io/vector_calculus_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Tanishtirish](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriyani koreyscha asl nusxa va 6 ta chet tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovi yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nashrga o'tiladi. Tarjima manzili bilan kirilsa, u to'g'ridan-to'g'ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til nashri fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (8 qism · 26 xona)

| Fayllar | qism | xona |
|---|---|---|
| [index.html](index.uz.html) | Mundarija · o'qish yo'li | — |
| [00_orientation.html](00_orientation.uz.html) | 0-qism kirish (o'tkazib yuborish mumkin) | A·B |
| [01_differential.html](01_differential.uz.html) | ①-qism differensial tomoni — ∇ to'rt aka-uka | 1~6 |
| [02_integral.html](02_integral.uz.html) | ②-qism integral tomoni — uchta teorema (chuqurlashtirilgan) | 7–9 + ikki o'ziga xoslik |
| [03_machine_learning.html](03_machine_learning.uz.html) | ③-qism mashinaviy o'qitish | 10~12 |
| [04_deep_learning.html](04_deep_learning.uz.html) | ④-qism chuqur o'qitish | 13~15 |
| [05_rendering.html](05_rendering.uz.html) | ⑤-qism render | 16~18 |
| [06_factory.html](06_factory.uz.html) | ⑥-qism zavod optimallashtirish (jarayon vaqti va xarajati) | 19~21 |
| [07_fish_market.html](07_fish_market.uz.html) | ⑦-qism baliq saralash optimallashtirish (model aniqligi, vaqti va xarajati) | 22~26 |

**Tezkor yo'l:** 0-qism → ①-qism (xona 1–5) → ⑦-qism. 6-xona va ②-qism chuqurlashtirilgan qismlar.

## Dars rejasi (90 daqiqa × 3 seans)

| Seans | Mazmun |
|---|---|
| 1-seans | 0-qism · ①-qism |
| 2-seans | ③-qism · ④-qism · ⑤-qism |
| 3-seans | ⑥-qism · ⑦-qism + bahs |
| Mustaqil ish · uy vazifasi | ②-qism integral tomoni |

## Manba materiallar

7 ta infografika — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, Grok yaratgan). Rasmlar nusxalanmasdan qayta chizildi; manba belgilaridagi farqlar har bir qismda "o'zgartirdik" deb ko'rsatilgan. Barcha tajriba ma'lumotlari tushuntirish uchun model va sun'iy raqamlardir.

## Yaratish

Sahifalar `tools/build.py` orqali matn ma'lumotlari (`tools/content/*.py`) bilan o'rnatilib, mustaqil HTML qilinadi (tashqi so'rov — bitta shrift).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — oson tilda to'ldirish: har bir xonada doktorning amaliy savoli, formuladan oldin "avval so'z bilan", formula bo'laklarini o'qish, qo'lda hisoblash to'ldiruvi, har bir qismda AI hukm burchagi (faqat matnni tahrirlash uchun shu fayl)
- `tools/content/easy.py` — laboratoriya kengaytmasi 2-bosqich: yordamchi formula qutisidagi "Raqam bilan bir marta ko'rib chiqish" har bir xonada 3 ta raqamli bosqichga bo'lingan (formulasiz, raqam va so'z bilan, hammasi qayta hisoblangan), asl formula bilan yechilgan raqamlar "Formula bilan ko'rish" yig'iladigan bo'limida
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — dizayn, umumiy modul, 26 ta tajriba paneli
- `docs/PLAN_v2.1.md` — reja (persona baholari hisobga olingan)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — muqova uchun 9 ta yo'riqnoma

Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ru"></a>

# ∇ Спецвыпуск — дифференцирование и интегрирование на одной стрелке и пять реальных примеров

Самостоятельный спецвыпуск серии «Чаши на осях координат». На одном символе ∇ (набла) разбираем градиент, дивергенцию, ротор и лапласиан, при интегрировании получаем три теоремы, а затем показываем, что машинное обучение, глубокое обучение, рендеринг, фабрика и сортировка рыбы — всё это движется по одним и тем же стрелкам. Объяснение для непрофессионалов в духе исследовательской лаборатории.

- Публичный адрес: https://adminmrobo.github.io/vector_calculus_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (8 частей · 26 комнат)

| Файлы | частей | Комната |
|---|---|---|
| [index.html](index.ru.html) | Оглавление · маршрут чтения | — |
| [00_orientation.html](00_orientation.ru.html) | Часть 0. Ориентация (можно пропустить) | A·B |
| [01_differential.html](01_differential.ru.html) | Часть ①. Дифференцирование — четыре брата ∇ | 1~6 |
| [02_integral.html](02_integral.ru.html) | Часть ②. Интегрирование — три теоремы (углублённо) | 7–9 + два тождества |
| [03_machine_learning.html](03_machine_learning.ru.html) | Часть ③. Машинное обучение | 10~12 |
| [04_deep_learning.html](04_deep_learning.ru.html) | Часть ④. Глубокое обучение | 13~15 |
| [05_rendering.html](05_rendering.ru.html) | Часть ⑤. Рендеринг | 16~18 |
| [06_factory.html](06_factory.ru.html) | Часть ⑥. Оптимизация фабрики (время и стоимость процесса) | 19~21 |
| [07_fish_market.html](07_fish_market.ru.html) | Часть ⑦. Оптимизация сортировки рыбы (точность, время и стоимость модели) | 22~26 |

**Быстрый путь:** часть 0 → часть ① (комнаты 1–5) → часть ⑦. Комната 6 и часть ② — углублённый материал.

## Расписание занятий (3 занятия по 90 минут)

| Занятие | Содержание |
|---|---|
| Занятие 1 | Часть 0 · часть ① |
| Занятие 2 | Части ③ · ④ · ⑤ |
| Занятие 3 | Части ⑥ · ⑦ + поединок |
| Самостоятельная работа и домашнее задание | Часть ② — интегральная сторона |

## Исходные материалы

7 инфографик — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, сгенерировано Grok). Рисунки перерисованы, а различия обозначений между исходниками отмечены в каждой части словом «заменяем». Все экспериментальные данные — учебные модели и условные значения.

## Сборка

Страницы собирает `tools/build.py`, подставляя текстовые данные (`tools/content/*.py`) в самодостаточный HTML (внешний запрос только к одному шрифту).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — упрощённые пояснения: в каждой комнате вопрос доктора из лаборатории, «сначала словами» перед формулой, как читать части формулы, дополнительные ручные расчёты, в каждой части раздел «Суждение ИИ» (для правки текста — этот файл)
- `tools/content/easy.py` — расширение лаборатории, часть 2: в каждой комнате в блоке формулы ассистента «Попробуйте с числами» — три пронумерованных шага (без формул, на числах и словах, все пересчитаны заново), а решение по исходной формуле — в сворачиваемом блоке «Смотреть через формулу»
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — дизайн, общие модули, 26 экспериментальных панелей
- `docs/PLAN_v2.1.md` — план проекта (с учётом оценок персонажей)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — описания для 9 обложек

Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="vi"></a>

# ∇ Special Edition — Differentiation and integration seen through a single arrow, and five real-world sites

This is an independent special edition of the 'Bowls on the Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl and the Laplacian; integrating them yields three theorems; and it shows, in a lab commentary for non-specialists, how machine learning, deep learning, rendering, factories, and fish sorting all move along this arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.vi.html
- Written by Ahn Sangsun (CEO, M-Robo) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Auto-switch: when you first enter a Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as is.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Tệp | Part | Room |
|---|---|---|
| [index.html](index.vi.html) | Contents · reading path | — |
| [00_orientation.html](00_orientation.vi.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.vi.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.vi.html) | Part ② Integration side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.vi.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.vi.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.vi.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.vi.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.vi.html) | Part ⑦ Fish-sorting optimization (model accuracy, time and cost) | 22~26 |

**Fast route:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | Nội dung |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + showdown |
| Self-study and homework | Part ② integration side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences among the source materials are noted as "we change it" in each part. All experimental data are illustrative models and hypothetical values.

## Building

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (external requests are limited to one font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: for each room the doctor's field question, "in words first" before the formula, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file when changing wording only)
- `tools/content/easy.py` — lab expansion round 2: the assistant's formula box "Try it once with numbers" becomes three numbered steps per room (in numbers and words without formulas, all recalculated), with the numbers from the original formulas placed inside a "See it as a formula" collapsible section
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels
- `docs/PLAN_v2.1.md` — planning document (reflecting persona evaluations)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 9 cover image prompts

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ∇ 特別編 — 矢印ひとつで見る微分・積分と五つの現場

「座標軸の上の器」シリーズの独立した特別編です。∇（ナブラ）ひとつで勾配・発散・回転・ラプラシアンを読み、積分すると三つの定理になること、そして機械学習・深層学習・レンダリング・工場・魚の選別台がすべてこの矢印の上で動いていることを、非専攻者向けの研究室解説で示します。

- 公開アドレス: https://adminmrobo.github.io/vector_calculus_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（8編 · 部屋26）

| ファイル | 編 | 部屋 |
|---|---|---|
| [index.html](index.ja.html) | 目次 · 読み方 | — |
| [00_orientation.html](00_orientation.ja.html) | 0編 オリエンテーション（飛ばしてもよい） | A·B |
| [01_differential.html](01_differential.ja.html) | ①編 微分の側 — ∇ 四兄弟 | 1~6 |
| [02_integral.html](02_integral.ja.html) | ②編 積分の側 — 三つの定理（応用） | 7～9 + 二つの恒等式 |
| [03_machine_learning.html](03_machine_learning.ja.html) | ③編 機械学習 | 10~12 |
| [04_deep_learning.html](04_deep_learning.ja.html) | ④編 深層学習 | 13~15 |
| [05_rendering.html](05_rendering.ja.html) | ⑤編 レンダリング | 16~18 |
| [06_factory.html](06_factory.ja.html) | ⑥編 工場の最適化（工程の時間・費用） | 19~21 |
| [07_fish_market.html](07_fish_market.ja.html) | ⑦編 魚の分類の最適化（モデルの正解率・時間・費用） | 22~26 |

**早い道:** 0編 → ①編（部屋1～5）→ ⑦編。部屋6と②編は応用です。

## 授業の配置（90分 × 3コマ）

| 回 | 内容 |
|---|---|
| 1回目 | 0編 · ①編 |
| 2回目 | ③編 · ④編 · ⑤編 |
| 3回目 | ⑥編 · ⑦編 + 対決 |
| 自習・課題 | ②編 積分の側 |

## 原資料

インフォグラフィック7枚 — Vector Differential Operator · Del Operator (@askwhyvalley)、Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium)、Gradient in Different Coordinate Systems (@matheorems)、Gradient, Divergence & Curl (Quantum Physics、Grok生成)。図は貼り付けず描き直しました。原資料どうしの記号の違いは、各編で「変えました」と明記しています。すべての実験データは説明用のモデル・仮想の数値です。

## 作り方

ページは `tools/build.py` が文言データ（`tools/content/*.py`）を組み込み、自己完結の HTML を作ります（外部リクエストはフォント1つだけ）。

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — やさしい言葉の補強: 部屋ごとに博士の現場の質問、数式の前の「ことばで先に」、式の断片の読み方、手計算の補強、編ごとの AI 判断コーナー（文言だけ直すときはこのファイル）
- `tools/content/easy.py` — 研究室の拡張2次: 助手の数式箱の「数字で一度やってみる」を部屋ごとに番号つきの3ステップに（式なしで数字と言葉で、すべて計算し直し）、元の式で解いた数字は「式で見る」の折りたたみの中へ
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — デザイン、共通モジュール、実験パネル26種
- `docs/PLAN_v2.1.md` — 企画案（ペルソナ評価を反映）
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 表紙9枚の指示文

キャラクター画像: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="en"></a>

# ∇ Special Edition — Derivatives, Integrals, and Five Real-World Cases Seen Through One Arrow

This is an independent special edition of the "Bowls on the Coordinate Axes" series. Using a single ∇ (nabla), it reads gradient, divergence, curl, and Laplacian; integrated, they become three theorems. In a lab-style explanation for non-specialists, it shows how machine learning, deep learning, rendering, factory operations, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Files | Part | Room |
|---|---|---|
| [index.html](index.en.html) | Contents · Reading path | — |
| [00_orientation.html](00_orientation.en.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.en.html) | Part ① The derivative side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.en.html) | Part ② The integral side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.en.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.en.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.en.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.en.html) | Part ⑥ Factory optimization (time and cost of a process) | 19~21 |
| [07_fish_market.html](07_fish_market.en.html) | Part ⑦ Fish sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast track:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (3 sessions × 90 minutes)

| Session | Content |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Parts ③ · ④ · ⑤ |
| Session 3 | Parts ⑥ · ⑦ + Showdown |
| Self-study and homework | Part ② integral side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences between the source materials are noted in each part as "changed." All experimental data are illustrative models or hypothetical values.

## How it is built

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into a self-contained HTML file (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: a Doctor's on-site question per room, "in words first" before each formula, how to read formula pieces, manual calculation enhancements, and an AI judgment corner per part (edit this file only for wording changes).
- `tools/content/easy.py` — Lab expansion, round 2: in the Assistant's formula box, "Try it with numbers" is given as three numbered steps per room (no formulas, only numbers and words, all recalculated); the numbers from the original formula appear in a collapsed "See it as a formula" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, and 26 experiment panels.
- `docs/PLAN_v2.1.md` — planning document (incorporates persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — prompts for nine cover images.

Character images: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="zh"></a>

# ∇ Special Edition — Differentiation and Integration Seen Through One Arrow, and Five Real-World Cases

This is a standalone special edition of the 'Bowls on Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl, and Laplacian; integrating them yields the three theorems; and it shows, in a lab guide for non-specialists, how machine learning, deep learning, rendering, factory processes, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.zh.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| 文件 | parts | 房间 |
|---|---|---|
| [index.html](index.zh.html) | Table of contents · Reading paths | — |
| [00_orientation.html](00_orientation.zh.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.zh.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.zh.html) | Part ② Integration side — the three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.zh.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.zh.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.zh.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.zh.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.zh.html) | Part ⑦ Fish-sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast path:** Part 0 → Part ①(rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | 内容 |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + match |
| Self-study · homework | Part ② integration side |

## Source materials

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notational differences between the source materials are noted in each part as "we convert." All experimental data are illustrative models and hypothetical values.

## Build

Pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language reinforcement: per room, the professor's on-site question, "in words first" before formulas, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file for wording changes only).
- `tools/content/easy.py` — lab expansion, second pass: the assistant's formula boxes get a "try it with numbers" section of three numbered steps per room (no formulas, only numbers and words, all recomputed); the results from the original formulas go into a collapsible "see with formulas" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels.
- `docs/PLAN_v2.1.md` — the plan document (reflecting persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — nine cover image prompts.

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ja"></a>

# ∇ 特別編 — 矢印ひとつで見る微分・積分と五つの現場

「座標軸の上の器」シリーズの独立した特別編です。∇（ナブラ）ひとつで勾配・発散・回転・ラプラシアンを読み、積分すると三つの定理になること、そして機械学習・深層学習・レンダリング・工場・魚の選別台がすべてこの矢印の上で動いていることを、非専攻者向けの研究室解説で示します。

- 公開アドレス: https://adminmrobo.github.io/vector_calculus_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（8編 · 部屋26）

| ファイル | 編 | 部屋 |
|---|---|---|
| [index.html](index.ja.html) | 目次 · 読み方 | — |
| [00_orientation.html](00_orientation.ja.html) | 0編 オリエンテーション（飛ばしてもよい） | A·B |
| [01_differential.html](01_differential.ja.html) | ①編 微分の側 — ∇ 四兄弟 | 1~6 |
| [02_integral.html](02_integral.ja.html) | ②編 積分の側 — 三つの定理（応用） | 7～9 + 二つの恒等式 |
| [03_machine_learning.html](03_machine_learning.ja.html) | ③編 機械学習 | 10~12 |
| [04_deep_learning.html](04_deep_learning.ja.html) | ④編 深層学習 | 13~15 |
| [05_rendering.html](05_rendering.ja.html) | ⑤編 レンダリング | 16~18 |
| [06_factory.html](06_factory.ja.html) | ⑥編 工場の最適化（工程の時間・費用） | 19~21 |
| [07_fish_market.html](07_fish_market.ja.html) | ⑦編 魚の分類の最適化（モデルの正解率・時間・費用） | 22~26 |

**早い道:** 0編 → ①編（部屋1～5）→ ⑦編。部屋6と②編は応用です。

## 授業の配置（90分 × 3コマ）

| 回 | 内容 |
|---|---|
| 1回目 | 0編 · ①編 |
| 2回目 | ③編 · ④編 · ⑤編 |
| 3回目 | ⑥編 · ⑦編 + 対決 |
| 自習・課題 | ②編 積分の側 |

## 原資料

インフォグラフィック7枚 — Vector Differential Operator · Del Operator (@askwhyvalley)、Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium)、Gradient in Different Coordinate Systems (@matheorems)、Gradient, Divergence & Curl (Quantum Physics、Grok生成)。図は貼り付けず描き直しました。原資料どうしの記号の違いは、各編で「変えました」と明記しています。すべての実験データは説明用のモデル・仮想の数値です。

## 作り方

ページは `tools/build.py` が文言データ（`tools/content/*.py`）を組み込み、自己完結の HTML を作ります（外部リクエストはフォント1つだけ）。

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — やさしい言葉の補強: 部屋ごとに博士の現場の質問、数式の前の「ことばで先に」、式の断片の読み方、手計算の補強、編ごとの AI 判断コーナー（文言だけ直すときはこのファイル）
- `tools/content/easy.py` — 研究室の拡張2次: 助手の数式箱の「数字で一度やってみる」を部屋ごとに番号つきの3ステップに（式なしで数字と言葉で、すべて計算し直し）、元の式で解いた数字は「式で見る」の折りたたみの中へ
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — デザイン、共通モジュール、実験パネル26種
- `docs/PLAN_v2.1.md` — 企画案（ペルソナ評価を反映）
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 表紙9枚の指示文

キャラクター画像: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="uz"></a>

# ∇ maxsus qism — bitta strelka bilan differensial va integral hamda beshta amaliy holat

"Koordinata o'qlaridagi idish" seriyasining mustaqil maxsus qismi. ∇ (nabla) yordamida gradiyent, divergensiya, rotor va Laplasiyan o'qiladi; integrallash uchta teoremaga olib keladi. Mashinaviy o'qitish, chuqur o'qitish, render, zavod va baliq saralash ham shu o'q ustida harakat qilishini texnik bo'lmagan o'quvchi uchun laboratoriya sharhi shaklida ko'rsatadi.

- Ochiq manzil: https://adminmrobo.github.io/vector_calculus_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Tanishtirish](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriyani koreyscha asl nusxa va 6 ta chet tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovi yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nashrga o'tiladi. Tarjima manzili bilan kirilsa, u to'g'ridan-to'g'ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til nashri fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (8 qism · 26 xona)

| Fayllar | qism | xona |
|---|---|---|
| [index.html](index.uz.html) | Mundarija · o'qish yo'li | — |
| [00_orientation.html](00_orientation.uz.html) | 0-qism kirish (o'tkazib yuborish mumkin) | A·B |
| [01_differential.html](01_differential.uz.html) | ①-qism differensial tomoni — ∇ to'rt aka-uka | 1~6 |
| [02_integral.html](02_integral.uz.html) | ②-qism integral tomoni — uchta teorema (chuqurlashtirilgan) | 7–9 + ikki o'ziga xoslik |
| [03_machine_learning.html](03_machine_learning.uz.html) | ③-qism mashinaviy o'qitish | 10~12 |
| [04_deep_learning.html](04_deep_learning.uz.html) | ④-qism chuqur o'qitish | 13~15 |
| [05_rendering.html](05_rendering.uz.html) | ⑤-qism render | 16~18 |
| [06_factory.html](06_factory.uz.html) | ⑥-qism zavod optimallashtirish (jarayon vaqti va xarajati) | 19~21 |
| [07_fish_market.html](07_fish_market.uz.html) | ⑦-qism baliq saralash optimallashtirish (model aniqligi, vaqti va xarajati) | 22~26 |

**Tezkor yo'l:** 0-qism → ①-qism (xona 1–5) → ⑦-qism. 6-xona va ②-qism chuqurlashtirilgan qismlar.

## Dars rejasi (90 daqiqa × 3 seans)

| Seans | Mazmun |
|---|---|
| 1-seans | 0-qism · ①-qism |
| 2-seans | ③-qism · ④-qism · ⑤-qism |
| 3-seans | ⑥-qism · ⑦-qism + bahs |
| Mustaqil ish · uy vazifasi | ②-qism integral tomoni |

## Manba materiallar

7 ta infografika — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, Grok yaratgan). Rasmlar nusxalanmasdan qayta chizildi; manba belgilaridagi farqlar har bir qismda "o'zgartirdik" deb ko'rsatilgan. Barcha tajriba ma'lumotlari tushuntirish uchun model va sun'iy raqamlardir.

## Yaratish

Sahifalar `tools/build.py` orqali matn ma'lumotlari (`tools/content/*.py`) bilan o'rnatilib, mustaqil HTML qilinadi (tashqi so'rov — bitta shrift).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — oson tilda to'ldirish: har bir xonada doktorning amaliy savoli, formuladan oldin "avval so'z bilan", formula bo'laklarini o'qish, qo'lda hisoblash to'ldiruvi, har bir qismda AI hukm burchagi (faqat matnni tahrirlash uchun shu fayl)
- `tools/content/easy.py` — laboratoriya kengaytmasi 2-bosqich: yordamchi formula qutisidagi "Raqam bilan bir marta ko'rib chiqish" har bir xonada 3 ta raqamli bosqichga bo'lingan (formulasiz, raqam va so'z bilan, hammasi qayta hisoblangan), asl formula bilan yechilgan raqamlar "Formula bilan ko'rish" yig'iladigan bo'limida
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — dizayn, umumiy modul, 26 ta tajriba paneli
- `docs/PLAN_v2.1.md` — reja (persona baholari hisobga olingan)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — muqova uchun 9 ta yo'riqnoma

Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ru"></a>

# ∇ Спецвыпуск — дифференцирование и интегрирование на одной стрелке и пять реальных примеров

Самостоятельный спецвыпуск серии «Чаши на осях координат». На одном символе ∇ (набла) разбираем градиент, дивергенцию, ротор и лапласиан, при интегрировании получаем три теоремы, а затем показываем, что машинное обучение, глубокое обучение, рендеринг, фабрика и сортировка рыбы — всё это движется по одним и тем же стрелкам. Объяснение для непрофессионалов в духе исследовательской лаборатории.

- Публичный адрес: https://adminmrobo.github.io/vector_calculus_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (8 частей · 26 комнат)

| Файлы | частей | Комната |
|---|---|---|
| [index.html](index.ru.html) | Оглавление · маршрут чтения | — |
| [00_orientation.html](00_orientation.ru.html) | Часть 0. Ориентация (можно пропустить) | A·B |
| [01_differential.html](01_differential.ru.html) | Часть ①. Дифференцирование — четыре брата ∇ | 1~6 |
| [02_integral.html](02_integral.ru.html) | Часть ②. Интегрирование — три теоремы (углублённо) | 7–9 + два тождества |
| [03_machine_learning.html](03_machine_learning.ru.html) | Часть ③. Машинное обучение | 10~12 |
| [04_deep_learning.html](04_deep_learning.ru.html) | Часть ④. Глубокое обучение | 13~15 |
| [05_rendering.html](05_rendering.ru.html) | Часть ⑤. Рендеринг | 16~18 |
| [06_factory.html](06_factory.ru.html) | Часть ⑥. Оптимизация фабрики (время и стоимость процесса) | 19~21 |
| [07_fish_market.html](07_fish_market.ru.html) | Часть ⑦. Оптимизация сортировки рыбы (точность, время и стоимость модели) | 22~26 |

**Быстрый путь:** часть 0 → часть ① (комнаты 1–5) → часть ⑦. Комната 6 и часть ② — углублённый материал.

## Расписание занятий (3 занятия по 90 минут)

| Занятие | Содержание |
|---|---|
| Занятие 1 | Часть 0 · часть ① |
| Занятие 2 | Части ③ · ④ · ⑤ |
| Занятие 3 | Части ⑥ · ⑦ + поединок |
| Самостоятельная работа и домашнее задание | Часть ② — интегральная сторона |

## Исходные материалы

7 инфографик — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, сгенерировано Grok). Рисунки перерисованы, а различия обозначений между исходниками отмечены в каждой части словом «заменяем». Все экспериментальные данные — учебные модели и условные значения.

## Сборка

Страницы собирает `tools/build.py`, подставляя текстовые данные (`tools/content/*.py`) в самодостаточный HTML (внешний запрос только к одному шрифту).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — упрощённые пояснения: в каждой комнате вопрос доктора из лаборатории, «сначала словами» перед формулой, как читать части формулы, дополнительные ручные расчёты, в каждой части раздел «Суждение ИИ» (для правки текста — этот файл)
- `tools/content/easy.py` — расширение лаборатории, часть 2: в каждой комнате в блоке формулы ассистента «Попробуйте с числами» — три пронумерованных шага (без формул, на числах и словах, все пересчитаны заново), а решение по исходной формуле — в сворачиваемом блоке «Смотреть через формулу»
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — дизайн, общие модули, 26 экспериментальных панелей
- `docs/PLAN_v2.1.md` — план проекта (с учётом оценок персонажей)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — описания для 9 обложек

Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="vi"></a>

# ∇ Special Edition — Differentiation and integration seen through a single arrow, and five real-world sites

This is an independent special edition of the 'Bowls on the Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl and the Laplacian; integrating them yields three theorems; and it shows, in a lab commentary for non-specialists, how machine learning, deep learning, rendering, factories, and fish sorting all move along this arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.vi.html
- Written by Ahn Sangsun (CEO, M-Robo) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Auto-switch: when you first enter a Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as is.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Tệp | Part | Room |
|---|---|---|
| [index.html](index.vi.html) | Contents · reading path | — |
| [00_orientation.html](00_orientation.vi.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.vi.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.vi.html) | Part ② Integration side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.vi.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.vi.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.vi.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.vi.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.vi.html) | Part ⑦ Fish-sorting optimization (model accuracy, time and cost) | 22~26 |

**Fast route:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | Nội dung |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + showdown |
| Self-study and homework | Part ② integration side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences among the source materials are noted as "we change it" in each part. All experimental data are illustrative models and hypothetical values.

## Building

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (external requests are limited to one font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: for each room the doctor's field question, "in words first" before the formula, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file when changing wording only)
- `tools/content/easy.py` — lab expansion round 2: the assistant's formula box "Try it once with numbers" becomes three numbered steps per room (in numbers and words without formulas, all recalculated), with the numbers from the original formulas placed inside a "See it as a formula" collapsible section
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels
- `docs/PLAN_v2.1.md` — planning document (reflecting persona evaluations)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 9 cover image prompts

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ∇ maxsus qism — bitta strelka bilan differensial va integral hamda beshta amaliy holat

"Koordinata o'qlaridagi idish" seriyasining mustaqil maxsus qismi. ∇ (nabla) yordamida gradiyent, divergensiya, rotor va Laplasiyan o'qiladi; integrallash uchta teoremaga olib keladi. Mashinaviy o'qitish, chuqur o'qitish, render, zavod va baliq saralash ham shu o'q ustida harakat qilishini texnik bo'lmagan o'quvchi uchun laboratoriya sharhi shaklida ko'rsatadi.

- Ochiq manzil: https://adminmrobo.github.io/vector_calculus_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Tanishtirish](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriyani koreyscha asl nusxa va 6 ta chet tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovi yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nashrga o'tiladi. Tarjima manzili bilan kirilsa, u to'g'ridan-to'g'ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til nashri fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (8 qism · 26 xona)

| Fayllar | qism | xona |
|---|---|---|
| [index.html](index.uz.html) | Mundarija · o'qish yo'li | — |
| [00_orientation.html](00_orientation.uz.html) | 0-qism kirish (o'tkazib yuborish mumkin) | A·B |
| [01_differential.html](01_differential.uz.html) | ①-qism differensial tomoni — ∇ to'rt aka-uka | 1~6 |
| [02_integral.html](02_integral.uz.html) | ②-qism integral tomoni — uchta teorema (chuqurlashtirilgan) | 7–9 + ikki o'ziga xoslik |
| [03_machine_learning.html](03_machine_learning.uz.html) | ③-qism mashinaviy o'qitish | 10~12 |
| [04_deep_learning.html](04_deep_learning.uz.html) | ④-qism chuqur o'qitish | 13~15 |
| [05_rendering.html](05_rendering.uz.html) | ⑤-qism render | 16~18 |
| [06_factory.html](06_factory.uz.html) | ⑥-qism zavod optimallashtirish (jarayon vaqti va xarajati) | 19~21 |
| [07_fish_market.html](07_fish_market.uz.html) | ⑦-qism baliq saralash optimallashtirish (model aniqligi, vaqti va xarajati) | 22~26 |

**Tezkor yo'l:** 0-qism → ①-qism (xona 1–5) → ⑦-qism. 6-xona va ②-qism chuqurlashtirilgan qismlar.

## Dars rejasi (90 daqiqa × 3 seans)

| Seans | Mazmun |
|---|---|
| 1-seans | 0-qism · ①-qism |
| 2-seans | ③-qism · ④-qism · ⑤-qism |
| 3-seans | ⑥-qism · ⑦-qism + bahs |
| Mustaqil ish · uy vazifasi | ②-qism integral tomoni |

## Manba materiallar

7 ta infografika — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, Grok yaratgan). Rasmlar nusxalanmasdan qayta chizildi; manba belgilaridagi farqlar har bir qismda "o'zgartirdik" deb ko'rsatilgan. Barcha tajriba ma'lumotlari tushuntirish uchun model va sun'iy raqamlardir.

## Yaratish

Sahifalar `tools/build.py` orqali matn ma'lumotlari (`tools/content/*.py`) bilan o'rnatilib, mustaqil HTML qilinadi (tashqi so'rov — bitta shrift).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — oson tilda to'ldirish: har bir xonada doktorning amaliy savoli, formuladan oldin "avval so'z bilan", formula bo'laklarini o'qish, qo'lda hisoblash to'ldiruvi, har bir qismda AI hukm burchagi (faqat matnni tahrirlash uchun shu fayl)
- `tools/content/easy.py` — laboratoriya kengaytmasi 2-bosqich: yordamchi formula qutisidagi "Raqam bilan bir marta ko'rib chiqish" har bir xonada 3 ta raqamli bosqichga bo'lingan (formulasiz, raqam va so'z bilan, hammasi qayta hisoblangan), asl formula bilan yechilgan raqamlar "Formula bilan ko'rish" yig'iladigan bo'limida
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — dizayn, umumiy modul, 26 ta tajriba paneli
- `docs/PLAN_v2.1.md` — reja (persona baholari hisobga olingan)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — muqova uchun 9 ta yo'riqnoma

Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="en"></a>

# ∇ Special Edition — Derivatives, Integrals, and Five Real-World Cases Seen Through One Arrow

This is an independent special edition of the "Bowls on the Coordinate Axes" series. Using a single ∇ (nabla), it reads gradient, divergence, curl, and Laplacian; integrated, they become three theorems. In a lab-style explanation for non-specialists, it shows how machine learning, deep learning, rendering, factory operations, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Files | Part | Room |
|---|---|---|
| [index.html](index.en.html) | Contents · Reading path | — |
| [00_orientation.html](00_orientation.en.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.en.html) | Part ① The derivative side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.en.html) | Part ② The integral side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.en.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.en.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.en.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.en.html) | Part ⑥ Factory optimization (time and cost of a process) | 19~21 |
| [07_fish_market.html](07_fish_market.en.html) | Part ⑦ Fish sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast track:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (3 sessions × 90 minutes)

| Session | Content |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Parts ③ · ④ · ⑤ |
| Session 3 | Parts ⑥ · ⑦ + Showdown |
| Self-study and homework | Part ② integral side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences between the source materials are noted in each part as "changed." All experimental data are illustrative models or hypothetical values.

## How it is built

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into a self-contained HTML file (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: a Doctor's on-site question per room, "in words first" before each formula, how to read formula pieces, manual calculation enhancements, and an AI judgment corner per part (edit this file only for wording changes).
- `tools/content/easy.py` — Lab expansion, round 2: in the Assistant's formula box, "Try it with numbers" is given as three numbered steps per room (no formulas, only numbers and words, all recalculated); the numbers from the original formula appear in a collapsed "See it as a formula" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, and 26 experiment panels.
- `docs/PLAN_v2.1.md` — planning document (incorporates persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — prompts for nine cover images.

Character images: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="zh"></a>

# ∇ Special Edition — Differentiation and Integration Seen Through One Arrow, and Five Real-World Cases

This is a standalone special edition of the 'Bowls on Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl, and Laplacian; integrating them yields the three theorems; and it shows, in a lab guide for non-specialists, how machine learning, deep learning, rendering, factory processes, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.zh.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| 文件 | parts | 房间 |
|---|---|---|
| [index.html](index.zh.html) | Table of contents · Reading paths | — |
| [00_orientation.html](00_orientation.zh.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.zh.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.zh.html) | Part ② Integration side — the three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.zh.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.zh.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.zh.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.zh.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.zh.html) | Part ⑦ Fish-sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast path:** Part 0 → Part ①(rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | 内容 |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + match |
| Self-study · homework | Part ② integration side |

## Source materials

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notational differences between the source materials are noted in each part as "we convert." All experimental data are illustrative models and hypothetical values.

## Build

Pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language reinforcement: per room, the professor's on-site question, "in words first" before formulas, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file for wording changes only).
- `tools/content/easy.py` — lab expansion, second pass: the assistant's formula boxes get a "try it with numbers" section of three numbered steps per room (no formulas, only numbers and words, all recomputed); the results from the original formulas go into a collapsible "see with formulas" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels.
- `docs/PLAN_v2.1.md` — the plan document (reflecting persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — nine cover image prompts.

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ja"></a>

# ∇ 特別編 — 矢印ひとつで見る微分・積分と五つの現場

「座標軸の上の器」シリーズの独立した特別編です。∇（ナブラ）ひとつで勾配・発散・回転・ラプラシアンを読み、積分すると三つの定理になること、そして機械学習・深層学習・レンダリング・工場・魚の選別台がすべてこの矢印の上で動いていることを、非専攻者向けの研究室解説で示します。

- 公開アドレス: https://adminmrobo.github.io/vector_calculus_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（8編 · 部屋26）

| ファイル | 編 | 部屋 |
|---|---|---|
| [index.html](index.ja.html) | 目次 · 読み方 | — |
| [00_orientation.html](00_orientation.ja.html) | 0編 オリエンテーション（飛ばしてもよい） | A·B |
| [01_differential.html](01_differential.ja.html) | ①編 微分の側 — ∇ 四兄弟 | 1~6 |
| [02_integral.html](02_integral.ja.html) | ②編 積分の側 — 三つの定理（応用） | 7～9 + 二つの恒等式 |
| [03_machine_learning.html](03_machine_learning.ja.html) | ③編 機械学習 | 10~12 |
| [04_deep_learning.html](04_deep_learning.ja.html) | ④編 深層学習 | 13~15 |
| [05_rendering.html](05_rendering.ja.html) | ⑤編 レンダリング | 16~18 |
| [06_factory.html](06_factory.ja.html) | ⑥編 工場の最適化（工程の時間・費用） | 19~21 |
| [07_fish_market.html](07_fish_market.ja.html) | ⑦編 魚の分類の最適化（モデルの正解率・時間・費用） | 22~26 |

**早い道:** 0編 → ①編（部屋1～5）→ ⑦編。部屋6と②編は応用です。

## 授業の配置（90分 × 3コマ）

| 回 | 内容 |
|---|---|
| 1回目 | 0編 · ①編 |
| 2回目 | ③編 · ④編 · ⑤編 |
| 3回目 | ⑥編 · ⑦編 + 対決 |
| 自習・課題 | ②編 積分の側 |

## 原資料

インフォグラフィック7枚 — Vector Differential Operator · Del Operator (@askwhyvalley)、Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium)、Gradient in Different Coordinate Systems (@matheorems)、Gradient, Divergence & Curl (Quantum Physics、Grok生成)。図は貼り付けず描き直しました。原資料どうしの記号の違いは、各編で「変えました」と明記しています。すべての実験データは説明用のモデル・仮想の数値です。

## 作り方

ページは `tools/build.py` が文言データ（`tools/content/*.py`）を組み込み、自己完結の HTML を作ります（外部リクエストはフォント1つだけ）。

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — やさしい言葉の補強: 部屋ごとに博士の現場の質問、数式の前の「ことばで先に」、式の断片の読み方、手計算の補強、編ごとの AI 判断コーナー（文言だけ直すときはこのファイル）
- `tools/content/easy.py` — 研究室の拡張2次: 助手の数式箱の「数字で一度やってみる」を部屋ごとに番号つきの3ステップに（式なしで数字と言葉で、すべて計算し直し）、元の式で解いた数字は「式で見る」の折りたたみの中へ
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — デザイン、共通モジュール、実験パネル26種
- `docs/PLAN_v2.1.md` — 企画案（ペルソナ評価を反映）
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 表紙9枚の指示文

キャラクター画像: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="uz"></a>

# ∇ maxsus qism — bitta strelka bilan differensial va integral hamda beshta amaliy holat

"Koordinata o'qlaridagi idish" seriyasining mustaqil maxsus qismi. ∇ (nabla) yordamida gradiyent, divergensiya, rotor va Laplasiyan o'qiladi; integrallash uchta teoremaga olib keladi. Mashinaviy o'qitish, chuqur o'qitish, render, zavod va baliq saralash ham shu o'q ustida harakat qilishini texnik bo'lmagan o'quvchi uchun laboratoriya sharhi shaklida ko'rsatadi.

- Ochiq manzil: https://adminmrobo.github.io/vector_calculus_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Tanishtirish](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriyani koreyscha asl nusxa va 6 ta chet tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovi yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nashrga o'tiladi. Tarjima manzili bilan kirilsa, u to'g'ridan-to'g'ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til nashri fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (8 qism · 26 xona)

| Fayllar | qism | xona |
|---|---|---|
| [index.html](index.uz.html) | Mundarija · o'qish yo'li | — |
| [00_orientation.html](00_orientation.uz.html) | 0-qism kirish (o'tkazib yuborish mumkin) | A·B |
| [01_differential.html](01_differential.uz.html) | ①-qism differensial tomoni — ∇ to'rt aka-uka | 1~6 |
| [02_integral.html](02_integral.uz.html) | ②-qism integral tomoni — uchta teorema (chuqurlashtirilgan) | 7–9 + ikki o'ziga xoslik |
| [03_machine_learning.html](03_machine_learning.uz.html) | ③-qism mashinaviy o'qitish | 10~12 |
| [04_deep_learning.html](04_deep_learning.uz.html) | ④-qism chuqur o'qitish | 13~15 |
| [05_rendering.html](05_rendering.uz.html) | ⑤-qism render | 16~18 |
| [06_factory.html](06_factory.uz.html) | ⑥-qism zavod optimallashtirish (jarayon vaqti va xarajati) | 19~21 |
| [07_fish_market.html](07_fish_market.uz.html) | ⑦-qism baliq saralash optimallashtirish (model aniqligi, vaqti va xarajati) | 22~26 |

**Tezkor yo'l:** 0-qism → ①-qism (xona 1–5) → ⑦-qism. 6-xona va ②-qism chuqurlashtirilgan qismlar.

## Dars rejasi (90 daqiqa × 3 seans)

| Seans | Mazmun |
|---|---|
| 1-seans | 0-qism · ①-qism |
| 2-seans | ③-qism · ④-qism · ⑤-qism |
| 3-seans | ⑥-qism · ⑦-qism + bahs |
| Mustaqil ish · uy vazifasi | ②-qism integral tomoni |

## Manba materiallar

7 ta infografika — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, Grok yaratgan). Rasmlar nusxalanmasdan qayta chizildi; manba belgilaridagi farqlar har bir qismda "o'zgartirdik" deb ko'rsatilgan. Barcha tajriba ma'lumotlari tushuntirish uchun model va sun'iy raqamlardir.

## Yaratish

Sahifalar `tools/build.py` orqali matn ma'lumotlari (`tools/content/*.py`) bilan o'rnatilib, mustaqil HTML qilinadi (tashqi so'rov — bitta shrift).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — oson tilda to'ldirish: har bir xonada doktorning amaliy savoli, formuladan oldin "avval so'z bilan", formula bo'laklarini o'qish, qo'lda hisoblash to'ldiruvi, har bir qismda AI hukm burchagi (faqat matnni tahrirlash uchun shu fayl)
- `tools/content/easy.py` — laboratoriya kengaytmasi 2-bosqich: yordamchi formula qutisidagi "Raqam bilan bir marta ko'rib chiqish" har bir xonada 3 ta raqamli bosqichga bo'lingan (formulasiz, raqam va so'z bilan, hammasi qayta hisoblangan), asl formula bilan yechilgan raqamlar "Formula bilan ko'rish" yig'iladigan bo'limida
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — dizayn, umumiy modul, 26 ta tajriba paneli
- `docs/PLAN_v2.1.md` — reja (persona baholari hisobga olingan)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — muqova uchun 9 ta yo'riqnoma

Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ru"></a>

# ∇ Спецвыпуск — дифференцирование и интегрирование на одной стрелке и пять реальных примеров

Самостоятельный спецвыпуск серии «Чаши на осях координат». На одном символе ∇ (набла) разбираем градиент, дивергенцию, ротор и лапласиан, при интегрировании получаем три теоремы, а затем показываем, что машинное обучение, глубокое обучение, рендеринг, фабрика и сортировка рыбы — всё это движется по одним и тем же стрелкам. Объяснение для непрофессионалов в духе исследовательской лаборатории.

- Публичный адрес: https://adminmrobo.github.io/vector_calculus_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (8 частей · 26 комнат)

| Файлы | частей | Комната |
|---|---|---|
| [index.html](index.ru.html) | Оглавление · маршрут чтения | — |
| [00_orientation.html](00_orientation.ru.html) | Часть 0. Ориентация (можно пропустить) | A·B |
| [01_differential.html](01_differential.ru.html) | Часть ①. Дифференцирование — четыре брата ∇ | 1~6 |
| [02_integral.html](02_integral.ru.html) | Часть ②. Интегрирование — три теоремы (углублённо) | 7–9 + два тождества |
| [03_machine_learning.html](03_machine_learning.ru.html) | Часть ③. Машинное обучение | 10~12 |
| [04_deep_learning.html](04_deep_learning.ru.html) | Часть ④. Глубокое обучение | 13~15 |
| [05_rendering.html](05_rendering.ru.html) | Часть ⑤. Рендеринг | 16~18 |
| [06_factory.html](06_factory.ru.html) | Часть ⑥. Оптимизация фабрики (время и стоимость процесса) | 19~21 |
| [07_fish_market.html](07_fish_market.ru.html) | Часть ⑦. Оптимизация сортировки рыбы (точность, время и стоимость модели) | 22~26 |

**Быстрый путь:** часть 0 → часть ① (комнаты 1–5) → часть ⑦. Комната 6 и часть ② — углублённый материал.

## Расписание занятий (3 занятия по 90 минут)

| Занятие | Содержание |
|---|---|
| Занятие 1 | Часть 0 · часть ① |
| Занятие 2 | Части ③ · ④ · ⑤ |
| Занятие 3 | Части ⑥ · ⑦ + поединок |
| Самостоятельная работа и домашнее задание | Часть ② — интегральная сторона |

## Исходные материалы

7 инфографик — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, сгенерировано Grok). Рисунки перерисованы, а различия обозначений между исходниками отмечены в каждой части словом «заменяем». Все экспериментальные данные — учебные модели и условные значения.

## Сборка

Страницы собирает `tools/build.py`, подставляя текстовые данные (`tools/content/*.py`) в самодостаточный HTML (внешний запрос только к одному шрифту).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — упрощённые пояснения: в каждой комнате вопрос доктора из лаборатории, «сначала словами» перед формулой, как читать части формулы, дополнительные ручные расчёты, в каждой части раздел «Суждение ИИ» (для правки текста — этот файл)
- `tools/content/easy.py` — расширение лаборатории, часть 2: в каждой комнате в блоке формулы ассистента «Попробуйте с числами» — три пронумерованных шага (без формул, на числах и словах, все пересчитаны заново), а решение по исходной формуле — в сворачиваемом блоке «Смотреть через формулу»
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — дизайн, общие модули, 26 экспериментальных панелей
- `docs/PLAN_v2.1.md` — план проекта (с учётом оценок персонажей)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — описания для 9 обложек

Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="vi"></a>

# ∇ Special Edition — Differentiation and integration seen through a single arrow, and five real-world sites

This is an independent special edition of the 'Bowls on the Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl and the Laplacian; integrating them yields three theorems; and it shows, in a lab commentary for non-specialists, how machine learning, deep learning, rendering, factories, and fish sorting all move along this arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.vi.html
- Written by Ahn Sangsun (CEO, M-Robo) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Auto-switch: when you first enter a Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as is.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Tệp | Part | Room |
|---|---|---|
| [index.html](index.vi.html) | Contents · reading path | — |
| [00_orientation.html](00_orientation.vi.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.vi.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.vi.html) | Part ② Integration side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.vi.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.vi.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.vi.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.vi.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.vi.html) | Part ⑦ Fish-sorting optimization (model accuracy, time and cost) | 22~26 |

**Fast route:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | Nội dung |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + showdown |
| Self-study and homework | Part ② integration side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences among the source materials are noted as "we change it" in each part. All experimental data are illustrative models and hypothetical values.

## Building

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (external requests are limited to one font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: for each room the doctor's field question, "in words first" before the formula, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file when changing wording only)
- `tools/content/easy.py` — lab expansion round 2: the assistant's formula box "Try it once with numbers" becomes three numbered steps per room (in numbers and words without formulas, all recalculated), with the numbers from the original formulas placed inside a "See it as a formula" collapsible section
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels
- `docs/PLAN_v2.1.md` — planning document (reflecting persona evaluations)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 9 cover image prompts

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ∇ Спецвыпуск — дифференцирование и интегрирование на одной стрелке и пять реальных примеров

Самостоятельный спецвыпуск серии «Чаши на осях координат». На одном символе ∇ (набла) разбираем градиент, дивергенцию, ротор и лапласиан, при интегрировании получаем три теоремы, а затем показываем, что машинное обучение, глубокое обучение, рендеринг, фабрика и сортировка рыбы — всё это движется по одним и тем же стрелкам. Объяснение для непрофессионалов в духе исследовательской лаборатории.

- Публичный адрес: https://adminmrobo.github.io/vector_calculus_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (8 частей · 26 комнат)

| Файлы | частей | Комната |
|---|---|---|
| [index.html](index.ru.html) | Оглавление · маршрут чтения | — |
| [00_orientation.html](00_orientation.ru.html) | Часть 0. Ориентация (можно пропустить) | A·B |
| [01_differential.html](01_differential.ru.html) | Часть ①. Дифференцирование — четыре брата ∇ | 1~6 |
| [02_integral.html](02_integral.ru.html) | Часть ②. Интегрирование — три теоремы (углублённо) | 7–9 + два тождества |
| [03_machine_learning.html](03_machine_learning.ru.html) | Часть ③. Машинное обучение | 10~12 |
| [04_deep_learning.html](04_deep_learning.ru.html) | Часть ④. Глубокое обучение | 13~15 |
| [05_rendering.html](05_rendering.ru.html) | Часть ⑤. Рендеринг | 16~18 |
| [06_factory.html](06_factory.ru.html) | Часть ⑥. Оптимизация фабрики (время и стоимость процесса) | 19~21 |
| [07_fish_market.html](07_fish_market.ru.html) | Часть ⑦. Оптимизация сортировки рыбы (точность, время и стоимость модели) | 22~26 |

**Быстрый путь:** часть 0 → часть ① (комнаты 1–5) → часть ⑦. Комната 6 и часть ② — углублённый материал.

## Расписание занятий (3 занятия по 90 минут)

| Занятие | Содержание |
|---|---|
| Занятие 1 | Часть 0 · часть ① |
| Занятие 2 | Части ③ · ④ · ⑤ |
| Занятие 3 | Части ⑥ · ⑦ + поединок |
| Самостоятельная работа и домашнее задание | Часть ② — интегральная сторона |

## Исходные материалы

7 инфографик — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, сгенерировано Grok). Рисунки перерисованы, а различия обозначений между исходниками отмечены в каждой части словом «заменяем». Все экспериментальные данные — учебные модели и условные значения.

## Сборка

Страницы собирает `tools/build.py`, подставляя текстовые данные (`tools/content/*.py`) в самодостаточный HTML (внешний запрос только к одному шрифту).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — упрощённые пояснения: в каждой комнате вопрос доктора из лаборатории, «сначала словами» перед формулой, как читать части формулы, дополнительные ручные расчёты, в каждой части раздел «Суждение ИИ» (для правки текста — этот файл)
- `tools/content/easy.py` — расширение лаборатории, часть 2: в каждой комнате в блоке формулы ассистента «Попробуйте с числами» — три пронумерованных шага (без формул, на числах и словах, все пересчитаны заново), а решение по исходной формуле — в сворачиваемом блоке «Смотреть через формулу»
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — дизайн, общие модули, 26 экспериментальных панелей
- `docs/PLAN_v2.1.md` — план проекта (с учётом оценок персонажей)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — описания для 9 обложек

Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="en"></a>

# ∇ Special Edition — Derivatives, Integrals, and Five Real-World Cases Seen Through One Arrow

This is an independent special edition of the "Bowls on the Coordinate Axes" series. Using a single ∇ (nabla), it reads gradient, divergence, curl, and Laplacian; integrated, they become three theorems. In a lab-style explanation for non-specialists, it shows how machine learning, deep learning, rendering, factory operations, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Files | Part | Room |
|---|---|---|
| [index.html](index.en.html) | Contents · Reading path | — |
| [00_orientation.html](00_orientation.en.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.en.html) | Part ① The derivative side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.en.html) | Part ② The integral side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.en.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.en.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.en.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.en.html) | Part ⑥ Factory optimization (time and cost of a process) | 19~21 |
| [07_fish_market.html](07_fish_market.en.html) | Part ⑦ Fish sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast track:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (3 sessions × 90 minutes)

| Session | Content |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Parts ③ · ④ · ⑤ |
| Session 3 | Parts ⑥ · ⑦ + Showdown |
| Self-study and homework | Part ② integral side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences between the source materials are noted in each part as "changed." All experimental data are illustrative models or hypothetical values.

## How it is built

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into a self-contained HTML file (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: a Doctor's on-site question per room, "in words first" before each formula, how to read formula pieces, manual calculation enhancements, and an AI judgment corner per part (edit this file only for wording changes).
- `tools/content/easy.py` — Lab expansion, round 2: in the Assistant's formula box, "Try it with numbers" is given as three numbered steps per room (no formulas, only numbers and words, all recalculated); the numbers from the original formula appear in a collapsed "See it as a formula" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, and 26 experiment panels.
- `docs/PLAN_v2.1.md` — planning document (incorporates persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — prompts for nine cover images.

Character images: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="zh"></a>

# ∇ Special Edition — Differentiation and Integration Seen Through One Arrow, and Five Real-World Cases

This is a standalone special edition of the 'Bowls on Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl, and Laplacian; integrating them yields the three theorems; and it shows, in a lab guide for non-specialists, how machine learning, deep learning, rendering, factory processes, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.zh.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| 文件 | parts | 房间 |
|---|---|---|
| [index.html](index.zh.html) | Table of contents · Reading paths | — |
| [00_orientation.html](00_orientation.zh.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.zh.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.zh.html) | Part ② Integration side — the three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.zh.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.zh.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.zh.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.zh.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.zh.html) | Part ⑦ Fish-sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast path:** Part 0 → Part ①(rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | 内容 |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + match |
| Self-study · homework | Part ② integration side |

## Source materials

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notational differences between the source materials are noted in each part as "we convert." All experimental data are illustrative models and hypothetical values.

## Build

Pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language reinforcement: per room, the professor's on-site question, "in words first" before formulas, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file for wording changes only).
- `tools/content/easy.py` — lab expansion, second pass: the assistant's formula boxes get a "try it with numbers" section of three numbered steps per room (no formulas, only numbers and words, all recomputed); the results from the original formulas go into a collapsible "see with formulas" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels.
- `docs/PLAN_v2.1.md` — the plan document (reflecting persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — nine cover image prompts.

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ja"></a>

# ∇ 特別編 — 矢印ひとつで見る微分・積分と五つの現場

「座標軸の上の器」シリーズの独立した特別編です。∇（ナブラ）ひとつで勾配・発散・回転・ラプラシアンを読み、積分すると三つの定理になること、そして機械学習・深層学習・レンダリング・工場・魚の選別台がすべてこの矢印の上で動いていることを、非専攻者向けの研究室解説で示します。

- 公開アドレス: https://adminmrobo.github.io/vector_calculus_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（8編 · 部屋26）

| ファイル | 編 | 部屋 |
|---|---|---|
| [index.html](index.ja.html) | 目次 · 読み方 | — |
| [00_orientation.html](00_orientation.ja.html) | 0編 オリエンテーション（飛ばしてもよい） | A·B |
| [01_differential.html](01_differential.ja.html) | ①編 微分の側 — ∇ 四兄弟 | 1~6 |
| [02_integral.html](02_integral.ja.html) | ②編 積分の側 — 三つの定理（応用） | 7～9 + 二つの恒等式 |
| [03_machine_learning.html](03_machine_learning.ja.html) | ③編 機械学習 | 10~12 |
| [04_deep_learning.html](04_deep_learning.ja.html) | ④編 深層学習 | 13~15 |
| [05_rendering.html](05_rendering.ja.html) | ⑤編 レンダリング | 16~18 |
| [06_factory.html](06_factory.ja.html) | ⑥編 工場の最適化（工程の時間・費用） | 19~21 |
| [07_fish_market.html](07_fish_market.ja.html) | ⑦編 魚の分類の最適化（モデルの正解率・時間・費用） | 22~26 |

**早い道:** 0編 → ①編（部屋1～5）→ ⑦編。部屋6と②編は応用です。

## 授業の配置（90分 × 3コマ）

| 回 | 内容 |
|---|---|
| 1回目 | 0編 · ①編 |
| 2回目 | ③編 · ④編 · ⑤編 |
| 3回目 | ⑥編 · ⑦編 + 対決 |
| 自習・課題 | ②編 積分の側 |

## 原資料

インフォグラフィック7枚 — Vector Differential Operator · Del Operator (@askwhyvalley)、Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium)、Gradient in Different Coordinate Systems (@matheorems)、Gradient, Divergence & Curl (Quantum Physics、Grok生成)。図は貼り付けず描き直しました。原資料どうしの記号の違いは、各編で「変えました」と明記しています。すべての実験データは説明用のモデル・仮想の数値です。

## 作り方

ページは `tools/build.py` が文言データ（`tools/content/*.py`）を組み込み、自己完結の HTML を作ります（外部リクエストはフォント1つだけ）。

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — やさしい言葉の補強: 部屋ごとに博士の現場の質問、数式の前の「ことばで先に」、式の断片の読み方、手計算の補強、編ごとの AI 判断コーナー（文言だけ直すときはこのファイル）
- `tools/content/easy.py` — 研究室の拡張2次: 助手の数式箱の「数字で一度やってみる」を部屋ごとに番号つきの3ステップに（式なしで数字と言葉で、すべて計算し直し）、元の式で解いた数字は「式で見る」の折りたたみの中へ
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — デザイン、共通モジュール、実験パネル26種
- `docs/PLAN_v2.1.md` — 企画案（ペルソナ評価を反映）
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 表紙9枚の指示文

キャラクター画像: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="uz"></a>

# ∇ maxsus qism — bitta strelka bilan differensial va integral hamda beshta amaliy holat

"Koordinata o'qlaridagi idish" seriyasining mustaqil maxsus qismi. ∇ (nabla) yordamida gradiyent, divergensiya, rotor va Laplasiyan o'qiladi; integrallash uchta teoremaga olib keladi. Mashinaviy o'qitish, chuqur o'qitish, render, zavod va baliq saralash ham shu o'q ustida harakat qilishini texnik bo'lmagan o'quvchi uchun laboratoriya sharhi shaklida ko'rsatadi.

- Ochiq manzil: https://adminmrobo.github.io/vector_calculus_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Tanishtirish](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriyani koreyscha asl nusxa va 6 ta chet tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovi yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nashrga o'tiladi. Tarjima manzili bilan kirilsa, u to'g'ridan-to'g'ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til nashri fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (8 qism · 26 xona)

| Fayllar | qism | xona |
|---|---|---|
| [index.html](index.uz.html) | Mundarija · o'qish yo'li | — |
| [00_orientation.html](00_orientation.uz.html) | 0-qism kirish (o'tkazib yuborish mumkin) | A·B |
| [01_differential.html](01_differential.uz.html) | ①-qism differensial tomoni — ∇ to'rt aka-uka | 1~6 |
| [02_integral.html](02_integral.uz.html) | ②-qism integral tomoni — uchta teorema (chuqurlashtirilgan) | 7–9 + ikki o'ziga xoslik |
| [03_machine_learning.html](03_machine_learning.uz.html) | ③-qism mashinaviy o'qitish | 10~12 |
| [04_deep_learning.html](04_deep_learning.uz.html) | ④-qism chuqur o'qitish | 13~15 |
| [05_rendering.html](05_rendering.uz.html) | ⑤-qism render | 16~18 |
| [06_factory.html](06_factory.uz.html) | ⑥-qism zavod optimallashtirish (jarayon vaqti va xarajati) | 19~21 |
| [07_fish_market.html](07_fish_market.uz.html) | ⑦-qism baliq saralash optimallashtirish (model aniqligi, vaqti va xarajati) | 22~26 |

**Tezkor yo'l:** 0-qism → ①-qism (xona 1–5) → ⑦-qism. 6-xona va ②-qism chuqurlashtirilgan qismlar.

## Dars rejasi (90 daqiqa × 3 seans)

| Seans | Mazmun |
|---|---|
| 1-seans | 0-qism · ①-qism |
| 2-seans | ③-qism · ④-qism · ⑤-qism |
| 3-seans | ⑥-qism · ⑦-qism + bahs |
| Mustaqil ish · uy vazifasi | ②-qism integral tomoni |

## Manba materiallar

7 ta infografika — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, Grok yaratgan). Rasmlar nusxalanmasdan qayta chizildi; manba belgilaridagi farqlar har bir qismda "o'zgartirdik" deb ko'rsatilgan. Barcha tajriba ma'lumotlari tushuntirish uchun model va sun'iy raqamlardir.

## Yaratish

Sahifalar `tools/build.py` orqali matn ma'lumotlari (`tools/content/*.py`) bilan o'rnatilib, mustaqil HTML qilinadi (tashqi so'rov — bitta shrift).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — oson tilda to'ldirish: har bir xonada doktorning amaliy savoli, formuladan oldin "avval so'z bilan", formula bo'laklarini o'qish, qo'lda hisoblash to'ldiruvi, har bir qismda AI hukm burchagi (faqat matnni tahrirlash uchun shu fayl)
- `tools/content/easy.py` — laboratoriya kengaytmasi 2-bosqich: yordamchi formula qutisidagi "Raqam bilan bir marta ko'rib chiqish" har bir xonada 3 ta raqamli bosqichga bo'lingan (formulasiz, raqam va so'z bilan, hammasi qayta hisoblangan), asl formula bilan yechilgan raqamlar "Formula bilan ko'rish" yig'iladigan bo'limida
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — dizayn, umumiy modul, 26 ta tajriba paneli
- `docs/PLAN_v2.1.md` — reja (persona baholari hisobga olingan)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — muqova uchun 9 ta yo'riqnoma

Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ru"></a>

# ∇ Спецвыпуск — дифференцирование и интегрирование на одной стрелке и пять реальных примеров

Самостоятельный спецвыпуск серии «Чаши на осях координат». На одном символе ∇ (набла) разбираем градиент, дивергенцию, ротор и лапласиан, при интегрировании получаем три теоремы, а затем показываем, что машинное обучение, глубокое обучение, рендеринг, фабрика и сортировка рыбы — всё это движется по одним и тем же стрелкам. Объяснение для непрофессионалов в духе исследовательской лаборатории.

- Публичный адрес: https://adminmrobo.github.io/vector_calculus_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (8 частей · 26 комнат)

| Файлы | частей | Комната |
|---|---|---|
| [index.html](index.ru.html) | Оглавление · маршрут чтения | — |
| [00_orientation.html](00_orientation.ru.html) | Часть 0. Ориентация (можно пропустить) | A·B |
| [01_differential.html](01_differential.ru.html) | Часть ①. Дифференцирование — четыре брата ∇ | 1~6 |
| [02_integral.html](02_integral.ru.html) | Часть ②. Интегрирование — три теоремы (углублённо) | 7–9 + два тождества |
| [03_machine_learning.html](03_machine_learning.ru.html) | Часть ③. Машинное обучение | 10~12 |
| [04_deep_learning.html](04_deep_learning.ru.html) | Часть ④. Глубокое обучение | 13~15 |
| [05_rendering.html](05_rendering.ru.html) | Часть ⑤. Рендеринг | 16~18 |
| [06_factory.html](06_factory.ru.html) | Часть ⑥. Оптимизация фабрики (время и стоимость процесса) | 19~21 |
| [07_fish_market.html](07_fish_market.ru.html) | Часть ⑦. Оптимизация сортировки рыбы (точность, время и стоимость модели) | 22~26 |

**Быстрый путь:** часть 0 → часть ① (комнаты 1–5) → часть ⑦. Комната 6 и часть ② — углублённый материал.

## Расписание занятий (3 занятия по 90 минут)

| Занятие | Содержание |
|---|---|
| Занятие 1 | Часть 0 · часть ① |
| Занятие 2 | Части ③ · ④ · ⑤ |
| Занятие 3 | Части ⑥ · ⑦ + поединок |
| Самостоятельная работа и домашнее задание | Часть ② — интегральная сторона |

## Исходные материалы

7 инфографик — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, сгенерировано Grok). Рисунки перерисованы, а различия обозначений между исходниками отмечены в каждой части словом «заменяем». Все экспериментальные данные — учебные модели и условные значения.

## Сборка

Страницы собирает `tools/build.py`, подставляя текстовые данные (`tools/content/*.py`) в самодостаточный HTML (внешний запрос только к одному шрифту).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — упрощённые пояснения: в каждой комнате вопрос доктора из лаборатории, «сначала словами» перед формулой, как читать части формулы, дополнительные ручные расчёты, в каждой части раздел «Суждение ИИ» (для правки текста — этот файл)
- `tools/content/easy.py` — расширение лаборатории, часть 2: в каждой комнате в блоке формулы ассистента «Попробуйте с числами» — три пронумерованных шага (без формул, на числах и словах, все пересчитаны заново), а решение по исходной формуле — в сворачиваемом блоке «Смотреть через формулу»
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — дизайн, общие модули, 26 экспериментальных панелей
- `docs/PLAN_v2.1.md` — план проекта (с учётом оценок персонажей)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — описания для 9 обложек

Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="vi"></a>

# ∇ Special Edition — Differentiation and integration seen through a single arrow, and five real-world sites

This is an independent special edition of the 'Bowls on the Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl and the Laplacian; integrating them yields three theorems; and it shows, in a lab commentary for non-specialists, how machine learning, deep learning, rendering, factories, and fish sorting all move along this arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.vi.html
- Written by Ahn Sangsun (CEO, M-Robo) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Auto-switch: when you first enter a Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as is.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Tệp | Part | Room |
|---|---|---|
| [index.html](index.vi.html) | Contents · reading path | — |
| [00_orientation.html](00_orientation.vi.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.vi.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.vi.html) | Part ② Integration side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.vi.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.vi.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.vi.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.vi.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.vi.html) | Part ⑦ Fish-sorting optimization (model accuracy, time and cost) | 22~26 |

**Fast route:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | Nội dung |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + showdown |
| Self-study and homework | Part ② integration side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences among the source materials are noted as "we change it" in each part. All experimental data are illustrative models and hypothetical values.

## Building

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (external requests are limited to one font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: for each room the doctor's field question, "in words first" before the formula, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file when changing wording only)
- `tools/content/easy.py` — lab expansion round 2: the assistant's formula box "Try it once with numbers" becomes three numbered steps per room (in numbers and words without formulas, all recalculated), with the numbers from the original formulas placed inside a "See it as a formula" collapsible section
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels
- `docs/PLAN_v2.1.md` — planning document (reflecting persona evaluations)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 9 cover image prompts

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# ∇ Special Edition — Differentiation and integration seen through a single arrow, and five real-world sites

This is an independent special edition of the 'Bowls on the Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl and the Laplacian; integrating them yields three theorems; and it shows, in a lab commentary for non-specialists, how machine learning, deep learning, rendering, factories, and fish sorting all move along this arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.vi.html
- Written by Ahn Sangsun (CEO, M-Robo) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Auto-switch: when you first enter a Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as is.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Tệp | Part | Room |
|---|---|---|
| [index.html](index.vi.html) | Contents · reading path | — |
| [00_orientation.html](00_orientation.vi.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.vi.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.vi.html) | Part ② Integration side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.vi.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.vi.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.vi.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.vi.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.vi.html) | Part ⑦ Fish-sorting optimization (model accuracy, time and cost) | 22~26 |

**Fast route:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | Nội dung |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + showdown |
| Self-study and homework | Part ② integration side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences among the source materials are noted as "we change it" in each part. All experimental data are illustrative models and hypothetical values.

## Building

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (external requests are limited to one font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: for each room the doctor's field question, "in words first" before the formula, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file when changing wording only)
- `tools/content/easy.py` — lab expansion round 2: the assistant's formula box "Try it once with numbers" becomes three numbered steps per room (in numbers and words without formulas, all recalculated), with the numbers from the original formulas placed inside a "See it as a formula" collapsible section
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels
- `docs/PLAN_v2.1.md` — planning document (reflecting persona evaluations)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 9 cover image prompts

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="en"></a>

# ∇ Special Edition — Derivatives, Integrals, and Five Real-World Cases Seen Through One Arrow

This is an independent special edition of the "Bowls on the Coordinate Axes" series. Using a single ∇ (nabla), it reads gradient, divergence, curl, and Laplacian; integrated, they become three theorems. In a lab-style explanation for non-specialists, it shows how machine learning, deep learning, rendering, factory operations, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address directly, it opens as is.
- Append `?lang=en` (or similar) to the address to open that language directly.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Files | Part | Room |
|---|---|---|
| [index.html](index.en.html) | Contents · Reading path | — |
| [00_orientation.html](00_orientation.en.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.en.html) | Part ① The derivative side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.en.html) | Part ② The integral side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.en.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.en.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.en.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.en.html) | Part ⑥ Factory optimization (time and cost of a process) | 19~21 |
| [07_fish_market.html](07_fish_market.en.html) | Part ⑦ Fish sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast track:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (3 sessions × 90 minutes)

| Session | Content |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Parts ③ · ④ · ⑤ |
| Session 3 | Parts ⑥ · ⑦ + Showdown |
| Self-study and homework | Part ② integral side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences between the source materials are noted in each part as "changed." All experimental data are illustrative models or hypothetical values.

## How it is built

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into a self-contained HTML file (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: a Doctor's on-site question per room, "in words first" before each formula, how to read formula pieces, manual calculation enhancements, and an AI judgment corner per part (edit this file only for wording changes).
- `tools/content/easy.py` — Lab expansion, round 2: in the Assistant's formula box, "Try it with numbers" is given as three numbered steps per room (no formulas, only numbers and words, all recalculated); the numbers from the original formula appear in a collapsed "See it as a formula" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, and 26 experiment panels.
- `docs/PLAN_v2.1.md` — planning document (incorporates persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — prompts for nine cover images.

Character images: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="zh"></a>

# ∇ Special Edition — Differentiation and Integration Seen Through One Arrow, and Five Real-World Cases

This is a standalone special edition of the 'Bowls on Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl, and Laplacian; integrating them yields the three theorems; and it shows, in a lab guide for non-specialists, how machine learning, deep learning, rendering, factory processes, and fish sorting all move along this same arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.zh.html
- Written by Ahn Sangsun (CEO, M-Robo Co., Ltd.) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as-is.
- Append `?lang=en` (or similar) to the address to open directly in that language.
- Translated files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| 文件 | parts | 房间 |
|---|---|---|
| [index.html](index.zh.html) | Table of contents · Reading paths | — |
| [00_orientation.html](00_orientation.zh.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.zh.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.zh.html) | Part ② Integration side — the three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.zh.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.zh.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.zh.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.zh.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.zh.html) | Part ⑦ Fish-sorting optimization (model accuracy, time, and cost) | 22~26 |

**Fast path:** Part 0 → Part ①(rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | 内容 |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + match |
| Self-study · homework | Part ② integration side |

## Source materials

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notational differences between the source materials are noted in each part as "we convert." All experimental data are illustrative models and hypothetical values.

## Build

Pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (only one external request: a font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language reinforcement: per room, the professor's on-site question, "in words first" before formulas, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file for wording changes only).
- `tools/content/easy.py` — lab expansion, second pass: the assistant's formula boxes get a "try it with numbers" section of three numbered steps per room (no formulas, only numbers and words, all recomputed); the results from the original formulas go into a collapsible "see with formulas" section.
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels.
- `docs/PLAN_v2.1.md` — the plan document (reflecting persona reviews).
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — nine cover image prompts.

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ja"></a>

# ∇ 特別編 — 矢印ひとつで見る微分・積分と五つの現場

「座標軸の上の器」シリーズの独立した特別編です。∇（ナブラ）ひとつで勾配・発散・回転・ラプラシアンを読み、積分すると三つの定理になること、そして機械学習・深層学習・レンダリング・工場・魚の選別台がすべてこの矢印の上で動いていることを、非専攻者向けの研究室解説で示します。

- 公開アドレス: https://adminmrobo.github.io/vector_calculus_lab/index.ja.html
- 執筆 · Ahn Sangsun（株式会社M-Robo 代表） · [紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて来ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 構成（8編 · 部屋26）

| ファイル | 編 | 部屋 |
|---|---|---|
| [index.html](index.ja.html) | 目次 · 読み方 | — |
| [00_orientation.html](00_orientation.ja.html) | 0編 オリエンテーション（飛ばしてもよい） | A·B |
| [01_differential.html](01_differential.ja.html) | ①編 微分の側 — ∇ 四兄弟 | 1~6 |
| [02_integral.html](02_integral.ja.html) | ②編 積分の側 — 三つの定理（応用） | 7～9 + 二つの恒等式 |
| [03_machine_learning.html](03_machine_learning.ja.html) | ③編 機械学習 | 10~12 |
| [04_deep_learning.html](04_deep_learning.ja.html) | ④編 深層学習 | 13~15 |
| [05_rendering.html](05_rendering.ja.html) | ⑤編 レンダリング | 16~18 |
| [06_factory.html](06_factory.ja.html) | ⑥編 工場の最適化（工程の時間・費用） | 19~21 |
| [07_fish_market.html](07_fish_market.ja.html) | ⑦編 魚の分類の最適化（モデルの正解率・時間・費用） | 22~26 |

**早い道:** 0編 → ①編（部屋1～5）→ ⑦編。部屋6と②編は応用です。

## 授業の配置（90分 × 3コマ）

| 回 | 内容 |
|---|---|
| 1回目 | 0編 · ①編 |
| 2回目 | ③編 · ④編 · ⑤編 |
| 3回目 | ⑥編 · ⑦編 + 対決 |
| 自習・課題 | ②編 積分の側 |

## 原資料

インフォグラフィック7枚 — Vector Differential Operator · Del Operator (@askwhyvalley)、Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium)、Gradient in Different Coordinate Systems (@matheorems)、Gradient, Divergence & Curl (Quantum Physics、Grok生成)。図は貼り付けず描き直しました。原資料どうしの記号の違いは、各編で「変えました」と明記しています。すべての実験データは説明用のモデル・仮想の数値です。

## 作り方

ページは `tools/build.py` が文言データ（`tools/content/*.py`）を組み込み、自己完結の HTML を作ります（外部リクエストはフォント1つだけ）。

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — やさしい言葉の補強: 部屋ごとに博士の現場の質問、数式の前の「ことばで先に」、式の断片の読み方、手計算の補強、編ごとの AI 判断コーナー（文言だけ直すときはこのファイル）
- `tools/content/easy.py` — 研究室の拡張2次: 助手の数式箱の「数字で一度やってみる」を部屋ごとに番号つきの3ステップに（式なしで数字と言葉で、すべて計算し直し）、元の式で解いた数字は「式で見る」の折りたたみの中へ
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — デザイン、共通モジュール、実験パネル26種
- `docs/PLAN_v2.1.md` — 企画案（ペルソナ評価を反映）
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 表紙9枚の指示文

キャラクター画像: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="uz"></a>

# ∇ maxsus qism — bitta strelka bilan differensial va integral hamda beshta amaliy holat

"Koordinata o'qlaridagi idish" seriyasining mustaqil maxsus qismi. ∇ (nabla) yordamida gradiyent, divergensiya, rotor va Laplasiyan o'qiladi; integrallash uchta teoremaga olib keladi. Mashinaviy o'qitish, chuqur o'qitish, render, zavod va baliq saralash ham shu o'q ustida harakat qilishini texnik bo'lmagan o'quvchi uchun laboratoriya sharhi shaklida ko'rsatadi.

- Ochiq manzil: https://adminmrobo.github.io/vector_calculus_lab/index.uz.html
- Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Tanishtirish](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriyani koreyscha asl nusxa va 6 ta chet tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifa yuqori menyusidagi 🌐 til tanlovi yoki o'ng pastdagi 🌐 banner orqali. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreyscha sahifaga birinchi kirganda brauzer tili qo'llab-quvvatlanadigan bo'lsa, shu tildagi nashrga o'tiladi. Tarjima manzili bilan kirilsa, u to'g'ridan-to'g'ri ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shilsa, o'sha tilda darhol ochiladi.
- Til nashri fayli `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi (8 qism · 26 xona)

| Fayllar | qism | xona |
|---|---|---|
| [index.html](index.uz.html) | Mundarija · o'qish yo'li | — |
| [00_orientation.html](00_orientation.uz.html) | 0-qism kirish (o'tkazib yuborish mumkin) | A·B |
| [01_differential.html](01_differential.uz.html) | ①-qism differensial tomoni — ∇ to'rt aka-uka | 1~6 |
| [02_integral.html](02_integral.uz.html) | ②-qism integral tomoni — uchta teorema (chuqurlashtirilgan) | 7–9 + ikki o'ziga xoslik |
| [03_machine_learning.html](03_machine_learning.uz.html) | ③-qism mashinaviy o'qitish | 10~12 |
| [04_deep_learning.html](04_deep_learning.uz.html) | ④-qism chuqur o'qitish | 13~15 |
| [05_rendering.html](05_rendering.uz.html) | ⑤-qism render | 16~18 |
| [06_factory.html](06_factory.uz.html) | ⑥-qism zavod optimallashtirish (jarayon vaqti va xarajati) | 19~21 |
| [07_fish_market.html](07_fish_market.uz.html) | ⑦-qism baliq saralash optimallashtirish (model aniqligi, vaqti va xarajati) | 22~26 |

**Tezkor yo'l:** 0-qism → ①-qism (xona 1–5) → ⑦-qism. 6-xona va ②-qism chuqurlashtirilgan qismlar.

## Dars rejasi (90 daqiqa × 3 seans)

| Seans | Mazmun |
|---|---|
| 1-seans | 0-qism · ①-qism |
| 2-seans | ③-qism · ④-qism · ⑤-qism |
| 3-seans | ⑥-qism · ⑦-qism + bahs |
| Mustaqil ish · uy vazifasi | ②-qism integral tomoni |

## Manba materiallar

7 ta infografika — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, Grok yaratgan). Rasmlar nusxalanmasdan qayta chizildi; manba belgilaridagi farqlar har bir qismda "o'zgartirdik" deb ko'rsatilgan. Barcha tajriba ma'lumotlari tushuntirish uchun model va sun'iy raqamlardir.

## Yaratish

Sahifalar `tools/build.py` orqali matn ma'lumotlari (`tools/content/*.py`) bilan o'rnatilib, mustaqil HTML qilinadi (tashqi so'rov — bitta shrift).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — oson tilda to'ldirish: har bir xonada doktorning amaliy savoli, formuladan oldin "avval so'z bilan", formula bo'laklarini o'qish, qo'lda hisoblash to'ldiruvi, har bir qismda AI hukm burchagi (faqat matnni tahrirlash uchun shu fayl)
- `tools/content/easy.py` — laboratoriya kengaytmasi 2-bosqich: yordamchi formula qutisidagi "Raqam bilan bir marta ko'rib chiqish" har bir xonada 3 ta raqamli bosqichga bo'lingan (formulasiz, raqam va so'z bilan, hammasi qayta hisoblangan), asl formula bilan yechilgan raqamlar "Formula bilan ko'rish" yig'iladigan bo'limida
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — dizayn, umumiy modul, 26 ta tajriba paneli
- `docs/PLAN_v2.1.md` — reja (persona baholari hisobga olingan)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — muqova uchun 9 ta yo'riqnoma

Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="ru"></a>

# ∇ Спецвыпуск — дифференцирование и интегрирование на одной стрелке и пять реальных примеров

Самостоятельный спецвыпуск серии «Чаши на осях координат». На одном символе ∇ (набла) разбираем градиент, дивергенцию, ротор и лапласиан, при интегрировании получаем три теоремы, а затем показываем, что машинное обучение, глубокое обучение, рендеринг, фабрика и сортировка рыбы — всё это движется по одним и тем же стрелкам. Объяснение для непрофессионалов в духе исследовательской лаборатории.

- Публичный адрес: https://adminmrobo.github.io/vector_calculus_lab/index.ru.html
- Текст · Ан Сансун (генеральный директор M-Robo) · [О себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна в корейском оригинале и в шести зарубежных версиях.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница открывается как есть.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Состав (8 частей · 26 комнат)

| Файлы | частей | Комната |
|---|---|---|
| [index.html](index.ru.html) | Оглавление · маршрут чтения | — |
| [00_orientation.html](00_orientation.ru.html) | Часть 0. Ориентация (можно пропустить) | A·B |
| [01_differential.html](01_differential.ru.html) | Часть ①. Дифференцирование — четыре брата ∇ | 1~6 |
| [02_integral.html](02_integral.ru.html) | Часть ②. Интегрирование — три теоремы (углублённо) | 7–9 + два тождества |
| [03_machine_learning.html](03_machine_learning.ru.html) | Часть ③. Машинное обучение | 10~12 |
| [04_deep_learning.html](04_deep_learning.ru.html) | Часть ④. Глубокое обучение | 13~15 |
| [05_rendering.html](05_rendering.ru.html) | Часть ⑤. Рендеринг | 16~18 |
| [06_factory.html](06_factory.ru.html) | Часть ⑥. Оптимизация фабрики (время и стоимость процесса) | 19~21 |
| [07_fish_market.html](07_fish_market.ru.html) | Часть ⑦. Оптимизация сортировки рыбы (точность, время и стоимость модели) | 22~26 |

**Быстрый путь:** часть 0 → часть ① (комнаты 1–5) → часть ⑦. Комната 6 и часть ② — углублённый материал.

## Расписание занятий (3 занятия по 90 минут)

| Занятие | Содержание |
|---|---|
| Занятие 1 | Часть 0 · часть ① |
| Занятие 2 | Части ③ · ④ · ⑤ |
| Занятие 3 | Части ⑥ · ⑦ + поединок |
| Самостоятельная работа и домашнее задание | Часть ② — интегральная сторона |

## Исходные материалы

7 инфографик — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, сгенерировано Grok). Рисунки перерисованы, а различия обозначений между исходниками отмечены в каждой части словом «заменяем». Все экспериментальные данные — учебные модели и условные значения.

## Сборка

Страницы собирает `tools/build.py`, подставляя текстовые данные (`tools/content/*.py`) в самодостаточный HTML (внешний запрос только к одному шрифту).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — упрощённые пояснения: в каждой комнате вопрос доктора из лаборатории, «сначала словами» перед формулой, как читать части формулы, дополнительные ручные расчёты, в каждой части раздел «Суждение ИИ» (для правки текста — этот файл)
- `tools/content/easy.py` — расширение лаборатории, часть 2: в каждой комнате в блоке формулы ассистента «Попробуйте с числами» — три пронумерованных шага (без формул, на числах и словах, все пересчитаны заново), а решение по исходной формуле — в сворачиваемом блоке «Смотреть через формулу»
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — дизайн, общие модули, 26 экспериментальных панелей
- `docs/PLAN_v2.1.md` — план проекта (с учётом оценок персонажей)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — описания для 9 обложек

Рисунки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)

---

<a id="vi"></a>

# ∇ Special Edition — Differentiation and integration seen through a single arrow, and five real-world sites

This is an independent special edition of the 'Bowls on the Coordinate Axes' series. Using ∇ (nabla) alone, it reads gradient, divergence, curl and the Laplacian; integrating them yields three theorems; and it shows, in a lab commentary for non-specialists, how machine learning, deep learning, rendering, factories, and fish sorting all move along this arrow.

- Public address: https://adminmrobo.github.io/vector_calculus_lab/index.vi.html
- Written by Ahn Sangsun (CEO, M-Robo) · [About](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the Korean original and six foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your chosen language is remembered by the browser.
- Auto-switch: when you first enter a Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated address, it opens as is.
- Append something like `?lang=en` to the address to open directly in that language.
- Language edition files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/vector_calculus_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Structure (8 parts · 26 rooms)

| Tệp | Part | Room |
|---|---|---|
| [index.html](index.vi.html) | Contents · reading path | — |
| [00_orientation.html](00_orientation.vi.html) | Part 0 Orientation (may be skipped) | A·B |
| [01_differential.html](01_differential.vi.html) | Part ① Differentiation side — the four siblings of ∇ | 1~6 |
| [02_integral.html](02_integral.vi.html) | Part ② Integration side — three theorems (advanced) | 7–9 + two identities |
| [03_machine_learning.html](03_machine_learning.vi.html) | Part ③ Machine learning | 10~12 |
| [04_deep_learning.html](04_deep_learning.vi.html) | Part ④ Deep learning | 13~15 |
| [05_rendering.html](05_rendering.vi.html) | Part ⑤ Rendering | 16~18 |
| [06_factory.html](06_factory.vi.html) | Part ⑥ Factory optimization (process time and cost) | 19~21 |
| [07_fish_market.html](07_fish_market.vi.html) | Part ⑦ Fish-sorting optimization (model accuracy, time and cost) | 22~26 |

**Fast route:** Part 0 → Part ① (rooms 1–5) → Part ⑦. Room 6 and Part ② are advanced.

## Class schedule (90 min × 3 sessions)

| Session | Nội dung |
|---|---|
| Session 1 | Part 0 · Part ① |
| Session 2 | Part ③ · Part ④ · Part ⑤ |
| Session 3 | Part ⑥ · Part ⑦ + showdown |
| Self-study and homework | Part ② integration side |

## Source material

Seven infographics — Vector Differential Operator · Del Operator (@askwhyvalley), Cartesian/Cylindrical/Spherical Coordinates · Lagrange Multipliers · Hessian Matrix (matharium), Gradient in Different Coordinate Systems (@matheorems), Gradient, Divergence & Curl (Quantum Physics, generated with Grok). The figures were not pasted in but redrawn; notation differences among the source materials are noted as "we change it" in each part. All experimental data are illustrative models and hypothetical values.

## Building

The pages are built by `tools/build.py`, which inserts the text data (`tools/content/*.py`) into self-contained HTML (external requests are limited to one font).

```bash
# 캐릭터 그림: ahnboat_lab_explainer/packs/character/character_pack/sprites_96.js 를 JSON으로 뽑아 둔다
python3 tools/build.py --sprites /path/to/sprites96.json
```

- `tools/content/edu.py` — plain-language enhancements: for each room the doctor's field question, "in words first" before the formula, how to read formula pieces, hand-calculation reinforcement, and an AI judgment corner per part (edit this file when changing wording only)
- `tools/content/easy.py` — lab expansion round 2: the assistant's formula box "Try it once with numbers" becomes three numbered steps per room (in numbers and words without formulas, all recalculated), with the numbers from the original formulas placed inside a "See it as a formula" collapsible section
- `tools/lab.css` · `tools/lab_core.js` · `tools/lab_mods.js` — design, shared modules, 26 experiment panels
- `docs/PLAN_v2.1.md` — planning document (reflecting persona evaluations)
- `docs/COVER_PROMPTS_vector_calculus_lab.md` — 9 cover image prompts

Character illustrations: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)
