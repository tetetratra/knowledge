---
tags: "Ruby on Rails, Ruby on Rails Tips, Rails"
---

# Ruby on Rails アップグレード

- Ruby on Rails
- Ruby on Rails tips
  - [Rails アップグレードガイド - Railsガイド](https://railsguides.jp/upgrading_ruby_on_rails.html#%E4%B8%80%E8%88%AC%E7%9A%84%E3%81%AA%E3%82%A2%E3%83%89%E3%83%90%E3%82%A4%E3%82%B9)
  - [Rails アプリケーションを設定する - Railsガイド](https://railsguides.jp/configuring.html#%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%83%99%E3%83%BC%E3%82%B9%E3%81%AE%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E7%9B%A3%E8%A6%96)
    - 3.18 load_defaultsの結果
  - [ANDPAD Rails 6.0へのアップグレード - ANDPAD Tech Blog](https://tech.andpad.co.jp/entry/2021/02/25/170000)
  - [Rails 6.0.3.7 -> 6.1.4 へのアップグレード - Reona's Blog](https://reona.dev/posts/20210702)
  - [継続的Railsアップグレード / Continuous Rails Upgrade - Speaker Deck](https://speakerdeck.com/sinsoku/continuous-rails-upgrade?slide=32)
  - [社内版 Rails アップグレードガイドを公開します - Timee Product Team Blog](https://tech.timee.co.jp/entry/2023/12/25/000000)
  - [Claude Code SkillsでRailsアップグレードを仕組み化した話 - freee Developers Hub](https://developers.freee.co.jp/entry/rails-upgrade-by-claude-skills)
- 既定値を切り替える仕組み（出典：上の Rails アップグレードガイドと「Rails アプリケーションを設定する」）
  - `config.load_defaults`
    - 引数に渡したバージョンまでに変わった既定値を、古い順にすべて適用する設定
    - Rails 本体のバージョンとは別に決める。古い値のまま Rails 本体だけを上げることもでき、その場合は上げていない分の新しい既定値が1つも有効にならない
    - 適用する既定値の一覧は、起動している Rails 本体が持っている。そのため引数が同じでも、Rails 本体を上げると設定される値が変わることがある
      - 例：`load_defaults 7.1` が `ActiveSupport.to_time_preserves_timezone` に設定する値は、Rails 7.2 では `true`、Rails 8.0 では `:offset` である（挙動は同じで、8.0 で値の名前が変わった）
      - 出典：rails/rails の `railties/lib/rails/application/configuration.rb`（各バージョンのタグ）
  - `bin/rails app:update`
    - 新しい Rails が生成する設定ファイルと今のファイルを1つずつ比べ、上書きするかを対話式に聞くコマンド
    - あわせて `config/initializers/new_framework_defaults_X_Y.rb` を作る
  - `new_framework_defaults_X_Y.rb`
    - バージョン X.Y で変わる既定値が、コメントアウトされた状態で並ぶファイル
    - `load_defaults` を上げる前に、新しい既定値を1つずつ有効にして試すために使う。全行がコメントのままなら挙動に影響しない
    - initializer は `config/application.rb` の `load_defaults` より後に読み込まれるため、このファイルに書いた値が `load_defaults` の値を上書きする
    - すべての項目を有効にできたら、`load_defaults` を X.Y に上げてこのファイルを消す。それまでの一時的なファイルである
    - 生成直後は、すべての行が「新しい既定値」をコメントアウトした形になっている。コメントアウトされていない行は1つもない
    - ガイドが説明している使い方は、コメントを外して新しい既定値を有効にすることだけである。値を旧来の値に書き換えて残す使い方や、`load_defaults` を上げたあとも残す使い方は説明されていない
      - 中身は普通の initializer なので、値を書き換えても効く。`load_defaults` を上げたあとにこの形で残っていると、「旧来の値に戻す上書き」として働き、コメントを外すと新しい値になるという読み方が通じなくなる
      - 一部の既定値だけを旧来の値に保つ設定は、`config/application.rb` の `load_defaults` の後ろに書ける
