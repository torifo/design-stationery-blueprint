---
name: design-stationery-blueprint
description: "stationery brand landing-page design study — 'blueprint' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'blueprint'-style stationery brand site aesthetic. 0.3mm. The line that doesn't hesitate. stationery brandの「blueprint」テーマLPのデザイン参照スキル。"
---

# design-stationery-blueprint

A landing-page **design study** for a fictional **blueprint**-theme stationery brand (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「blueprint」テーマのstationery brand LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'blueprint'-style stationery brand site — match its palette, typography and layout discipline.
- **JP:** 「blueprint」系のstationery brandサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: design tokens (CSS custom properties in `:root`), layout CSS, markup and a few lines of vanilla JS at the end
- `spec.md` — fixed values for buttons, header, spacing, text colors and motion
- `DESIGN_LEARNINGS.md` — why it is built this way, and pitfalls to avoid
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | DRAFT.SUPPLY |
| **Theme** | Blueprint (technical, dark) |
| **Target** | Vocational / art / architecture / engineering students |
| **Live Site** | `design.stationery-blueprint.riumu.net` |

### Design Concept
- **Color**: Blueprint navy `#0D2240` × cyan `#5DD4F0` × ink `#E8F0FA`; secondary text `#A9C1DA`, frames and rules `#5A8EC0` (lines only, never text)
- **Typography**: JetBrains Mono (labels, numbers) + Inter / Noto Sans JP (body); body 16px, labels 12–13px
- **Aesthetic**: Grid background, HUD header, drawing-number / scale / code comment decorations, dimension lines under the headline
- **UX**: 6 drafting tools w/ spec tables, 4 major-specific use cases, README.md-style owner note, command-list menu on phones
- **Layout**: Header 64px (56px from 768px up); header, sections and footer share the same left / right edges (max 1104px); section gap 3rem / 4.5rem; the only button is the outlined MENU (14px text, 46px high, square corners)
- **Motion**: One place only — the dimension lines under the headline extend, then the end mark bounces

### 概要
| | |
|---|---|
| **ブランド** | DRAFT.SUPPLY |
| **テーマ** | ブループリント（技術系ダーク） |
| **対象** | 専門・美大・建築・工業学生 |
| **公開URL** | `design.stationery-blueprint.riumu.net` |

### デザインコンセプト
- **カラー**: ブループリント紺 `#0D2240` × シアン `#5DD4F0` × 白磁 `#E8F0FA`。補足の文字は `#A9C1DA`、枠と罫線は `#5A8EC0`（線だけ。文字には使わない）
- **フォント**: JetBrains Mono（ラベル・数字） + Inter / Noto Sans JP（本文）。本文 16px、ラベル 12〜13px
- **世界観**: 方眼背景、HUDヘッダ、図番・縮尺とコードコメントによる装飾、見出しの下の寸法線
- **UX**: 製図用具6点（スペック表付き）、学科別おすすめ4件、README.md形式の店主ノート、スマホはコマンドの一覧のメニュー
- **配置**: 頭の帯は 64px（768px 以上は 56px）。頭の帯・各節・フッターの左右の端を同じ線にそろえる（最大 1104px）。節の間隔は 3rem / 4.5rem。ボタンは枠だけの MENU 1 つ（文字 14px・高さ 46px・角丸なし）
- **動き**: 1 か所だけ。見出しの下の寸法線が伸び、端の印が弾む

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS

## How to apply / 適用方法
1. Reuse the custom properties in the `:root` block of `index.html` (color / type / spacing / easing tokens) as the design-system base.
2. Copy the `index.html` layout as the starting structure, then swap brand name and content (also `canonical`, `og:*`, the favicon and the QR code, which carry this site's URL and mark).
3. Keep the palette, font pairing and layout discipline described above.

## 流用するときの決まり / Rules when reusing
- **寸法線 / Dimension lines** — 見出しの下の線は文字の幅に合わせ、行末の「、」「。」の空きを引いて字の見える所で止める。大きく動かすのはここだけ。 / Fit the line to the text (`width: fit-content`, minus the blank after 、。) and keep this as the only showpiece motion.
- **色は 3 役 / Three color roles** — シアンは印・番号・値段・押せる所、`--muted` は補足の文字、`--line` は線だけ。 / Cyan marks and controls, `--muted` for secondary text, `--line` for lines only.
- **日本語の折れ方 / Japanese line breaks** — 本文は `word-break: keep-all` と `<wbr>` で折れる所を書く。見出しは 1 行に入る字の大きさにする。`auto-phrase` は使わない。 / Write the break points yourself; size the headline so each line fits; never rely on `auto-phrase`.
- **スマホのメニュー / Phone menu** — `popover` のコマンド一覧にし、上の行から順に出す。営業の表示は隠さず店名の下に置く。 / A `popover` command list that prints top to bottom; keep the open status visible under the shop name.
- **値は本物に / Real values** — 絵の角度・寸法・QR は書いた値のとおりに描く。英字のラベルは雰囲気、伝えたいこと（商品名・学科・説明）は日本語で書く。 / Draw angles, sizes and QR codes true to their labels; English labels set the mood, Japanese carries the meaning.
- **やらないこと / Don't** — 罫線の表の枠に余白を付けない（線の色の帯になる）。角丸・左だけ太い線のカード・絵文字を使わない。押せない札を絞り込みのボタンに見せない。 / No padding on a hairline grid, no rounded corners, no left-bar cards, no emoji, no labels that look like filters.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
