---
title: "Build with rules"
source: https://straion.com/docs/guides/build-with-rules
description: "Use the straion-implement workflow to have Straion select relevant rules, validate your plan, generate constrained code, and check the output before you commit."
section: "Guides"
order: 13
prev: apply-rules-to-other-repositories.md
next: example-prompts.md
---

# Build with rules

The `/straion-implement` workflow guides AI-assisted development from the start. Straion selects the rules most relevant to your task, validates your existing spec or plan against those rules, builds an implementation plan constrained by those rules, generates code under those constraints, and then validates the output before you commit.

The result: compliant code, without manual cross-referencing of your team’s standards.

## When to use this

- Turning a spec or task into production-ready code
- Avoiding rework caused by non-compliant AI output

## How to trigger

Trigger the skill directly:

```text
/straion-implement I want to add a password reset flow using email verification
```

If you prefer not to use the slash command, you can phrase the request naturally and your agent will invoke the Straion skill automatically:

```text
Implement and validate the following task using Straion: [task description]
```

```text
Use Straion to build [feature description]
```

To have your agent look up rules in every session, not only when you use a skill, turn on [Automode](automode.md).

## What happens step by step

### 1. Rule selection

Straion queries your rules and matches rules to the task context, the feature description, the files involved, and any metadata in the task. Only rules relevant to this specific work are included, so the AI is not overloaded with irrelevant constraints.

### 2. Spec or task validation

If you provide a spec or existing task definition, Straion validates it against the matched rules before planning begins. This catches gaps or conflicts at the cheapest possible stage, before any code is written. See [Validate specs](check-compliance.md) for details on how this works.

### 3. Implementation planning

Straion produces an implementation plan and validates it against the matched rules. Each step in the plan is checked for rule compliance before code generation starts. See [Validate implementation plans](check-compliance.md) for details on the plan validation report.

### 4. Code generation

The AI generates code using the matched rules and any sample code they contain as explicit constraints. This replaces generic AI defaults with your team’s actual patterns.

### 5. Audit trail

While the agent works, Straion records a verdict on every matched rule in the audit trail. If the agent stops while a rule is still open, Straion sends it back with the list of open rules. A violation that ships needs your approval. You read one audit report for the session before you commit. See [Audit trail](../concepts/audit-trail.md) for how it works and [Read the audit report](read-the-audit-report.md) for the steps.

## Example prompts

### From a feature description

```text
/straion-implement Implement issue #123
```

### From an existing spec

```text
/straion-implement Here's my spec, validate and implement it: [paste spec]
```

### Break down into tasks without implementing yet

```text
/straion-implement Break down this spec into tasks, don't implement yet: [paste spec]
```
