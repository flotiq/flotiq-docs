---
title: Account Settings
description: How to manage account and organization settings in Flotiq.
tags:
  - Content Creator
  - Administrator
---

# Account Settings

This page explains where account-related settings are managed in the Flotiq Panel and which role is required.

## Settings scope

Flotiq has two settings scopes:

- **User account settings** for your profile data and password.
- **Organization settings** for users, Spaces, and billing.

## User account settings

To update your profile data, click your name in the menu and choose `Profile Settings`. Organization Admins can also edit other users in the `Users` section.

![Edit user](images/EditUser.png){: .center .width75 .border}

Typical updates include:

- Display name
- Password
- Email preferences
- Interface and e-mail language

## Interface language

The Flotiq Panel is available in English and Polish. The language you choose is used for:

- the Panel interface,
- e-mails that Flotiq sends to you,
- notifications in the [notification center](./notification-center.md), when a translation is available.

### Change your language

You change the language in `Profile Settings -> Language`:

1. Click your name in the menu and choose `Profile Settings`.
2. In the `Language` field, select `English` or `Polish`.
3. Click `Save changes`.

The Panel switches to the new language right after saving. Flotiq stores the language in your user account, so the Panel opens in this language in every browser after you log in.

![Profile Settings with the Language dropdown open](images/profile-language.png){: .border .center}

Organization Admins can set the language of other users in `Users`, in the same `Language` field of the user form. When you invite a new user, the language is set to English by default. Change it before you send the invitation if the user prefers Polish, because the invitation e-mail uses this language.

### Language before you log in

The login, registration, and password reset pages have a language switcher (`English` / `Polski`) in the top navigation bar. The language is also part of the page address, for example `/en/login` or `/pl/login`.

On your first visit, Flotiq selects the language from your browser settings. If your browser does not prefer English or Polish, the pages open in English. When you switch the language, Flotiq remembers your choice in this browser.

When you register, the registration form has a `Language` field. It is preset to the language of the page and becomes the language of your new account.

### E-mails in your language

Flotiq sends account and Space e-mails in the language set in your user account. This includes:

- account activation and welcome e-mails after registration,
- invitations to an Organization,
- password reset e-mails,
- account deletion confirmation e-mails,
- warnings when a Space reaches 75%, 90%, or 100% of a plan limit,
- the thank-you e-mail after you upgrade a Space from a trial to a paid plan,
- the confirmation that Support received your [issue report](./support-issue-reporting.md).

E-mails about Space import, export, and synchronization are sent in English only.

!!! note
    The language setting changes only the interface and e-mails. It does not change the languages of your content. To manage content in several languages, see [Content translations](./translations.md).

## Organization settings

Use `Organization Settings` to manage account-wide configuration.

![Organization settings](images/OrganizationSettings.png){: .width25 .border .center}

From there, you can:

- Manage users in the Organization
- Manage Spaces and usage
- Access billing and invoices

## Role requirements

- **Organization Admin** can manage organization-wide settings.
- Users without organization admin permissions can only manage their own account-level details.

## Related docs

- [Users](./users.md)
- [User Roles](./user-roles.md)
- [Spaces and Organization](./spaces.md)
- [Plans and Billing](./billing.md)
- [Authentication](./authentication.md)

