# Hane.js

重いページを、少しの書き足しで軽くするJavaScriptです（圧縮版は約2.5KB）。

デモサイト: https://hanejs.pages.dev ／ [比較の録画](docs/hane-demo.mp4)

## 使い方

`<head>` の中で読み込みます。`defer` は付けません。

```html
<script src="https://cdn.kosasorena.workers.dev/hane.js"></script>
```

### HTMLがすでにあるページ: `data-light`

```html
<div data-light>
  <article>…</article>
  <article>…</article>
</div>
```

画面の外の描画を後回しにします。子が200件以上あれば、50件ずつ自動でまとめます。

### JSで大量に作る一覧: `hane.list`

```html
<div id="list"></div>
<script>
  hane.list(document.getElementById('list'), 3000, i => `<div>${i + 1}件目</div>`);
</script>
```

近づいた分だけ作り、残りは空白で高さを確保します。

### その他

- `hane.limit(関数)`: 呼び出しを1秒50回までにします
- `data-hane-deco`: 画面の2%未満の飾りを非表示にします
- `requestAnimationFrame` は自動で約60fpsまでになります

## 測定結果

3000件のチャット画面（iPhoneのSafari、pages.devのキャッシュ削除後、再読み込みを繰り返して測定）

| | 表示まで |
|---|---|
| Hane.jsなし | 約300〜390ms |
| Hane.jsあり（`hane.list`） | 約8〜13ms |

「あり」は最初の50件だけを作る時間です。通信の時間は含みません。

## 注意

- `hane.list` でまだ作っていない項目は、ページ内検索に引っかかりません
- 高さは平均からの見積もりなので、スクロールバーが少し動くことがあります
- 自動でまとめると `div` が1段増えるため、`親 > 子` のCSSが効かなくなることがあります
