---
title: "Enforce your rules in Claude Code"
source: https://straion.com/docs/agent-integrations/claude-code-rules
description: "Set up Straion in Claude Code so the agent gets the rules for each task, and Straion sends it back if it stops while a rule is still open."
section: "Agent integrations"
order: 19
prev: ../guides/run-in-ci.md
next: claude-code-live-pane.md
---

# Enforce your rules in Claude Code

Set up Straion in Claude Code so the agent gets the rules for each task, and Straion sends it back if it stops while a rule is still open.

Claude Code reads `CLAUDE.md`, `AGENTS.md` and the files in `.claude/rules/` as context. It can still miss or ignore an instruction in them. Straion gives Claude Code only the [rules](../concepts/rules-and-collections.md) that apply to the task, and asks for a verdict on each one.

## Prerequisites

- Claude Code 2.1.84 or later. Check with `claude --version`.
- The Straion CLI, installed and logged in. See [Get started with Straion](../get-started/quickstart.md).
- git 2.54 or later. Straion uses it to check commits.
- Rules in your organization. To turn your `CLAUDE.md` into rules, see [Import AGENTS.md, CLAUDE.md and Grok Build rules](../get-started/import-rules.md).

## Install

1. Run the setup for Claude Code:

   ```bash
   straion setup --agent claude-code
   ```

   To pick from a list of agents instead, run `straion setup`.
2. Turn on [Automode](../guides/automode.md) in your repository, so Claude Code looks up your rules in every session:

   ```bash
   straion config automode true
   ```
3. Start a new Claude Code session.

## Verify

1. List the installed plugins:

   ```bash
   claude plugin list
   ```

   The list contains `straion` and `straion-trail`, both enabled.
2. In your repository, give Claude Code a small task that one of your rules covers. It runs `straion find-rules` before it changes code.
3. Check that Straion recorded the session:

   ```bash
   straion audit list
   ```

   Your session is at the top of the list.

## What the plugin adds

| Part | What it does |
| --- | --- |
| Skills | `/straion-implement` builds a feature with your rules. `/straion-check-compliance` checks a spec, a plan or code. `/straion-import-rules` imports your instruction files. `/straion-config` changes Straion settings. |
| Hooks | Run when a session starts, around file edits and shell commands, and at the end of a turn. By default, they send the agent back if it stops while a rule has no verdict. |
| MCP server | The Model Context Protocol (MCP) server that Claude Code uses to record verdicts in the [audit trail](../concepts/audit-trail.md). |
| Live pane | Shows the audit trail next to the conversation while Claude Code works. Needs Claude Code 2.1.287 or later. See [Use the live pane in Claude Code](claude-code-live-pane.md). |

When Claude Code wants to ship a violation, it asks you first. You pick fix, accept or not applicable.

## Troubleshooting

- **Claude Code doesn’t look up rules.** Automode is off, or the session started before you turned it on. Run `straion config automode` to check, then start a new session.
- **A skill is missing.** Another skill in `~/.claude/skills` or in the `.claude/skills` folder of your repository has the same name. See [Agent setup finished, but skills are not available](../resources/troubleshooting.md#agent-setup-finished-but-skills-are-not-available).
- **Claude Code follows an old version of a rule.** The rule is still in `CLAUDE.md` or `.claude/rules/`. [Retire the old files](../get-started/import-rules.md#6-retire-the-old-files) after you import them.
- **Setup says that git is too old.** Upgrade to git 2.54 or later and run the setup again.

For other problems, see [Troubleshooting](../resources/troubleshooting.md).
