---
title: "Set up your organization"
source: https://straion.com/docs/administration/organization-setup
description: "Set up your Straion organization so your team shares one set of rules and logs in with the right access."
section: "Administration"
order: 24
prev: ../agent-integrations/grok-build.md
next: members-and-roles.md
---

# Set up your organization

Set up your Straion organization so your team shares one set of rules and logs in with the right access.

An organization holds your members, your [rules](../concepts/rules-and-collections.md) and your subscription. One person creates it and invites the others.

## Prerequisites

- A work email address, or a Google account.
- A git repository for your rules, and permission to push a new branch to it.
- For single sign-on: the enterprise plan and admin access to your identity provider.

## 1. Create the organization

1. Sign up at [straion.app](https://straion.app/auth/signup).
2. Enter an **Organization name** and click **Create and sign up**. Use the name of your company or team. Your team sees it in the invite.
3. If you signed up with a password, click the link in the confirmation email. You can’t invite anyone before that.

You are now the first admin of the organization. The 14-day free trial starts, and you don’t need a credit card.

## 2. Connect your rules

Do this before you invite your team, so that their agents get rules from the first day.

- You have files such as `AGENTS.md` or `CLAUDE.md`: [import them](../get-started/import-rules.md).
- You start without files: [connect a rule source](../guides/connect-a-rule-source.md).

Both ways put your rules on a branch in your own git repository.

## 3. Invite your team

1. Click your organization name in the top-left corner and open **User Management**.
2. Click **Invite Users**, enter the email addresses and click **Invite**.
3. New members join as **Editor**. To change that, choose their **Role** under **Organization Members** after they have joined.

| Role | Can do |
| --- | --- |
| **Editor** | Use the rules with a coding agent, and import, connect and sync rules. |
| **Admin** | Everything an editor can do. Also manage members, single sign-on, organization access tokens and billing. |

Give at least two people the **Admin** role. Then you keep access when one of them is away.

See [Manage members and roles](members-and-roles.md) for pending invites and deactivated members.

## 4. Connect your identity provider

This step is optional and needs the enterprise plan. Both settings are on the **Identity & provisioning** page.

1. [Set up SAML single sign-on](saml-sso.md), so members log in with their company account.
2. [Set up SCIM provisioning](scim-provisioning.md), so your identity provider adds and deactivates members for you.

## 5. Sync your rules from CI

Create an organization access token and add it to your CI system. Your pipeline then sends each merged rule change to Straion.

See [Run Straion in CI](../guides/run-in-ci.md) for the pipeline, and [Manage access tokens](access-tokens.md) for the token.

## 6. Choose a plan

Open **Billing** from the organization menu and choose a plan before the trial ends. The page shows the end date. See [Pricing](../../pricing.md) for what each plan includes.

## Verify

1. Open **User Management**. Each person you invited is listed under **Organization Members** with the right role.
2. Open the **Rules** page. It shows your collections.
3. Ask one member to [install the Straion CLI](../get-started/quickstart.md) and [run a test match](../resources/troubleshooting.md#check-that-straion-finds-your-rules). The output lists rules from your collections.

## Troubleshooting

- **The organization menu doesn’t show User Management.** You are an editor. Ask an admin to change your role.
- **You can’t invite users.** Confirm your email address first. **User Management** shows a message until you do. Check your spam folder for the email.
- **An invite expired.** An invite is valid for 14 days. Click **Resend Invite** in **User Management**.
- **A team member signed up separately and created their own organization.** Send a new invite so they can join with their existing account.
  1. Open **User Management** and check **Organization Invites**. If an invite from before they signed up is still listed, click **Delete** and confirm. **Resend Invite** still sends them to the signup page.
  2. Click **Invite Users**, enter the email address they signed up with and click **Invite**.
  3. Ask them to click **Accept invite** in the new email.
- **`straion find-rules` says your organization does not have access to this feature.** Your trial or plan doesn’t include it. See [Troubleshooting](../resources/troubleshooting.md#straion-find-rules-says-your-organization-does-not-have-access-to-this-feature).
