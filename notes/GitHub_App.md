---
tags: "GitHub, GitHub Actions, GitHub Apps"
---

# GitHub App

## 別のリポジトリに PR を作るのに、なぜ GitHub App を使う？

`infra` の GitHub Actions から `frontend` に PR を作りたい。
Actions が自動で発行する [`GITHUB_TOKEN`](https://docs.github.com/en/actions/concepts/security/github_token) で操作できるのは `infra` だけ。
そこで、個人のアカウントに頼らず `frontend` を操作するために GitHub App を使う。

App を登録するときは「何をしてよいか」を設定する。この例では、PR の書き込み権限を指定する。
App を[インストール](https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party)するときは「どこでしてよいか」を指定する。ここでは `frontend` だけを選ぶ。

App 自体が処理を実行するわけではない。
実行するのは `infra` のワークフローで、GitHub が発行する短命なトークン（インストールアクセストークン）を使って、App の権限で PR を作る。
