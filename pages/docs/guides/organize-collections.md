---
title: "Organize rules in collections"
source: https://straion.com/docs/guides/organize-collections
description: "Group your rules into collections by topic, so agents get the right rules and the right people review each change."
section: "Guides"
order: 10
prev: write-a-good-rule.md
next: connect-a-rule-source.md
---

# Organize rules in collections

Group your rules into collections by topic, so agents get the right rules and the right people review each change.

A [collection](../concepts/rules-and-collections.md) is a named group of related rules. Its name and description count when Straion [matches rules](../concepts/rule-matching.md) to a task. It is also the unit you assign to a reviewer or apply to other repositories.

## Prerequisites

- A connected repository. See [Connect a rule source](connect-a-rule-source.md).
- The Straion CLI, installed and logged in. See [Get started with Straion](../get-started/quickstart.md).
- Permission to open a pull request against the `straion/rules/v1` branch.

## 1. Choose your collections

Make one collection per topic. Good topics answer the question “what is this rule about?”:

| Instead of | Use |
| --- | --- |
| `backend-rules` | `api-design`, `database-migrations`, `logging` |
| `misc` | A topic for each rule, or no rule at all |
| `team-payments` | `payments-safety`, `idempotency` |

Split a collection when one of these is true:

- **Different people approve its rules.** One reviewer per collection keeps ownership clear.
- **Its rules apply to different repositories.** A [binding](../concepts/bindings.md) applies a whole collection, not single rules.
- **You can’t describe it in one or two sentences.**

## 2. Create the collection

A collection is a folder under `rules/` with a `README.md` file.

1. Create a work branch. Start from the rules branch, not from `main`. The two share no history.

   ```bash
   git fetch origin straion/rules/v1
   git checkout -b add-logging-collection --no-track origin/straion/rules/v1
   ```
2. Create the file `rules/logging/README.md`:

   ```md
   ---
   $schema: https://straion.com/schemas/rule-collection/v1.json
   name: Logging
   meta:
     tags: [logging, observability]
   provenance:
     updatedBy: <jane@example.com>
   ---

   How services write logs: format, log levels, and data that must never be logged.
   Applies to all backend services.
   ```

   Replace `jane@example.com` with your email address, and keep the angle brackets.
3. Add at least one rule as a Markdown file in the same folder, for example `rules/logging/no-access-tokens.md`:

   ```md
   ---
   $schema: https://straion.com/schemas/rule/v1.json
   meta:
     tags: [logging, security]
   provenance:
     updatedBy: <jane@example.com>
   ---

   MUST NOT write access tokens to logs.
   ```

Write the description for someone who has never seen the rules. Say what the collection covers and when it applies. For every field, see [Rule file format](../reference/rule-file-format.md).

## 3. Group collections in folders

When you have many collections, put them in plain folders by team or domain. You can nest folders to any depth:

```text
rules/
  logging/
    README.md
    no-access-tokens.md
  security/                  (grouping folder, no README.md)
    authentication/
      README.md
      expire-reset-tokens.md
    payments/
      README.md
      mask-card-numbers.md
```

A grouping folder holds only other folders. It has no rules of its own.

## 4. Move rules between collections

To move a rule, move its file into the folder of the other collection:

```bash
git mv rules/logging/expire-reset-tokens.md rules/security/authentication/
```

To change only the display name of a collection, edit `name` in its `README.md`. The rules keep their shortcodes.

## 5. Assign reviewers

Add a `.github/CODEOWNERS` file on the rules branch, so the right people approve each collection:

```text
/rules/ @acme/platform
/rules/security/ @acme/security
```

The last matching line wins. Here the security team approves every collection under `rules/security/`, and the platform team approves the rest.

On GitHub, this blocks a merge only when the branch protection for `straion/rules/v1` has **Require review from Code Owners** turned on. GitLab and Bitbucket have their own code owners feature.

## Verify

1. Check the files before you open a pull request:

   ```bash
   straion source repo validate
   ```

   The output contains `✓ Valid` and counts your collections and rules. If a file is wrong, the output names the file and the problem.
2. Commit, push, and open a pull request against `straion/rules/v1`.
3. After the merge and the sync, open the **Rules** page in the Straion app. The new collection is in the list.

## Troubleshooting

- **A rule file in a grouping folder is rejected.** Every rule belongs to a collection. Move the file into a collection folder, or add a `README.md` to the folder to make it a collection.
- **A folder or file name is rejected.** Use lowercase letters, digits and `-`, and start with a letter or a digit.
- **A binding reports an unknown collection.** The collection moved. Update the path in `collections`. It is the full path under `rules/`, for example `security/payments`.
- **The new collection isn’t in the app.** The sync didn’t run. See [Run Straion in CI](run-in-ci.md).
