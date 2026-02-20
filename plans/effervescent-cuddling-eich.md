# 実装計画：Hero セクション SP・タブレット 中央揃え修正

## Context

Hero セクション（`#top`）は 1024px 以上でのみ 2カラムグリッドになる設計（`@media (min-width: 1024px)`）。
それ未満（375px SP・768px タブレット）は 1カラム表示だが、`.hero__text` 内の各要素に中央揃えが未設定で左寄りのまま。
全セクションヘッダーは `text-align: center` で統一されているのに対し、Hero だけが例外となり視覚的一貫性を損なっている。

### 現状の問題箇所（styles.css 抜粋）

```css
.hero__lead {
  max-width: 520px;
  /* margin-inline: auto が未設定 → タブレットで左寄り */
}

.hero__checklist {
  display: flex;
  flex-direction: column;
  /* align-items 未設定 → デフォルト stretch で左寄り */
}

.hero__cta {
  display: flex;
  flex-wrap: wrap;
  /* justify-content 未設定 → flex-start で左寄り */
}
```

---

## 変更内容

**変更ファイル:** [styles.css](../styles.css)（1ファイルのみ、index.html 変更不要）

### 追加するメディアクエリブロック

`@media (min-width: 768px)` ブロック（900行目付近）の直後に挿入：

```css
/* ============================================================
   Responsive: SP・タブレット 〜1023px（Hero 中央揃え）
   ============================================================ */
@media (max-width: 1023px) {
  .hero__text {
    text-align: center;
  }

  .hero__lead {
    margin-inline: auto;
  }

  .hero__checklist {
    align-items: center;
  }

  .hero__cta {
    justify-content: center;
  }
}
```

### 各ルールの根拠

| セレクタ | 追加プロパティ | 理由 |
|---|---|---|
| `.hero__text` | `text-align: center` | eyebrow badge・h1・lead の文字を中央揃えにする |
| `.hero__lead` | `margin-inline: auto` | `max-width: 520px`（タブレット時）を保ちつつブロック中央配置。SP では `max-width: 100%` になるため無害 |
| `.hero__checklist` | `align-items: center` | `flex-direction: column` なので cross-axis（水平方向）の中央揃えになる |
| `.hero__cta` | `justify-content: center` | タブレットで横並びボタン群を中央揃え。SP では `flex-direction: column` に変わるが干渉なし |

### 既存ルールは変更しない

- `@media (max-width: 767px)` 内の SP 固有ルールはすべて維持
  - `.hero__lead { max-width: 100% }` ✓
  - `.hero__cta { flex-direction: column }` ✓
  - `.hero__cta .btn { width: 100%; justify-content: center }` ✓
- `@media (min-width: 1024px)` 内の PC ルールはすべて維持（hero__text は左揃えのまま）

### 変更後のメディアクエリ構造

```
@media (min-width: 768px)   /* 768px+：services/flow/footer グリッド2カラム化（既存・変更なし） */
@media (max-width: 1023px)  /* 〜1023px：hero テキスト中央揃え（新規追加） ★ */
@media (min-width: 1024px)  /* 1024px+：hero 2カラム化・PC レイアウト（既存・変更なし） */
@media (max-width: 767px)   /* 〜767px：SP nav 切り替え・hero__cta 縦積み（既存・変更なし） */
```

---

## 検証方法

Chrome DevTools → デバイスツールバー（Ctrl+Shift+M）で以下を確認：

### 375px（スマートフォン）

| 確認項目 | 期待する状態 |
|---|---|
| hero eyebrow badge | 横方向中央に表示 |
| `h1.hero__title` | 中央揃えテキスト |
| `.hero__lead` | コンテナ中央配置（max-width: 100%） |
| `.hero__checklist` | アイコン＋テキストの塊が横方向中央 |
| `.hero__cta` ボタン | 縦積み・全幅・中央揃え |

### 768px（タブレット）

| 確認項目 | 期待する状態 |
|---|---|
| hero eyebrow badge | 横方向中央に表示 |
| `h1.hero__title` | 中央揃えテキスト |
| `.hero__lead` | `max-width: 520px` を保ちつつ中央配置 |
| `.hero__checklist` | リスト項目が横中央 |
| `.hero__cta` ボタン | 横並び中央揃え |

### 1024px（PC 回帰確認）

| 確認項目 | 期待する状態 |
|---|---|
| `.hero__inner` | `1fr 1fr` の 2カラム |
| `.hero__text` | 左揃えのまま（`text-align: center` 未適用） |

### 境界幅でのカスケード確認（DevTools Computed タブ）

各ブレークポイントの境界で `.hero__text` の `text-align` 適用状態を確認：

| 幅 | `text-align` | `justify-content`（.hero__cta） | 期待 |
|---|---|---|---|
| 767px | center | center（+縦積み） | SP 中央揃え |
| 768px | center | center（横並び） | タブレット 中央揃え |
| 1023px | center | center（横並び） | タブレット 中央揃え |
| 1024px | left（継承なし） | flex-start | PC 左揃え（回帰確認） |

### 横スクロール確認（DevTools コンソール）

```js
document.documentElement.scrollWidth > window.innerWidth
// → false であること（横スクロールなし）
```
