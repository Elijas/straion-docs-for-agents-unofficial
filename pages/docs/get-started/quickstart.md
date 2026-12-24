---
title: "Get started with Straion"
source: https://straion.com/docs/get-started/quickstart
description: "Set up Straion: install the CLI, import your rules, and connect your first AI coding agent in under five minutes."
section: "Get started"
order: 2
prev: ../../docs.md
next: import-rules.md
---

# Get started with Straion

Set up Straion: install the CLI, import your rules, and connect your first AI coding agent in under five minutes.

Straion keeps your coding agents aligned with your engineering standards.

## Prerequisites

- macOS or Windows.
- Node.js 22 or later.
- Permission to install the Straion CLI on your computer.
- One of these coding agents:
  - [Claude Code](https://www.anthropic.com/claude-code) 2.1.84 or later
  - [Codex](https://developers.openai.com/codex/cli) 0.162.1 or later
  - [Grok Build](https://cursor.com)
  - [GitHub Copilot](https://github.com/features/copilot)

## 1. Sign up

Create an account at [straion.app](https://straion.app/auth/signup).

## 2. Install the CLI and log in

Install the Straion CLI with your package manager. You can find more information in the [npm listing](https://www.npmjs.com/package/@straion/cli).

**npm**

```bash
npm install -g @straion/cli
```

**pnpm**

```bash
pnpm add -g @straion/cli
```

Now log in and start the setup:

```bash
straion
```

If you are not logged in yet, this starts the login flow and then walks you through setup.

To log in without prompts, for example on a build machine, pass a Personal Access Token instead:

```bash
straion --token <your-token>
```

Get a token from your [User Settings](https://straion.app/auth/login?redirectUrl=%2Fsettings%2Fuser-tokens) or the [Getting Started](https://straion.app/auth/login?redirectUrl=%2Fgetting-started) page. The token inherits your permissions and can be scoped with an expiration date.

The CLI configures your agent during setup. See the [agent setup guide](../resources/troubleshooting.md#check-agent-setup) for how to verify your installation.

## 3. Import rules

Setup offers to import your existing standards from files such as `AGENTS.md` and `CLAUDE.md`. Choose **Connect repository and import**.

Your rules then live as files on a branch in your own repository, and you review each change in a pull request. They are read-only in the Straion app, because git is the source of truth.

See [Import AGENTS.md, CLAUDE.md and Grok Build rules](import-rules.md) for each step of the import, and [Connect a rule source](../guides/connect-a-rule-source.md) to start without existing files.

## 4. Start using Straion

Straion extends your coding agent with skills: specialized workflows that validate code against your rules, break down specs into tasks, and check pull requests for compliance. Skills are invoked using slash commands (e.g. `/straion-implement`), which guarantees the skill is loaded before your agent starts working. Any text after the slash command provides context for what the skill should do. Your agent may also invoke skills automatically based on your prompt and other skills it has loaded.

Find ready-to-use prompts to get the most out of Straion in the [example prompts](../guides/example-prompts.md) guide.

## Troubleshooting

Having issues? Check the [troubleshooting guide](../resources/troubleshooting.md) or reach out to support via email at [support@straion.com](mailto:support@straion.com) or on [Discord](https://discord.gg/KjgK5EHP74).
