---
tags: "GitHub App, GitHub Actions, OIDC"
---

# GitHub App の Workload Federation

GitHub Actions のワークフローが、App の秘密鍵を持たずに GitHub App として認証する仕組み。

## App として認証する二つの方法

`infra` のワークフローが App として `frontend` に PR を作るには、操作用のインストールアクセストークンが要る。そのトークンを受け取る前に、ワークフローは GitHub に「この App として認証してよい」と分かる証明を渡す。

- 秘密鍵
  - ワークフローは App の秘密鍵で署名したトークンを GitHub に提示する。
    - ワークフロー内で署名する方式では、あらかじめ Secrets などを通じて鍵を渡す。
- OIDC
  - GitHub Actions は、どのリポジトリのどのワークフローが動いたかを示す OIDC トークンを発行する。
  - ワークフローは OIDC トークンを GitHub に提示する。
  - GitHub は、トークンに記された実行情報が App に設定された信頼条件を満たすか確かめる。
    - たとえば `infra` の指定したワークフローが `main` で動いたことを条件にできる。

## 認証後に使える権限

どちらの方式でも、ワークフローは認証が通ったあとでインストールアクセストークンを取得する。トークンでできる操作は、App のインストールで許可された範囲に限られる。

[GitHub の公式発表](https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)
