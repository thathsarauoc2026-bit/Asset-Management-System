# GitHub Automation Setup Guide

This bundle adds CI validation, MkDocs publishing, security checks, Dependabot, releases and an approval-gated SSH deployment workflow.

## 1. Copy files into the repository

Merge the files and directories in this bundle into the root of your existing repository. Do not overwrite existing project files without reviewing them first.

## 2. Configure GitHub Pages

In GitHub:

1. Open **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a GitHub Actions workflow**.
3. Ensure the default branch is `main`.
4. Push the `mkdocs.yml`, `docs/` and workflow files.
5. Check **Actions → Publish Documentation**.

The expected site URL is:
`https://thathsarauoc2026-bit.github.io/Asset-Management-System/`

## 3. Configure security

- Enable Secret scanning and Push protection if available for the repository plan.
- Enable Dependabot alerts.
- Review the repository Actions permissions.
- Keep workflow permissions read-only by default; individual jobs request only what they need.

The Gitleaks workflow scans repository history on pushes and pull requests. If it detects a secret, revoke/rotate the exposed credential; deleting the file alone is not sufficient.

## 4. Configure production approval

1. Open **Settings → Environments**.
2. Create an environment named `production`.
3. Add required reviewers and prevent self-review where supported.
4. Add the six environment secrets listed in `docs/operations-and-deployment.md`.
5. Verify the backup script on the server and test a restore.
6. Run the workflow manually from **Actions → Production Deployment (Approval Required)**.

The workflow will wait for the environment reviewer before accessing production secrets and running deployment steps. The dispatch input must also be confirmed.

## 5. Create a release

After reviewing the changes, create and push a version tag, for example:

```bash
git tag -a v1.0.0 -m "Initial documented automation release"
git push origin v1.0.0
```

The release workflow creates GitHub release notes from merged pull requests and commits.

## 6. Recommended branch protection

Under **Settings → Branches** (or Rulesets), protect `main`:

- Require pull requests before merging.
- Require the CI checks to pass.
- Require at least one approval if collaborators are involved.
- Block force pushes and deletion.
- Require conversation resolution.

Select the actual check names produced by the first successful workflow run.

## 7. Before production use

The deployment workflow is a controlled Compose update mechanism, not a complete disaster-recovery system. Do not enable it until the backup script, restore test, SSH host key, dedicated account, Compose project and rollback procedure have been verified.
