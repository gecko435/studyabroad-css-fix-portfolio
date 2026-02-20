# カードレイアウト変更計画：バッジ・アイコンをタイトルの左横に配置

## Context

**問題:** サービスカード（`.card--service`）とフロー番号カード（`.flow__step`）で、アイコン・丸数字バッジがタイトルの**上**に縦積み表示されている。
**目的:** バッジをタイトルの**左横**に横並び表示させ、すべてのブレークポイント（375px・768px・1024px+）で共通の見た目にする。
**方針:** HTML 変更なし。CSS のみで対応。

---

## 根本原因

両コンポーネントが `flex-direction: column` を使用しているため、子要素が縦に積まれている。

| セレクター | 現在値 | 問題 |
|---|---|---|
| `.card--service`（行 281-285） | `display: flex; flex-direction: column; gap: var(--space-4)` | アイコン→タイトル→説明が縦積み |
| `.flow__step`（行 846-849） | `display: flex; flex-direction: column; gap: var(--space-3)` | 番号バッジ→タイトル→説明が縦積み |

---

## 採用アプローチ：CSS Grid 2カラム構成

`flex-direction: row` ではなく **CSS Grid** を採用する理由:
- `flex-direction: row` にすると説明文 `p` も横に並んでしまい、全幅配置が困難
- CSS Grid なら `grid-column: 1 / -1` で説明文だけを全幅スパンにできる（HTML 変更不要）

**グリッド構造:**
```
列1（固定px）| 列2（1fr）
─────────────┼────────────────
  [バッジ]   | [タイトル]      ← 行1: align-items: center で上下中央
─────────────┴────────────────
  [説明文（grid-column: 1 / -1 で全幅スパン）]  ← 行2
```

---

## 変更内容

### 変更1：`.card--service`（styles.css 行 281-285）

**BEFORE:**
```css
.card--service {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}
```

**AFTER:**
```css
.card--service {
  display: grid;
  grid-template-columns: 48px 1fr;
  column-gap: var(--space-4);
  row-gap: var(--space-2);
  align-items: center;
}
```

- `48px`：アイコンサイズ（`.card__icon` の `width: 48px`）と一致
- `column-gap: var(--space-4)`：旧 `gap` と同値（1rem）でアイコン〜タイトル間を維持
- `row-gap: var(--space-2)`：0.5rem。タイトル行と説明文行の間隔を適切に調整
- `align-items: center`：アイコンとタイトルを垂直中央で揃える

---

### 変更2：`.card--service p`（styles.css 行 298-301）

**BEFORE:**
```css
.card--service p {
  color: var(--color-text-secondary);
  font-size: 0.9375rem;
}
```

**AFTER:**
```css
.card--service p {
  color: var(--color-text-secondary);
  font-size: 0.9375rem;
  grid-column: 1 / -1;
}
```

- `grid-column: 1 / -1`：説明文をアイコン列〜テキスト列の全幅に伸ばす

---

### 変更3：`.flow__step`（styles.css 行 846-855）

**BEFORE:**
```css
.flow__step {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  box-shadow: var(--shadow-sm);
}
```

**AFTER:**
```css
.flow__step {
  display: grid;
  grid-template-columns: 40px 1fr;
  column-gap: var(--space-4);
  row-gap: var(--space-2);
  align-items: center;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  box-shadow: var(--shadow-sm);
}
```

- `40px`：バッジサイズ（`.flow__step-number` の `width: 40px`）と一致
- 他のボックスモデルプロパティ（border/padding/shadow）はすべて保持

---

### 変更4：`.flow__step p`（styles.css 行 875-878）

**BEFORE:**
```css
.flow__step p {
  color: var(--color-text-secondary);
  font-size: 0.9375rem;
}
```

**AFTER:**
```css
.flow__step p {
  color: var(--color-text-secondary);
  font-size: 0.9375rem;
  grid-column: 1 / -1;
}
```

---

## 変更しないセレクター

| セレクター | 理由 |
|---|---|
| `.card--service .card__icon` | `flex-shrink: 0` は Grid では無効だが副作用なし。サイズ・色指定はそのまま保持 |
| `.card--service h3` | 変更不要 |
| `.flow__step-number` | サイズ・背景・border-radius 等はすべて保持 |
| `.flow__step h3` | 変更不要 |
| メディアクエリ内の `.services__grid`・`.flow__steps` | 親コンテナのカラム数変更。カード内部レイアウトとは独立しているため不要 |

---

## 修正対象ファイル

- [styles.css](../styles.css)（行 281-285、行 298-301、行 846-855、行 875-878）

---

## 検証手順

### DevTools で各ブレークポイントを確認

| ブレークポイント | 確認項目 |
|---|---|
| 375px | サービスカード：SVG アイコン（48px）がタイトルの左に横並び。説明文が全幅で折り返す |
| 375px | フローカード：丸番号バッジ（40px）がタイトルの左に横並び。説明文が全幅 |
| 768px | 上記に加え、`.services__grid` が 2カラム・`.flow__steps` が 2カラムであること |
| 1024px+ | `.services__grid` が 3カラム・`.flow__steps` が 4カラム。各カード内レイアウトは横並びを維持 |

### 回帰確認

- [ ] 横スクロールが発生しないこと
- [ ] カードの `padding: var(--space-6)` が保たれていること（`.flow__step` のみ）
- [ ] アイコン・バッジのサイズ（48px / 40px）が変わっていないこと
- [ ] 他のカード（`.card--ticket` 等）に影響がないこと
