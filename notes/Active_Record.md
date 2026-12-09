---
tags: "Ruby on Rails, Ruby on Rails model, DB, データベース, ORM, SQL, ログ, activerecord-import, bulk_insert, find_each や in_batchesはクエリキャッシュが無効化されている, リードレプリカ, find_each, preload, N+1, distribute_reads, 複数データベース"
---

# Active Record

- ActiveRecordの更新系操作をするときは、モデルにhookがついていないかを注意する
- テスト中にSQLのログを見たいとき
  - `ActiveRecord::Base.logger = Logger.new(STDOUT)`
  - `less +F log/test.log` にも残っているからこっちを見たほうが楽かも
- `User`に`default_scope`がついていて(論理削除とか)、`belongs_to :user`なモデル`m`があったときの罠、
  - DB上では`m`は`user_id`を持っている
  - `m.user #=> nil` になってしまう罠がある
  - `m.update(...)`したときに、Userが無い旨のエラーが出てしまう
    - `m.update(..., user: user)`のようにわざわざ入れてあげれば抑制できる
    - `belongs_to :user, optional: true`のようにして、`presence`バリデーションで`user_id`をチェックする方法もある
    - `belongs_to :user, -> { User.unscoped }` のように、どのように紐付けるかを指定する方法もある
      - これが一番綺麗そう
