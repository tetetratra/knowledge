---
tags: "Rollbar, エラー処理, エラー, 例外, 例外処理, ログ"
---

# rollbar

- エラーメッセージに`id`などの、ユーザーごとに異なる値を入れると、それぞれ別のエラーになってslack通知が爆発する懸念がある
  - 独自例外クラスに`rollbar_context`というフィールドを作り、そこに値を入れることで
    - エラータイトルは一緒になるから1種類のエラーにまとまる
    - rollbar上からもその値を見れる
      - https://docs.rollbar.com/docs/ruby#error-contexts
```ruby
class ExampleClass
  def any_method(params)
    // do work…
  rescue ArgumentError => e
    // Let the uncaught exception handler or other application code
    // report this later with the context set here.
    e.rollbar_context = { foo: ‘bar’ }
    raise
  end
end
```

- gemを使っていれば`StandardError`に自動で属性を追加してくれているので、↑ のようにするだけでOK
  - [Allow rollbar_context to be added to StandardError  rollbar/rollbar-gem](https://github.com/rollbar/rollbar-gem/issues/917)

- person（People Tracking）
  - エラーの報告に「誰の操作中に起きたか」を付ける機能。アプリが報告に `person` を入れて送ると、Rollbar が人ごとに集計する
  - 必須なのは `id` だけで、`username` と `email` は任意
  - 人の区別は `id` で行うので、名前やメールアドレスを送らなくても、影響を受けた人数や、ある人が遭ったエラーの履歴は見られる
  - [Person Tracking](https://docs.rollbar.com/docs/person-tracking)
- telemetry
  - ブラウザ用のライブラリ（rollbar.js）が自動で集める、エラー直前の操作の記録。画面遷移、クリック、入力、通信が時系列で並び、エラーの報告に付けて送られる
  - 入力欄の値も記録されるので、個人情報が入りうる。`scrubTelemetryInputs: true` にすると、入力欄の値だけをすべて伏せ、操作の流れは残せる
- `scrub_fields`
  - 値を伏せて送る項目名のリスト。Ruby の gem の設定
  - gem が自動で付けるリクエスト情報には、Rails の `filter_parameters` も効く
  - どちらも名前を挙げた項目しか伏せない。リストにない項目や、エラーメッセージに入った値はそのまま送られる
