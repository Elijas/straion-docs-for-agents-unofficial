---
title: "Troubleshooting"
source: https://straion.com/docs/resources/troubleshooting
description: "Solutions to common Straion issues: agent setup checks, missing rules, network, certificate and Codex sandbox errors, hook timeouts, blocked commits, skills that do not show up after setup, and SAML SSO and SCIM provisioning errors."
section: "Resources"
order: 20
prev: ../reference/binding-file-format.md
next: changelog.md
---

# Troubleshooting

Solve common Straion issues: agent setup checks, missing rules, network, certificate and Codex sandbox errors, hook timeouts, blocked commits, skills that do not show up after setup, and SAML SSO and SCIM provisioning errors.

## Prerequisites

- Access to one or more of these coding agents: Claude Code (minimum version 2.1.84), Codex (minimum version 0.162.1), Grok Build, or GitHub Copilot
- A Straion account
- MacOS/Windows and Node.js v22+
- Sufficient permissions on your computer to install the Straion CLI

## Check Agent Setup

Before connecting Straion, verify your coding agent CLI is installed. Run the command for your agent:

| Agent | Check command | Supported version |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/setup) | `claude --version` | > 2.1.84 |
| [GitHub Copilot](https://docs.github.com/copilot/how-tos/set-up/install-copilot-cli) | `copilot --version` | > 1.0.0 |
| [Codex](https://developers.openai.com/codex/cli) | `codex --version` | > 0.162.0 |
| [Grok Build](https://cursor.com/docs/cli/installation) | `agent --version` | > 3.0.0 |

If a command is not found, follow the install guide linked in the table above.

## Firewall Issues

Some corporate or network firewalls may block outbound requests from the Straion CLI. If you’re seeing connection errors or timeouts, check with your network administrator to ensure that outbound HTTPS traffic to Straion’s services is allowed.

## Permission Issues

Double-check your user token or generate a new one in the [User Settings](http://straion.app/auth/login?redirectUrl=%2Fsettings%2Fuser-tokens). The token inherits your permissions and can be scoped with an expiration date.

## Common issues

### Check that Straion finds your rules

The agent can give findings that look plausible even when Straion returned no rules. Check that Straion works before you trust the results.

Run a rule match yourself in the repository. Describe a task that your rules cover:

```bash
straion find-rules --title "<task-title>" --body "<task-description>"
```

- `<task-title>`: a short title for the task, such as `Add input validation`.
- `<task-description>`: what the task changes, such as `Validate the email field of the signup form`.

Pick a task that matches your own rules. If your rules cover API security, for example, describe a change to an API endpoint. A task that none of your rules cover returns no rules, even when Straion works.

The output starts with a `Rules for:` line that names the repository, followed by the matched rules. An error here means the agent got no rules either. The sections below cover the common errors.

To see what happened in an earlier session, list your sessions and open the audit report of one:

```bash
straion audit list
straion audit view <session-id>
```

- `<session-id>`: the session id from `straion audit list`, or a unique prefix of it, such as `9f3c`.

The Straion CLI writes a log file per day to `~/.straion/logs/` (`%USERPROFILE%\.straion\logs\` on Windows). Send the file to [support@straion.com](mailto:support@straion.com) if you need help.

### `straion find-rules` fails with `Error: fetch failed` on a corporate network

Many corporate networks inspect HTTPS traffic with their own root certificate authority (CA). Node.js does not trust that CA by default, so the Straion CLI cannot reach the Straion servers. A `curl` call to the same address often fails with a certificate error as well.

Upgrade Node.js to 22.19 or newer and the Straion CLI to the latest version:

```bash
npm install -g @straion/cli@latest
```

The Straion CLI then trusts the CAs in your operating system’s certificate store. If your root CA is not in that store, or you cannot upgrade Node.js, point Node.js at the CA file:

```bash
export NODE_EXTRA_CA_CERTS=<path-to-root-ca>
```

- `<path-to-root-ca>`: the absolute path to your organization’s root CA certificate as a PEM file. Your IT department can provide it.

On Windows, set `NODE_EXTRA_CA_CERTS` as a user environment variable in the system settings. Then restart your terminal and your agent.

### Codex works in the terminal, but the desktop app or VS Code extension reports `fetch failed`

Codex runs the agent’s shell commands in a sandbox. In `workspace-write` mode, the sandbox blocks network access and writes outside the project folder. Straion needs both: `straion find-rules` calls the Straion servers, and Straion writes the audit trail to `~/.straion/audit`.

The Codex desktop app and the VS Code extension read their sandbox settings from `~/.codex/config.toml` (`%USERPROFILE%\.codex\config.toml` on Windows). Add these lines:

```toml
[sandbox_workspace_write]
network_access = true
writable_roots = ["<home>/.straion/audit"]
```

- `<home>`: the absolute path to your home directory, such as `/Users/alex` or `C:/Users/alex`.

Restart Codex afterwards.

`network_access` cannot be limited to single domains. It lets every shell command in the sandbox reach the internet, not only Straion. Check with your security team before you turn it on.

### Hooks log `checkpoint not written`

Straion’s hooks record which files the agent’s shell commands changed. Security software that scans every git call can slow this down until the hook runs out of time.

Upgrade the Straion CLI to the latest version:

```bash
npm install -g @straion/cli@latest
```

Since version 0.1.28, hooks run fewer git commands and get 15 seconds instead of 5. If the message still appears, check how many changed and untracked files the repository has:

```bash
git status --short
```

Thousands of files slow every checkpoint. Add build output and other generated files to `.gitignore`. If that does not help, send the log file from `~/.straion/logs/` to [support@straion.com](mailto:support@straion.com). It names the step that ran out of time.

### The agent does not look up rules on its own

Without Automode, the agent looks up rules only when you start a skill such as `/straion-implement`. With a normal prompt, it often skips the lookup, and Straion has nothing to check.

Turn on Automode in the repository:

```bash
straion config automode true
```

Start a new agent session afterwards. To turn it on for all repositories or for your whole organization, see [Automode](../guides/automode.md).

### `straion find-rules` says your organization does not have access to this feature

Your organization’s plan does not include rule matching, for example because the trial has ended. The message includes a link. If you manage billing, the link opens the subscription page. Otherwise, it asks an organization admin to upgrade.

To extend a trial, contact [support@straion.com](mailto:support@straion.com).

### An unattended run ends with an open rule

With `audit.mode` set to `gate`, the agent can fix a violation but cannot accept one. Accepting needs a person. In CI or another run without a person, the turn ends with the rule still open. This is intended: the work either meets the rules or comes back to a person.

If a run must finish without a person, set the audit mode to `trail` for that run:

```bash
export STRAION_AUDIT_MODE=trail
```

In `trail` mode, nothing holds the turn, and agents record far fewer verdicts. See [Audit mode setting](../guides/read-the-audit-report.md#audit-mode-setting) before you use it.

### Git refuses the agent’s commit

Straion’s pre-commit hook refuses a commit by the agent while a rule with `gate: deny` is still open, marked for fixing, or stale. The message names each rule and the step that settles it. Commits outside an agent session are not affected.

A verdict goes stale when a file it covers changes again. The agent then has to check the rule again and record a new verdict. Ask the agent to settle each rule the message names, then commit again. See [Audit trail](../concepts/audit-trail.md) for how verdicts are settled.

### Results vary a lot between runs

Small models, such as Claude Haiku, vary more from run to run. They look up fewer of the relevant rules and skip more of the fixes they plan. Sometimes they record a rule as compliant when the code breaks it. Use a larger model, such as Claude Sonnet or Claude Opus, for work with Straion.

### Agent setup finished, but skills are not available

First, upgrade your agent to a supported version (see the table above) and run `straion setup` again.

If the skills are still missing in Claude Code, check for a name collision. Straion installs its skills into `~/.claude/skills`, the directory Claude Code scans for user-level skills:

```text
~/.claude/skills/
├── straion-import-rules
├── straion-check-compliance
└── straion-implement
```

Setup skips any name that is already taken, so an unrelated skill called `straion-implement` silently blocks ours. Rename or remove the conflicting directory and run `straion setup` again.

A skill in your repository shadows a user-level skill of the same name. If `.claude/skills/` in the project defines one of the names above, the project copy wins. Rename it, or remove it if it was a leftover.

### The agent lists a skill twice, or under an old name

Straion skills used to live inside the plugin directory, where Claude Code loaded them under a `straion:` prefix. They now live in `~/.claude/skills` and carry a `straion-` prefix in the name itself:

| Old | New |
| --- | --- |
| `/straion:import-rules` | `/straion-import-rules` |
| `/validating-rules` | `/straion-check-compliance` |
| `/developing-with-rules` | `/straion-implement` |

Run `straion setup` to pick up the new set. Setup also deletes the copies an earlier install left inside the plugin, which is what caused the duplicates. The plugin itself stays: it still provides Straion’s hooks.

Start a fresh agent session afterwards, since skills are loaded at session start.

## SAML SSO

Setup steps live on the [SAML SSO](../administration/saml-sso.md) page.

### “The connection is not setup for login. Please contact your organization admin!”

No SAML connection exists for that subdomain. Check the spelling (the subdomain is the slug in your workspace URL: `acme` for `acme.straion.app`) and confirm the connection exists on the Identity & provisioning page.

### “User not part of organization”

SSO authenticated the user, but they aren’t a member of your Straion organization yet. [Invite them](../administration/members-and-roles.md) or provision them via [SCIM](../administration/scim-provisioning.md) first. The email address in your IdP must match their Straion account email exactly.

### “SAML connection could not be created / updated”

Straion couldn’t fetch or parse the metadata. Two common causes:

- The **metadata URL** isn’t reachable from Straion’s servers (e.g. it requires an authenticated session). Download the XML and paste it instead. Clear the Metadata URL field, because a filled URL takes precedence over pasted XML.
- The **pasted XML is incomplete or was reformatted** by an editor. Re-download the metadata from your IdP and paste it unmodified.

### Login loops back to the login page

The assertion was rejected. Verify the **Audience URI** in your IdP exactly matches the value shown in Straion (including the scheme, no trailing slash) and that the NameID is the user’s email address.

## SCIM provisioning

Setup steps live on the [SCIM provisioning](../administration/scim-provisioning.md) page.

### The IdP’s connection test fails with 401 Unauthorized

The bearer token doesn’t match. Copy the **SCIM Secret** again (use the copy button. A revealed secret can be mis-selected) and make sure the authentication mode is *HTTP Header / Bearer token*. If the connection was deleted and recreated in Straion, the old secret is no longer valid.

### “User already exists” when assigning someone

The user was already provisioned through this connection, usually after retrying a partially failed assignment. Unassign and re-assign them, or check whether they already appear in User Management.

### A provisioned user can’t log in with SSO

SCIM and SSO match users by **email address**. Make sure the email your IdP sends via SCIM is the same one used as the SAML NameID (see [SAML SSO](../administration/saml-sso.md)).

### Deprovisioned users still appear in User Management

They’re deactivated, not deleted. Access is already revoked. The default member list hides them; enable the *show deactivated* toggle to see them.

### Groups from my IdP aren’t showing up in Straion

Straion doesn’t sync groups yet. Assigning a group in your IdP provisions its members as individual users. The members get access, but the group itself isn’t created in Straion.

If you’re running into an issue, reach out to support via email at [support@straion.com](mailto:support@straion.com) or on [Discord](https://discord.gg/KjgK5EHP74) and we’ll help you get unblocked.
