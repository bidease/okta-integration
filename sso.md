---
title: Bidease single sign-on with Okta
---

# Bidease single sign-on with Okta

Your people sign in to Bidease through your Okta, under your Okta's sign-in and multi-factor policies. Access is granted and removed in Okta.

## Prerequisites

- An Okta administrator who can add applications.
- Your Bidease account manager, or <support@bidease.com>, told that you want single sign-on, with every e-mail domain your people use (for example `example.com` and `example.co.uk`). Bidease links these domains to your Okta after confirming them with you in writing.
- Each person's Okta username is their e-mail address on one of those domains (Okta's default).
- A way to share a secret once, such as a one-time link from your password manager. Never send a secret by e-mail or chat.

## Supported features

- **SP-initiated SSO**: the sign-in process is initiated from <https://ui.bidease.com>. A person enters their work e-mail address and is sent to your Okta.
- **IdP-initiated SSO**: a person clicks the Bidease tile on their Okta dashboard and lands in Bidease signed in.
- **Single sign-on enforced for your domains**: once your domains are linked, addresses on them can sign in only through your Okta. Bidease has no password, password reset or e-mail sign-in for these addresses, administrators included.
- **Access by assignment**: only people assigned to the Bidease application in Okta can sign in.

Not supported:

- Just-in-time provisioning: people get Bidease access through [provisioning](scim.md) and your account manager, not by signing in.
- Single logout: signing out of Okta does not sign a person out of Bidease.

## Security

- **Multi-factor authentication and conditional access** are those of the authentication policy you attach to the Bidease application in Okta. Bidease adds no second factor of its own for your domains.
- **Removing access**: with [provisioning](scim.md), unassigning or deactivating a person in Okta refuses their next sign-in at once, and a Bidease session that is already open ends within one hour at most. Without provisioning, tell your account manager about every leaver: Bidease deactivates the account by hand.
- **Roles inside Bidease** (which advertisers and reports a person sees) are set by your account manager on your request, not by Okta groups.
- **Your data** belongs to your company account: removing a person does not delete campaigns or reports.
- **If your Okta is unavailable or misconfigured** your people cannot sign in to Bidease, since there is no password fallback. Contact your account manager.

## Configuration steps

If **Bidease** is not in your Okta's app catalog yet, follow [setup before the catalog listing](custom-app.md) instead.

1. In the Okta Admin Console go to **Applications** → **Applications** → **Browse App Catalog**, search for **Bidease** and click **Add Integration**.
2. Leave **Bidease SSO connection ID** empty for now; you receive it in step 5. Click **Done**.
3. On the **Sign On** tab copy the **Client ID** and **Client secret**.
4. Send to Bidease:
   - your Okta domain, for example `https://example.okta.com`;
   - the client ID, in a normal message;
   - the client secret, through a one-time link only.
5. Bidease links your domains to your Okta and replies with your **Bidease SSO connection ID**. On the **General** tab click **Edit**, enter it, and **Save**. The dashboard tile and provisioning both use it. If you use provisioning, continue with the [provisioning guide](scim.md) before assigning anyone.
6. On the **Assignments** tab assign the group of people who should use Bidease. We recommend one group, for example `Bidease users`.

Your account manager then adds these people to your company in Bidease with their roles. With provisioning, a person can be added once Okta has provisioned them; without it, after their first sign-in.

## Sign in

From the Okta dashboard: click the **Bidease** tile.

From Bidease (SP-initiated SSO):

1. Open <https://ui.bidease.com> and click **Sign in**.
2. Enter your work e-mail address and click **Continue**.
3. Sign in on your Okta page. You are back in Bidease, signed in.

## Troubleshooting

| What you see | Cause | What to do |
|---|---|---|
| Okta: "User is not assigned to the client application" | The person is not assigned to Bidease in Okta | Assign them, or add them to the assigned group |
| Bidease asks for a password or mails an invitation instead of going to Okta | Your domain is not linked yet, or the person was provisioned moments ago | Check with your account manager; with provisioning, wait two minutes and retry |
| Bidease: "User not found" after signing in to Okta | The person has no Bidease user yet | Ask your account manager to add them |
| Okta sign-in works, Bidease refuses the person | Their Okta username is not their e-mail address | Make the Okta username the e-mail address |

Help: <support@bidease.com>
