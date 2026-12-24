---
title: "Write a good rule"
source: https://straion.com/docs/guides/write-a-good-rule
description: "Turn AGENTS.md best practices into rules that coding agents can follow and check, one clear requirement at a time."
section: "Guides"
order: 9
prev: ../concepts/audit-trail.md
next: organize-collections.md
---

# Write a good rule

Turn AGENTS.md best practices into rules that coding agents can follow and check, one clear requirement at a time.

The advice for a good `AGENTS.md` file also holds for a good [rule](../concepts/rules-and-collections.md): be specific, keep it short, and show an example. A rule goes further. It stands on its own, so Straion can [match it to a task](../concepts/rule-matching.md), and the agent can record a verdict on it.

## Prerequisites

- A [connected repository](../concepts/rule-sources.md), where the rule lives as a file.
- A requirement your team agrees on. If reviewers still argue about it, settle that first.

Do you already have an `AGENTS.md` or `CLAUDE.md` file? [Import it](../get-started/import-rules.md) first. The import writes rules in this format, and you improve them with the steps below.

## 1. Start with a keyword

Start the statement with an RFC 2119 keyword in uppercase. It says how strict the rule is:

| Keyword | Use it when |
| --- | --- |
| `MUST`, `MUST NOT` | Breaking the rule is a defect, such as a security hole. |
| `SHOULD`, `SHOULD NOT` | The rule is the default, and a good reason can justify an exception. |
| `MAY` | You want to say that something is allowed. |

- Good: `MUST reject requests without an Authorization header.`
- Bad: `It is important that requests are authenticated.` It has no keyword, so its strength is unclear.

Don’t make every rule a `MUST`. When everything is mandatory, nobody can tell what matters most.

## 2. Describe one requirement

If a statement contains “and”, it is often two rules. Split it, so each rule gets its own verdict and its own fix.

- Good: `MUST reject requests without an Authorization header.`
- Good: `MUST log every rejected request at warning level.`
- Bad: `MUST reject unauthenticated requests and log all errors.`

## 3. Make it checkable

Write the rule so that two people who read the same code agree on whether it is met. Name the action, the object and the limit. Avoid verbs such as “handle”, “support” and “ensure”.

- Good: `MUST retry failed webhook deliveries up to 3 times with exponential backoff.`
- Bad: `MUST handle webhook failures.`
- Good: `MUST accept uploads up to 500 MB.`
- Bad: `SHOULD support large files.`

## 4. Say when it applies

Put the condition in the same sentence. The agent reads the rule alone, without the rules around it.

- Good: `MUST use a parameterized query when a SQL statement contains user input.`
- Bad: `MUST use parameterized queries here.`

Name what the rule governs, such as webhooks, SQL statements or React components. Straion compares these words with the task. A general rule such as `MUST write clean code` fits every task and helps with none.

If a rule applies only to some programming languages, set `meta.languages`. Leave it out for a rule that applies to all of them.

## 5. Show an example

Add a short code sample that meets the rule, and one that breaks it. Both go below the statement in the rule file:

````md
---
$schema: https://straion.com/schemas/rule/v1.json
meta:
  tags: [naming, style]
  languages: [cpp]
provenance:
  updatedBy: <jane@example.com>
---

MUST use UPPER_CASE for constant names.

## Examples

```cpp kind=compliant
constexpr int MAX_RETRIES = 3;
```

```cpp kind=violating
constexpr int maxRetries = 3;
```
````

Each sample is a fenced code block with a language and either `kind=compliant` or `kind=violating`. Keep it to the few lines that show the point. For every field, see [Rule file format](../reference/rule-file-format.md).

## 6. Leave out what isn’t a rule

An `AGENTS.md` file often mixes instructions with background. Only requirements become rules:

| Line in `AGENTS.md` | What to do with it |
| --- | --- |
| `Always validate request bodies with zod. Don't use any.` | Write two rules: `MUST validate request bodies with zod.` and `MUST NOT use the any type.` |
| `Write good tests.` | Make it checkable: `MUST add a unit test for every new public function.` |
| `Be careful with migrations.` | Name the risk: `MUST NOT drop a column in the same release that stops using it.` |
| `This service handles billing.` | Move it to your README. It explains, but requires nothing. |
| `Indent with two spaces.` | Leave it to your formatter. A tool checks it faster than an agent. |

After the import, retire the old file, so there is one place to change a rule.

## Verify

1. Check the format:

   ```bash
   straion source repo validate
   ```
2. After the rule is merged and synced, describe a task that it covers and check that Straion returns it:

   ```bash
   straion find-rules --title "Add a webhook sender" --body "Send order events to customer webhooks and retry failed deliveries."
   ```
3. Describe a task that has nothing to do with the rule. The rule isn’t in the list.

## Troubleshooting

- **The rule never matches.** The statement is too general, or the task uses other words for the same thing. Name the technology or the component in the rule. Check that `meta.languages` fits the files.
- **The rule matches tasks where it doesn’t apply.** Add the condition to the statement.
- **The agent marks the rule as partial again and again.** The statement holds more than one requirement. Split it.
- **People accept violations of the rule often.** It is stricter than your team works. Change `MUST` to `SHOULD`, or delete the rule.
- **Nobody is allowed to accept a violation.** Set the rule’s `gate` field to `deny`. See [Rules that can’t be accepted](../concepts/audit-trail.md#rules-that-cant-be-accepted).

## Next steps

- [Organize rules in collections](organize-collections.md): group related rules.
- [Connect a rule source](connect-a-rule-source.md): store your rules in git and review each change.
