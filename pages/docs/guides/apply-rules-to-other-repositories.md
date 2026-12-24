---
title: "Apply rules to other repositories"
source: https://straion.com/docs/guides/apply-rules-to-other-repositories
description: "Keep shared rules in one central source and use bindings to choose which repositories they apply to."
section: "Guides"
order: 12
prev: connect-a-rule-source.md
next: build-with-rules.md
---

# Apply rules to other repositories

Keep shared rules in one central source and use bindings to choose which repositories they apply to.

A central source is a [connected repository](../concepts/rule-sources.md) that is marked as central. A [binding](../concepts/bindings.md) is a small YAML file that says: these collections apply to these repositories. You set up the central source once. After that, each change is one pull request.

## Prerequisites

- A connected repository for your shared rules. Use a separate repository, not one with product code, because agents get no rules inside a central source. See [Connect a rule source](connect-a-rule-source.md).
- The organization admin role in Straion, to mark the repository as central.
- The Straion CLI, installed and logged in with your own account. An organization access token can’t mark a repository as central.
- A CI job that syncs the rules branch. See [Run Straion in CI](run-in-ci.md).

## 1. Mark the repository as central

Run this command in a clone of the repository:

```bash
straion source repo connect --central
```

The command adds no files. You add them in the next steps.

## 2. Protect the rules branch

A binding changes which rules agents follow, so review it like code. Require a review for `straion/rules/v1`, and don’t push to it directly.

To choose who approves, add a `.github/CODEOWNERS` file on the rules branch:

```text
/bindings/ @acme/platform
/rules/ @acme/platform
/rules/payments-safety/ @acme/payments
```

The last matching line wins. Here the payments team approves changes to the `payments-safety` collection, and the platform team approves everything else.

On GitHub, this blocks a merge only when the branch protection has **Require review from Code Owners** turned on. GitLab and Bitbucket have their own code owners feature.

## 3. Find the repository keys

A binding names each repository by its key: the URL without the scheme, the user and `.git`. Run this command in a repository to see its URL:

```bash
git remote get-url origin
```

Both `https://github.com/acme/billing.git` and `git@github.com:acme/billing.git` give the key `github.com/acme/billing`. See [Repository keys](../reference/binding-file-format.md#repository-keys) for other hosts.

## 4. Add a binding

1. Create a work branch. Start from the rules branch, not from `main`. The two share no history.

   ```bash
   git fetch origin straion/rules/v1
   git checkout -b bind-payments-safety --no-track origin/straion/rules/v1
   ```
2. Save the binding as `bindings/payments-safety.yaml`:

   ```yaml
   $schema: https://straion.com/schemas/rule-binding/v1.json
   description: Payments safety rules for the services that move money.
   collections:
     - payments-safety
   repos:
     - github.com/acme/billing
     - github.com/acme/ledger
   submodules: exclude
   ```

   `collections` lists folder paths under `rules/`, for example `security/payments`. It doesn’t take the display name.
3. Check the files:

   ```bash
   straion source repo validate
   ```
4. Commit, push, and open a pull request against `straion/rules/v1`. Give the reason for the binding in the description.

The binding applies after the pull request is merged and your CI has synced the rules branch.

## Examples

Each example is one file in `bindings/`. For every field, see [Binding file format](../reference/binding-file-format.md).

### Apply collections to every repository

Set `repos` to `all`:

```yaml
$schema: https://straion.com/schemas/rule-binding/v1.json
description: Baseline rules that every repository in the organization must obey.
collections:
  - secure-coding
  - logging
repos: all
submodules: exclude
```

**Result:** your agents follow `secure-coding` and `logging` in every repository.

### Include submodules

Set `submodules` to `include`:

```yaml
$schema: https://straion.com/schemas/rule-binding/v1.json
description: Embedded C rules for the firmware and all the libraries it vendors.
collections:
  - embedded-c
repos:
  - github.com/acme/firmware
submodules: include
```

**Result:** your agents follow `embedded-c` in `firmware` and in every submodule of `firmware`, at any depth.

### Roll out a new collection step by step

Start with one pilot repository:

```yaml
$schema: https://straion.com/schemas/rule-binding/v1.json
description: New API design rules, tried first on the billing service.
collections:
  - api-design
repos:
  - github.com/acme/billing
submodules: exclude
```

Add the collection and its binding in the same pull request, so the collection never applies everywhere by accident. When the pilot goes well, add more repositories to `repos`. When the rules are ready for everyone, change `repos` to `all`.

**Result:** the rules reach more repositories only when a reviewer approves it.

### Combine an organization baseline with team rules

The platform team binds a baseline to `all`. Each team has its own central source, for example `acme/payments-rules`, and binds its collections to its own repositories:

```yaml
$schema: https://straion.com/schemas/rule-binding/v1.json
description: Payments team rules for the payments services.
collections:
  - payments-logging
repos:
  - github.com/acme/billing
  - github.com/acme/ledger
submodules: exclude
```

**Result:** in `billing`, your agents follow the payments rules and the baseline. Each team changes its own rules without waiting for the platform team.

## Change a binding later

Every change is a pull request against `straion/rules/v1`:

- **Add a repository.** Add its key to `repos` in each binding that it needs.
- **Stop applying a collection to a repository.** Remove the repository from `repos`.
- **Stop applying a collection anywhere.** Delete the collection folder too. If you delete only the binding, the collection applies to every repository.

## Verify

Run a rule match in one of the bound repositories. Describe a task that the collection covers:

```bash
straion find-rules --title "Add a refund endpoint" --body "Refund a payment in full. Retries must not refund twice." --files "src/refunds.ts"
```

The `Rules for:` lines show the repository key that Straion used. The matched rules below include rules from the collection.

Run the same command in a repository that isn’t bound. The collection is not in the list.

## Troubleshooting

- **`validate` says that the source is not central.** An organization admin has to run `straion source repo connect --central`.
- **A collection applies to repositories that no binding lists.** No binding lists the collection, so it applies everywhere. Add a binding for it.
- **A collection doesn’t apply.** Compare the key in the `Rules for:` line with the key in `repos`. In a fork, `origin` is usually your fork, which has its own key.
- **The binding is merged, but nothing changed.** The sync didn’t run or failed. Look at the last CI run on the rules branch. See [Run Straion in CI](run-in-ci.md#troubleshooting).
- **Rules don’t reach a submodule.** A submodule is its own repository. Set `submodules` to `include`, or list the submodule’s repository in `repos`.
