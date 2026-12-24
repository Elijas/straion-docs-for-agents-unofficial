---
title: "Enforce your rules in Codex"
source: https://straion.com/docs/agent-integrations/codex
description: "Set up Straion in Codex so the agent gets the rules for each task instead of one long AGENTS.md file, and checks its work against them."
section: "Agent integrations"
order: 21
prev: claude-code-live-pane.md
next: github-copilot.md
---

# Enforce your rules in Codex

Set up Straion in Codex so the agent gets the rules for each task instead of one long `AGENTS.md` file, and checks its work against them.

Codex loads your `AGENTS.md` files at the start of a session, up to 32 KiB in total by default. Instructions past that limit are cut off. Straion has no such file. It gives Codex only the [rules](../concepts/rules-and-collections.md) that apply to the task, and asks for a verdict on each one.

## Prerequisites

- Codex 0.162.1 or later. Check with `codex --version`. On macOS, the ChatGPT desktop app also works, because it contains Codex.
- The Straion CLI, installed and logged in. See [Get started with Straion](../get-started/quickstart.md).
- git 2.54 or later. Straion uses it to check commits.
- Rules in your organization. To turn your `AGENTS.md` into rules, see [Import AGENTS.md, CLAUDE.md and Grok Build rules](../get-started/import-rules.md).

## Install

1. Run the setup for Codex:

   ```bash
   straion setup --agent codex
   ```

   To pick from a list of agents instead, run `straion setup`.
2. Turn on [Automode](../guides/automode.md) in your repository, so Codex looks up your rules in every session:

   ```bash
   straion config automode true
   ```
3. Start a new Codex session in your repository.
4. Trust the Straion hooks. Codex skips hooks from a plugin until you review them. In the Codex CLI, type `/hooks`, then review and trust the hooks from Straion. In the desktop app, open **Settings**, then **Hooks**.
5. Start another new session, so the hook that runs at session start takes effect.

## Verify

1. List the installed plugins:

   ```bash
   codex plugin list
   ```

   The list contains `straion`. If you only have the desktop app, look for Straion in its list of installed plugins.
2. In your repository, give Codex a small task that one of your rules covers. It runs `straion find-rules` before it changes code.
3. Check that Straion recorded the session:

   ```bash
   straion audit list
   ```

   Your session is at the top of the list.

## What the plugin adds

| Part | What it does |
| --- | --- |
| Skills | `$straion-implement` builds a feature with your rules. `$straion-check-compliance` checks a spec, a plan or code. `$straion-import-rules` imports your instruction files. `$straion-config` changes Straion settings. |
| Hooks | Run when a session starts, around patches and shell commands, and at the end of a turn. By default, they hold the turn while a rule has no verdict. |
| MCP server | The Model Context Protocol (MCP) server that Codex uses to record verdicts in the [audit trail](../concepts/audit-trail.md). |

Codex starts skills with `$`, not `/`.

If you fork a Codex session, the new session keeps the verdicts of the first one.

## Troubleshooting

- **Codex doesn’t look up rules, and nothing is recorded.** The hooks aren’t trusted. Type `/hooks` and trust them. Codex asks again when an update changes a hook, so check this after you update Straion.
- **Straion commands report `fetch failed` in the desktop app or the VS Code extension.** The Codex sandbox blocks network access. See [Codex works in the terminal, but the desktop app or VS Code extension reports `fetch failed`](../resources/troubleshooting.md#codex-works-in-the-terminal-but-the-desktop-app-or-vs-code-extension-reports-fetch-failed).
- **Codex follows an old version of a rule.** The rule is still in `AGENTS.md`. [Retire the old files](../get-started/import-rules.md#6-retire-the-old-files) after you import them.
- **Setup says that git is too old.** Upgrade to git 2.54 or later and run the setup again.

For other problems, see [Troubleshooting](../resources/troubleshooting.md).
