## AWS credentials for GitHub Actions

Run the one-time [OIDC bootstrap](oidc.tf) with local AWS credentials from a dedicated Terraform directory. Keep its state separate from the workload that the apply and destroy workflows manage. The bootstrap expects the `token.actions.githubusercontent.com` IAM provider with the `sts.amazonaws.com` audience.

After the bootstrap has created the role, run this from the bootstrap directory to save its ARN in the GitHub Actions repository secret the workflows use.

```bash
terraform output -raw role_arn | gh secret set AWS_ROLE_ARN --repo rossislike/github-actions-w-slack
```

If the credential step shows `aws-region` and `audience` but omits `role-to-assume`, check **Settings → Secrets and variables → Actions → Repository secrets** for `AWS_ROLE_ARN`.

`github_subject` is the `sub` claim in the GitHub Actions OIDC token. AWS checks it for an exact match before letting the workflow assume the role.

For the `main` branch and the immutable format shown in your homework, replace `OWNER/REPO` with the path from your GitHub repository URL and run this with the GitHub CLI:

```bash
gh api 'repos/OWNER/REPO' \
  --jq '"repo:\(.owner.login)@\(.owner.id)/\(.name)@\(.id):ref:refs/heads/main"'
```
