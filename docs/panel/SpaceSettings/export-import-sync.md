---
title: Export, import and synchronization of a Space
description: Export a Space or a single content type to a ZIP file, import a ZIP file, or copy one Space into another from the Flotiq editor. Flotiq saves a snapshot before every import and synchronization.
tags:
  - Administrator
  - Developer
---

# Export, import and synchronization

You can move content between Spaces without the command line:

- **Export to ZIP** - Flotiq packs a Space, or one content type, into a ZIP file and
  e-mails you a download link.
- **Import from ZIP** - Flotiq loads a ZIP file exported earlier into a Space.
- **Synchronize Space** - Flotiq copies one Space into another Space of your Organization.

A package contains content type definitions, their content objects and media files.

All three operations run in the background and can take a few minutes, depending on
the amount of data. When an operation finishes, Flotiq sends an e-mail with the result
to the user who started it.

!!! note
    To do the same from a terminal, or to automate it, use the Flotiq CLI. See
    [Migrating data between Spaces](../../CLI/migrating-data-between-spaces.md).

## Before you start

- You can only export, import or synchronize Spaces that you are assigned to. For other
  Spaces the buttons are disabled.
- Import and synchronization write to the Space through its read and write API key. If a
  Space has no API key with read, create, update and delete access, the operation fails
  and you get an e-mail with the error.
- Only one operation of each type runs in a Space at a time. If you start a second one,
  Flotiq shows a message that the operation is already in progress.

## Export a Space

1. Go to `Organization -> Spaces` and open the Space in the [Edit Space](../spaces.md#edit-space) view.
2. Open the actions menu in the top bar and select **Export to ZIP**.
3. Select **Start export**.

![Edit Space actions menu](../images/space-settings/space-actions-menu.png){: .border .center}

When the ZIP file is ready, you get the e-mail **Your export is ready to download**.
It shows how many content type definitions and content objects were exported and
has a **Download Export File** button. The link expires after 7 days, so download the
file before then.

## Export one content type

You can also export a single content type definition with all of its objects:

- on the content type's object list, open the actions menu and select **Export to ZIP**, or
- on the content type definition edit page, open the actions menu and select **Export to ZIP**.

You get the same e-mail as for a Space export.

## Import from ZIP

The import adds the content from the file to the Space. It creates content types that
do not exist yet and updates the ones that do, depending on the imported data.

1. Open the import window in one of these places:
    - `Organization -> Spaces` -> [Edit Space](../spaces.md#edit-space) -> actions menu -> **Import from ZIP**,
    - **Import** on the `Content Type Definitions` page,
    - actions menu -> **Import from ZIP** on a content type's object list,
    - **Import data** -> **Import from ZIP** on the `Content Type Definitions` page of an empty Space.
2. Drop the ZIP file into the window, or select **Choose file**.
3. Select **Import**.

![Import Space window](../images/space-settings/import-space.png){: .border .center}

Requirements for the file:

- it must be a ZIP archive,
- it can be at most 200 MB.

Importing on the `Content Type Definitions` page and on an object list requires
permission to create content type definitions.

When the import finishes, you get the e-mail **Your import is ready** with the number of
imported content type definitions and content objects and a link to download the
snapshot (see [Snapshots](#snapshots)). If the import fails, you get
**Your import failed** with the reason.

## Synchronize two Spaces

Synchronization copies content type definitions, content objects and media from the
Space you start in (the source) to the Space you select (the target).

1. Go to `Organization -> Spaces` and open the source Space in the [Edit Space](../spaces.md#edit-space) view.
2. Open the actions menu and select **Synchronize Space**.
3. In **Select a Space**, choose the target Space.
4. Select **Synchronize**.

![Synchronize Space window](../images/space-settings/synchronize-space.png){: .border .center}

!!! warning
    Synchronization writes to the target Space. Check that you selected the right
    Space before you start. Flotiq saves a snapshot of the target Space first, so you
    can go back to its earlier state.

### Plan requirements

The target Space must be on a plan that can hold the content of the source Space.
Otherwise Flotiq rejects the synchronization with the message *Target space
subscription plan must be at least the same as the source space plan*.

| Source Space plan | Allowed target Space plans |
|-------------------|----------------------------|
| Free              | any plan                   |
| Basic             | Basic, Growth, Pro, Enterprise, Custom |
| Growth            | Growth, Enterprise, Custom |
| Pro               | Pro, Growth, Enterprise, Custom |
| Enterprise        | Enterprise, Custom         |
| Custom            | Enterprise, Custom         |
| AppSumo           | AppSumo, Growth, Enterprise, Custom |

The source and the target must be different Spaces.

When the synchronization finishes, you get the e-mail **Your space synchronization is
complete** with the number of synchronized content type definitions and content
objects and a link to download the snapshot of the target Space.

## Snapshots

Before Flotiq imports a ZIP file or synchronizes into a Space, it saves the current
state of that Space as a ZIP file, called a snapshot. The e-mail sent after a
successful import or synchronization has a **Download snapshot** link.

To go back to the state from before the operation:

1. Download the snapshot from the e-mail.
2. Optionally, clear the Space in `Space Settings -> Manage Space Data`
   (see [Manage Space data](manage-data.md)). An import creates and updates content,
   but it does not remove content that the previous operation added.
3. Import the snapshot with **Import from ZIP**.

!!! tip
    Download the snapshot soon after you get the e-mail and keep it with your other
    backups.

## E-mails

| Operation       | Success e-mail                           | Failure e-mail       |
|-----------------|------------------------------------------|----------------------|
| Export          | Your export is ready to download         | Your export failed   |
| Import          | Your import is ready                     | Your import failed   |
| Synchronization | Your space synchronization is complete   | Your space synchronization failed |

The e-mails go to the address of the user who started the operation, in that user's
language.

## Related docs

- [Spaces and Organization](../spaces.md)
- [Manage Space data](manage-data.md)
- [Migrating data between Spaces (CLI)](../../CLI/migrating-data-between-spaces.md)
- [Plans and billing](../billing.md)
