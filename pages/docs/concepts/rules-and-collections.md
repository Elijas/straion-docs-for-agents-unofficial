---
title: "Rules and collections"
source: https://straion.com/docs/concepts/rules-and-collections
description: "A rule is one requirement for your code, and a collection is a named group of related rules."
section: "Concepts"
order: 4
prev: ../get-started/import-rules.md
next: rule-sources.md
---

# Rules and collections

A rule is one requirement for your code, and a collection is a named group of related rules.

## Rules

Rules are the core input Straion uses to keep your AI coding agents aligned with your engineering standards. They capture requirements from your existing documentation, markdown files, and repositories, and connect them to the agent’s implementation plan.

### What are rules?

A rule is a single requirement that says how your code is written in a specific context. You can import rules from sources such as architecture docs, security guidelines or Markdown files in a repository.

### How a rule is structured

Every rule begins with a modal keyword that sets how strongly it is enforced, following the [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) convention:

- **Mandatory** rules start with `MUST` or `MUST NOT`. These are enforced: security controls, compliance constraints, org-wide decisions.
- **Recommended** rules start with `SHOULD` or `SHOULD NOT`. These are preferred, and a deviation is allowed with justification.
- **Optional** rules start with `MAY`. These describe a truly optional choice: an item is genuinely allowed, and another team or vendor can leave it out without harming interoperability.

Straion derives whether a rule is mandatory or recommended straight from this keyword, and uses it when reporting how a plan measures up. See [Write a good rule](../guides/write-a-good-rule.md) for how to phrase strong rules. Straion’s import functionality produces rules in this format automatically.

### How does Straion use rules?

- It selects the rules that apply to a task. See [Rule matching](rule-matching.md).
- It checks the agent’s spec or implementation plan against those rules before code is written. The agent fixes the steps that break a rule. See [Check compliance](../guides/check-compliance.md).
- It checks the finished code against the same rules and records a verdict for each one. See [Audit trail](audit-trail.md).

## Collections

Rules are grouped into **collections**, a set of related rules that share a theme, such as “C++ Naming Conventions” or “API Security”. A collection has a name and a description, and it’s the unit you organize and govern rules by. When you store rules as code, a collection is a folder of rule files. See [Rule file format](../reference/rule-file-format.md) for the details.

To decide which rules belong together, see [Organize rules in collections](../guides/organize-collections.md).

## Related

- [Rule sources](rule-sources.md): where rules come from, and where you change them.
- [Rule matching](rule-matching.md): how Straion picks the rules for a task.
- [Bindings](bindings.md): apply collections to other repositories.
- [Write a good rule](../guides/write-a-good-rule.md): phrase a rule that agents follow.
