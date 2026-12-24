---
title: "Rule sources"
source: https://straion.com/docs/concepts/rule-sources
description: "A rule source is a connected git repository that holds your rules and sends them to Straion."
section: "Concepts"
order: 5
prev: rules-and-collections.md
next: bindings.md
---

# Rule sources

A rule source is a connected git repository that holds your rules and sends them to Straion.

Your [rules](rules-and-collections.md) are files in your own repository. You change them there, and your reviewers approve each change. An organization can have several rule sources, for example one per team.

![Rules go from git to the agent. In your repository, you change rules in pull requests on the rules branch. A sync sends them to Straion, which keeps a read-only copy. Straion gives the coding agent the rules that match its task](https://straion.com/.netlify/images?url=_astro%2F01-from-git-to-agent.BXnq0jhL.png&w=2400&h=440&dpl=6b2c03fb54a243b061b32009)

## The connected repository

A connected repository is a git repository that you register with `straion source repo connect`. Your git history is the source of truth, and Straion keeps a read-only copy.

| Question | Answer |
| --- | --- |
| Where do the rules live? | On a branch in your git repository. |
| How do you change a rule? | With a pull request. You can’t edit or delete rules in the Straion app. |
| Who reviews a change? | Your reviewers, through branch protection and `CODEOWNERS`. |
| Where do you see the history? | In your git log. |
| Which repositories do the rules apply to? | Only the connected repository. To apply them to others, use [bindings](bindings.md). |

## The rules branch

The rules branch is `straion/rules/v1`. It holds the rule files of a connected repository, separate from your code. It shares no history with your main branch, so you never merge one into the other.

The branch has up to two folders:

- `rules/`: one folder per collection, with one Markdown file per rule. See [Rule file format](../reference/rule-file-format.md).
- `bindings/`: the bindings, if the repository applies its rules to other repositories. See [Binding file format](../reference/binding-file-format.md).

A change reaches your agents in three steps:

1. You merge a pull request into the rules branch.
2. Your CI runs `straion source repo sync`, which sends the rules on the branch to Straion.
3. The next time an agent looks up rules, it gets the new version.

Each sync makes Straion match the branch. A rule that you delete from the branch is also deleted from Straion.

The sync runs in your environment. It sends your rules and bindings, not your code. Straion doesn’t need access to your repository.

## Existing instruction files

Files such as `AGENTS.md` and `CLAUDE.md` aren’t rule sources. You [import them once](../get-started/import-rules.md). The import turns their instructions into rules on the rules branch, and then you retire the files.

## Related

- [Connect a rule source](../guides/connect-a-rule-source.md): register a repository and create the rules branch.
- [Run Straion in CI](../guides/run-in-ci.md): sync the rules branch after each merge.
- [Bindings](bindings.md): apply the rules of one repository to others.
- [Rules and collections](rules-and-collections.md): what a rule is and how rules are grouped.
