---
title: "CLI reference"
source: https://straion.com/docs/reference/cli
description: "Reference for every Straion CLI command: login, logout, setup, and import-rules, with the options and flags each command accepts."
section: "Reference"
order: 17
prev: ../administration/scim-provisioning.md
next: rule-file-format.md
---

# CLI reference

A complete reference for the `straion` CLI. Install it with `npm install -g @straion/cli`. See the [Getting Started](../get-started/quickstart.md) guide for full setup instructions.

---

## `straion`

Running `straion` with no subcommand opens the interactive dashboard. If you are not logged in, it starts the login flow. If you are already logged in, it shows your current status and next steps.

```text
straion
```

---

## `straion login`

Authenticate with your Personal Access Token. On success, credentials are stored securely on your machine and the selected organization is set as the default.

```text
straion login [options]
```

**Options**

| Option | Description |
| --- | --- |
| `--org <subdomain>` | Organization subdomain to activate after login. Skips the org selection prompt |

**Examples**

```bash
# Interactive login
straion login

# Select org in one step
straion login --org acme
```

---

## `straion logout`

Clear stored credentials and reset the active organization.

```text
straion logout
```

---

## `straion setup`

Configure your coding agents (Claude Code, Codex, Grok Build, GitHub Copilot, etc.) to use Straion. Runs an interactive wizard that installs the required skills and hooks for each agent you select.

```text
straion setup
```

---

## `straion import-rules`

Extract rules from the current repository’s instruction files and upload them as structured collections. This command is normally invoked for you by the `/straion-import-rules` agent skill rather than run by hand. Requires a git repository with an `origin` remote.

```text
straion import-rules [options]
```

Without options, the command reads collections from stdin as NDJSON: one collection per line, each with its rules in a `rules` array. It validates them the same way as the files of a connected rules repository, then uploads them.

**Options**

| Option | Description |
| --- | --- |
| `--precheck` | List the rules already imported for this repository and exit. Run it before importing to avoid duplicates |
| `--force` | Replace the rules already imported for this repository, including any you have grouped in folders |

**Examples**

Check whether this repository already has imported rules:

```bash
straion import-rules --precheck
```

Upload collections that were extracted into a file:

```bash
straion import-rules < collections.ndjson
```

---

## `straion source repo connect`

One-time setup for storing your rules as code in your own git repository. Creates and pushes a dedicated `straion/rules/v1` branch, moves any previously imported rules from this repo onto it, registers the repository as a synced rule source, and runs the first sync. Run it from inside a checkout of the repository. Requires git 2.42 or newer and a configured git identity.

```text
straion source repo connect [options]
```

**Options**

| Option | Description |
| --- | --- |
| `--sample` | Seed an empty repository with an example collection to show the layout |
| `--remote <name>` | Use a remote other than `origin` |

**Examples**

```bash
# Connect the current repository
straion source repo connect

# Connect and seed an example collection
straion source repo connect --sample
```

---

## `straion source repo sync`

Read the `straion/rules/v1` branch and upload the current rules to Straion. Collections can sit directly under `rules/` or inside grouping folders at any depth; see [Rule file format](rule-file-format.md) for the layout. Run it in CI on every change to the rules branch. It reads the access token from the `STRAION_API_KEY` environment variable, so no interactive login is needed.

```text
straion source repo sync [options]
```

**Options**

| Option | Description |
| --- | --- |
| `--dry-run` | Validate every rule and collection and print the results without uploading. Exits non-zero if any file is invalid |
| `--remote <name>` | Use a remote other than `origin` |

**Examples**

```bash
# Upload the current rules
straion source repo sync

# Validate locally without uploading
straion source repo sync --dry-run
```

---

## `straion switch`

Change the active organization. With no flags, an interactive selector is shown.

```text
straion switch [--org <subdomain>]
```

**Options**

| Option | Description |
| --- | --- |
| `--org <subdomain>` | Organization subdomain to switch to directly. Skips the interactive selector |

**Examples**

```bash
# Interactive org selector
straion switch

# Non-interactive
straion switch --org acme
```

---

## Global Options

These options are available on every command.

| Option | Description |
| --- | --- |
| `--version` | Print the installed CLI version |
| `--help` | Show help for any command |
| `--token <token>` | Personal Access Token. Use this to pass a token directly without logging in |
