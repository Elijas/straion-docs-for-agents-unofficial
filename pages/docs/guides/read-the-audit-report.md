---
title: "Read the audit report"
source: https://straion.com/docs/guides/read-the-audit-report
description: "Read the audit report for a session, choose the audit mode, and set up your coding agent for the audit trail."
section: "Guides"
order: 12
prev: automode.md
next: ../agent-integrations/claude-code-live-pane.md
---

# Read the audit report

Read the audit report for a session, choose the audit mode, and set up your coding agent for the audit trail.

For how the audit trail works, what the agent decides, and when Straion asks you, see [Audit trail](../concepts/audit-trail.md).

## Prerequisites

- The Straion CLI is installed and set up for your coding agent. See [Get started with Straion](../get-started/quickstart.md).
- A coding agent from [Supported agents](#supported-agents).

## Reading the report

The trail lives on your machine, one file per session. Two commands read it.

List your sessions, newest first:

```bash
straion audit list
```

Read one session by its id, or by the first few characters if they’re unique:

```bash
straion audit view 9f3c
```

The report is plain Markdown on stdout, so you can save it or post it on a pull request:

```bash
straion audit view 9f3c > audit-report.md
straion audit view 9f3c | gh pr comment 42 --body-file -
```

The report opens with the session, the agent, the repo and the time. Then it lists each `find-rules` call with the rules it returned and their state, then the totals. Open rules are repeated in an **Issues** section, worst first, so you see what’s unresolved without reading everything. Every accepted violation shows its reason and whether a person was asked.

In Claude Code you can also follow the trail while the agent works, in the [live pane](../agent-integrations/claude-code-live-pane.md).

## Audit mode setting

The `audit.mode` setting has three values:

| Mode | Records decisions | Asks you | Holds the turn |
| --- | --- | --- | --- |
| `gate` | Yes | Yes | Yes |
| `trail` | Yes | No | No |
| `off` | No | No | No |

`gate` is the default, and the Straion plugin sets it up for you. To change it on your machine, edit `~/.straion/config.json`:

```json
{ "audit": { "mode": "trail" } }
```

To set it for everyone in your organization, set the `STRAION_AUDIT_MODE` environment variable, for example in your coding agent’s managed settings, which developers can’t edit. The variable overrides the config file.

Be careful with `trail`. It sounds like the same record without the interruptions, but you’ll get far fewer decisions. Agents record decisions because Straion won’t let them finish until they do. In `trail` nothing holds the turn, so agents mostly skip it, and many rules end the session without one. The decisions that do get recorded were never shown to a person, including accepted violations. The report’s Mode line says asking was off on this machine, so nobody mistakes that for a lapse.

## In CI and unattended runs

With nobody there to approve, nothing gets approved. On a headless run in `gate` mode, the agent can fix a violation but can’t accept one. Either the work meets the rules, or it comes back to a person.

## Supported agents

The gate works in **Claude Code**, **Codex**, **Grok Build**, and **GitHub Copilot** (with the Copilot CLI installed).
