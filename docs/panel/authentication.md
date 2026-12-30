---
title: Authentication
description: Authentication methods and access flow in Flotiq.
tags:
  - Content Creator
  - Developer
  - Administrator
---

# Authentication

Flotiq supports login with email and password, and sign-in with a Microsoft, GitHub or Google account. Access after login depends on your assigned role and Space.

## Standard account flow

Typical user access flow:

1. A user is invited by an `Organization Admin`.
2. The user receives an invitation email.
3. The user sets a password and activates the account.
4. The user signs in to the Flotiq Panel.

![Invitation email](images/NewUserVerificationEmail.png){:.width50 .center .border}

![Set password](images/NewUserEnterPswd.png){: .center .border}

## Sign in with Microsoft, GitHub or Google

On the login page, users can click **Continue with Microsoft**, **Continue with GitHub** or **Continue with Google**
instead of typing a password. Flotiq matches the account by its email address:

- if a Flotiq account with that email exists, the user signs in to it,
- if not, Flotiq creates a new account with its own organization and Space.

Invite users with the same email address they use for Microsoft, GitHub or Google. A user can belong to several
organizations, so an invitation works also for someone who already signed in and has an organization of their own.
See [Sign in with Microsoft, GitHub or Google](./sso.md) for details.

!!! note
    Automatic sign-in through a company Active Directory (LDAP) is no longer available.

## Authentication and authorization

Authentication confirms who the user is.
Authorization controls what the user can access.

In Flotiq, authorization is defined by:

- Organization role (for organization-wide management),
- Space role (for content access within a selected Space).

See [User Roles](./user-roles.md) for role details.

## API access note

Panel login credentials and API keys are separate authentication methods.
For API keys and scoped access, see [API access & scoped keys](../API/index.md).

## Related docs

- [Sign in with Microsoft, GitHub or Google](./sso.md)
- [Users](./users.md)
- [User Roles](./user-roles.md)
- [Access control](./access-control.md)
- [Account Settings](./account-settings.md)

