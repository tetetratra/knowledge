---
tags: "Vue Test Utils, テスト, Vue.js, JavaScript"
---

# Vue Test Utils

Vue のコンポーネントをテストするための公式ライブラリ（`@vue/test-utils`）。

- `mount(コンポーネント, オプション)` は、コンポーネントをテスト用の DOM に実際に描き、操作と確認の入り口になる wrapper を返す（[mount - Vue Test Utils](https://test-utils.vuejs.org/api/#mount)）
  - `props` には、親が渡すのと同じ値を入れる
  - `global` の `plugins`・`components`・`stubs` には、アプリの起動処理がふだん行っている登録の代わりを入れる。テストの `mount` はアプリの起動処理を通らないため
  - wrapper からは、要素を探す（`find`）、操作する（`trigger`・`setValue`）、表示を読む（`text`）、props を変える（`setProps`）ことができる
- `shallowMount` は、子のコンポーネントを描かずに仮のもの（スタブ）へ置き換える。子まで本物で動かしたいときは `mount` を使う
- `<Teleport>` で別の場所（`<body>` の直下など）へ移された中身は、`wrapper.find` では見つからない（[Teleport のテスト - Vue Test Utils](https://test-utils.vuejs.org/guide/advanced/teleport)）
  - `wrapper.find` が探すのは、wrapper の中の DOM だけ。移された側には中身がなく、目印のコメントだけが残る
  - 対処は、`findComponent` で子のコンポーネントとして探すか、`global.stubs` に `teleport: true` を指定して中身をその場に描かせる
  - モーダルの部品が中身を `<body>` へ移す作りのときも同じで、中身をその場に描くだけのスタブに置き換えれば探せる
