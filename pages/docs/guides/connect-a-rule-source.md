---
title: "Connect a rule source"
source: https://straion.com/docs/guides/connect-a-rule-source
description: "Store your rules as code in your own git repository and keep them in sync with Straion."
section: "Guides"
order: 11
prev: organize-collections.md
next: apply-rules-to-other-repositories.md
---

# Connect a rule source

Store your rules as code in your own git repository and keep them in sync with Straion.

You review them through your normal git workflow (pull requests, code review, branch protection). Straion keeps a read-only copy in sync, so your agents always match against the current rules.

A connected repository is the only place where rules live, so every rule is versioned and reviewed like code. See [Rule sources](../concepts/rule-sources.md).

## How it works

- Your rules are plain Markdown files on a dedicated branch in your repository. Your git history is the source of truth.
- You edit them through normal pull requests. Your existing branch protection and [CODEOWNERS](https://docs.github.com/articles/about-code-owners) govern who can change what.
- A sync step, run in your CI/CD pipeline or locally, sends the current rules to Straion, where they become available to your agents for matching and validation.

Straion never needs write access to your repository. The sync runs inside your own environment and only sends your rules.

## Prerequisites

- The Straion CLI installed. See [Getting Started](../get-started/quickstart.md).
- An access token. We recommend using an *Organization Access Token* to use in CI. Creating an Organization Access Token requires certain permissions. [Organization Token](https://straion.app/organization/tokens).
- git 2.42 or newer, and a configured git identity (`user.name` and `user.email`) on the machine where you run `straion source repo connect`.

## Step 1: Connect the repository

From inside a checkout of the repository you want to connect, run:

```bash
straion source repo connect
```

This creates a dedicated `straion/rules/v1` branch in your repository, writes your rules to it as Markdown files, pushes the branch, registers the repository as a synced rule source, and runs the first sync.

### Starting from an empty repository

If Straion doesn’t hold any rules for the repository yet, `connect` creates an empty rules branch for you to add rules to. To include a small example collection so you can see the expected layout, pass `--sample`:

```bash
straion source repo connect --sample
```

## Where your rules live

Your rules live on the `straion/rules/v1` branch, under a top-level `rules/` directory. Each collection is a folder with a `README.md` header and one Markdown file per rule:

```text
rules/
  cpp-naming-conventions/
    README.md                        ← collection: name + description
    upper-case-constant-names.md     ← one rule
    lower-case-function-names.md
  cpp-build-and-tooling/
    README.md
    treat-compiler-warnings-errors.md
```

You can organize collections in plain folders by team or domain, for example `rules/security/payments/`, nested as deep as you like. A collection keeps its rules directly inside it.

See [Rule file format](../reference/rule-file-format.md) for the full anatomy of a collection frontmatter header and a rule file, how to group collections in folders, and the handful of things to get right when editing them by hand.

## Step 2: Author rules through git

Because your rules are files on a branch, you change them the same way you change code:

1. Branch off `straion/rules/v1`.
2. Add, edit, or remove rule files.
3. Open a pull request and get it reviewed.
4. Merge.

Check your changes before you open a pull request:

```bash
straion source repo validate
```

It checks every rule and collection in your checkout, uncommitted edits included, and uploads nothing. It exits with a non-zero code if a file is invalid.

Two commands check rules without uploading them:

| Command | Use it | What it checks |
| --- | --- | --- |
| `straion source repo validate` | On your computer, before you push. | The files in your checkout, on any branch. |
| `straion source repo sync --dry-run` | In CI, on each pull request. | The `straion/rules/v1` branch, the same one that a sync uploads. |

## Step 3: Sync on every change

Add two jobs to your CI pipeline on the `straion/rules/v1` branch:

- On each pull request, `straion source repo sync --dry-run` checks the changed rules before they merge.
- After each merge, `straion source repo sync` sends the rules to Straion, so your agents get them.

[Run Straion in CI](run-in-ci.md) has complete pipelines for GitHub Actions and GitLab CI, and explains the access token they need.

## Governance

Because your rules live in your repository, you govern them with the tools you already use:

- **Require review** on the `straion/rules/v1` branch with branch protection.
- **Assign ownership** of rule folders with `CODEOWNERS`, so the right people approve changes to each collection. Group a team’s collections under one folder, such as `rules/security/`, and one `CODEOWNERS` line covers all of them.
- **Audit history** through your normal git log. Every rule change is a reviewed commit.

Straion does not run a separate approval process. Whatever your repository accepts is what gets synced.

## Verify

1. Check the rules branch:

   ```bash
   straion source repo validate
   ```

   The output contains `✓ Valid` and counts your collections and rules.
2. Open the **Rules** page in the Straion app. Your collections are in the list, and the page of each one says that its rules are managed in git.

## Troubleshooting

- **The first sync reports an error.** Your repository is still connected. Fix the files that the error names and run `straion source repo sync` again.
- **`connect` can’t find a git user or email.** Set `user.name` and `user.email` in git, then run the command again.
- **A merged change isn’t in Straion.** The sync didn’t run. See [Run Straion in CI](run-in-ci.md#troubleshooting).

## Good to know

- **Re-running a sync is safe.** Syncing the same commit again does nothing. There’s no harm in running the sync again, or on a schedule, as a safety net that keeps the branch and Straion in step.
- **A sync makes Straion match the branch.** Rules and collections that you delete from the branch are also deleted from Straion. If the branch has no collections at all, the sync fails and deletes nothing. Require a review on the branch, so nobody deletes rules by accident.

## Command reference

| Command | What it does |
| --- | --- |
| `straion source repo connect` | One-time setup: create and push the rules branch, move existing rules into it, register the source, run the first sync. |
| `straion source repo connect --sample` | Same, but seed an empty repository with an example collection. |
| `straion source repo sync` | Read the rules branch and upload the current rules to Straion. Run this in CI. |
| `straion source repo sync --dry-run` | Check the rules branch without uploading. Run this in CI on pull requests. |
| `straion source repo validate` | Check the rules in your checkout without uploading. Use it before you open a pull request. |

All commands accept `--remote <name>` if you push to a remote other than `origin`.
