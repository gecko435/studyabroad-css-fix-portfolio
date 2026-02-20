# チケット #01：SP文字崩れ — テキストのはみ出し・改行崩れ

## 案件概要

| 項目 | 内容 |
|------|------|
| クライアント | 留学エージェント A社（国内向けLP） |
| 対象ページ | トップページ Hero セクション・サービス説明文 |
| ブラウザ | Safari / Chrome（iOS 16, Android 12） |
| 対応時間 | 約2時間 |

---

## 問題の状況

スマートフォン（375px）での表示時に、見出しテキストおよびサービス説明文が
画面の右端を突き破って横スクロールが発生していた。
また、タブレット（768px）でもフォントサイズが固定値のため、
コンテンツ幅に対して文字が大きすぎてレイアウトが崩れていた。

---

## 修正前の問題コード

```css
.hero-title {
  font-size: 24px;
  word-break: keep-all;
}

.service-text {
  font-size: 16px;
  word-break: keep-all;
}
```

### 根本原因

- `word-break: keep-all` を本文テキストに適用していた。このプロパティは「単語の途中で改行しない」設定で、日本語の本文に使うと文節の切れ目がないと判断した箇所では改行が起こらず、コンテナからはみ出す
- `font-size` が固定 `px` のため、ビューポート幅に関係なく常に同じサイズで表示される
- 英数字の長い文字列（URL・型名など）に対する `overflow-wrap` が未設定

---

## 修正後のソリューション

```css
/* 見出し：clamp() でSP〜PCを滑らかにスケール */
.hero-title {
  font-size: clamp(1.5rem, 5vw, 2rem);
  word-break: keep-all;       /* 見出し・ラベルはkeep-allで見栄えを維持 */
  overflow-wrap: anywhere;    /* 英数字長文のはみ出し防止 */
}

/* 本文：normal（デフォルト）+ strict + anywhere の組み合わせ */
.service-text {
  font-size: clamp(0.9375rem, 2.5vw, 1rem);
  word-break: normal;         /* 本文はnormal（日本語の禁則は維持） */
  overflow-wrap: anywhere;    /* 英数字はどこでも改行OK */
  line-break: strict;         /* 句読点・記号の禁則処理を強化 */
}
```

```html
<!-- サービステキストの構造例 -->
<p class="service-text">
  スマートフォンでの表示崩れを、clamp()と正しい改行制御で解決します。
</p>
```

### ポイント解説

1. **`word-break: keep-all` の使い分け**：見出し・ボタンラベル・バッジなど「短くて改行させたくない要素」に限定して使用。本文テキストには `normal` を使う
2. **`clamp(最小, 推奨, 最大)` によるレスポンシブフォント**：`font-size: clamp(1rem, 4vw, 1.5rem)` のようにすると、SPで小さく・PCで大きく自動調整される。`px` 固定値より安全
3. **`overflow-wrap: anywhere`**：URLや英語の技術用語など長い英数字列が折り返されずにはみ出す問題を防ぐ
4. **`line-break: strict`**：日本語の句読点（。、）やカッコ類の禁則処理をより厳密に適用。`normal` よりも読みやすい位置で改行される

---

## 確認観点チェックリスト

- [ ] 375px（iPhone SE相当）で横スクロールが発生しないこと
- [ ] 768px（iPad）でテキストが適切なサイズで表示されること
- [ ] 1024px（PC）でフォントサイズが最大値を超えないこと
- [ ] 英数字を含む文章（例：`overflow-wrap: anywhere`）が正しく折り返されること
- [ ] 見出しが途中で不自然に分割されていないこと（`keep-all` の効果確認）
- [ ] 句読点が行頭に来ていないこと（`line-break: strict` の効果確認）
