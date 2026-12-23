---
title: Working in several Organizations
description: How to work in several Organizations with one Flotiq account - invitations, switching, roles, leaving and deleting.
tags:
  - Administrator
  - Content Creator
---

# Working in several Organizations

One Flotiq account can belong to several Organizations. You log in once and switch between them.
Each Organization keeps its own Spaces, users, billing and roles, so you see only the content of the Organization
you are working in.

For a description of Spaces and Organizations, see [Spaces and Organization](./spaces.md).

## Roles in an Organization

You have a separate Organization role in each Organization you belong to:

- **Organization Admin** (`ROLE_HEADLESS_ADMIN`) manages Spaces, users and billing of the Organization, not only within
  the assigned Spaces.
- **Organization User** (`ROLE_HEADLESS_USER`) works only with the content of the Spaces they are assigned to.

For example, you can be an Organization Admin in your own Organization and an Organization User in a client's
Organization. Space roles (`Admin`, `Content Editor`, `Viewer`) are also set per Space, so they never carry over
to another Organization. See [User Roles](./user-roles.md).

Only an Organization Admin can change the roles of other members.

## Invitations

### Inviting a user

An Organization Admin invites users from `Organization Users` with the `Invite user` button. Enter the email address,
choose the Organization role and, optionally, the Spaces and Space roles.

- If the email address has no Flotiq account yet, the person gets an email with a link to set a password. They
  enter their name and language when they set the password.
- If the email address already has a Flotiq account, the person gets an invitation email. They keep their account
  and their current Organizations, and they accept or decline the invitation in Flotiq.

### Accepting or declining an invitation

After you log in, Flotiq shows each pending invitation with the Organization name, the person who invited you and
your Organization role.

![Invitation to an Organization](images/OrganizationInvitation.png){: .center .width75 .border}

Choose one of the options:

- `Join organization` adds you to the Organization. You keep access to your current Organizations.
- `Decline` rejects the invitation. To join later, an Organization Admin has to invite you again.
- `Decide later` closes the invitation. It stays in the `Pending invitations` section of the Organization switcher.
  To answer it later, choose `View` next to the invitation, and then `Join organization` or `Decline`. You can also
  use `Accept` or `Decline` on the `Organizations` page.

The Organization Admins get an email when you accept or decline an invitation.

If the invitation was sent to another email address than the account you are logged in with, Flotiq shows
`This invitation is for another account`. Log out and log in with the invited account.

## Switching Organizations

The Organization switcher is in the sidebar, above the main menu. It lists your Organizations, the Spaces you can
open in each of them, and your pending invitations.

![Organization switcher with a pending invitation](images/OrganizationSwitcher.png){: .center .width50 .border}

To switch, open the switcher and choose an Organization or one of its Spaces. Flotiq opens the selected
Organization in the current browser tab. Other open tabs follow the change.

The `Organizations` page in the management menu lists all your Organizations with their Spaces and your role.
From there you can switch to an Organization, open its settings, manage its Spaces and open `Organization Users`
(Organization Admin only), or leave it. Pending invitations are listed there with the `Accept` and `Decline` buttons.

![Organizations page](images/Organizations.png){: .border}

### Default Organization

The Organization you switched to last becomes your default Organization. The next time you log in, Flotiq opens it,
with the Space you used last in that Organization.

### Creating an Organization

To create a new Organization, open the switcher and choose `Create organization`. Enter the Organization name and
the name of its first Space. You become the Organization Admin of the new Organization. The first Space starts on
a free Basic trial.

### Without an Organization

If you are not a member of any Organization, for example because you declined your only invitation or were removed
from your Organization, Flotiq shows `You’re not a member of any organization`. Your account stays active. You can
create your own Organization or accept a pending invitation from that screen.

## Leaving a Space

You can leave a Space you are assigned to. On the `Organizations` page, open the actions of the Space and choose
`Leave Space`. You lose access to the content, media and settings of that Space. To rejoin, an Organization Admin
has to add you to the Space again.

## Leaving an Organization

![Leave and delete an Organization in Organization Settings](images/OrganizationSettingsPage.png){: .border}

You can leave an Organization from the `Organizations` page (`Leave`) or from `Organization Settings`
(`Leave organization`). You lose access to all Spaces of that Organization. Your Flotiq account and your other
Organizations are not affected. To rejoin, an Organization Admin has to invite you again.

If you are the only Organization Admin, Flotiq asks you to choose another member who becomes the Organization Admin
before you leave. If you are the only member of the Organization, you cannot leave it. Delete the Organization
instead.

## Deleting an Organization

!!! warning
    Deleting an Organization deletes all its Spaces and their content. This cannot be undone.

Only an Organization Admin can delete an Organization:

1. Open `Organization Settings` and choose `Delete organization`.
2. Flotiq sends an email with a confirmation link to your email address.
3. Open the link to confirm. Flotiq deletes the Organization.

The members of the deleted Organization keep their Flotiq accounts and their other Organizations.

## Deleting your account

To delete your account, open `Profile Settings` and choose `Delete account`. Flotiq sends an email with a
confirmation link. After you confirm:

- You are removed from all your Organizations.
- An Organization where you are the last active member is deleted together with its Spaces.
- In the other Organizations, the content you created stays in place.
- Flotiq sends an email that confirms the deletion.

If you are the last Organization Admin of an Organization that has other active members, you cannot delete your
account. First give the Organization Admin role to another member, or remove the other members.

## Related docs

- [Spaces and Organization](./spaces.md)
- [Users](./users.md)
- [User Roles](./user-roles.md)
- [Account Settings](./account-settings.md)
