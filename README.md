# CSS Fix Portfolio — 留学エージェント LP 専門

HTML/CSS 修正専門のポートフォリオサイト。
テキスト崩れ・画像レイアウト・レスポンシブ対応の実績を Before/After 形式で公開しています。

🔗 **ライブデモ**: https://your-username.github.io/studyabroad-css-fix-portfolio/

---

## 修正チケット一覧

| # | タイトル | 主なキーワード | リンク |
|---|---------|--------------|--------|
| 01 | SP文字崩れ：テキストのはみ出し・改行崩れ | `clamp()`, `word-break`, `overflow-wrap`, `line-break` | [tickets/01-text.md](tickets/01-text.md) |
| 02 | 画像縦横比崩れ：アスペクト比・object-fit 未設定 | `aspect-ratio`, `object-fit: cover`, CLS対策 | [tickets/02-image.md](tickets/02-image.md) |
| 03 | ナビ SP 対応：横スクロール発生・メニュー非表示 | `flex-wrap`, `details/summary`, `@media` | [tickets/03-responsive.md](tickets/03-responsive.md) |

---

## ファイル構成

```
studyabroad-css-fix-portfolio/
├── index.html          # サイト本体（全セクション）
├── styles.css          # CSS変数・全コンポーネント・レスポンシブ
├── .nojekyll           # GitHub Pages の Jekyll 無効化
├── tickets/
│   ├── 01-text.md      # テキスト崩れ修正チケット
│   ├── 02-image.md     # 画像レイアウト修正チケット
│   └── 03-responsive.md # ナビレスポンシブ修正チケット
└── plans/
    └── sharded-whistling-cocoa.md  # 実装計画書
```

---

## 技術仕様

| 項目 | 内容 |
|------|------|
| マークアップ | HTML5 セマンティック要素（header, main, section, article, footer, nav, dl） |
| スタイリング | CSS3 / CSS カスタムプロパティ（変数） / Flexbox / Grid |
| JavaScript | **なし**（details/summary によるSPナビもCSSのみ） |
| クラス設計 | BEM 風（`.block__element--modifier`） |
| フォント | Noto Sans JP（Google Fonts） |
| アクセシビリティ | WCAG AA 準拠（コントラスト比・スキップリンク・ARIA ランドマーク） |

---

## ローカル確認

```bash
# Python が入っていれば即起動（Node.js 不要）
python3 -m http.server 8080

# → ブラウザで http://localhost:8080 を開く
```

### 確認ポイント

1. **meta viewport** — `<meta name="viewport" content="width=device-width, initial-scale=1.0">` が存在することを DevTools で確認
2. **レスポンシブ** — DevTools で 375px / 768px / 1024px を切り替え、横スクロールが出ないこと
3. **アクセシビリティ** — Lighthouse > Accessibility スコア 90 以上
4. **キーボード操作** — Tab でフォーカスリングが全リンク・ボタンに表示されること
5. **見出し階層** — DevTools > Accessibility > Headings で h1→h2→h3 の順序が正しいこと
