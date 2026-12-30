In [oidc.tf](/Users/stratus/dev/cloud/BalericaAI/SEIR-Foundations-hw/module1/github-actions-hw/oidc.tf:29), `github_subject` is the `sub` claim in the GitHub Actions OIDC token. AWS checks it for an exact match before letting the workflow assume the role.

For the `main` branch and the immutable format shown in your homework, replace `OWNER/REPO` with the path from your GitHub repository URL and run this with the GitHub CLI:

```bash
gh api 'repos/OWNER/REPO' \
  --jq '"repo:\(.owner.login)@\(.owner.id)/\(.name)@\(.id):ref:refs/heads/main"'
```
