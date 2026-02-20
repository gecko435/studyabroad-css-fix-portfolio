# 実装計画：HTML/CSS修正サポート案件向けポートフォリオ

## Context

GitHub Pagesで公開する「留学エージェント向けLPのCSS修正専門ポートフォリオ」を、
JavaScriptなし・index.html + styles.css のみの静的サイトとして構築する。
修正案件っぽさ（Before/After・チケットカード・チェックリスト）を前面に出し、
HTML/CSS修正スキルをクライアントに伝えることが目的。

現状：index.html・styles.css・tickets/*.md はすべて空。ディレクトリ構造のみ存在。

---

## 成果物と対象ファイル

| ファイル | 状態 | 内容 |
|---------|------|------|
| `index.html` | 空→実装 | 全セクションのHTML |
| `styles.css` | 空→実装 | CSS変数・全コンポーネント・レスポンシブ |
| `tickets/01-text.md` | 空→実装 | テキスト崩れ修正チケット |
| `tickets/02-image.md` | 空→実装 | 画像レイアウト修正チケット |
| `tickets/03-responsive.md` | 空→実装 | ナビレスポンシブ修正チケット |
| `README.md` | タイトルのみ→更新 | ローカル起動手順・確認項目 |

---

## セクション構成（index.html）

```
スキップリンク
<header> 固定ヘッダー＋ナビ（PC：横並び / SP：details/summary縦積みトグル）
<main>
  #top      Hero         キャッチコピー・チェックリスト・CTAボタン・コードプレビューウィジェット
  #services サービス概要  3つの強み（インラインSVGアイコン + カード）
  #tickets  修正チケット  チケット3本（diff-block付きカード）
  #gallery  B/Aギャラリー 修正前後の視覚比較（CSSモックアップ3点）
  #flow     対応フロー    4ステップ（番号付きol + 接続線::before）
  #faq      FAQ          dl/dt/ddによるQ&A（5問）
<footer id="contact">  連絡先・GitHubリンク・フッターナビ
```

見出し階層: h1（Hero） → h2（各section）→ h3（カード・ステップ）

---

## styles.css 設計

### CSS カスタムプロパティ（:root）

```css
/* --- Color --- */
--color-primary:        #0f766e;   /* teal-700: テキスト・ボタン（コントラスト4.6:1 on white） */
--color-primary-hover:  #0d6b63;
--color-primary-light:  #f0fdfa;
--color-primary-muted:  #99f6e4;
--color-bg:             #f8fafc;
--color-surface:        #ffffff;
--color-border:         #e2e8f0;
--color-text:           #0f172a;
--color-text-secondary: #475569;
--color-text-muted:     #94a3b8;
--color-code-bg:        #0f172a;
--color-danger:         #dc2626;
--color-danger-bg:      #fef2f2;
--color-success:        #16a34a;
--color-success-bg:     #f0fdf4;

/* --- Typography --- */
--font-sans: 'Noto Sans JP', -apple-system, 'Hiragino Kaku Gothic ProN', sans-serif;
--font-mono: ui-monospace, 'SFMono-Regular', 'Consolas', monospace;

/* --- Spacing (8px base) --- */
--space-1: 0.25rem; --space-2: 0.5rem; --space-3: 0.75rem; --space-4: 1rem;
--space-5: 1.25rem; --space-6: 1.5rem; --space-8: 2rem; --space-10: 2.5rem;
--space-12: 3rem; --space-16: 4rem; --space-20: 5rem; --space-24: 6rem;

/* --- Layout --- */
--container-max: 1100px;
--container-padding-x: 1rem; /* SP: 1rem / PC: 1.5rem */
--header-height: 64px;

/* --- Border --- */
--radius-sm: 4px; --radius-md: 8px; --radius-lg: 12px;
--radius-xl: 16px; --radius-full: 9999px;

/* --- Shadow --- */
--shadow-sm: 0 1px 2px 0 rgb(0 0 0/.05);
--shadow-md: 0 4px 6px -1px rgb(0 0 0/.07), 0 2px 4px -1px rgb(0 0 0/.04);
--shadow-lg: 0 10px 15px -3px rgb(0 0 0/.07), 0 4px 6px -2px rgb(0 0 0/.03);

/* --- Transition --- */
--transition-fast: 150ms ease; --transition-base: 250ms ease;
```

### 主要コンポーネントクラス

| クラス | 役割 |
|--------|------|
| `.container` | max-width 1100px 中央寄せ |
| `.btn--primary / --secondary / --sm / --lg` | ボタン |
| `.badge--teal`, `.ticket-badge`, `.ticket-status--resolved` | バッジ |
| `.card`, `.card--service`, `.card--ticket`, `.card--faq` | カード |
| `.card__tag` | チケットのfont-monoタグ |
| `.diff-block` | CSS Before/After 2カラムグリッド |
| `.code-preview` | Heroのコードウィジェット（macOS風ドット+preタグ） |
| `.section-header` | セクション共通ヘッダー（h2+lead） |
| `.flow__steps` | 4列Gridフロー（::before接続線） |
| `.gallery-item__compare` | 3列Grid（before / 矢印 / after） |
| `.site-header`, `.site-nav` | 固定ヘッダー |
| `.site-footer` | ダーク（slate-900）フッター |
| `.skip-link` | スキップリンク（:focus時に表示） |
| `.sr-only` | スクリーンリーダー専用 |

---

## レスポンシブ設計

| ブレークポイント | グリッド変化 |
|-----------------|-------------|
| PC 1024px〜 | services 3列・tickets 3列・flow 4列・footer 3列 |
| タブレット 768〜1023px | services 2列・tickets 1列・flow 2列・footer 2列 |
| スマホ 〜767px | 全1列・diff-block縦積み・gallery矢印縦・details/summaryナビ（常時アクセス可） |

SPナビ方針（JSなし）：`<details>/<summary>` を使ったCSSのみのトグルナビを採用。
`<summary>` クリックでナビリストが縦積み表示される。HTMLネイティブな開閉機能のため、
キーボード・スクリーンリーダーでも同等の操作性を維持できる。
フッターナビも補助的に設置するが、主要ナビはヘッダー内で完結させる。

```html
<!-- SP用ナビ（details/summaryハンバーガー代替） -->
<details class="site-nav--sp">
  <summary class="site-nav__toggle" aria-label="メニューを開く">
    <span aria-hidden="true">&#9776;</span> メニュー
  </summary>
  <ul class="site-nav__list site-nav__list--sp" role="list">
    <li><a href="#services">サービス</a></li>
    ...
  </ul>
