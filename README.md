# あの丘の向こうへ

青空と緑の丘がどこまでも続く 3D の草原を、ひつじが好きな方向へ走り続けるブラウザゲームです。転がってくる干し草ロールや歩き回るうしを、よけたりジャンプで飛び越えたりします。

**遊ぶ:** https://turntuptechnologies-ai.github.io/ano-oka/

## モード

- **のんびり**: ぶつかっても終わりません。好きなだけ走れます
- **チャレンジ**: 干し草・うし・岩にぶつかったら終わり。だんだん速くなります

チャレンジモードのゲームオーバー画面と、のんびりモードの一時停止画面から、走った距離を X にポストできます。

画面上部の矢印はスタート地点の方向です。ベスト記録はブラウザ（localStorage）に保存されます。

## 操作

| | キーボード | タッチ |
|---|---|---|
| 曲がる | ← → / A D | 押したまま左右にドラッグ |
| ジャンプ（2段まで） | Space / ↑ / W | タップ |
| ゆっくり | ↓ / S | — |
| 一時停止 | P / Esc | 右上の II |

## 構成

ビルドの無い静的サイトです。

- `index.html` — ゲーム本体（HTML・CSS・JS を 1 ファイルに収めています）
- `vendor/three.min.js` — [three.js](https://threejs.org/) r128（MIT, `vendor/three.LICENSE`）
- `.github/workflows/pages.yml` — `main` への push で GitHub Pages に公開

手元で動かすときは、任意の静的サーバーで配信してください。

```sh
python3 -m http.server 8000
# http://localhost:8000/ を開く
```

## License

MIT（`LICENSE`）。three.js は MIT（`vendor/three.LICENSE`）。
