# チケット #03：ナビSP対応 — 横スクロール発生・メニュー非表示

## 案件概要

| 項目 | 内容 |
|------|------|
| クライアント | 留学エージェント C社（キャンペーンLP） |
| 対象ページ | 全ページ共通ヘッダーナビ |
| ブラウザ | Safari / Chrome（iOS 16, Android 13） |
| 対応時間 | 約3時間 |

---

## 問題の状況

PCで5項目表示のヘッダーナビが、スマートフォン（375px）で横一列のまま表示され、
ビューポート幅を超えて横スクロールが発生していた。
また、ナビ項目の文字サイズが小さく、タップターゲットが小さすぎる問題もあった。
JavaScriptは使用不可という制約があった。

---

## 修正前の問題コード

```css
.nav {
  display: flex;
  gap: 24px;
  align-items: center;
}

.nav a {
  font-size: 15px;
  white-space: nowrap;
}
```

```html
<nav class="nav">
  <a href="#about">留学について</a>
  <a href="#country">国・地域</a>
  <a href="#price">料金</a>
  <a href="#faq">FAQ</a>
  <a href="#contact">お問い合わせ</a>
</nav>
```

### 根本原因

- `display: flex` でアイテムが横並びになっているが、`flex-wrap: wrap` がないため折り返されない
- `white-space: nowrap` がついているため、テキストが絶対に折り返されない
- SP用のメディアクエリがなく、PC用のレイアウトがそのまま全サイズに適用されている
- SPでナビを非表示にする代替手段（ハンバーガーメニュー等）も存在しない

---

## 修正後のソリューション

```css
/* PC: 横並びナビ（デフォルト） */
.site-nav--pc {
  display: flex;
  align-items: center;
  gap: 24px;
}

.site-nav--pc a {
  color: #475569;
  text-decoration: none;
  font-size: 15px;
  font-weight: 500;
}

/* SP: details/summary によるトグルナビ（JSなし） */
.site-nav--sp {
  display: none; /* PC では非表示 */
}

.site-nav__toggle {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 12px;
  font-weight: 700;
  cursor: pointer;
  list-style: none; /* デフォルトの▶マーカーを除去 */
}

.site-nav__toggle::-webkit-details-marker {
  display: none;
}

.site-nav__list--sp {
  position: absolute;
  top: 64px; /* ヘッダー高さ */
  left: 0;
  right: 0;
  background: #fff;
  border-bottom: 1px solid #e2e8f0;
  padding: 16px;
}

.site-nav__list--sp a {
  display: block;
  padding: 12px 8px;
  border-bottom: 1px solid #e2e8f0;
  font-weight: 500;
  text-decoration: none;
  min-height: 44px; /* タップターゲット最小サイズ */
}

/* SP: PCナビを隠し、SPナビを表示 */
@media (max-width: 767px) {
  .site-nav--pc {
    display: none;
  }

  .site-nav--sp {
    display: block;
    position: relative;
  }
}

/* PC: SPナビを隠し、PCナビを表示 */
@media (min-width: 768px) {
  .site-nav--pc {
    display: flex;
  }

  .site-nav--sp {
    display: none;
  }
}
```

```html
<!-- PC ナビ -->
<nav class="site-nav--pc" aria-label="サイトナビゲーション">
  <a href="#about">留学について</a>
  <a href="#country">国・地域</a>
  <a href="#price">料金</a>
  <a href="#faq">FAQ</a>
  <a href="#contact">お問い合わせ</a>
</nav>

<!-- SP ナビ（details/summary で JSなし開閉） -->
<details class="site-nav--sp">
  <summary class="site-nav__toggle" aria-label="メニューを開く">
    <span aria-hidden="true">&#9776;</span> メニュー
  </summary>
  <ul class="site-nav__list--sp" role="list">
    <li><a href="#about">留学について</a></li>
    <li><a href="#country">国・地域</a></li>
    <li><a href="#price">料金</a></li>
    <li><a href="#faq">FAQ</a></li>
    <li><a href="#contact">お問い合わせ</a></li>
  </ul>
</details>
```

### ポイント解説

1. **PCとSPでHTML要素を分ける設計**：`display: none / flex` を使ってブレークポイントごとに切り替える。メディアクエリ内で `display` を上書きするだけでよいため、保守性が高い
2. **`details/summary` によるJSなしトグル**：HTMLネイティブの開閉機能を使うため、JavaScriptが不要。キーボード（Enterキー）・スクリーンリーダーでも同等に操作できる
3. **タップターゲットサイズ**：`min-height: 44px` を各リンクに設定。WCAG 2.5.8（Target Size）の推奨値に準拠し、スマートフォンでのタップミスを防ぐ
4. **`aria-label` の付与**：`<nav aria-label="サイトナビゲーション">` と `<details>` の `<summary aria-label="メニューを開く">` を設定し、スクリーンリーダーで意味が伝わるようにする

---

## 確認観点チェックリスト

- [ ] 375px で横スクロールが発生しないこと
- [ ] 375px で details/summary ナビが正しく開閉すること
- [ ] 375px でナビリンクのタップターゲットが十分な大きさであること（min-height 44px）
- [ ] 768px でPCナビが表示され、SPナビが非表示になること
- [ ] キーボード（Tab・Enter）でナビの開閉・リンク移動ができること
- [ ] スクリーンリーダーで「メニューを開く」ボタンが認識されること
- [ ] `<nav aria-label>` でナビの目的が識別されること
