---
title: Dashboard
description: How to use the Dashboard in Flotiq.
tags:
  - Content Creator
  - Developer
  - Administrator
---

# Dashboard

The Dashboard is the first screen after you log in to the Flotiq Panel. It gives you a quick view of your current Space and shortcuts to common tasks.

A Space is an isolated workspace for one project. It has its own content, users, limits, and settings.

![Flotiq dashboard](images/Dashboard.png){: .border}

## What you can do on the Dashboard

- Review onboarding tasks for a new project (`First steps`).
- Check Space usage (`Stats`).
- See the latest content changes and who made them (`Latest updates`).
- Open links to documentation, templates, plugins, and integrations (`Quick Links`).
- Choose which panels you see and in which order (`Customize dashboard`).
- Read announcements from the Flotiq team in the [notification center](./notification-center.md).
- Verify which Space context is currently active.
- Move to content, media, users, and settings sections from the main menu.

## Space context on Dashboard

Dashboard data is always shown in the context of the selected Space.
If you work in multiple Spaces, switch the Space from the selector above the menu.

![Flotiq dashboard - spaces](images/DashboardSpaces.png){: .border}

!!! note
    The selected Space changes what content and limits you see across the whole application.

## Customize the Dashboard

You can choose which panels the Dashboard shows and change their order. The built-in panels are:

- `Stats`
- `First steps` (shown only until you finish the onboarding tasks)
- `Latest updates`
- `Quick Links`

Plugins can add their own panels to the Dashboard. They appear in the same list as the built-in panels.

To customize the Dashboard:

1. Open the `Dashboard` of a Space.
2. Click `Customize dashboard` below the welcome message.
3. The `Edit Dashboard` sidebar opens. It lists the panels in 2 groups:
    - `Active` - panels shown on the Dashboard,
    - `Available` - hidden panels.
4. Change the layout:
    - To hide a panel, click the minus icon next to it in `Active`, or click `Hide` on the panel itself.
    - To show a panel, click the plus icon next to it in `Available`.
    - To change the order, drag the panels in the sidebar or on the Dashboard. You can also drag a panel between `Active` and `Available`.
5. Click `Save changes` and confirm.

![Edit Dashboard sidebar with Active and Available panels](images/dashboard-customize.png){: .border .center}

To leave without saving, click `Cancel` and confirm `Discard changes`.

The layout is saved in your user account, separately for each Space. Other users keep their own layouts.

!!! note
    Dashboard customization is not available on small screens (1024 px wide or less). If the window becomes this small while you edit the Dashboard, the Panel asks you to save or discard your changes.

### Panels from disabled plugins

If you disable a plugin that added a panel to your Dashboard, the panel shows `This plugin is disabled` instead of data. Click `Manage plugins` to enable the plugin again, or `Remove Panel` to remove the panel from your Dashboard. Removing the panel saves the layout immediately.

## Latest updates

The `Latest updates` panel lists the 10 most recently updated content objects and media files in the Space, with pagination for older changes. The table has these columns:

- `Status`
- `Object title`
- `Content type`
- `Updated at`
- `Updated by` - the name of the user who last saved the object. When Flotiq does not know the author of the change, the column shows `N/A`.
- `Publish date`

You can search the list, filter it by status, title, content type, and dates, and sort it by any other column. The `Updated by` column cannot be used for sorting or filtering.

![Your latest updates panel with the Updated by column](images/dashboard-latest-updates.png){: .border .center}

## Common checks

### Dashboard does not show expected data

- Confirm that you selected the correct Space.
- Confirm that your user has access to that Space.
- Confirm that your role allows access to the section you are trying to open.

### Dashboard sections differ between users

Dashboard sections can differ by role and plan. Organization Admin users usually see more management options than content-focused roles.
Each user can also hide, show, and reorder Dashboard panels. See [Customize the Dashboard](#customize-the-dashboard).

### New account view looks different

The first login view can include onboarding tasks and starter links. This can differ by role and account state.

### Dashboard is mostly empty

An empty Dashboard is common in a new Space. Add your first Content Type Definition and content objects to populate workspace activity.

## Related docs

- [Notification center](./notification-center.md)
- [Spaces and Organization](./spaces.md)
- [User Roles](./user-roles.md)
- [Users](./users.md)
- [Plans and Billing](./billing.md)

