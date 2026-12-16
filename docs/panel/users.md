---
title: Users
description: How to manage users in Flotiq.
tags:
  - Administrator
---

This page explains how to manage **Users**, including your own settings, using the [Flotiq Dashboard](https://editor.flotiq.com){:target="_blank"}. 

!!! hint
    Only `Organization Admin` can manage users in an Organization. In API and internal role names, this role is represented as `ROLE_HEADLESS_ADMIN` (legacy wording: `headless admin`). If you do not have this role, you will not see the `Users` tab.

## Who can manage users

- **Organization Admin** can invite, edit, and delete users in the Organization.
- **Content Editor** is a Space role. It can manage content in assigned Spaces but cannot manage Organization users, Spaces, or billing.

To manage users, navigate to `Manage Spaces` or `Organization Settings`.

![](images/ManageSpaces.png){: .center .width75 .border}

## Listing users

Click `Users` in the menu on the left to get to users list:

![](images/UsersMenu.png){: .center .width75 .border}

If you don't have any new user added, you will see only your own user on the list.

![](images/UserList.png){: .center .border}

## Adding new User :fontawesome-solid-triangle-exclamation:{ .pricing-info title="Limits apply" }[^1]

You can invite more team members to your Flotiq project by clicking the `Invite user` button in the Users tab, which opens user editor.

![](images/AddUserMenu.png){: .center .border}

When adding a new user, enter their email address and choose their Organization role and, optionally, the Spaces they can access. After saving, an invitation email is sent to the provided address. A person without a Flotiq account enters their name when setting the password.

If the email address already has a Flotiq account, the person keeps it and accepts or declines the invitation after logging in. See [Invitations](./organizations.md#invitations).

![](images/NewUserVerificationEmail.png){:.width50 .center .border}

Once the new user accepts the invitation, they will be prompted to set a password, completing the onboarding process.

![](images/NewUserEnterPswd.png){: .center .border}

## Editing users

When browsing users list in `Users` tab from the left panel, you can make changes to your user by clicking the pencil icon, which will open the `Edit User` tab.

![](images/EditUser.png){: .center .width75 .border}

Here you can change your settings, like your name and password, but also edit your email subscription preferences, or the user.

## Removing users from the Organization

Only an `Organization Admin` (sometimes labeled `headless admin`) can remove a user from the Organization.

!!! warning
    Removing a user cannot be undone. To give the user access again, invite them again.

Removing a user from the Organization does not delete their Flotiq account, because the account can belong to other Organizations. Users delete their own account in their profile; see [Deleting your account](./organizations.md#deleting-your-account).

### What happens after removing a user

- Content created by the removed user is not removed.
- Existing Content Objects stay in place and remain available according to their current status and permissions.
- Version History entries are preserved and still show the user as the author of their changes.

When the user deletes their account:

- Their changes are shown in the Version History as edits made by a deleted account.
- Their personal data is anonymized in the database.

## Related docs

- [Panel overview](./index.md)
- [Working in several Organizations](./organizations.md)
- [API access & scoped keys](../API/index.md)
- [Content Objects](../API/content-objects.md)
- [Webhooks overview](./webhooks/index.md)


[^1]: Number of available Team Members depends on the chosen subscription plan. Check pricing and limits [here](https://flotiq.com/pricing){:target="_blank"}
