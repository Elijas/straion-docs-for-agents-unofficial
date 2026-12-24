---
title: "Manage access tokens"
source: https://straion.com/docs/administration/access-tokens
description: "Create, store, rotate and delete the access tokens that connect the Straion CLI and your CI pipelines to Straion."
section: "Administration"
order: 28
prev: scim-provisioning.md
next: ../reference/cli.md
---

# Manage access tokens

Create, store, rotate and delete the access tokens that connect the Straion CLI and your CI pipelines to Straion.

## Prerequisites

- A member account in a Straion organization.
- For organization access tokens: the **Admin** role.

## Choose the type of token

Use a personal access token on your own computer. Use an organization access token in CI.

|  | Personal access token | Organization access token |
| --- | --- | --- |
| Belongs to | One member | The organization |
| Use it for | The Straion CLI on your computer | CI pipelines and other automation |
| Works in | Every organization you belong to | Only the organization that created it |
| Who can create it | Every member | Admins |
| Starts with | `st_user_` | `st_org_` |

An organization access token doesn’t depend on one person. Your pipeline keeps working when that person leaves.

## Create a token

1. Open the page for your type of token:
   - Personal: open the user menu in the sidebar and select **Personal Access Token**, or go to [Personal Access Tokens](https://straion.app/settings/user-tokens).
   - Organization: click your organization name in the top-left corner and select **Organization Access Tokens**, or go to [Organization Access Tokens](https://straion.app/organization/tokens).
2. Click **Create New Token**.
3. Enter a **Name** that says where you use the token, such as `work-laptop` or `github-actions-rules-sync`.
4. Choose an **Expiration**: 7, 30, 60 or 90 days, or a custom date. The default is **No expiration**. Set a date, so that a forgotten token stops working.
5. Click **Generate token** and copy the token. The app shows it only once, because Straion stores only a hash of it.

Create one token for each place you use it. Then you can delete one without breaking the others.

## Store the token

### On your computer

Run the login command and paste your personal access token when the CLI asks for it:

```bash
straion login
```

The CLI saves the token in `~/.straion/credentials.json`. The file is not encrypted, but only your user account can read it. Don’t copy it to other machines and don’t commit it.

To remove the token from your computer, run `straion logout`. This doesn’t delete the token in Straion.

### In CI

Save the organization access token as a secret with the name `STRAION_API_KEY`. The CLI reads it from the environment, so you don’t need a login step. See [Run Straion in CI](../guides/run-in-ci.md).

Never put a token in a file in your repository, such as a workflow file.

## Rotate a token

Rotating replaces the token with a new one under the same name. There are two ways to do it.

### Replace it immediately

Use this when a token leaked.

1. Click **rotate** next to the token.
2. Copy the new token and update it everywhere you use it.

### Replace it without an interruption

Use this for planned changes, or when the new token must be valid for longer than 30 days.

1. Create a second token with the expiration you want.
2. Update the CI secret, or run `straion login` again on your computer.
3. Check that the new token works. See [Verify](#verify).
4. Delete the old token.

## Delete a token

Click **Delete** next to the token and confirm. Everything that uses the token loses access immediately. You can’t undo this.

Delete a token when you no longer use it. The **Last used at** column shows which tokens are still in use.

When an admin leaves your organization, rotate the organization access tokens that they had access to. These tokens belong to the organization, so they keep working after the person is gone.

## Verify

- **On your computer:** [run a test match](../resources/troubleshooting.md#check-that-straion-finds-your-rules). The command returns rules and no login error.
- **In CI:** run the sync job with the new token. Check that the job succeeds and the log shows `✓ Synced` or `✓ Already up to date`. The second message means Straion already has that commit.
- **In the Straion app:** reload the token page. Hover over the date under **Last used at** to check that the time matches your test. Rotating a token keeps its previous usage timestamp until you use the new token.

## Troubleshooting

- **You don’t see Organization Access Tokens in the menu.** Only admins see it. Ask an admin to create the token or to change your role.
- **The CLI worked before and now rejects the token.** The token expired, or someone rotated or deleted it. Check **Valid until** on the token page. Create a new token and run `straion login` again.
- **`No credentials for the straion cli found`.** You are not logged in, or the CI job doesn’t get `STRAION_API_KEY`. Run `straion login`, or check the secret in your CI system.
- **The CLI uses the wrong organization.**
  - With a personal access token, run `straion switch` on your computer. In CI, set `STRAION_ORG_ID` to the organization’s ID or subdomain.
  - An organization access token works only in the organization that issued it. The CLI ignores `STRAION_ORG_ID` for these tokens. Replace the `STRAION_API_KEY` secret with a token from the intended organization.
- **You lost the token.** Straion can’t show it again. Create a new token and delete the old one.

## Related

- [Run Straion in CI](../guides/run-in-ci.md): validate and sync your rules in a pipeline.
- [Manage members and roles](members-and-roles.md): make a member an admin.
- [CLI reference](../reference/cli.md): every `straion` command and option.
