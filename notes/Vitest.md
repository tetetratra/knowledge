---
tags: "Vitest, テスト, JavaScript, モック, Promise"
---

# Vitest

Vite の上で動く、JavaScript / TypeScript のテスト実行ツール。

- `vi.mock('モジュール', ファクトリ)` は、モジュールを仮のものに置き換える指定（[vi.mock - Vitest](https://vitest.dev/api/vi.html#vi-mock)）
  - Vitest は `vi.mock` の呼び出しを、書いた位置に関係なくファイルの先頭に移し、すべての import より前に実行する（巻き上げ）
    - テスト対象がそのモジュールを import する時点で、置き換えが済んでいる必要があるため
  - そのため、ファクトリの中では、ファクトリの外でふつうに宣言した変数を使えない。`vi.mock` が動く時点では、その変数はまだ作られていない
- `vi.hoisted(() => 値)` は、渡した関数を `vi.mock` と同じく import より前に実行し、戻り値を返す
  - `vi.mock` より前に書いておけば、その戻り値をファクトリの中から使える
  - 同じ値をテストの本文からも参照できるので、仮の関数の呼び出し記録を確かめるのに使う

```ts
const api = vi.hoisted(() => ({ get: vi.fn() }))
vi.mock('./api', () => ({ createClient: () => api }))
```

- `vi.doMock` は巻き上げられない。書いた位置より後の動的 import にだけ効く
- `vi.fn()` は、本物の代わりに呼び出せる仮の関数（モック関数）を作る（[Mock Functions - Vitest](https://vitest.dev/api/mock.html)）
  - 何を返すかは、モック関数そのものに生えているメソッドで予約する。予約した時点では何も起きず、関数が呼ばれたときに使われる
    - `mockReturnValueOnce(値)`：次に呼ばれた1回だけ、値をそのまま返す
    - `mockResolvedValueOnce(値)`：次に呼ばれた1回だけ、その値で成功する Promise を返す。`mockImplementationOnce(async () => 値)` の短縮形
    - `mockRejectedValueOnce(エラー)`：次に呼ばれた1回だけ、そのエラーで失敗する Promise を返す。呼んだ側が `await` していれば、そこで例外になって `catch` に入る
  - `Once` の予約は、呼ばれるたびに、書いた順に1つずつ使われる
  - API を呼ぶ関数をモック関数に差し替えれば、サーバーなしで、通信が成功した場合と失敗した場合の両方を試せる
  - `mock.calls` は、呼ばれたときの引数の記録。外側の配列が呼ばれた回数分、内側の配列が1回分の引数
    - `expect(f.mock.calls).toEqual([...])` と丸ごと比べると、回数と引数を同時に確かめられる
    - `toHaveBeenCalledWith(...)` は、その引数で1回でも呼ばれていれば通る。余分に呼ばれていても気づけない
  - `mockReset()` は、記録と予約を消す。`beforeEach` で呼ぶと、使い残した予約が次のテストに持ち越されない

```ts
const fetchUser = vi.fn()
fetchUser.mockResolvedValueOnce({ name: 'a' })      // 1回目は成功
fetchUser.mockRejectedValueOnce(new Error('失敗'))  // 2回目は失敗

await fetchUser(1) // { name: 'a' }
await fetchUser(2) // ここで例外が投げられる
fetchUser.mock.calls // [[1], [2]]
```
