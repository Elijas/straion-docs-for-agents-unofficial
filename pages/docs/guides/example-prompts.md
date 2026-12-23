---
title: "Use example prompts"
source: https://straion.com/docs/guides/example-prompts
description: "Copy-paste prompts for common Straion workflows: build a feature end-to-end, plan an implementation, validate a spec, and validate code."
section: "Guides"
order: 10
prev: build-with-rules.md
next: check-compliance.md
---

# Use example prompts

A quick copy-paste reference for the most common Straion workflows. Adapt them to your own task and development environment. For the full explanation of each workflow, follow the linked guide.

Before you start, make sure you’ve completed the Straion setup. See [Getting Started](../get-started/quickstart.md).

## Build a feature end-to-end

See [Implement with rules](build-with-rules.md) for details.

```text
/straion-implement I want to add a password reset flow using email verification
```

```text
/straion-implement Here's my spec, validate and implement it: [paste spec]
```

```text
Implement and validate the following task using Straion: [task description]
```

## Plan an implementation

See [Implement with rules](build-with-rules.md) for details.

```text
/straion-implement Break down this spec into tasks, don't implement yet: [paste spec]
```

## Validate a spec or implementation plan

See [Validate specs](check-compliance.md) and [Validate implementation plans](check-compliance.md) for details.

```text
/straion-check-compliance Does this spec meet our rules? [paste spec]
```

```text
Validate this RFC with Straion. RFC: [rfc content]
```

```text
Validate the implementation plan against my rules using Straion
```

## Validate code

See [Validate code](check-compliance.md) for details.

```text
/straion-check-compliance Check the changes in PR #42 against our rules
```

```text
Validate these changes against matching rules using Straion
```
