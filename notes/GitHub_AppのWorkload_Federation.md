---
tags: "GitHub App, GitHub Actions, OIDC"
---

# GitHub App の Workload Federation

- Workload Federation では、App の秘密鍵の代わりに何を提示する？
  - ワークフローは、GitHub Actions が発行した実行元の証明（OIDC トークン）を提示する。
    - GitHub はどうやって、信頼してよい実行かを判断する？
      - 証明が示すリポジトリやワークフローを、App の信頼条件と照らし合わせる。
        - 条件を満たすと何を受け取れる？
          - App のインストールとして操作するための短命なトークン（インストールアクセストークン）。
- 秘密鍵を使う場合と比べて、操作できる範囲は変わる？
  - どちらも、インストールで許可された範囲に限られる。

[GitHub の公式発表](https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)
