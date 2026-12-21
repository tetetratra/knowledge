---
tags: "attrs, python, 型ヒント"
---

# attrs

Python のクラスに、フィールドの宣言から `__init__` などの定型のメソッドを自動で作るライブラリ。

- `__attrs_post_init__`
  - 自動で作られた `__init__` が、すべてのフィールドに値を入れ終えたあとに呼ぶメソッド
  - インスタンスをどの入口から作っても必ず通るので、複数のフィールドにまたがる値の確かめを書く場所になる
  - 呼ばれる時点で値はもう入っているので、別の形の入力（dict など）をフィールドに読み替える処理は書けない
- 別の形の入力からインスタンスを作りたいときは、`__init__` を書き換えずに、classmethod で入口を足す
  - 標準ライブラリの `datetime.fromisoformat()` や `dict.fromkeys()` と同じ書き方
  - `__init__` の引数を変えないので、フィールドを直接渡して作っている既存の箇所は動き続ける

```python
import attr

@attr.s
class Period:
    start = attr.ib()
    end = attr.ib()

    def __attrs_post_init__(self):
        if self.start > self.end:
            raise ValueError("start は end 以前にする")

    @classmethod
    def from_dict(cls, d):
        return cls(start=d["start"], end=d["end"])
```

- 型注釈と実行時の検証
  - `名前: 型` の注釈からフィールドを集める書き方（`auto_attribs=True` や `@define`）では、名前はフィールドとして使われるが、型は記録されるだけで、渡された値とは比べられない
    - `count: int` に文字列を渡しても、エラーにならずにインスタンスができる
  - 値を実行時に確かめるには、フィールドごとに validator を付ける（`attr.ib(validator=attr.validators.instance_of(int))`）
    - [Validators](https://www.attrs.org/en/stable/examples.html#validators)
  - 注釈の型から validator を自動で付けたいときは、フィールドの一覧を書き換える関数を `field_transformer` に渡す
    - [Automatic Field Transformation and Modification](https://www.attrs.org/en/stable/extending.html#automatic-field-transformation-and-modification)
  - pydantic の dataclass は、デコレータを付けるだけで注釈の型を実行時に確かめる
    - [Pydantic Dataclasses](https://docs.pydantic.dev/latest/concepts/dataclasses/)
