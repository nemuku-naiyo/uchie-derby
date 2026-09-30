# うーちーダービー

うーちー（牛のぬいぐるみ）たちのレースに賭けて、10枚の券で資金をどこまで増やせるかを競うブラウザゲーム。

**ver.1.0.2** / Presented by YMD

## 遊び方

`index.html` をブラウザで開くだけ。インストール不要、スマホ対応。

- 初期所持金 ¥10,000
- 1レース最大2枚、合計10枚まで
- 賭け方は「単勝」と「うーちー単（1着・2着を順番通り）」
- コンディション（好調・普通・不調）と特技でレース展開が変わる
- オッズは実力とコンディションから計算される

## ファイル構成

| ファイル | 内容 |
|---|---|
| `index.html` | 公開用。React込みでビルド済みの1ファイル |
| `src/CowRace.jsx` | ゲーム本体のソース |
| `src/entry.jsx` | ビルド用の入口 |

## ソースからビルドする場合

```bash
npm install react react-dom esbuild
npx esbuild src/entry.jsx --bundle --minify --format=iife --jsx=automatic \
  --define:process.env.NODE_ENV=\"production\" --outfile=app.js
```

出来上がった `app.js` の中身を `index.html` の `<script>` 内に差し替える。
