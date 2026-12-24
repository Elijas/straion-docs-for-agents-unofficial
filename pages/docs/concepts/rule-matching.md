---
title: "Rule matching"
source: https://straion.com/docs/concepts/rule-matching
description: "Rule matching is how Straion picks the rules that apply to a task, so the coding agent gets those rules and not your whole rule set."
section: "Concepts"
order: 7
prev: bindings.md
next: audit-trail.md
---

# Rule matching

Rule matching is how Straion picks the rules that apply to a task, so the coding agent gets those rules and not your whole rule set.

An agent follows a short list of relevant [rules](rules-and-collections.md) better than a long file with every rule in it. Rule matching makes that list for each task.

![Rule matching in four steps. First, the agent describes the task with a title, a description and the files. Then Straion filters by repository and keeps the collections that apply there. Next, it filters by language and drops rules for other languages. Last, it compares by meaning and keeps the rules that the task has to follow. The agent gets the matched rules](https://straion.com/.netlify/images?url=_astro%2F01-how-rules-are-matched.Ce9-JTDx.png&w=2400&h=620&dpl=6b2c03fb54a243b061b32009)

## The agent describes the task

The agent runs `straion find-rules` and describes the work. You don’t run this command yourself in daily work.

```bash
straion find-rules \
  --title "Add a password reset endpoint" \
  --body "Add POST /password-reset. It validates the email address, creates a token and sends an email." \
  --files "src/auth/reset.controller.ts,src/auth/reset.service.ts" \
  --tags "api,security" \
  --keywords "password,token,email"
```

| Input | Required | How Straion uses it |
| --- | --- | --- |
| `--title` and `--body` | Yes | The task itself. Straion compares its meaning with your rules. |
| `--summary` | No | The larger feature or plan that the task belongs to. |
| `--files` | No | The files the task changes. They decide the repository and the programming languages. |
| `--tags` | No | Topics such as `api`, `security` or `testing`. Rules with the same tags rank higher. |
| `--keywords` | No | Technical terms to search for, such as `jwt`. |

## Straion picks the rules

Straion narrows down your rules in three steps:

1. **Repository.** Each file belongs to a git repository. Straion keeps only the collections that apply to that repository. The [rule source](rule-sources.md) and your [bindings](bindings.md) decide which ones do. Without `--files`, the repository of the current folder counts.
2. **Language.** Straion reads the languages from the file extensions. A rule that names only other languages in `meta.languages` is dropped. A rule that names no language always stays.
3. **Meaning.** Straion compares the task with the statement of each rule, and with the name and description of its collection. Then a model decides for each candidate whether the task has to follow it.

The language step only applies when the files show which language the task is about. Files such as Markdown, YAML, SQL or CSS don’t. If a task changes only such files, no rule is dropped because of its language.

## The agent gets a short list

The answer shows which repository was used, and the matched rules grouped by collection:

```text
Rules for:
  src/auth/reset.controller.ts → github.com/acme/shop
  src/auth/reset.service.ts → github.com/acme/shop

Found 3 matching rule(s) across 2 collection(s):

## API design
- [3kQ9fX2a] MUST validate request bodies with zod.
## Secure coding
- [7mPq2LxR] MUST NOT write access tokens to logs. [blocking]
- [b4TzW8nC] MUST expire password reset tokens after 30 minutes.
```

The code in brackets is the rule’s shortcode. The agent uses it to record a verdict in the [audit trail](audit-trail.md). `[blocking]` marks a rule with its `gate` field set to `deny`, so nobody can accept a violation of it.

## When matching happens

- **You start a skill.** `straion-implement` and `straion-check-compliance` match rules for the task, spec or change you give them.
- **Automode is on.** At the start of each session, the agent gets the names of your collections. It then matches rules before it writes code. See [Turn on Automode](../guides/automode.md).

The agent matches again for each separate task. A session that covers an API endpoint and a database migration gets rules for both.

What the agent describes depends on the work:

- **A spec or an implementation plan:** the technologies, components and patterns in the text.
- **A code change:** what the change does, and the changed files.

## What improves the match

- **A capable model.** Your coding agent writes the task description that Straion matches against. A more capable model describes the task more precisely.
- **Specific rules.** A rule that names what it governs matches the right tasks. See [Write a good rule](../guides/write-a-good-rule.md).
- **Clear collections.** The name and description of a collection count in every match. See [Organize rules in collections](../guides/organize-collections.md).
- **Correct languages.** Set `meta.languages` only on rules that apply to those languages alone.

## Limits

Matching is a judgment about meaning, so it isn’t exact. It can return a rule that doesn’t fit the change. In that case, the agent asks you to mark the rule as not applicable. It can also miss a rule when the task description is vague.

To see which rules a task gets, [run a match yourself](../resources/troubleshooting.md#check-that-straion-finds-your-rules).

## Related

- [Check compliance](../guides/check-compliance.md): check a spec, a plan or a code change against the matched rules.
- [Build with rules](../guides/build-with-rules.md): give the agent a task and let it match the rules.
- [Bindings](bindings.md): decide which repositories a collection applies to.
- [CLI reference](../reference/cli.md): every `straion` command and option.
