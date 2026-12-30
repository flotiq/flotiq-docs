---
title: Sign in with Microsoft, GitHub or Google
description: Sign in to the Flotiq Panel with a Microsoft, GitHub or Google account instead of a password.
tags:
  - Content Creator
  - Developer
  - Administrator
---

# Sign in with Microsoft, GitHub or Google

Besides email and password, you can sign in to the Flotiq Panel with an account you already have:

- **Microsoft** - a personal Microsoft account or a work or school account (Microsoft Entra ID, formerly Azure Active Directory),
- **GitHub**,
- **Google**.

!!! note "Active Directory single sign-on was removed"
    Earlier versions of Flotiq could sign users in automatically through the company Active Directory (LDAP). This
    option is no longer available. Users who signed in that way can set a password with **Forgot your password?** on the
    login page, or use **Continue with Microsoft** if their company uses Microsoft work accounts.

## How to sign in

1. Open the Flotiq Panel login page.
2. Click **Continue with Microsoft**, **Continue with GitHub** or **Continue with Google**.
3. Sign in to that service, if you are not signed in already, and allow Flotiq to read your name and email address.
4. You return to the Flotiq Panel, signed in.

## How Flotiq matches your account

Flotiq finds your Flotiq account by the **email address** of the Microsoft, GitHub or Google account:

- **The email belongs to a Flotiq account** - you sign in to that account, with all its organizations, Spaces and
  roles. The password of the account keeps working. Pending invitations to other organizations stay pending: accept or
  decline them in the Flotiq Panel after you sign in.
- **There is no Flotiq account with that email** - Flotiq creates a new account with its own organization and Space, as
  when you register.
- **The account is disabled** - sign-in is refused. Ask your `Organization Admin` to enable the account again.

To work in your company's organization, ask your `Organization Admin` to invite the email address that your
Microsoft, GitHub or Google account uses. If you signed in before you were invited, you already have your own
organization; the invitation then adds the company's organization to your account, and you switch between them in the
Flotiq Panel.

## Troubleshooting

- *We cannot get the email from your account* - your Microsoft account does not share an email address. Add an email
  address to the account, or sign in with email and password.
- *Github verification error, try again* - the GitHub sign-in expired or was cancelled. Start again from the login page.
- *Your account is currently unavailable* - the Flotiq account is disabled. Contact your `Organization Admin` or
  hello@flotiq.com.

## Related docs

- [Authentication](./authentication.md)
- [Account settings](./account-settings.md)
- [User Roles](./user-roles.md)
- [API access & scoped keys](../API/index.md)
