---
tags: "GitHub, GitHub Actions, GitHub Apps"
---

# GitHub App

GitHub App は、プログラムが個人のアカウントを使わずに、GitHub 上で操作するための身分。App 自体がコードを実行するわけではない。

たとえば、`infra` のワークフローから `frontend` に PR を作りたい。Actions が最初から用意する `GITHUB_TOKEN` は `infra` に対する権限しか持たないので、この操作には GitHub App を使える。

- App を登録する人が、App に求める操作を決める。この例では、プルリクエストの書き込み権限。
- 組織に App をインストールする人が、どのリポジトリでその操作を許すかを決める。この例では `frontend`。App を登録しただけでは `frontend` にアクセスできない。
- ワークフローは、そのインストール用の短時間だけ使えるトークン（インストールアクセストークン）を GitHub に渡し、`frontend` に App として PR を作る。
