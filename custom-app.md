---
title: Bidease with Okta before the catalog listing
---

# Bidease with Okta before the catalog listing

Bidease is in review for the Okta Integration Network. Until **Bidease** appears in **Browse App Catalog**, you set up two applications by hand instead of the catalog one: an OIDC application for [single sign-on](sso.md) and a SCIM application for [provisioning](scim.md). Supported features, security and attributes are the same as in those guides.

Once the catalog application is available you may move to it; your account manager arranges the switch so nobody loses access. Staying on these two applications is also fine.

## Prerequisites

The same as for [single sign-on](sso.md#prerequisites) and [provisioning](scim.md#prerequisites).

## Single sign-on application

1. In the Okta Admin Console go to **Applications** → **Applications** → **Create App Integration**, choose **OIDC - OpenID Connect** and **Web Application**, click **Next**.
2. Fill in:
   - **App integration name**: `Bidease`;
   - **Grant type**: **Authorization Code** only;
   - **Sign-in redirect URIs**: `https://auth.bidease.com/idps/callback`;
   - **Sign-out redirect URIs**: none;
   - **Assignments**: **Skip group assignment for now**.
3. **Save**, then copy the **Client ID** and **Client secret** from the **General** tab.
4. Send to Bidease:
   - your Okta domain, for example `https://example.okta.com`;
   - the client ID, in a normal message;
   - the client secret, through a one-time link only.
5. Bidease links your domains to your Okta and replies with your **Bidease SSO connection ID**.
6. On the **General** tab click **Edit** under **General Settings** and set:
   - **Login initiated by**: **Either Okta or App**;
   - **Application visibility**: **Display application icon to users**;
   - **Login flow**: **Redirect to app to initiate login (OIDC Compliant)**;
   - **Initiate login URI**: `https://dsp-api-ui.bidease.com/api/v1/auth/login?org=<Bidease SSO connection ID>`.

   **Save**.

## Provisioning application

An OIDC application created this way cannot carry provisioning, so provisioning runs in a second application that your people do not see.

1. Ask your account manager for a provisioning token. Bidease sends it through a one-time link.
2. In **Browse App Catalog** search for **SCIM 2.0 Test App (OAuth Bearer Token)** and click **Add Integration**. Name it `Bidease provisioning`, check **Do not display application icon to users** and **Do not display application icon in the Okta Mobile App**, click **Next** and **Done**.
3. On the **Provisioning** tab click **Configure API Integration**, check **Enable API integration** and fill in:
   - **SCIM 2.0 Base Url**: `https://auth.bidease.com/scim/v2/<Bidease SSO connection ID>`;
   - **OAuth Bearer Token**: the provisioning token.

   Clear **Import Groups**, click **Test API Credentials**, then **Save**.
4. Continue with steps 4 and 5 of the [provisioning guide](scim.md#configuration-steps) in this application: the **To App** settings and the **Email** username format.

## Assigning people

Assign the same people to both applications, best by one group, for example `Bidease users`:

1. Assign one person to **Bidease provisioning** first. Within a minute they appear in Bidease; tell your account manager.
2. Assign the same person to **Bidease**. Your account manager checks the sign-in with them.
3. Then assign your group to **Bidease provisioning** and to **Bidease**.

A person assigned only to **Bidease** cannot sign in, since nobody created their account. A person assigned only to **Bidease provisioning** has an account but is refused by Okta at sign-in. To remove someone, unassign them from both, or deactivate them in Okta.

Troubleshooting: see the [single sign-on](sso.md#troubleshooting) and [provisioning](scim.md#troubleshooting) guides.

Help: <support@bidease.com>
