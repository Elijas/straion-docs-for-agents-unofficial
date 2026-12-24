---
title: "Bindings"
source: https://straion.com/docs/concepts/bindings
description: "A binding is a YAML file that applies collections from a central source to other repositories."
section: "Concepts"
order: 6
prev: rule-sources.md
next: rule-matching.md
---

# Bindings

A binding is a YAML file that applies collections from a central source to other repositories.

By default, the rules of a [connected repository](rule-sources.md) apply only to that repository. Bindings let you keep shared rules in one place and choose where they apply.

![A central source holds three collections: secure-coding, payments-safety and embedded-c. Each has a binding. The first binding applies secure-coding to all repositories. The second applies payments-safety to the billing and ledger repositories. The third applies embedded-c to the firmware repository and its submodules](https://straion.com/.netlify/images?url=_astro%2F01-collections-to-repositories.C7ohzJqu.png&w=2400&h=800&dpl=6b2c03fb54a243b061b32009)

This binding applies one [collection](rules-and-collections.md) to two repositories:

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

## How bindings work

- **They live in a central source.** A central source is a connected repository that an organization admin marks as central. Only a central source can have bindings.
- **They are files next to the rules.** They sit in the `bindings/` folder on the rules branch.
- **They change through pull requests.** A binding applies after its pull request is merged and the rules branch is synced.
- **They work on whole repositories.** You can’t bind a collection to one folder.

A binding has two main parts. `collections` lists what to apply, and `repos` lists where. `repos` is either `all` or a list of repositories. With `submodules: include`, the collections also reach every submodule of those repositories.

## Which rules your agent follows

When your agent works on a file, it follows the collections that apply to the repository of that file. The rest of [rule matching](rule-matching.md) happens after that.

- **Own rules stay in their repository.** A submodule doesn’t get the rules of the repository around it. Use `submodules: include` to send rules down.
- **A parent repository doesn’t get the rules of its submodules.**
- **Your agent gets no rules in the central source itself.** Changes to rules and bindings aren’t checked against your rules.
- **Without a remote, your agent gets only the rules for every repository.** This happens outside a git repository, or in a repository without a usable remote. Straion prints a warning.
- **A fork is its own repository.** Straion uses the `origin` remote, which in a fork is usually your fork. Bindings for the upstream repository don’t reach it.
- **Your agent still sees every collection name at the start of a session.** The rules it checks a file against are only the ones that apply.

For the exact resolution, see [How a file gets its collections](../reference/binding-file-format.md#how-a-file-gets-its-collections).

## Related

- [Apply rules to other repositories](../guides/apply-rules-to-other-repositories.md): set up a central source and add your first binding.
- [Binding file format](../reference/binding-file-format.md): every field and every check.
- [Rule sources](rule-sources.md): where rules come from and which repositories they apply to by default.
- [Rule matching](rule-matching.md): how Straion picks rules for a task.
