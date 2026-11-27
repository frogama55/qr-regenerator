# QRコード再生成ツール

QRコードを撮った写真から中身（URLなど）を読み取り、きれいなQRコードを作り直す静的Webアプリです。
画像はサーバーに送信されず、ブラウザ内だけで処理されます。

## 使い方
1. 写真を選択（スマホならその場で撮影も可）／ドラッグ&ドロップ／貼り付け
2. 読み取った内容を確認・必要なら編集
3. 誤り訂正レベルとサイズを選んで「PNGで保存」

## 技術
- 読み取り: ブラウザ標準 `BarcodeDetector`（対応環境のみ）→ [jsQR](https://github.com/cozmo/jsQR)（複数解像度・中央切り抜きで再試行）
- 生成: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)（UTF-8 / Byteモード）
- ビルド不要。`index.html` 1枚を GitHub Pages で配信
