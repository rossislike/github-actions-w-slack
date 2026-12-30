## AWS credentials for GitHub Actions

The apply and destroy workflows manage the VPC in the repository root. They share the state at `s3://rumo-state-bucket/wk11/vpc.tfstate` and use S3 state locking.

Run the one-time [OIDC bootstrap](.oidc-bootstrap/oidc.tf) from `.oidc-bootstrap/` with local AWS credentials. It uses its own local state and expects the `token.actions.githubusercontent.com` IAM provider with the `sts.amazonaws.com` audience.

After the bootstrap has created the role, run this from the repository root to save its ARN in the GitHub Actions repository secret the workflows use.

```bash
terraform -chdir=.oidc-bootstrap output -raw role_arn | gh secret set AWS_ROLE_ARN --repo rossislike/github-actions-w-slack
```

If the credential step shows `aws-region` and `audience` but omits `role-to-assume`, check **Settings → Secrets and variables → Actions → Repository secrets** for `AWS_ROLE_ARN`.

`github_subject` is the `sub` claim in the GitHub Actions OIDC token. AWS checks it for an exact match before letting the workflow assume the role.

For the `main` branch and the immutable format shown in your homework, replace `OWNER/REPO` with the path from your GitHub repository URL and run this with the GitHub CLI:

```bash
gh api 'repos/OWNER/REPO' \
  --jq '"repo:\(.owner.login)@\(.owner.id)/\(.name)@\(.id):ref:refs/heads/main"'
```
