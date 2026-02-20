# チケット #02：画像縦横比崩れ — アスペクト比・object-fit 未設定

## 案件概要

| 項目 | 内容 |
|------|------|
| クライアント | 留学エージェント B社（留学先紹介ページ） |
| 対象ページ | 留学先カード一覧（写真付きグリッド） |
| ブラウザ | Chrome / Safari（iOS 16, Windows 11） |
| 対応時間 | 約1.5時間 |

---

## 問題の状況

留学先（カナダ・オーストラリア等）の写真をカードに配置しているが、
タブレット表示（768px）でカードの幅が縮んだ際に画像が縦方向に引き伸ばされていた。
また、各写真はサイズがバラバラで、グリッドの高さが揃わずカードの整列が崩れていた。

---

## 修正前の問題コード

```css
.card-image {
  width: 100%;
}
```

```html
<img src="canada.jpg" class="card-image" alt="カナダ留学イメージ">
```

### 根本原因

- `width: 100%` のみでは、画像の元のアスペクト比がそのまま反映されるため、コンテナ幅が変わると高さも変動する
- `aspect-ratio` が未設定のため、画像ごとに高さがバラバラになり、グリッドが不均一になる
- `object-fit` が未設定のため、縦横比を維持せず引き伸ばし表示になる
- HTMLに `width`/`height` 属性がなく、CLS（Cumulative Layout Shift）が発生する

---

## 修正後のソリューション

```css
/* 画像コンテナ：アスペクト比を固定 */
.card-image-wrap {
  overflow: hidden;
  border-radius: 8px 8px 0 0;
}

/* 画像：aspect-ratio + object-fit でクロップ表示 */
.card-image {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 16 / 9;
  object-fit: cover;
  object-position: center;
}
```

```html
<!-- width/height 属性でCLS防止 -->
<div class="card-image-wrap">
  <img
    src="canada.jpg"
    class="card-image"
    width="800"
    height="450"
    alt="カナダ・バンクーバー 留学イメージ"
  >
</div>
```

### ポイント解説

1. **`aspect-ratio: 16 / 9`**：コンテナ幅に関わらず常に16:9の比率を維持。写真が縦横に引き伸ばされなくなる
2. **`object-fit: cover`**：画像をコンテナに合わせてクロップ表示。元画像のアスペクト比を変えずに収める
3. **`object-position: center`**：クロップ時の基準点を中央に設定。被写体が端に切れるリスクを減らす
4. **HTMLの `width`/`height` 属性**：ブラウザがレンダリング前に高さを事前計算できるため、画像ロード時のレイアウトシフト（CLS）を防止できる。Core Web Vitalsの改善にも効果的

---

## 確認観点チェックリスト

- [ ] 375px で画像のアスペクト比が 16:9 で固定されること
- [ ] 768px でグリッド内の全カード画像の高さが揃うこと
- [ ] 1024px で画像が縦や横に引き伸ばされていないこと
- [ ] 画像ロード時にレイアウトシフトが発生しないこと（DevTools > Performance で確認）
- [ ] `alt` テキストが状況を適切に説明していること
- [ ] 画像の主要な被写体（空・建物など）が `object-position` によって適切にクロップされていること
