# DRAFT.SUPPLY Design Learnings

## 目的

「シンプル × 学生」のお題から外れない範囲で、唯一のダークテーマかつ技術書体UIで成立させる挑戦。「専門学生」という限定キーワードを最大限に活かし、製図用紙そのものを画面に変換した。

このブランドは架空店舗であり、実在の店舗・商品ではない。

## 設計したこと

- body 全面に「方眼グリッド」を `linear-gradient` の重ねがけで実装（20px の細グリッド + 100px の太グリッド）
- HUD ヘッダーに「OPEN — 10:00」のステータスインジケーターを置き、技術ダッシュボード感
- 商品ごとに `dl` で寸法・素材・スペックを必ず付け、買い手の判断材料を完全公開
- 店主ノートを README.md 形式に変え、ターゲット読者（エンジニア系学生）に馴染ませた
- 学科別おすすめセクションを「USE_01 / USE_02 / USE_03 / USE_04」の番号管理で技術仕様風に

## CSS

```css
:root {
  --bg:#0d2240;        /* ブループリント紺 */
  --cyan:#5dd4f0;
  --grid: rgba(168,212,236,.12);
  --grid-strong: rgba(168,212,236,.2);
  --mono:'JetBrains Mono',monospace;
}

/* 方眼グリッド（細×太の二重） */
body {
  background-image:
    linear-gradient(var(--grid) 1px, transparent 1px),
    linear-gradient(90deg, var(--grid) 1px, transparent 1px),
    linear-gradient(var(--grid-strong) 1px, transparent 1px),
    linear-gradient(90deg, var(--grid-strong) 1px, transparent 1px);
  background-size: 20px 20px, 20px 20px, 100px 100px, 100px 100px;
}

/* 章タイトル */
.shou h2::before {
  content: "//";
  color: var(--cyan);
}

/* ステータスインジケータ */
.stat::before {
  content: "";
  width: .5em; height: .5em;
  background: var(--cyan);
  border-radius: 50%;
  animation: pulse 2s ease-in-out infinite;
  box-shadow: 0 0 8px var(--cyan);
}
```

`var(--grid-strong)` を 100px ごとに重ねたことで、製図用紙特有の「主格子＋副格子」の階層が再現できた。

## アニメーション

- HUD のステータスインジケータが 2s で点滅
- 商品カードのホバー時に枠線がシアンに変化し、ボックスシャドウで `0 0 24px rgba(93,212,240,.15)` の青い光彩
- その他のアニメーションは不採用（技術系UIはノイズを嫌う）

## フォント

- 全体タイトル / コード風要素: `JetBrains Mono`
- 本文・商品名: `Inter`
- 日本語フォールバック: `Noto Sans JP`

セリフ系・装飾系は全く使わない。製図室の硬質感に合わせて、機能的書体だけで構成。

## ボタン

実質ボタンはなし。`[ ITEM_001 ]` のような ID 表記、`USE_01` の番号管理、README コメント `//` のような記号で、CTA を最小限に抑制。

## UI/UX

- ナビ4項目（ITEMS / USES / README / INFO）すべて英大文字
- 商品ごとに `dl` のスペック表（SIZE / LEAD / BODY 等）が必須
- 「学生証提示で 5% 割引」「まとめ買い5000円以上で送料無料」など、専門学生の現実的なニーズを明示
- フッターに `// FICTITIOUS · FOR DESIGN STUDY` をコメント形式で

## レイアウト

`max-width: 1200px` で広めに取り、HUD ヘッダーは sticky + backdrop-filter。コンテンツ間の区切りは `border-top: 1px solid var(--line)` の細い水平線のみで、装飾的なセクション区切りを排した。

QR コード風モチーフを店情報セクションに置き、「学生が QR で来店記録を取りそう」な技術系想定を演出。
