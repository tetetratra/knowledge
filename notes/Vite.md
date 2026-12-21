---
tags: "Vite, JavaScript, フロントエンド"
---

# Vite

フロントエンドのビルドツール。
本番用のビルドでは、JavaScript と CSS を複数のファイルに分け、ファイル名に内容のハッシュを付けて出力する。

- CSS の分割と preload
  - 動的 import で後から読み込む部品（非同期チャンク）が使う CSS は、その部品専用の CSS ファイルに分けて出力される
  - 部品を読み込むとき、Vite が入れた処理が先にその CSS を読み込み、読み終えてから部品のコードを実行する。この「先に読み込む」処理が preload
  - 先に読むのは、スタイルが当たっていない状態が一瞬見えるのを防ぐため
  - [CSS Code Splitting](https://vite.dev/guide/features#css-code-splitting)
- デプロイ後に出る `Unable to preload CSS for ...`
  - デプロイ前から開いたままの画面は、古いビルドのファイル名を覚えている
  - デプロイで古いファイルが配信元から消えると、その画面が部品を初めて表示しようとしたときに CSS を取得できず、このエラーになる
  - CSS を読めないと部品のコードも実行されないので、見た目が崩れるのではなく、部品が表示されない
- 読み込みの失敗を受け取る仕組み
  - 動的 import の読み込みに失敗すると、Vite は `window` に `vite:preloadError` イベントを出す
  - ここで画面を再読み込みすれば新しいビルドに切り替わるが、利用者が入力中の内容は消える
  - [Load Error Handling](https://vite.dev/guide/build#load-error-handling)
