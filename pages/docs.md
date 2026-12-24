---
title: "What is Straion?"
source: https://straion.com/docs
description: "Straion is the governance layer that helps your coding agents follow your team's rules and keeps a record of every verdict and approval."
section: "Get started"
order: 1
next: docs/get-started/quickstart.md
---

# What is Straion?

Straion is the governance layer that helps your coding agents follow your team’s rules and keeps a record of every verdict and approval.

It helps prevent rule violations while the agent works, and its audit trail shows what was decided and approved. It works with Claude Code, Codex, Grok Build and GitHub Copilot.

Ready to set it up? Go to the [Quickstart](docs/get-started/quickstart.md).

## The problem

Coding agents write code faster than your team can check it. Without Straion, two things go wrong:

- **Violations show up late.** The agent doesn’t know your rules, or misses one in a long `AGENTS.md` or `CLAUDE.md` file. You find out in code review, when the code is already written.
- **Exceptions leave no record.** Sometimes breaking a rule is the right call. Months later, nobody knows if someone agreed to it, or why.

## How Straion helps prevent violations

![Four boxes in a row. Your rules, in your git repository, go to Straion. Straion picks the rules that apply to the task and gives them to the coding agent. Straion steers the agent: it checks the plan and the code to prevent violations, and asks you before a violation ships. Straion records the verdicts and approvals in the audit trail, the last box. The matching and the audit trail are both marked as parts of Straion](https://straion.com/.netlify/images?url=_astro%2F01-where-straion-fits.DiQAVhep.png&w=2400&h=600&dpl=6b2c03fb54a243b061b32009)

1. **Before the code: the right rules.** The agent describes the task, and Straion returns only the [rules](docs/concepts/rules-and-collections.md) that apply. The agent checks its implementation plan against them before it writes code.
2. **After the code: a verdict for every rule.** The agent checks its changes and records whether they meet each rule. If it stops while a rule is open, Straion sends it back. If it stops again, Straion tells you which rules are open.
3. **For a violation: a fix, or your approval.** The agent fixes the code, or asks you to accept the violation. You answer in the agent’s own prompt.
4. **For your strictest rules: no exceptions.** Set a rule’s `gate` field to `deny`, and nobody can accept a violation of it. Straion also blocks the agent’s commits until every `deny` rule is settled.

For example, you ask the agent to add an API endpoint. Straion returns your rules for authentication and input validation, and leaves out the ones for CSS. The agent forgets to validate one field, finds the violation in its own check, and fixes it before you see the code.

## What the audit trail records

Straion keeps one [audit trail](docs/concepts/audit-trail.md) per session. It answers these questions:

| Question | What the audit trail shows |
| --- | --- |
| Which rules applied? | Every rule Straion returned, with the task and the files it was for. |
| Does the code meet them? | One verdict per rule: compliant, partial or violation. |
| What did a person approve? | Every accepted violation, with the reason and whether a person was asked. |
| Did the code change after that? | Every verdict that reopened because the code changed. |

You read it as an [audit report](docs/guides/read-the-audit-report.md), which you can post on a pull request.

Straion also records which changes came from an agent. Each commit gets a git note that lists the lines an agent wrote and the session they came from. The notes are pushed together with your commits.

## Where Straion fits

Straion adds to some of your tools and replaces others:

| You have | With Straion |
| --- | --- |
| A coding agent | Keep it. `straion setup` installs a plugin into it. Straion doesn’t generate code. |
| `AGENTS.md`, `CLAUDE.md` or `.cursor/rules` | [Import them once](docs/get-started/import-rules.md), then retire them. Straion becomes the single source of truth. |
| Linters, tests and static analysis | Keep them. They check finished code. Straion acts before and while the agent writes it. |
| Code review | Keep it. Reviewers see which rules were checked and which violations were accepted. |

## Where to start

Pick the path that matches what you want to do.

- [Use Straion with your coding agent Install the Straion CLI, connect your agent, and get the relevant rules while you code.  Quickstart](docs/get-started/quickstart.md)
- [Write and manage rules Turn your team's conventions into rules, organize them in collections, and keep them in git.  Write a good rule](docs/guides/write-a-good-rule.md)
- [Run your organization Invite members, and set up single sign-on and automatic user provisioning.  Members and roles](docs/administration/members-and-roles.md)
- [Script and automate Straion Check and sync your rules in your pipelines with the Straion CLI.  Run Straion in CI](docs/guides/run-in-ci.md)

Coding agents can read every page as Markdown. The index of all pages is at [/llms.txt](https://straion.com/llms.txt). The full text of the docs is at [/llms-full.txt](https://straion.com/llms-full.txt).
