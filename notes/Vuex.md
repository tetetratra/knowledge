---
tags: "Vuex, Vue.js, JavaScript"
---

# Vuex

Vue のアプリ全体で共有する状態を、1 か所で管理するためのライブラリ。

- store は、状態とそれを扱う仕組みをまとめた入れ物の全体。`createStore(...)` で作り、どのコンポーネントも同じ store を見る
- store は次の 4 つを持つ
  - state：データそのもの（今の値）
  - getter：state から計算した値を返す関数
  - mutation：state を書き換える関数。state を書き換えてよいのは mutation の中だけで、同期的に終わる処理にする
  - action：API の呼び出しなどの非同期の処理をして、その中で mutation を呼ぶ関数
- mutation は `store.commit('名前', 値)` で、action は `store.dispatch('名前', 値)` で呼ぶ
  - store をモジュールに分けて名前空間を付けたときは、`'モジュール名/名前'` と書く
- テストでは、API を通さずに `commit` で state へ値を直接入れると、画面を開いた直後の状態を作れる
