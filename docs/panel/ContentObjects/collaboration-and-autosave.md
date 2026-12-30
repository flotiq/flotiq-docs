---
title: Real-time collaboration and autosave
description: Edit content objects together with other users in real time, see who else is editing, and save changes automatically every two minutes.
tags:
  - Content Creator
---

# Real-time collaboration and autosave

The content object form has two features that help when you edit longer content or work in a team:

- **Real-time collaboration** - several users edit the same object at the same time and see each other's changes as they type.
- **Autosave** - the form saves your changes automatically every two minutes.

Both features are turned off by default.

## Real-time collaboration

### Turn on real-time collaboration

Collaboration is turned on for a whole space:

1. In the left menu, open `Space settings`.
2. In the first section (with the space name and ID), turn on the `Real-time Collaboration` switch.
3. Click `Save` in the top right corner.

![Real-time Collaboration in Space settings](../images/SpaceSettingsCollaboration.png){: .center .width75 .border}

From now on, every user of the space who opens an existing content object joins a shared editing session for that object.

### What you see while editing

When another user opens the same object:

- Their initials appear in the top bar of the form, next to the object status. When more users are present, the top bar shows a `+N` counter.
- Changes they type appear in your form right away, and your changes appear in theirs.
- The field that another user is working on gets an outline in that user's color. Hover over the field to see the user's name.

![Two users editing the same Content Object](../images/Collaboration.png){: .center .width75 .border}

The same collaboration also works in the media edit form.

### How Flotiq prevents conflicts

- **One editor per field.** While another user edits a field, that field is read-only for you. It becomes editable again when they leave the field, or after 2 minutes without activity in it.
- **Lists and relations.** Users can add, move and remove items in list and relation fields at the same time.
- **Shared unsaved changes.** All users work on the same draft of the form. When any user clicks `Save`, Flotiq saves all current changes, including changes made by others. The new version in [version history](index.md#version-history) shows the user who clicked `Save`.
- **Changes from sync webhooks.** If a [synchronous webhook](../webhooks/sync.md) changes the data during save, the changed values appear in the forms of all users in the session.

### Connection problems

If the editor cannot connect to the collaboration service, or loses the connection, the top bar shows a warning icon and a `Reconnect` button. Click `Reconnect` to join the session again.

!!! warning
    While you are disconnected, other users do not see your changes. If someone else changes the same fields in this time, your unsaved changes in those fields may be lost after you reconnect.

### Limits

- Collaboration works only for objects that are already saved. When you add a new object or duplicate an object, you edit it alone until you save it.
- Users join the session when they open the object form. Users who are viewing the objects list are not shown.

## When the content type definition changes during editing

Another user can change the content type definition (for example, add, remove or change a field) while you edit an object of that type. Flotiq checks for such changes while the form is open:

- with real-time collaboration turned on, users in the same session are notified as soon as one of them detects the change,
- in every space, the form also checks the definition every minute.

When Flotiq detects a change, the form shows the `Content structure has changed` window, and the `Save` button stays disabled. Click `Reload` to load the new structure. Flotiq keeps your unsaved changes where it can.

If some of your changes do not fit the new structure, the window lists them under `Changes that will be lost`, with the reason for each field:

- `Field no longer exists` - the field was removed from the definition.
- `Field type changed` - the field now has a different type.
- `List item type changed` - the type of a field inside a list changed.

![Content structure has changed window](../images/content-structure-changed.png){: .border .center}

This check runs only for objects that are already saved, not when you add or duplicate an object.

## Autosave

### Turn on autosave

Autosave is turned on per content type:

1. Open the content type definition.
2. Turn on the `Auto save mode` switch (next to the `Draft & Public` switch).
3. Save the content type definition.

![Content type definition form with the Auto save mode switch](../images/ctd-autosave-singleton.png){: .border .center}

The setting is stored in the `autoSave` property of the content type definition, so you can also set it through the [API](../../API/content-types.md):

```
{
  "name": "blogpost",
  "label": "Blog post",
  "draftPublic": true,
  "autoSave": true,
  ...
}
```
{ data-search-exclude }

### How autosave works

When autosave is on, the content object form checks every 2 minutes whether you have unsaved changes. If you do, it saves them the same way as clicking `Save`:

- Autosave runs in the background. It does not show the saving indicator or the `Saved` message. If the save fails, you see the error as usual.
- If the form has validation errors, nothing is saved until you fix them.
- In a content type with [Draft & Public](draft-public.md) mode, autosave saves a `draft` or `modified` version. It never publishes the object.
- Every autosave creates a new entry in version history, and runs the webhooks set up for object updates, the same as a manual save.
- When you add a new object, the first autosave creates it, and the form switches to editing the new object.

You can still click `Save` at any time.

## Related docs

- [Content objects](index.md)
- [Draft & Public](draft-public.md)
- [Space Settings](../SpaceSettings/index.md)
- [Synchronous webhooks](../webhooks/sync.md)
