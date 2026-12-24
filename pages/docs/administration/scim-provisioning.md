---
title: "Set up SCIM provisioning"
source: https://straion.com/docs/administration/scim-provisioning
description: "Set up SCIM provisioning so your identity provider creates, updates and deactivates Straion members for you."
section: "Administration"
order: 27
prev: saml-sso.md
next: access-tokens.md
---

# Set up SCIM provisioning

Set up SCIM provisioning so your identity provider creates, updates and deactivates Straion members for you.

System for Cross-domain Identity Management (SCIM) is a standard that identity providers (IdPs) use to manage accounts in other apps. Straion supports SCIM 2.0. It works with Okta, Microsoft Entra ID, OneLogin, JumpCloud and any other SCIM 2.0 provider.

SCIM manages the accounts. [SAML single sign-on (SSO)](saml-sso.md) logs people in.

## Prerequisites

- The enterprise plan. On other plans, the SCIM form is read-only.
- The **Admin** role in your Straion organization.
- Admin access to your IdP.
- A Straion application in your IdP that supports SCIM. You can reuse the application you created for [SAML single sign-on](saml-sso.md) if it supports provisioning. For OneLogin, [check the connector](#onelogin) first.

## 1. Create the SCIM connection in Straion

1. Click your organization name in the top-left corner and open **Identity & provisioning**.
2. Scroll to **SCIM provisioning**.
3. Enter a **Name**, for example “Okta”.
4. Under **SCIM Connection Type**, select your provider. If it is not in the list, select **Generic SCIM v2.0**.

   ![The SCIM provisioning form with the connection type list open, showing Entra ID, OneLogin, Okta, JumpCloud and Generic SCIM v2.0](https://straion.com/.netlify/images?url=_astro%2F01-connection-types.sjWhLOyO.jpg&w=3832&h=2544&dpl=6b2c03fb54a243b061b32009)
5. Click **Create SCIM Connection**. Straion shows the two values your IdP needs:

   - **SCIM Endpoint**: the URL your IdP sends its requests to.
   - **SCIM Secret**: the bearer token that authenticates those requests. Treat it like a password.

   ![The SCIM connection with the SCIM Endpoint, the hidden SCIM Secret and their copy buttons](https://straion.com/.netlify/images?url=_astro%2F02-endpoint-and-secret.Csvi6YC2.jpg&w=3832&h=2544&dpl=6b2c03fb54a243b061b32009)

Keep this page open. You copy both values into your IdP in the next step.

## 2. Connect your identity provider

Follow the steps for your provider: [Okta](#okta), [Microsoft Entra ID](#microsoft-entra-id), [OneLogin](#onelogin), or [JumpCloud and other providers](#jumpcloud-and-other-scim-20-providers).

### Okta

1. Open your Straion application in the Okta Admin Console.
2. On the **General** tab, click **Edit** in **App Settings**. Turn on **SCIM provisioning** and save. A **Provisioning** tab appears.
3. On the **Provisioning** tab, click **Edit** under **SCIM Connection** and enter these values:

   | Okta field | Value |
   | --- | --- |
   | SCIM connector base URL | Your **SCIM Endpoint** from Straion |
   | Unique identifier field for users | `userName` |
   | Supported provisioning actions | **Push New Users** and **Push Profile Updates** |
   | Authentication Mode | **HTTP Header** |
   | Authorization (Bearer) | Your **SCIM Secret** from Straion |
4. Click **Test Connector Configuration**. When the test passes, save.
5. Under **Provisioning**, open **To App**. Turn on **Create Users**, **Update User Attributes** and **Deactivate Users**, then save.
6. Open **Assignments**. Okta marks people assigned before you enabled provisioning with a warning. Click **Provision Users** to send those accounts to Straion.
7. Assign any additional people or groups. Okta provisions new assignments automatically.

### Microsoft Entra ID

Microsoft Entra ID was called Azure AD before.

1. Open your Straion enterprise application in the [Entra admin center](https://entra.microsoft.com).
2. Open **Provisioning** and set the mode to **Automatic**.
3. Under **Admin Credentials**, enter these values:

   | Entra field | Value |
   | --- | --- |
   | Tenant URL | Your **SCIM Endpoint** from Straion |
   | Secret Token | Your **SCIM Secret** from Straion |
4. Click **Test Connection**. When the test passes, save.
5. Under **Users and groups**, assign people or groups.
6. Click **Start provisioning**.

Entra ID syncs about every 40 minutes. To add one person right away, use **Provision on demand**.

### OneLogin

If you use **SAML Custom Connector (Advanced)** for sign-in, keep it. It has no SCIM settings, so you need a separate application for provisioning.

1. In the OneLogin admin portal, open **Applications** and select your **SCIM Provisioner with SAML** application for Straion. If you don’t have one, click **Add App**, search for **SCIM Provisioner with SAML** and add it.
2. On the **Configuration** tab, enter these values:

   | OneLogin field | Value |
   | --- | --- |
   | SCIM Base URL | Your **SCIM Endpoint** from Straion |
   | SCIM Bearer Token | Your **SCIM Secret** from Straion |
3. Click **Save**, then **Enable** to turn on the API connection.
4. On the **Provisioning** tab, turn on **Enable provisioning**. Select the actions that need admin approval. For a fully automatic sync, select none.
5. Assign people to the provisioning application. If you use separate applications, make sure each person also has access to the sign-in application.

### JumpCloud and other SCIM 2.0 providers

1. Open the SCIM settings of your Straion application in your IdP.
2. Enter these values. The field names differ between providers.

   | Setting | Value |
   | --- | --- |
   | Base URL or tenant URL | Your **SCIM Endpoint** from Straion |
   | Authentication | HTTP header with a bearer token |
   | Bearer token | Your **SCIM Secret** from Straion |
   | Unique identifier | `userName`, set to the person’s email address |
3. Test the connection if your provider offers a test, then save.
4. Assign people to the application.

## Verify

1. Assign a test account without admin access to the provisioning application in your IdP. Wait for the sync to finish.
2. In Straion, click your organization name and open **User Management**. Clear **Show deactivated members** to see only active members.
3. Find the test account under **Organization Members**. Check that **Provisioned by SCIM** marks it as a SCIM member.
4. Unassign the test account in your IdP and wait for the next sync.
5. Refresh **User Management**. With **Show deactivated members** cleared, confirm that the account is gone. Select the checkbox again to see the deactivated account.

## What SCIM syncs

| Change in your IdP | Result in Straion |
| --- | --- |
| Assign a person | Straion creates their account and adds them to your organization. An existing member with the same email address becomes a SCIM member. |
| Change their name | Straion updates the name. |
| Unassign or deactivate them | Straion deactivates the member. They lose access to your organization. |
| Assign them again | Straion reactivates the member. |

- **Seats**: your seat count follows the number of active members. SCIM changes it automatically.
- **Groups**: Straion does not sync groups. If you assign a group, its people become individual members.
- **Email addresses**: Straion finds members by email address. Changing an address while the person is still assigned can leave both accounts active. Follow the [steps to change an email address](#change-an-email-address).
- **Manual changes**: you can’t change the role of a SCIM member or deactivate them in the Straion app. Deactivate them in your IdP.

## Change an email address

1. Unassign the person from the provisioning application in your IdP. Wait for the sync to finish.
2. Refresh **User Management** in Straion and clear **Show deactivated members**. Confirm that the old address no longer appears before you continue.
3. Change the email address in your IdP and assign the person again.
4. After the next sync, refresh the active member list. Check that only the new address appears and verify the member’s role.

## Replace the SCIM secret

Deleting the connection removes the links between your IdP and existing Straion members. Members keep their access. Before you start, make sure you have a test account without admin access that the current connection has already provisioned.

1. On **Identity & provisioning**, click **Delete SCIM Connection**. The old secret stops working immediately.
2. [Create a new connection](#1-create-the-scim-connection-in-straion).
3. Copy the new **SCIM Endpoint** and the new **SCIM Secret** into your IdP. Both values change.
4. In your IdP, reprovision all existing assignments against the new connection. Check the provisioning logs for failures.
5. [Verify deactivation](#verify) with the test account from the old connection. Start at step 2. A successful connection test alone doesn’t confirm that your IdP can deactivate existing members.

## Troubleshooting

- **The connection test fails with `401 Unauthorized`.** The secret does not match. Copy the **SCIM Secret** again with the copy button. See [The IdP’s connection test fails with 401 Unauthorized](../resources/troubleshooting.md#the-idps-connection-test-fails-with-401-unauthorized).
- **Your IdP reports `User already exists`.** The person was already provisioned through this connection. See [“User already exists” when assigning someone](../resources/troubleshooting.md#user-already-exists-when-assigning-someone).
- **A SCIM member can’t log in with SSO.** The email address from SCIM and the one from SAML are different. See [A provisioned user can’t log in with SSO](../resources/troubleshooting.md#a-provisioned-user-cant-log-in-with-sso).
- **You can’t find Identity & provisioning.** Only members with the **Admin** role see it. Ask an admin of your organization.
- **You can’t edit the SCIM form.** Your organization is not on the enterprise plan.

For other problems, see [SCIM provisioning troubleshooting](../resources/troubleshooting.md#scim-provisioning).
