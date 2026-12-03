---
tags: "Ruby on Rails, ActiveRecord, コネクションプール, DB"
---

# Active Recordのコネクションプール

Active Record が DB への接続をためておき、スレッドに貸し出す仕組み（`ActiveRecord::ConnectionAdapters::ConnectionPool`）。
接続の借り方は3つあり、誰がプールに返すかが違う。

- `checkout`
  - プールから接続を1本取り出す。取り出した接続は、返すまで他のスレッドから使えない
  - 返すのは呼んだ側で、`checkin(接続)` を自分で呼ぶ。Rails は自動では回収しない
  - 返し忘れるとプールの空きが1本減る。空きがなくなると、次に借りる処理は待たされ、時間切れで `ActiveRecord::ConnectionTimeoutError` になる
- `lease_connection`（Rails 7.2 で追加）
  - 接続を今のスレッドに貸し出す。同じスレッドで何度呼んでも同じ接続が返る
  - リクエストやジョブが終わると、Rails がまとめて回収してプールに戻す。それまでは、DB を使っていない間（外部 API の応答待ちなど）も接続を持ち続ける
- `with_connection`
  - ブロックに接続を渡し、ブロックが終わるとプールに戻す
  - そのスレッドがすでに `lease_connection` などで接続を持っている場合は、その接続を渡し、ブロックの終わりでは戻さない
- 借りる側と返す側で前提がずれると、接続が戻らなくなる
  - 例：接続を `checkout` で借りているのに、返す処理を「Rails が回収する」前提で省くと、誰も返さない
- 出典：[ActiveRecord::ConnectionAdapters::ConnectionPool - Rails API](https://api.rubyonrails.org/classes/ActiveRecord/ConnectionAdapters/ConnectionPool.html)