</details>
```

---

## アクセシビリティ対応

- **スキップリンク**: `<a class="skip-link" href="#main">メインコンテンツへスキップ</a>`（`:focus`で表示）
- **ランドマーク**: `<header role="banner">` / `<main id="main" tabindex="-1">` / `<footer role="contentinfo">`
- **nav aria-label**: ヘッダー「サイトナビゲーション」・フッター「フッターナビゲーション」
- **section aria-labelledby**: 各sectionにid付きh2を紐付け
- **フォーカスリング**: `:focus-visible` で3px solid teal-700、`:focus:not(:focus-visible)` で非表示
- **SVGアイコン**: 装飾的なものは `aria-hidden="true" focusable="false"`
- **コントラスト比**: 本文 slate-900/white ≈ 19.6:1、ボタン white/teal-700 ≈ 4.6:1（WCAG AA準拠）
- **改行制御（日本語）**: 本文は `word-break: normal`（デフォルト）を基本とし、
  英数字長文対策に `overflow-wrap: anywhere`、禁則処理強化に `line-break: strict` を併用。
  `word-break: keep-all` は短いラベル・見出し等の限定用途のみに使用（本文に使うと改行機会が
  失われてSPではみ出す原因になるため使用範囲を限定する）。
- **img alt**: Before/Afterモックアップは状態を説明するaltを付与

---

## チケットファイル内容（各.md）

各チケットは以下の構造で記述：

```
## 案件概要（表形式: クライアント・対象ページ・ブラウザ・対応時間）
## 問題の状況
## 修正前の問題コード（```css）
### 根本原因（箇条書き）
## 修正後のソリューション（```css + ```html）
### ポイント解説
## 確認観点チェックリスト（- [ ] 形式）
```

| チケット | テーマ | 主な修正プロパティ |
|---------|--------|-------------------|
| 01-text | SP文字崩れ | `clamp()`, `word-break: normal`（本文）+ `keep-all`（見出し/ラベル限定）, `overflow-wrap: anywhere`, `line-break: strict` |
| 02-image | 画像縦横比崩れ | `aspect-ratio`, `object-fit: cover`, `width`/`height`属性 |
| 03-responsive | ナビSP対応（CSSのみ） | `flex-wrap`, `flex-direction: column`, `@media` |

---

## README.md 更新内容

- ライブデモURL（デプロイ後）
- チケット一覧表（#・タイトル・キーワード・リンク）
- ファイル構成ツリー
- 技術仕様（HTML5/CSS3/JSなし/BEM風クラス）
- ローカル確認コマンド: `python3 -m http.server 8080`

---

## 実装順序

```
Phase 1: CSS変数定義・Reset・Typography・Container・Button・Badge
Phase 2: index.html 骨格（head必須項目・スキップリンク・header・main・footer）
         head必須: charset / meta viewport（width=device-width, initial-scale=1.0）/
         description / OGP / Google Fonts preconnect / stylesheet link / title
Phase 3: Hero セクション（code-previewウィジェット・チェックリスト・CTA）
Phase 4: Services セクション（3強みカード・インラインSVGアイコン）
Phase 5: Tickets セクション（diff-blockコンポーネント・3チケットカード）
Phase 6: Gallery セクション（3点のBefore/AfterモックアップSVG）
Phase 7: Flow セクション（4ステップ・接続線）
Phase 8: FAQ セクション（dl/dt/dd）
Phase 9: Footer（ダーク背景・ナビ・連絡先）
Phase 10: レスポンシブ（mediaクエリ 768px/1023px）
Phase 11: アクセシビリティ通し確認（ARIA・コントラスト・キーボード）
Phase 12: tickets/*.md（3本）・README.md 更新
```

---

## 検証方法

```bash
# ローカルサーバー起動
python3 -m http.server 8080
# → http://localhost:8080

# 確認ポイント
# 0. meta viewport（width=device-width, initial-scale=1.0）が存在することをHTMLで確認
# 1. DevTools: 375px / 768px / 1024px の3ビューポート（初期スケール1=デバイス幅で等倍表示）
# 2. Lighthouse: Accessibility スコア 90+
# 3. キーボード操作: Tab でフォーカスリングが全リンク/ボタンに付くこと
# 4. 横スクロールが出ないこと（全ブレークポイント）
# 5. 見出し階層: DevTools > Accessibility > Headings
# 6. GitHub Pages デプロイ後に本番URLで動作確認
```
