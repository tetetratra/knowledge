---
tags: "GitHub App, GitHub Actions, OIDC"
---

# GitHub App の Workload Federation

GitHub Actions のワークフローが、App の秘密鍵を持たずに GitHub App として認証する仕組み。

`infra` のワークフローが App として `frontend` に PR を作るには、操作用のトークンが要る。そのトークンを受け取る前に、ワークフローは GitHub に「この App として認証してよい」と分かる証明を渡す。

- 秘密鍵を使う方式では、App の秘密鍵で署名したトークンを提示する。ワークフロー内で署名するには、あらかじめ Secrets などを通じて鍵を渡しておく必要がある。
- Workload Federation では、GitHub Actions が「どのリポジトリの、どのワークフローが動いたか」を記した証明（OIDC トークン）を発行する。ワークフローがそれを提示し、GitHub が App 側の条件と照合する。たとえば、`infra` の指定したワークフローが `main` で動いた場合だけ認める。
- 認証が通ると GitHub が操作用の短命なトークン（インストールアクセストークン）を発行する。変わるのは取得前に渡す証明で、取得したトークンでできる操作は、引き続き App のインストールで許可された範囲に限られる。[GitHub の公式発表](https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)
