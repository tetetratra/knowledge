---
tags: "Ruby on Rails, ActiveSupport, 署名, HMAC, Cookie"
---

# MessageVerifier

`ActiveSupport::MessageVerifier`は、メッセージに署名を付け、受け取ったときに書き換えられていないかを確かめるRailsの部品。

- `generate`は、サーバーだけが知る鍵でHMACを計算し、`Base64にした本体--署名（16進数）`の文字列を作る
- `verified`は署名を計算し直し、合わなければ`nil`を返す
  - 暗号化はしないので、本体はBase64を戻せば誰でも読める
- 有効期限（`expires_at`、`expires_in`）と用途（`purpose`）を付けると、本体は`{"_rails": {..., "exp": ..., "pur": ...}}`の形に包まれてから署名される
  - 読むときに期限が切れているか、用途が一致しなければ無効になる
- 署名付きCookie（`cookies.signed`）はこの部品で作られる
  - 既定では用途に`cookie.{Cookie名}`が入るので、あるCookieの値を別の名前のCookieに貼り替えても読めない
  - Cookieの値は、検証器に渡す前に`cookies_serializer`で文字列にされる。検証器自身はシリアライズをしない（`NullSerializer`）
  - 包み方を新しい形式に切り替える設定`use_message_serializer_for_metadata`は、検証器のシリアライザがJSONなどのときだけ効く。そのため、この設定を変えても署名付きCookieの形式は変わらない
