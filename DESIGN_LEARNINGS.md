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
  width: 6px; height: 6px;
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
- 見出しの下の寸法線が左から伸び、着いた所で端の印が弾む。目立つ動きはここだけに絞る（技術系UIはノイズを嫌う）
- スマホのメニューは、コマンドの一覧として上の行から順に出る

## フォント

- 全体タイトル / コード風要素: `JetBrains Mono`
- 本文・商品名: `Inter`
- 日本語フォールバック: `Noto Sans JP`

セリフ系・装飾系は全く使わない。製図室の硬質感に合わせて、機能的書体だけで構成。

## ボタン

ボタンはスマホの「MENU」だけ。`[ ITEM_001 ]` のような ID 表記、`USE_01` の番号管理、README コメント `//` のような記号で、CTA を最小限に抑制。

## UI/UX

- ナビ4項目（ITEMS / USES / README / INFO）すべて英大文字
- 商品ごとに `dl` のスペック表（SIZE / LEAD / BODY 等）が必須
- 「学生証提示で 5% 割引」「まとめ買い5000円以上で送料無料」など、専門学生の現実的なニーズを明示
- フッターに `// FICTITIOUS · FOR DESIGN STUDY` をコメント形式で

## レイアウト

中身の幅は最大 1104px（69rem）。HUD ヘッダー（sticky + backdrop-filter）とフッターも同じ左右の端にそろえる。コンテンツ間の区切りは `border-top: 1px solid var(--line)` の細い水平線のみで、装飾的なセクション区切りを排した。

店情報セクションの QR コードは、このページの URL を実際に読み取れるもの。29×29 のマスを SVG の線 1 本で描いている。

## 2026-12 の見直し

- 地の色と `gap:1px` で罫線を作る表には、その枠自身に余白を付けない。余白まで線の色で塗られ、太い帯になる。余白は枠の外の幅で取る。
- 見出しの線は、行の箱を `width:fit-content` にして文字の幅に合わせる。行末の「、」「。」は右側が空くので、その分（約 0.58em）を引いて字の見える所で止める。
- 片方が中身の幅で止まる 2 列は、`1.2fr .8fr` でなく `3fr 2fr` のように整数の比で書く。`fr` の合計が 1 未満になると、余りの幅が配られず右端がそろわない。
- 日本語の本文は、`word-break:keep-all` と `<wbr>` で折れる所を決める。どのブラウザでも語の途中で切れない。
- 絵に書いた角度・寸法・QR は、書いた値のとおりに描く（45° の定規は 45° に、QR は開ける URL に）。
