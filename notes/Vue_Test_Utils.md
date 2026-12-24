---
tags: "Vue Test Utils, テスト, Vue.js, JavaScript, Promise"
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
- `trigger('click')` は、見つけた要素でイベントを起こす。Promise を返し、Vue が画面を描き直し終えると完了する（[trigger - Vue Test Utils](https://test-utils.vuejs.org/api/#trigger)）
  - Vue は、値が変わってもすぐには描き直さず、少し後にまとめて描き直す。そのため、`await` で待ってから表示を確かめる
  - `disabled` の要素では、何も起こさない
- `flushPromises()` は、結果がもう決まっている Promise の続きの処理を、すべて済ませるまで待つ関数（[flushPromises - Vue Test Utils](https://test-utils.vuejs.org/api/#flushpromises)）
  - `await trigger(...)` が待つのは、描き直しまで。クリックで始まった非同期の処理（API を呼び、結果を受けて表示を変える、など）が終わるまでは待たない
  - `await` の続きは、その場では実行されず、後で実行する列に並ぶ。続きが何段連なっていても、`await flushPromises()` の1行で、列が空になるまで進む
  - `setTimeout` の待ち時間は進まない。タイマーを使う処理では、Vitest の `vi.advanceTimersByTimeAsync(ミリ秒)` のような、時間を進める関数と組み合わせる

```ts
await wrapper.find('button').trigger('click') // クリックして、描き直しまで待つ
await flushPromises()                         // クリックで始まった非同期の処理を済ませる
expect(wrapper.text()).toContain('保存しました')
```
