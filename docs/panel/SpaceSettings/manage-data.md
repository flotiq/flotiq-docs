---
title: Manage Space data
description: Fill an empty Space with demo data from a Flotiq template, or remove all content from a Space in Space Settings.
tags:
  - Administrator
  - Developer
---

# Manage Space data

The **Manage Space Data** section in [Space Settings](index.md) has two actions:

- **Fill in demo data** - adds sample content types, content objects and media from a
  Flotiq template to an empty Space.
- **Clear all data** - permanently removes all content from the Space.

To open it, go to `Space Settings` and scroll to **Manage Space Data**.

![Manage Space Data section](../images/space-settings/manage-data.png){: .border .center}

## Fill in demo data

Use demo data to explore Flotiq or to start a project from a ready structure.

The **Fill in demo data** button is shown only when the Space is empty: it has no
content types of its own and no media.

1. Select **Fill in demo data**.
2. Pick a template. Each template shows its content type definitions, content, plugins
   and a link to a live demo and the source code, if available.
3. Select **Use this template**.

![Template selection window](../images/space-settings/demo-templates.png){: .border .center}

Flotiq copies the template's content type definitions, content objects and media into
the Space. This takes a moment. When it finishes, the page reloads with the new
content.

The list of templates comes from Flotiq and can change over time. To start with an
empty Space instead, close the window or select **Start with empty space**.

Filling the Space uses its read and write API key. If the Space has no such key,
Flotiq shows the error *Account doesn't have Read and Write API key*.

!!! tip
    Organization Admins can also open the template list with **Try demo** on the
    `Content Type Definitions` page of an empty Space.

## Clear all data

**Clear all data** removes all content from the Space. Use it to start over, for
example before you import a [snapshot](export-import-sync.md#snapshots) or fill the
Space with another template.

Only an `Organization Admin` can clear a Space. The button is disabled when the
Space has no content.

1. Select **Clear all data**.
2. In the **Clear Space Data?** window, type the Space ID. You can copy it from the top
   of the `Space Settings` page.
3. Select **Clear Space Data**.

![Clear Space Data confirmation window](../images/space-settings/clear-space-data.png){: .border .center}

!!! danger
    This action cannot be undone. Export the Space first if you may need the data
    later. See [Export, import and synchronization](export-import-sync.md).

### What is removed and what stays

| Removed | Kept |
|---------|------|
| All content type definitions | The Space and its plan |
| All content objects and their versions | Users and user roles |
| All media files | Read-only and read and write API keys |
| Webhooks, plugin settings and other Space settings stored as objects, for example Content Translations, Content Preview and Custom Links | |
| Scoped API keys | |

After clearing, the usage counters of the Space (content types, objects, file
storage, webhooks, scoped API keys) start from zero.

## Related docs

- [Space Settings](index.md)
- [Export, import and synchronization](export-import-sync.md)
- [User roles](../user-roles.md)
- [Templates and Starters](../templates.md)
