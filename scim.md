---
title: Bidease provisioning with Okta (SCIM)
---

# Bidease provisioning with Okta (SCIM)

Okta creates, updates and deactivates your people's Bidease accounts, so removing someone in Okta removes their Bidease access without a separate request.

## Prerequisites

- [Single sign-on](sso.md) set up, with your **Bidease SSO connection ID** entered on the application's **General** tab.
- Okta Lifecycle Management in your Okta plan.
- Nobody assigned to the Bidease application yet.

## Supported features

- **Create users**: assigning a person to Bidease in Okta creates their Bidease account.
- **Update user attributes**: changes to a person's first and last name in Okta update their Bidease account.
- **Deactivate users**: unassigning or deactivating a person in Okta deactivates their Bidease account within seconds. Their next sign-in is refused at once; a session that is already open ends within one hour at most.
- **Reactivate users**: assigning the person again reactivates the same account, with the roles it had. Ask your account manager to change them if needed.

Not supported: group push, importing groups, roles from Okta, password sync.

## Attributes

| Okta | SCIM | Bidease |
|---|---|---|
| Username (the e-mail address) | `userName` | sign-in address, on one of your linked domains |
| Primary e-mail | `emails` | contact address |
| First name | `name.givenName` | first name |
| Last name | `name.familyName` | last name |

If a person's e-mail address changes, tell your account manager so it is changed in Bidease as well.

A provisioned person sees no data until your account manager adds them to your company with a role.

## Configuration steps

If you set up Bidease [before the catalog listing](custom-app.md), provisioning is configured there.

1. Ask your account manager for a provisioning token. It is a secret: keep it out of shared channels. It is valid for up to a year; Bidease sends a new one before it expires and revokes it at your request.
2. In the Bidease application in Okta open the **Provisioning** tab and click **Configure API Integration**.
3. Check **Enable API integration**, paste the token into **API Token**, clear **Import Groups** (Bidease takes no groups), click **Test API Credentials**, then **Save**.
4. Under **Provisioning** → **To App** click **Edit** and turn on **Create Users**, **Update User Attributes** and **Deactivate Users**. Clear **Set password when creating new users** and leave **Sync Password** off: Bidease keeps no passwords for your people. **Save**. Without **Deactivate Users**, unassigning a person in Okta does not remove their Bidease access.
5. On the **Sign On** tab check that **Application username format** is **Email**.
6. Assign one person first on the **Assignments** tab. Within a minute they appear in Bidease; tell your account manager, who checks the sign-in with them.
7. Then assign your group. Okta provisions its members within a minute.

## Known issues

- A person who already has a Bidease account with a password on your domain cannot be provisioned until Bidease moves that account to your Okta. Tell your account manager before you start; your people keep their Bidease roles and data.
- Deactivation keeps the account, so its history stays readable; it is not deleted.

## Troubleshooting

| What you see | Cause | What to do |
|---|---|---|
| **Test API Credentials** fails | Wrong or expired token, or wrong SSO connection ID | Check the SSO connection ID on the **General** tab; ask for a new token |
| Okta: "Matching user not found", nobody created | **Create Users** is off | Turn it on under **To App** and retry the assignment |
| Okta: the user already exists | That address already has a Bidease account | Contact your account manager (see "Known issues") |
| Unassigned person still has a Bidease account | **Deactivate Users** is off | Turn it on, then unassign the person again |
| A provisioned person gets an invitation e-mail from Bidease | The account is being linked to your Okta, which takes up to two minutes | Ignore the e-mail, wait two minutes, then sign in again |

Okta shows provisioning errors on the application's **Tasks** page and in the System Log.

Help: <support@bidease.com>
