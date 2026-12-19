---
tags: "GitHub App, GitHub Actions, OIDC"
---

# GitHub App の Workload Federation

GitHub Actions のワークフローが、App の秘密鍵を持たずに GitHub App として認証する仕組み。

- App として認証するには、App の秘密鍵で署名した JWT を提示する方式がある。Workload Federation では、代わりに GitHub Actions がワークフローの実行時に発行する OIDC トークンを使う。
- GitHub は、トークンに入っているリポジトリ、ワークフローファイル、ブランチなどの情報を、App に設定された信頼条件と照合する。条件に合う実行は、短命なインストールアクセストークンを取得できる。
- 変わるのは、トークンを取得するために提示するもの。取得後にどこで何ができるかは、従来どおりインストールで許可された範囲に限られる。[GitHub の公式発表](https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)
