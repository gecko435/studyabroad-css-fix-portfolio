# 実装計画：UI改善5項目

## Context

ポートフォリオサイトの完成後レビューで判明した改善点を一括対応する。
目的は「採用担当者への訴求力向上」と「技術的な正確さの担保」。

---

## 変更一覧

### 1. 「留学エージェントLP専門」文言の削除

**対象ファイル**: `index.html`

| 行 | 現在 | 変更後 |
|----|------|--------|
| 7 | `og:title` に「留学エージェントLP専門」を含む | `CSS修正 ポートフォリオ` のみに変更 |
| 14 | `<title>` に「留学エージェントLP専門」を含む | `CSS修正 ポートフォリオ` のみに変更 |
| 71 | `<span class="badge badge--teal">留学エージェント LP 専門</span>` | この `<span>` 要素ごと削除 |

変更後の値（例）:
```html
<!-- 行7 -->
<meta property="og:title" content="CSS修正 ポートフォリオ">

<!-- 行14 -->
<title>CSS修正 ポートフォリオ</title>

<!-- 行71: 削除のみ（他要素はそのまま） -->
```

---

### 2. チケットカードの高さを min-height で揃える

**対象ファイル**: `styles.css`（`.card--ticket` セレクター、約行306）

現在の `.card--ticket` は `min-height` 未設定のため、カードごとに高さがバラつく。

```css
/* 追加するプロパティ */
.card--ticket {
  /* 既存プロパティはそのまま維持 */
  min-height: 280px;   /* ← 追加 */
}
```

値の根拠: チケットカードは「番号バッジ・タイトル・説明・詳細ボタン」の4要素構成。
280px はそれらを余裕をもって収める最小値。視覚テスト後に微調整可。

**補完的な構造対応（テキスト量が将来増えても崩れないように）**:

`min-height` だけでは将来コンテンツが増えた際に再発する恐れがある。
CTAボタンを常にカード末尾に固定する `margin-top: auto` も合わせて追加する。

```css
/* .card--ticket a.btn--secondary（詳細を見るボタン）に追加 */
.card--ticket .btn--secondary {
  margin-top: auto;   /* ← カード内で余白を吸収してボタンを末尾に固定 */
  align-self: flex-start;  /* ← ボタン幅を内容サイズに合わせる */
}
```

前提: `.card--ticket` が `display: flex; flex-direction: column` であるため機能する（現状確認済み）。

---

### 3. ボタン・リンクの hover/focus（キーボード枠）追加

**対象ファイル**: `styles.css`

現状の把握:
- グローバル `:focus-visible` は 行136-139 で定義済み（`outline: 3px solid var(--color-primary); outline-offset: 2px;`）
- `.btn` のトランジションに `outline` が含まれていないため、フォーカスリングのアニメーションがない
- `.btn--primary` / `.btn--secondary` / ナビリンク等は `:focus-visible` の上書きなし

#### 3-a. ボタンの `:focus-visible` を明示追加

グローバル定義はあるが、ボタン固有の視覚的明瞭さを高めるため明示追記する。

```css
/* .btn の後、行230付近に追加 */
.btn:focus-visible {
  outline: 3px solid var(--color-primary);
  outline-offset: 3px;
  box-shadow: 0 0 0 5px var(--color-primary-light);
}

.btn--primary:focus-visible {
  outline-color: #fff;
  box-shadow: 0 0 0 3px var(--color-primary), 0 0 0 6px var(--color-primary-hover);
}
```

理由: `btn--primary` は背景が紺系のため白アウトライン + 外側に濃いリングの二重構造が視認性を高める。

#### 3-b. ナビリンクの `:focus-visible` 追加

```css
/* .site-nav--pc a の後に追加 */
.site-nav--pc a:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
  border-radius: var(--radius-sm);
}

/* .site-nav__list--sp a の後に追加 */
.site-nav__list--sp a:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: -2px;
}
```

#### 3-c. btn-ghost クラスの追加

ユーザー指定の `class="btn btn-ghost"` に対応するクラスを追加（既存の `btn--*` 命名と別に `btn-ghost` を定義）。

```css
/* .btn--sm の後に追加 */
.btn-ghost {
  background-color: transparent;
  color: var(--color-text-secondary);
  border-color: var(--color-border);
}

.btn-ghost:hover {
  background-color: var(--color-surface);
  color: var(--color-text);
  border-color: var(--color-text-secondary);
}

.btn-ghost:focus-visible {
  outline: 3px solid var(--color-primary);
  outline-offset: 3px;
}
```

**フッター専用の反転スタイル（コンテキスト上書き）**:

