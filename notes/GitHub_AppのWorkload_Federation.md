---
tags: "GitHub App, GitHub Actions, OIDC"
---

# GitHub App の Workload Federation

## Actions はどうやって、秘密鍵なしで GitHub App として動く？

`infra` のワークフローが GitHub App として `frontend` に PR を作るには、GitHub から操作用のトークンを発行してもらう。
従来は、その前にワークフローが App の秘密鍵を使って認証していた。鍵を Actions の Secrets に置く運用なら、鍵の保管と入れ替えが必要になる。

Workload Federation では、秘密鍵の代わりに、GitHub Actions が発行する「どのワークフローが動いたか」の証明（OIDC トークン）を提示する。
GitHub は、たとえば「`infra` の指定ワークフローが `main` への push で動いた」という App の信頼条件に合うかを確かめる。

条件に合えば、GitHub は PR を作るための短命なトークン（インストールアクセストークン）を発行する。
変わるのはトークンを受け取るための証明だけで、どのリポジトリを操作できるかは、App のインストールで許可された範囲のまま。

[GitHub の公式発表](https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)
