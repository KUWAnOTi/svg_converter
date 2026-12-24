# SVG・HEIC変換

SVGロゴやiPhoneの写真（HEIC・HEIF）を、PNG・JPEG・BMPに変換できます。画像は端末内で処理され、外部へのアップロードはありません。

## 使い方

1. GitHubの「Code」→「Download ZIP」から取得し、フォルダごと展開します。
2. index.html をEdgeまたはChromeで開きます。オフライン配布版では SVG変換.html を開きます。vendor フォルダはHTMLと同じ場所に置いてください。
3. 画像を1枚ドロップし、保存形式とサイズを選んで保存します。元の画素数を保つには「原寸」を選びます。

「画像をコピー」でPNGとして貼り付けられます。Ctrl + O で開く、Ctrl + S で保存、Ctrl + V でファイルやSVGコードを貼り付けられます。

## 写真について

- HEIC・HEIFの主画像を静止画として書き出します。Live Photosの動画や撮影情報（日時・GPSなど）は引き継ぎません。HDRの見え方や色が変わることがあります。
- テスト用のHEIC・HEIFで検証しました。iPhone実機の撮影データは未検証です。
- ブラウザが直接読めないHEIC・HEIFを開いたときにだけ、同梱のデコーダーを読み込みます。

## 同梱ライブラリ

vendor/heic.js は Hopper Gee による [heic-to 1.6.7](https://www.npmjs.com/package/heic-to/v/1.6.7)（LGPL-3.0-or-later）のCSP版です。[ソース一式](https://registry.npmjs.org/heic-to/-/heic-to-1.6.7.tgz)の dist/csp/heic-to.js を即時関数で囲み、末尾のESモジュール出力を window.decodeHeic=B に置き換え、ローカルで読み込めるようにしています。デコーダーはこのファイルを交換して更新可能です。[libheif 1.23.7](https://github.com/strukturag/libheif/tree/v1.23.7) を利用しています。ライセンスは vendor/heic-to-LICENSE.txt と vendor/GPL-3.0.txt を参照してください。
