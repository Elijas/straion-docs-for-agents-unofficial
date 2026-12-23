---
title: "Import AGENTS.md, CLAUDE.md and Grok Build rules"
source: https://straion.com/docs/get-started/import-rules
description: "Turn the instructions in your AGENTS.md, CLAUDE.md, .cursor/rules and CONTRIBUTING.md files into Straion rules that every coding agent gets."
section: "Get started"
order: 3
prev: quickstart.md
next: ../concepts/rules-and-collections.md
---

# Import AGENTS.md, CLAUDE.md and Grok Build rules

Turn the instructions in your `AGENTS.md`, `CLAUDE.md`, `.cursor/rules` and `CONTRIBUTING.md` files into Straion rules that every coding agent gets.

You run the import once per repository. Your coding agent reads the files, writes each instruction as a [rule](../concepts/rules-and-collections.md), and uploads the rules to Straion. Then you retire the files, and Straion becomes the single source of truth.

## Prerequisites

- The Straion CLI, installed and logged in. See [Get started with Straion](quickstart.md).
- Claude Code, Codex, Grok Build or GitHub Copilot on your computer.
- A local clone of the repository, with a remote named `origin`. Straion links the imported rules to that remote.
- git 2.42 or later, if you want to keep the rules in git.

## What gets imported

The agent looks for these files in the root folder of the repository:

| Source | What the agent reads |
| --- | --- |
| `AGENTS.md` | The file, and the local Markdown files it links to. `AGENT.md` works the same way. |
| `CLAUDE.md` | The file, and the local Markdown files it links to or includes with `@path`. |
| `.cursor/rules` | Every `.mdc` file directly in the folder. Also the older `.cursorrules` file. Grok Build, formerly Cursor, still uses this folder. |
| `CONTRIBUTING.md` | The file. Also `STYLEGUIDE.md` and `CODESTYLE.md`. |
| Other agents | `.github/copilot-instructions.md`, `.windsurfrules` and `.clinerules`. |

The agent follows links up to two files deep. It imports instructions, such as “always validate input” or “never log tokens”. It skips text that only explains, such as a project overview. It doesn’t invent rules from your source code.

## 1. Start the import

Go to the root folder of the repository and run:

```bash
straion
```

If the repository has no rules yet, Straion asks how you want to import them. Pick where the rules live:

- **Connect repository and import** (recommended): the rules live in your repository, on the `straion/rules/v1` branch. You change them through pull requests. See [Connect a rule source](../guides/connect-a-rule-source.md).
- **Import without connecting**: the rules live in Straion, and you edit them in the Straion app. You can connect the repository later.

## 2. Pick an agent

If you have more than one coding agent, Straion asks which one runs the import. If the agent isn’t set up for Straion yet, Straion sets it up first.

Use the strongest model you have, such as Claude Opus. A stronger model finds more of your rules and words them better.

What happens next depends on the agent:

- **Claude Code, Codex and the GitHub Copilot CLI** start on their own and run the import.
- **Grok Build** doesn’t start on its own. The Straion CLI lists it under its former name, **Cursor**. Open the repository in Grok Build and type `/straion-import-rules` in the chat.
- **GitHub Copilot in VS Code**, without the Copilot CLI, works the same way. Open the repository in VS Code and type `/straion-import-rules` in the chat.

## 3. Confirm the files

The agent lists the files it found. Some files mix instructions and explanations, such as a README with a “Conventions” section. The agent asks you which of those to include.

## 4. Wait for the upload

The agent groups the rules into collections by topic, such as “Testing” or “API design”. It writes every rule as one sentence that starts with `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT` or `MAY`. For example, this line in an `AGENTS.md` file:

```md
- Always validate request bodies with zod. Don't use `any`.
```

becomes two rules:

```text
MUST validate request bodies with zod.
MUST NOT use the `any` type.
```

At the end, the agent shows the collections it created:

![The Straion CLI printing a 'Created collections' summary table, listing each rule collection and the number of rules it contains](https://straion.com/.netlify/images?url=_astro%2F03-created-collections.ChjMU2b4.jpg&w=806&h=510&dpl=6b2b7070e162d5ad97606e51)

If your rules branch is protected, Straion can’t push to it. It pushes a branch that starts with `straion/rules/import-` instead. Open a pull request from that branch into `straion/rules/v1`. After the merge, run `straion source repo sync`, unless your CI already does.

## 5. Review the rules

Open the **Rules** page in the Straion app and read through the new collections.

![The Straion Rules page listing imported collections such as Backend Tests, Playwright Patterns, Zod DTOs, and Node Definitions, each with a description and an 'Extracted from' repository badge](https://straion.com/.netlify/images?url=_astro%2F04-rules-list.CQ8CKef2.jpg&w=1080&h=596&dpl=6b2b7070e162d5ad97606e51)

Check two things:

- **Is anything missing?** Compare the rules with your files.
- **Is each rule as strict as you want?** `MUST` is mandatory. `SHOULD` is a recommendation.

![A single collection opened in Straion, showing its rules numbered in order, each beginning with a strength word such as MUST or SHOULD](https://straion.com/.netlify/images?url=_astro%2F05-collection-rules.D0p0r1Ur.jpg&w=1080&h=596&dpl=6b2b7070e162d5ad97606e51)

## 6. Retire the old files

Your agents now get these rules from Straion. If the old files stay, the agent reads every instruction twice, and the two copies drift apart.

1. Turn on [Automode](../guides/automode.md), so the agent looks up your rules in every session:

   ```bash
   straion config automode true
   ```

   This setting applies only to your computer. Everyone who works in the repository turns it on for themselves, or an admin [sets it for the organization](../guides/automode.md#step-1-turn-it-on).
2. Move text that isn’t a rule, such as a project overview, to your README.
3. Delete the imported instruction files in a pull request. Keep `CONTRIBUTING.md` if people outside your team read it.

## What you built

- Your instructions are now rules, grouped into collections.
- Claude Code, Codex, Grok Build and GitHub Copilot all get the same rules, and only the ones that apply to the task.
- There is one place to change a rule.

## Next steps

- [Build with rules](../guides/build-with-rules.md): give your agent a task and let it use the rules.
- [Write a good rule](../guides/write-a-good-rule.md): improve the rules you imported.
- [Bindings](../concepts/bindings.md): apply the rules to other repositories.

If you need to import the same repository again, type `/straion-import-rules` in your agent (`$straion-import-rules` in Codex). The agent asks before it replaces the rules from the first import. Rules that aren’t in the files anymore are removed, including rules you added by hand.

If the import fails, see [Troubleshooting](../resources/troubleshooting.md).
