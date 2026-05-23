# DRAFT.SUPPLY — stationery/blueprint Spec

**Status:** Approved
**Author:** torifo
**Created:** 2026-05-23
**Updated:** 2026-05-23

---

## 1. Overview

### Problem Statement
専門学校・美大・建築・工業学生は「製図用具一覧」の中で大手文房具店の在庫が薄い品（0.3mm 替芯 4H、真鍮コンパスの替針など）に毎学期困る。EC側も「製図特化」を打ち出す店が少ない。

### Goal
紺×シアン×白の「ブループリント＝青焼き」世界観で構築した架空の製図文房具店「DRAFT.SUPPLY」を実装。シャープ・三角定規・雲形定規・コンパス・テンプレートを扱い、技術文書のような硬質UIで「学生向けでも詳細スペックを出す」店を成立させる。

### Non-Goals
- カート / 決済
- 製品レビュー機能
- 学生証認証機能

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | 専門・美大・工業学生 | 学科ごとの必須リストに辿りつきたい | 必要な道具を漏れなく揃えられる |
| US-02 | 同上 | 寸法・素材・規格を即座に確認したい | スペックで判断できる |
| US-03 | 同上 | 学生証割引があるか確認したい | 予算内で揃えられる |

---

## 3. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | 全面方眼グリッド背景 | P0 |
| FR-02 | HUD ヘッダー（接続風ステータス）| P0 |
| FR-03 | 商品 6 アイテム（製図用具）+ スペック表 | P0 |
| FR-04 | 学科別おすすめセクション（4件） | P0 |
| FR-05 | README.md 風の店主ノート | P1 |
| FR-06 | 座標・コード記号で装飾 | P1 |
| FR-07 | QRコード風モチーフ | P2 |
| FR-08 | モバイル対応（375px） | P0 |

---

## 4. Key Design Decisions

| Decision | Chosen | Rationale | Rejected |
|----------|--------|-----------|----------|
| モード | ダーク（紺）| 唯一のダークモードで対比立てる | ライト |
| 主書体 | JetBrains Mono + Inter | 製図 / コードの記号 + 本文の可読性 | サンセリフのみ |
| 装飾 | 方眼・座標・コメント記号 | 「製図用紙＝コード」のメタファ | アイコン主体 |
| 商品スコープ | 製図特化 | 既存4店との重複回避 | 一般文具を混ぜる |
| 店主の声 | README形式 | エンジニア / 専門学生に馴染む | エッセイ |

---

## 5. Design System

```css
--bg:#0d2240;       /* ブループリント紺 */
--bg-deep:#081930;
--cyan:#5dd4f0;
--line:#5a8ec0;
--grid:rgba(168,212,236,.12);
--ink:#e8f0fa;
--mono:'JetBrains Mono',monospace;
--sans:'Inter','Noto Sans JP',sans-serif;
```

---

## 6. References

- [navigator README](../README.md)
- Font: [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono), [Inter](https://fonts.google.com/specimen/Inter)
