---
tags: "Vitest, テスト, JavaScript"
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
