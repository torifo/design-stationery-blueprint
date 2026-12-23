[English](#english) | [日本語](#japanese)

---

<a id="english"></a>

# DRAFT.SUPPLY — design-stationery-blueprint

> **"0.3mm. The line that doesn't hesitate."**

A design study of a simple, student-targeted stationery shop, executed under the **blueprint / technical drafting** theme — for vocational, art-school, architecture, and engineering students.

## Overview

| | |
|---|---|
| **Brand** | DRAFT.SUPPLY |
| **Theme** | Blueprint (technical, dark) |
| **Target** | Vocational / art / architecture / engineering students |
| **Live Site** | [design.stationery-blueprint.riumu.net](https://design.stationery-blueprint.riumu.net/) |

## Design Concept

- **Color**: Blueprint navy `#0D2240` × cyan `#5DD4F0` × ink `#E8F0FA`
- **Typography**: JetBrains Mono (mono) + Inter (sans)
- **Aesthetic**: Grid background, HUD header, coordinate / code comment decorations
- **UX**: 6 drafting tools w/ spec tables, 4 major-specific use cases, README.md-style owner note

## Tech

- Pure HTML + CSS Custom Properties + Vanilla JS

## Spec

See [spec.md](./spec.md) and [DESIGN_LEARNINGS.md](./DESIGN_LEARNINGS.md).

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-stationery-blueprint
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-stationery-blueprint
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-stationery-blueprint`). / エージェント再起動後、`description` に基づき自動マッチします。

## Part of

stationery study — 1 of 4. Navigator: [design showroom](https://design-showroom.riumu.net/)

---

<a id="japanese"></a>

# DRAFT.SUPPLY — design-stationery-blueprint（日本語）

> **「0.3mm の、迷いのない線を。」**

シンプルな学生向け文房具サイトの研究、**製図 / ブループリント**テーマで実装した架空店舗です。専門学校・美大・建築・工業学生向けの製図用具に特化した品揃え。

## 概要

| | |
|---|---|
| **ブランド** | DRAFT.SUPPLY |
| **テーマ** | ブループリント（技術系ダーク） |
| **対象** | 専門・美大・建築・工業学生 |
| **公開URL** | [design.stationery-blueprint.riumu.net](https://design.stationery-blueprint.riumu.net/) |

## デザインコンセプト

- **カラー**: ブループリント紺 × シアン × 白磁
- **フォント**: JetBrains Mono（モノ） + Inter（サンセリフ）
- **世界観**: 方眼背景、HUDヘッダ、座標・コードコメントによる装飾
- **UX**: 製図用具6点（スペック表付き）、学科別おすすめ4件、README.md形式の店主ノート

## 技術

- 純粋なHTML + CSS Custom Properties + Vanilla JS

## 仕様書

詳細は [spec.md](./spec.md)、設計判断は [DESIGN_LEARNINGS.md](./DESIGN_LEARNINGS.md) に。

## シリーズ

文房具デザイン研究シリーズ4作のうち1作。
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)
