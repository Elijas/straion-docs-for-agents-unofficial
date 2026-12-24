---
title: "Enforce your rules in Grok Build"
source: https://straion.com/docs/agent-integrations/grok-build
description: "Set up Straion in Grok Build, formerly Cursor, so the agent gets the rules for each task instead of everything in .cursor/rules, and checks its work against them."
section: "Agent integrations"
order: 23
prev: github-copilot.md
next: ../administration/organization-setup.md
---

# Enforce your rules in Grok Build

Set up Straion in Grok Build, formerly Cursor, so the agent gets the rules for each task instead of everything in `.cursor/rules`, and checks its work against them.

Grok Build reads `.cursor/rules` and `AGENTS.md` as context. It can still miss or ignore an instruction in them. Straion gives Grok Build only the [rules](../concepts/rules-and-collections.md) that apply to the task, and asks for a verdict on each one.

## Prerequisites

- The [Grok Build desktop app](https://cursor.com/downloads). Open it at least once before you run the setup.
- The Straion CLI, installed and logged in. See [Get started with Straion](../get-started/quickstart.md).
- git 2.54 or later. Straion uses it to check commits.
- Rules in your organization. To turn your `.cursor/rules` into Straion rules, see [Import AGENTS.md, CLAUDE.md and Grok Build rules](../get-started/import-rules.md).
- On a Grok Build Enterprise plan, an admin has to turn on **Allow local plugin imports**. It is off by default.

## Install

1. Run the setup for Grok Build. The Straion CLI still uses its former name, `cursor`:

   ```bash
   straion setup --agent cursor
   ```

   To pick from a list of agents instead, run `straion setup` and select **Cursor**.
2. Let Grok Build write to the Straion folder. Its sandbox blocks this by default, and then every Straion command fails. Add the folder to `~/.cursor/sandbox.json`:

   ```json
   {
     "type": "workspace_readwrite",
     "additionalReadwritePaths": ["<home>/.straion"]
   }
   ```

   - `<home>`: the absolute path to your home folder, such as `/Users/alex`.
3. In Grok Build, set the run mode to Allowlist. In the other run modes, a violation can be recorded as approved without asking you.
4. Turn on [Automode](../guides/automode.md) in your repository, so Grok Build looks up your rules in every session:

   ```bash
   straion config automode true
   ```
5. Restart Grok Build.

## Verify

1. In Grok Build, open **Customize**. The Straion skills and the `straion` MCP server are listed.
2. In your repository, give Grok Build a small task that one of your rules covers. It runs `straion find-rules` before it changes code.
3. Check that Straion recorded the session:

   ```bash
   straion audit list
   ```

   Your session is at the top of the list.

## What the plugin adds

| Part | What it does |
| --- | --- |
| Skills | `/straion-implement` builds a feature with your rules. `/straion-check-compliance` checks a spec, a plan or code. `/straion-import-rules` imports your instruction files. `/straion-config` changes Straion settings. |
| Hooks | Run when a session starts, around file edits and shell commands, and at the end of a turn. By default, they send the agent back once while a rule has no verdict. |
| MCP server | The Model Context Protocol (MCP) server that Grok Build uses to record verdicts in the [audit trail](../concepts/audit-trail.md). |

When Grok Build wants to ship a violation, it asks you first, in its own permission prompt. This works only in the Allowlist run mode.

## Troubleshooting

- **The Straion skills don’t show up.** Restart Grok Build. If they are still missing on an Enterprise plan, ask an admin to turn on **Allow local plugin imports**.
- **Setup says that `cursor` is not available.** Straion looks for the `~/.cursor` folder. Open the Grok Build desktop app once, then run the setup again.
- **Every Straion command fails in Grok Build.** The sandbox can’t write to `~/.straion`. Check the path in `~/.cursor/sandbox.json`, then restart Grok Build.
- **Grok Build follows an old version of a rule.** The rule is still in `.cursor/rules` or `AGENTS.md`. [Retire the old files](../get-started/import-rules.md#6-retire-the-old-files) after you import them.
- **Setup says that git is too old.** Upgrade to git 2.54 or later and run the setup again.

For other problems, see [Troubleshooting](../resources/troubleshooting.md).