- [週刊Railsウォッチ:（20220510前編）Active RecordにPromiseと非同期集計メソッドがマージ、climate_control gemほか｜TechRacho by BPS株式会社](https://techracho.bpsinc.jp/?p=117612)
  - >Rails API: `load_async` — `ActiveRecord::Relation`
  - `async_count`や`async_average`のようなメソッドが使える
- [Active Recordともっと仲良くなって自然に優しいコードを書くぞ - SmartHR Tech Blog](https://tech.smarthr.jp/entry/2021/11/11/151444)
- `in_batches`
  - 時前で`each_slice`せずに`find_each`のバッチ版の処理を書ける
  - [Railsでin_batches使うととても遅い｜zochang](https://note.zochang.com/n/nf77b9e37ef46) 遅いらしい？
  - [in_batches では order できない！？ - インゲージ開発者ブログ](https://blog.ingage.jp/entry/2023/03/30/093000) ソートを指定できないらしい
  - 実装
    - https://github.com/rails/rails/blob/v7.0.4.3/activerecord/lib/active_record/relation/batches.rb#L204
- `in_batches`で実行されるクエリについて
  - [週刊Railsウォッチ: Active Modelのパターンマッチングがいったん取り消し、Ruby技術者認定試験が10月3日から3.xに対応ほか（20220719）｜TechRacho by BPS株式会社](https://techracho.bpsinc.jp/?p=119870)
  - 2022年ごろまでは`IN`句にidを渡すやり方だった
    - クエリが長くなってしまう問題があった
  - 今はidの大なり小なりを使う方式に変わっている
```rb
User.in_batches(of: 3) do |relation|
  puts relation.to_sql; nil
end; nil
```

```sql
-- 初回ループ
SELECT "users".* FROM "users" WHERE "users"."id" < 4 ORDER BY "users"."id" ASC LIMIT 3

-- 2週目
SELECT "users".* FROM "users" WHERE "users"."id" >= 4 AND "users"."id" < 7 ORDER BY "users"."id" ASC LIMIT 3

SELECT "users".* FROM "users" WHERE "users"."id" >= 7 AND "users"."id" < 10 ORDER BY "users"."id" ASC LIMIT 3

SELECT "users".* FROM "users" WHERE "users"."id" >= 10 AND "users"."id" < 13 ORDER BY "users"."id" ASC LIMIT 3

SELECT "users".* FROM "users" WHERE "users"."id" >= 13 ORDER BY "users"."id" ASC LIMIT 3

```

- activerecord-import でupdateするには
  - `on_duplicate_key_update: キーの配列` という引数を渡す
- **時間経過で次々に増えていくレコードをin_batchやfind_eachしないように注意！**
  - 実行すると無限に終わらなくなってしまう
  - STGとかでは(リアルタイムに新規レコードの追加は起きなくて)気付けないから本当に注意
- `where(created_at: Date.today)`のように、date型をdatetime型に渡してはいけない！
  - 型変換により`where created_at = '2020/01/01 00:00'`になってしまい、**0分0秒のレコードのみが対象になってしまう**
- `first`や`last`の並び順の決まり方
  - `order`を付けずにリレーションへ`first`、`last`、`second`などを呼ぶと、Rails は主キーなど（`implicit_order_column`、`query_constraints`、`primary_key`）で並べ替えてから1件を取る
  - 主キーもないモデルでは並べ替えに使える列がなく、`ORDER BY`なしの SQL になる。どの行が返るかは DB 次第になる
  - `config.active_record.raise_on_missing_required_finder_order_columns`（Rails 8.1 の既定値は`true`）
    - 上の「並べ替えに使える列がない」場合に、`ActiveRecord::MissingRequiredOrderError`の例外にする設定。`false`だと非推奨の警告を出して従来どおり実行する
    - 主キーのあるモデルでは何も変わらない
    - `take`、`find`、`find_by`は並び順を使わないので対象外。読み込み済みのリレーションの`first`も、SQL を出さないので対象外
  - 出典：rails/rails の`activerecord/lib/active_record/relation/finder_methods.rb`（v8.1 系）
- ActiveRecordインスタンスのサイズは数KB
  - ActiveRecord自体のサイズは、基本的にどんなテーブルであっても224byte
    - `ObjectSpace.memsize_of(record) => 224`
  - ただ、カラムの量によって違うので、辿れるものまで辿って計測する必要がある
    - [カラム追加で増えるActiveRecordのメモリサイズ イメージできますか? - Speaker Deck](https://speakerdeck.com/asayamakk/karamuzhui-jia-dezeng-eruactiverecordnomemorisaizu-imezidekimasuka?slide=10)
    - [だいありー](https://www.atdot.net/~ko1/diary/201212.html#d8)
    - 上記サンプルコードで試すと、`bigint, integer, date` なカラムを持つレコード1件で、約2KBだった
      - 各レコードのインスタンスが共通して参照している分を除くと約1KB
- find_each や in_batchesはクエリキャッシュが無効化されているので注意
- リードレプリカを使ってかつキャッシュも無効化する場合は、「リードレプリカに接続 →  キャッシュ無効化」の順で行う必要がある
  - キャッシュ無効化はプライマリー・リードレプリカごとに設定されるものなので、逆順だとプライマリーのキャッシュが無効化されてしまう
**例.rb**

```
ApplicationRecord.connected_to(role: リードレプリカ) do # まずリードレプリカに接続
    User.uncached do # 次にキャッシュ無効化
      # ここに処理を書く
    end
  end

```

- リードレプリカへの振り分けは、Rails 6.0 以降は標準の複数データベース機能でできる
  - [Rails ガイド「Active Record で複数のデータベースを利用する」](https://guides.rubyonrails.org/active_record_multiple_databases.html)
  - 接続先の登録：`connects_to database: { writing: :primary, reading: :primary_replica }`
  - ブロック単位の切り替え：`ActiveRecord::Base.connected_to(role: :reading) { ... }`
    - レプリカに向いている間に書き込むとエラーになる
  - リクエスト単位の自動切り替え：`ActiveRecord::Middleware::DatabaseSelector`
    - GET と HEAD はレプリカ、それ以外は主 DB に振り分ける
    - 書き込みの直後（既定は2秒）は主 DB を読むので、書いたばかりのデータが見えない問題を防げる
  - gem の `distribute_reads`（`distribute_reads { ... }` のブロックでレプリカを読む）は、標準機能が入る前からある手段
    - `failover: true` で、レプリカにつながらないときに主 DB を読ませられる
    - [ankane/distribute_reads](https://github.com/ankane/distribute_reads)
- クエリがリードレプリカに接続されているか調べる方法 → クエリログに接続先を加えてあげる
  - [ruby on rails - Include the role of Active Record queries in logs - Stack Overflow](https://stackoverflow.com/questions/68539123/include-the-role-of-active-record-queries-in-logs)
```rb
# lib/extent_dblog.rb
ActiveRecord::ConnectionAdapters::AbstractAdapter.class_eval do
  alias_method(:origin_log, :log)
  def log(sql, name = 'SQL', binds = [], 
          type_casted_binds = [], statement_name = nil, &block)
    # prepend the current role before the log
    name = "[role: #{ActiveRecord::Base.current_role}] #{name}"
    origin_log(sql, name, binds, type_casted_binds, statement_name, &block)
  end
end


```

- (Railsでは)リクエストが終了するときに Rack middleware によってコネクションがpoolに戻されるので、たとえ一瞬で終わるクエリであってもリクエスト自体が長引くと、その間ずっとコネクションプールを占有してしまう
  - [trilogy を調査したら Active Record が抱える問題にまで辿り着いた - Money Forward Developers Blog](https://moneyforward-dev.jp/entry/2024/01/04/102733)
  - > 現状の Active Record は request 内で connection を獲得した場合、その request が終了するまで DB Connection を占有します。 これは
  - > with_connectionといった block を明示的に使わなくてもModel.findなどを呼び出せば自動的に connection を獲得してくれる
  - > Rack middleware によって connection が pool に戻されるので、ユーザーは connection 管理を意識する必要がない
  - > というメリットがある一方、DB Connection を占有する時間が長くなるというデメリットがあります。 つまり、query の所要時間が 1ms であっても、request の所要時間が 1s であれば、DB Connection は 1s 間占有されてしまいます。
- [ActiveRecordでの大量データとの付き合い方 / How to handle a lot of records with ActiveRecord - Speaker Deck](https://speakerdeck.com/yuji_developer/how-to-handle-a-lot-of-records-with-activerecord)
- find_eachとpreloadを組み合わせた場合でも、find_each内部で1000件ごとにpreloadしてくれるからN+1は起きない
  - find_eachというよりもpreloadの機能
  - preloadを付けると、そのクエリを取得するときに紐づいたテーブルのレコードも取得するようになるので、1000件取得時に一緒に取ってくれる
- モデルが持つ列の情報（列名・型）を読み込むタイミング
  - 既定では、プロセスの起動時ではなく、そのモデルを初めて使ったとき（属性に触れる、クエリを組み立てるなど）に、DB からテーブルの定義を読み込む
  - 読み込んだ列の情報はプロセスの中で使い回し、読み直さない
    - そのため、プロセスが列の情報を読み込んだ後にマイグレーションで列を足しても、そのプロセスはその列を知らないまま動く（その列の属性メソッドを呼ぶと NoMethodError になる）
    - 読み直させるには、`Model.reset_column_information` を呼ぶか、プロセスを再起動する
  - `config.eager_load = true` で起動時に読み込まれるのはクラスのコードだけで、それだけでは列の情報は読み込まれない
    - 例外として、本番などで、スキーマキャッシュ（`db/schema_cache.yml`）があり、`config.active_record.check_schema_cache_dump_version = false` のときは、起動時にそのファイルから列の情報を読んで属性メソッドを定義する
    - 起動時に DB へ問い合わせないのは、DB が不調でもアプリを起動できるようにするため
    - [rails/rails の activerecord/lib/active_record/railtie.rb（v7.2）の `active_record.define_attribute_methods`](https://github.com/rails/rails/blob/v7.2.2.2/activerecord/lib/active_record/railtie.rb#L145-L185)
