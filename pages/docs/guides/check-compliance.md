---
title: "Check compliance"
source: https://straion.com/docs/guides/check-compliance
description: "Check a spec, an implementation plan or a code change against your rules before you build or merge it."
section: "Guides"
order: 11
prev: example-prompts.md
next: automode.md
---

# Check compliance

Check a spec, an implementation plan or a code change against your rules before you build or merge it.

The `straion-check-compliance` skill asks Straion for the rules that apply to the work. Then it reports which rules the work meets, which it breaks, and which it leaves out. The earlier you check, the less you rework: fixing a spec means editing text, fixing code means changing files.

## Prerequisites

- The Straion CLI is installed and set up for your coding agent. See [Get started with Straion](../get-started/quickstart.md).
- Your organization has rules in Straion. See [Import AGENTS.md, CLAUDE.md and Grok Build rules](../get-started/import-rules.md).

## Check a spec or an implementation plan

Check the text before anyone writes code. A spec describes what you build: a technical specification, a design document, a Request for Comments (RFC), a ticket with acceptance criteria, or a product requirements document. An implementation plan lists the steps the agent takes to build it: which components it touches, what logic it adds, which tests it writes, and in what order.

Start the skill with the spec or the plan:

```text
/straion-check-compliance Does this spec meet our rules? [paste spec]
```

```text
/straion-check-compliance Validate the implementation plan against my rules using Straion
```

You can also ask in your own words:

```text
Check this spec against our rules before we share it with the team: [paste spec]
```

For each **violation** or **partial** rule in the report, change the section or step that breaks the rule, or add the part that is missing. You can also paste the violation into the chat and ask the agent to rewrite it.

## Check a code change

Check a change after it is written and before it is merged. You can check a pull request, uncommitted changes, or code the agent generated. [Build with rules](build-with-rules.md) runs this check for you as its last step.

Check a pull request by its number:

```text
/straion-check-compliance Check the changes in PR #42 against our rules
```

Check your uncommitted changes:

```text
/straion-check-compliance Validate the code changes using Straion
```

For each **violation** or **partial** rule, fix the code before you ask for a review. If the violation shows that the rule itself is wrong or out of date, change the rule in Straion first.

## Verify

Run the same check again after your changes. The work is ready when every rule in the report is settled: compliant, an accepted violation, or not applicable.

## How Straion picks the rules

Straion uses [rule matching](../concepts/rules-and-collections.md) to select only the rules that apply to the work:

- **Specs and implementation plans:** the technologies, components and patterns they mention. A step that touches authentication gets the authentication rules.
- **Code changes:** the changed files, their paths, extensions and content. A change to the data access layer gets the data rules.

Rules that do not relate to the work are left out of the report.

## Read the report

The report lists every rule Straion matched to the work, so you see which rules are in scope. The agent gives each rule an assessment:

- **compliant**: the work meets the rule.
- **partial**: the work meets part of the rule. Straion treats it as a violation.
- **violation**: the work breaks the rule. The report says where and why, and suggests a fix.

For each violation, the agent proposes the decision **fix**. Only you can choose **accept** (ship it as it is, on purpose) or **not applicable** (the rule does not apply to this change). In Claude Code, the agent asks you before it records either one.

The agent records each verdict in the [audit trail](../concepts/audit-trail.md).

The report checks rules coverage only. It does not judge design quality, architecture or product completeness beyond what your rules say.

## Troubleshooting

If the skill does not start or finds no rules, see [Troubleshooting](../resources/troubleshooting.md).
