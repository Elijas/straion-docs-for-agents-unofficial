---
title: "Run Straion in CI"
source: https://straion.com/docs/guides/run-in-ci
description: "Set up your CI pipeline to check rule changes in pull requests and sync the rules branch to Straion after each merge."
section: "Guides"
order: 18
prev: read-the-audit-report.md
next: ../agent-integrations/claude-code-rules.md
---

# Run Straion in CI

Set up your CI pipeline to check rule changes in pull requests and sync the rules branch to Straion after each merge.

You need two jobs. The first runs `straion source repo sync --dry-run` on each pull request and stops broken rule files. The second runs `straion source repo sync` after each merge, so your agents get the new rules.

## Prerequisites

- A connected repository with a `straion/rules/v1` branch. See [Connect a rule source](connect-a-rule-source.md).
- The organization admin role in Straion, to create an organization access token.
- Permission to add secrets to the CI system of the repository.
- Node.js 22 or later on the CI runner. The examples use Node.js 24.

## 1. Create an organization access token

Use an organization access token for CI. It belongs to your organization, so the pipeline keeps working when a person leaves.

1. In the Straion app, open [**Organization Access Tokens**](https://straion.app/organization/tokens).
2. Select **Create New Token**.
3. Enter a name that says where the token is used, such as `github-actions-rules-sync`, and choose an expiration.
4. Create the token and copy it. The app shows it only once.

## 2. Store the token as a secret

Save the token as a CI secret with the name `STRAION_API_KEY`. In GitHub, go to the repository’s **Settings**, then **Secrets and variables**, then **Actions**. In GitLab, go to **Settings**, then **CI/CD**, then **Variables**, and mask the variable.

The Straion CLI reads these environment variables, so no login step is needed:

| Variable | Required | Value |
| --- | --- | --- |
| `STRAION_API_KEY` | Yes | The access token. |
| `STRAION_ORG_ID` | Only for a personal access token | The ID or the subdomain of the organization. |

An organization access token always acts on its own organization. If you set `STRAION_ORG_ID` too, the CLI ignores it and prints a warning.

A personal access token works in every organization you belong to. Set `STRAION_ORG_ID` with it, or the CLI uses the default organization of the token.

## 3. Add the pipeline

Add the files on the `straion/rules/v1` branch, not on your main branch. The rules branch has its own files, so workflows on your main branch don’t run for it.

### GitHub Actions

Create `.github/workflows/straion-rules-validate.yml` to check each pull request:

```yaml
name: Validate rules

on:
  pull_request:
    branches:
      - straion/rules/v1

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: 24
      - run: npm install -g @straion/cli
      - name: Validate rules
        run: straion source repo sync --dry-run
        env:
          STRAION_API_KEY: ${{ secrets.STRAION_API_KEY }}
```

Create `.github/workflows/straion-rules-sync.yml` to sync after each merge:

```yaml
name: Sync rules to Straion

on:
  push:
    branches:
      - straion/rules/v1

permissions:
  contents: read

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: 24
      - run: npm install -g @straion/cli
      - name: Sync rules to Straion
        run: straion source repo sync
        env:
          STRAION_API_KEY: ${{ secrets.STRAION_API_KEY }}
```

### GitLab CI

Create `.gitlab-ci.yml` on the rules branch:

```yaml
straion-rules-validate:
  image: node:24
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event" && $CI_MERGE_REQUEST_TARGET_BRANCH_NAME == "straion/rules/v1"
  script:
    - npm install -g @straion/cli
    - straion source repo sync --dry-run

straion-rules-sync:
  image: node:24
  rules:
    - if: $CI_COMMIT_BRANCH == "straion/rules/v1"
  script:
    - npm install -g @straion/cli
    - straion source repo sync
```

### Other CI systems

Run these commands in a clone of the repository, with `STRAION_API_KEY` set:

| When | Command |
| --- | --- |
| On a pull request against `straion/rules/v1` | `straion source repo sync --dry-run` |
| After a push to `straion/rules/v1` | `straion source repo sync` |

Both commands exit with a non-zero code when a file is invalid. They need Node.js, git and a remote named `origin`. For a remote with another name, add `--remote <name>`.

## 4. Require the check

In the branch protection of `straion/rules/v1`, mark the validate job as a required check. Then nobody can merge a broken rule file.

## Rotate the token

On **Organization Access Tokens**, select **rotate** next to the token. The old token stops working immediately, and the new one is valid for 30 days. Update the CI secret right away.

For a longer lifetime, create a new token with the expiration you want, update the secret, and then delete the old token.

## Verify

1. Open a pull request against `straion/rules/v1` that breaks a rule on purpose. For example, remove the `MUST` from a statement. The validate job fails and names the file.
2. Fix the rule. The job passes, and its log contains `✓ Valid`.
3. Merge the pull request. The log of the sync job contains `✓ Synced` and the number of changed collections.
4. Open the **Rules** page in the Straion app. The collection shows the new rule.

## Troubleshooting

- **`No credentials for the straion cli found`.** The job has no `STRAION_API_KEY`. GitHub doesn’t pass secrets to workflows for pull requests from forks. In GitLab, a protected variable reaches only protected branches, so merge request jobs don’t get it.
- **`STRAION_ORG_ID` did not match any of your organizations.** The personal access token has no access to that organization. The message lists the ones you can use.
- **The workflow doesn’t run.** The file is on your main branch. Move it to `straion/rules/v1`.
- **The sync is rejected because the commit is older.** Someone re-ran the job of an earlier commit. Straion already has a newer version, so you don’t need to do anything.
- **`No rule collections found`.** The `rules/` folder is empty, or no folder in it has a `README.md` with a Straion `$schema`. See [Rule file format](../reference/rule-file-format.md).
- **The sync worked, but agents don’t get the rules in another repository.** Rules apply only to their own repository by default. See [Apply rules to other repositories](apply-rules-to-other-repositories.md).