フッターの背景色は `#0f172a`（濃紺）のため、`btn-ghost` のデフォルト色
`--color-text-secondary`（#475569）は暗背景でコントラスト不足になる。
フッター内に限定した上書きスタイルを追加する。

```css
/* .site-footer__contact または .site-footer 内のボタン用に追加 */
.site-footer .btn-ghost {
  color: #cbd5e1;
  border-color: #94a3b8;
}

.site-footer .btn-ghost:hover {
  background-color: rgba(255, 255, 255, 0.08);
  color: #fff;
  border-color: #cbd5e1;
}

.site-footer .btn-ghost:focus-visible {
  outline-color: #fff;
  box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.3);
}
```

理由: `#cbd5e1` on `#0f172a` のコントラスト比は約 9.5:1（WCAG AA の 4.5:1 を大幅超過）。

---

### 4. 「GitHubを見る」ボタンの差し替え

**対象ファイル**: `index.html`（行535-537）

現在:
```html
<a class="btn btn--primary" href="https://github.com/" target="_blank" rel="noopener noreferrer">
  GitHub を見る
</a>
```

変更後（2ボタン構成）:
```html
<a class="btn btn--primary" href="https://github.com/gecko435/studyabroad-css-fix-portfolio" target="_blank" rel="noopener noreferrer">
  ソースコード（GitHub）
</a>

<a class="btn btn-ghost" href="https://github.com/gecko435/studyabroad-css-fix-portfolio/commits/main" target="_blank" rel="noopener noreferrer">
  コミット履歴
</a>
```

ポイント: `gecko435` / `studyabroad-css-fix-portfolio` は調査で確認済みの実際のGitHub情報を使用。

---

### 5. 「詳細を見る」リンクを GitHub Blob URL に変更

**対象ファイル**: `index.html`

現在の `href="tickets/01-text.md"` 等はサイト上では `.md` ファイルが生テキスト表示になる。
GitHub 上では Markdown が完全レンダリングされるため、そちらへリンクする。

| チケット | 現在のhref | 変更後のhref |
|---------|-----------|------------|
| #01 | `tickets/01-text.md` | `https://github.com/gecko435/studyabroad-css-fix-portfolio/blob/main/tickets/01-text.md` |
| #02 | `tickets/02-image.md` | `https://github.com/gecko435/studyabroad-css-fix-portfolio/blob/main/tickets/02-image.md` |
| #03 | `tickets/03-responsive.md` | `https://github.com/gecko435/studyabroad-css-fix-portfolio/blob/main/tickets/03-responsive.md` |

また各リンクに `target="_blank" rel="noopener noreferrer"` を追加する（現在は未設定）。

---

### 6. CSS パスを相対パスに統一

**対象ファイル**: `index.html`（行13）

現在:
```html
<link rel="stylesheet" href="styles.css">
```

変更後:
```html
<link rel="stylesheet" href="./styles.css">
```

理由: 現状の `href="styles.css"` も相対パスであり機能上の差はないが、
`./` を明示することで「意図的に現在ディレクトリを参照している」ことが読み手に伝わる。
ルート相対パス（`/styles.css` 形式）との混同を防ぐ統一記法として追記する。
画像はインラインSVGのみのため他の変更は不要。

---

## 変更ファイルのまとめ

| ファイル | 変更箇所 |
|---------|---------|
| `index.html` | 行7, 14, 13, 71, 211, 243, 277, 535-537 |
| `styles.css` | `.card--ticket`（min-height追加）、`.btn`関連（focus-visible追加）、`.btn-ghost`（新規追加） |

---

## 検証チェックリスト

- [ ] 「留学エージェントLP専門」文言がページタイトル・OGP・バッジのいずれにも表示されない
- [ ] 3枚のチケットカードの高さが揃っている（または大きく乖離しない）
- [ ] Tab キーでボタン・ナビリンクを操作したとき、枠（フォーカスリング）が表示される
- [ ] 「ソースコード（GitHub）」ボタンが正しいGitHubリポジトリへ遷移する
- [ ] 「コミット履歴」ボタンが正しいコミット履歴ページへ遷移する
- [ ] 「詳細を見る」が GitHub 上のレンダリング済み Markdown に遷移する
- [ ] `./styles.css` でCSSが正常に読み込まれる（ローカルのブラウザで確認）
- [ ] フッター内「ソースコード（GitHub）」「コミット履歴」ボタンの通常時コントラストが十分（WCAG AA 4.5:1以上）
- [ ] フッター2ボタンの hover 時・`:focus-visible` 時に背景上で明瞭に識別できる
