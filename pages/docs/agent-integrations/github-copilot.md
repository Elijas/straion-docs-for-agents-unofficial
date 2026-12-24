---
title: "Enforce your rules in GitHub Copilot"
source: https://straion.com/docs/agent-integrations/github-copilot
description: "Set up Straion in GitHub Copilot so the agent gets the rules for each task instead of one long AGENTS.md file, and checks its work against them."
section: "Agent integrations"
order: 22
prev: codex.md
next: grok-build.md
---

# Enforce your rules in GitHub Copilot

Set up Straion in GitHub Copilot so the agent gets the rules for each task instead of one long `AGENTS.md` file, and checks its work against them.

GitHub Copilot reads `AGENTS.md` and `.github/copilot-instructions.md` as context. It can still miss or ignore an instruction in them. Straion gives Copilot only the [rules](../concepts/rules-and-collections.md) that apply to the task, and asks for a verdict on each one.

## Prerequisites

- The [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/set-up/install-copilot-cli), version 1.0.0 or later. Check with `copilot --version`.
- The Straion CLI, installed and logged in. See [Get started with Straion](../get-started/quickstart.md).
- git 2.54 or later. Straion uses it to check commits.
- Rules in your organization. To turn your `AGENTS.md` into rules, see [Import AGENTS.md, CLAUDE.md and Grok Build rules](../get-started/import-rules.md).

## Install

1. Run the setup for GitHub Copilot:

   ```bash
   straion setup --agent github-copilot
   ```

   To pick from a list of agents instead, run `straion setup`.
2. Turn on Automode in your repository, so Copilot looks up your rules in every session:

   ```bash
   straion config automode true
   ```
3. Start a new Copilot session.

If you install the Copilot CLI later, run the setup again. It then adds the plugin.

## Verify

1. List the installed plugins:

   ```bash
   copilot plugin list
   ```

   The list contains `straion`.
2. In your repository, give Copilot a small task that one of your rules covers. It runs `straion find-rules` before it changes code.
3. Check that Straion recorded the session:

   ```bash
   straion audit list
   ```

   Your session is at the top of the list.

With only VS Code, type `/straion-check-compliance` in the Copilot chat instead. If the skill shows up, the setup worked.

## What the plugin adds

| Part | What it does |
| --- | --- |
| Skills | `/straion-implement` builds a feature with your rules. `/straion-check-compliance` checks a spec, a plan or code. `/straion-import-rules` imports your instruction files. `/straion-config` changes Straion settings. |
| Hooks | Run when a session starts, around file edits and shell commands, and at the end of a turn. By default, they hold the turn while a rule has no verdict. |
| MCP server | The Model Context Protocol (MCP) server that Copilot uses to record verdicts in the audit trail. |

You get asked before a violation is shipped inside your agent session.

## Troubleshooting

- **There is no audit trail.** The Copilot CLI wasn’t installed when you ran the setup. Install it, check that `copilot --version` prints a version, and run the setup again.
- **`copilot --version` asks you to install the CLI.** VS Code adds its own `copilot` command, which isn’t the real CLI. Install the GitHub Copilot CLI.
- **Copilot follows an old version of a rule.** The rule is still in `AGENTS.md` or `.github/copilot-instructions.md`. [Retire the old files](../get-started/import-rules.md#6-retire-the-old-files) after you import them.
- **Setup says that git is too old.** Upgrade to git 2.54 or later and run the setup again.

For other problems, see [Troubleshooting](../resources/troubleshooting.md).
