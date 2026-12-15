---
tags: "JavaScript, pnpm, パッケージマネージャー, Node.js"
---

# pnpm

JavaScript のパッケージマネージャー。
パッケージのファイルをマシン全体で1つだけ保存し、各プロジェクトの `node_modules` にはリンクを張る。

- パッケージの置き場所は3層になっている
  - store：パッケージのファイルの実体を、マシン全体で1つだけ持つ場所
  - virtual store：パッケージごとのディレクトリを並べた場所。既定では、各プロジェクトの `node_modules/.pnpm` にある。中のファイルは store へのハードリンク
  - `node_modules/<パッケージ名>`：virtual store の中のディレクトリへのシンボリックリンク。プロジェクトが直接依存するパッケージの分だけ作られる
- global virtual store
  - virtual store をプロジェクトごとに作らず、マシン全体で共有する1か所（既定では store の中の `links`）に置く設定。既定は無効
  - 有効にすると、各プロジェクトの `node_modules` にはシンボリックリンクだけが残り、リンク先が共有の virtual store になる
  - 共有の virtual store では、パッケージのディレクトリ名は、依存グラフのハッシュから決まる
  - 共有の virtual store にパッケージが揃っていれば、インストールはリンクを張るだけで済む。CI のようにキャッシュのない環境では、かえって遅くなることがある
  - 設定は `enableGlobalVirtualStore: true`。新しいバージョンでは `virtualStoreType: global` に置き換えられた
  - 出典：[Settings (node_modules) | pnpm](https://pnpm.io/settings/node-modules)
