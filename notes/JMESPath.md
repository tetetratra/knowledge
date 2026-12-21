---
tags: "JMESPath, JSON, AWS, AWS CLI"
---

# JMESPath

JSON から欲しい部分を取り出すための問い合わせ言語。
AWS CLI の `--query` は、この書き方で指定する。

- 基本の書き方
  - `a.b`：キーをたどる
  - `a[0]`：リストから番号で1つ取り出す。負の番号は後ろから数える
  - `a[*].b`：リストの各要素から `b` を取り出し、リストにする
  - `a[?b=='x']`：条件に合う要素だけを残す。当たったのが1件でも0件でも、結果はリスト
  - 文字列は `'x'`、数値などの JSON の値は `` `1` `` と書く
- `[*]` と `[?条件]` の後ろに続く式は、リスト全体ではなく、各要素に1つずつ当たる（プロジェクション）
  - Ruby で書くと、`a[*].b[0]` は `a.map { |x| x.b[0] }` にあたる
  - パイプ `|` は、各要素に当てるのをそこでやめ、それまでの結果全体を次の式に渡す。`a[*].b | [0]` は `a.map { |x| x.b }[0]` にあたる
  - かっこで囲んでも同じように止まる（`(a[*].b)[0]`）
- 例：ECS のタスクに入っているコンテナのうち、名前が `app` のものの終了コードを取る

```json
{
  "tasks": [
    {
      "containers": [
        { "name": "log-agent", "exitCode": 143 },
        { "name": "app",       "exitCode": 1 }
      ]
    }
  ]
}
```

```text
tasks[0].containers[?name=='app']                    → [{"name": "app", "exitCode": 1}]
tasks[0].containers[?name=='app'].exitCode           → [1]
tasks[0].containers[?name=='app'].exitCode | [0]     → 1
tasks[0].containers[?name=='app'].exitCode[0]        → []
```

- 最後の式が空のリストになるのは、`[0]` がリスト `[1]` ではなく、各要素の数値 `1` に当たるため
  - 型が合わない式（数値や文字列に `[0]` を当てる、リストと数値を大小で比べる、など）は、エラーにならず `null` になる
  - 結果のリストでは `null` は除かれ、条件の中では偽として扱われる。そのため、書き間違えても空のリストが返るだけで、気づきにくい
  - AWS CLI の `--output text` では、`null` は `None` と表示される
- 出典
  - [JMESPath Tutorial](https://jmespath.org/tutorial.html)
  - [JMESPath Specification](https://jmespath.org/specification.html)
