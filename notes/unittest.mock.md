---
tags: "unittest.mock, python, テスト, mock, モック"
---

# unittest.mock

Python の標準ライブラリにある、テストで本物の代わりに使う偽物のオブジェクトを作るモジュール。

- `patch`
  - 文字列で指定した名前のものを、`with` の中だけ偽物（`MagicMock`）に差し替える
  - `with` を抜けると元に戻る。テストが失敗して例外で抜けても戻るので、ほかのテストには影響しない
  - 偽物は、呼ばれても本物の処理をせず、受け取った引数と呼ばれた回数を記録する。`as` で受け取り、`assert_called_once_with(...)` や `assert_not_called()` で呼ばれ方を確かめる
  - 指定するのは、テスト対象のコードがその名前を探しに行く場所。下の例では、`mailer` モジュールが `smtplib.SMTP` と書いて呼ぶので、`mailer.smtplib.SMTP` と指定する
  - [unittest.mock.patch](https://docs.python.org/ja/3/library/unittest.mock.html#patch)

```python
from unittest.mock import patch

import mailer  # 中で import smtplib して、smtplib.SMTP(...) を呼ぶ


def test_send():
    with patch("mailer.smtplib.SMTP") as smtp_mock:
        mailer.send("hello")
    smtp_mock.assert_called_once()
```
