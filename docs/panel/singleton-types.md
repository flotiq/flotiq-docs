---
title: Singleton content types
description: Mark a content type as a singleton so it holds exactly one object, for example a homepage, layout or site settings. Built into Flotiq, it replaces the Singleton Types plugin.
tags:
  - Developer
  - Content Creator
---

# Singleton content types

A singleton content type holds only one content object. Use it for content that
exists once on your site, such as a homepage, a layout, a footer or global settings.

Singletons are built into the content type editor and need no plugin.

!!! note
    Singleton content types replace the [Singleton Types plugin](Plugins/Singleton-types.md).
    Flotiq marked the content types selected in the plugin as singletons. See
    [Moving from the Singleton Types plugin](#moving-from-the-singleton-types-plugin).

## Make a content type a singleton

1. Go to `Content Type Definitions` and open the content type, or create a new one.
2. Turn on **Singleton**.
3. Select **Save**.

![Content type definition form with the Singleton switch](images/ctd-autosave-singleton.png){: .border .center}

You can turn on **Singleton** only when the content type has at most one object. If it
has more, delete the extra objects first.

## Edit a singleton

When you open a singleton content type in `Content`, Flotiq skips the object list:

- if the object exists, the object editor opens,
- if there is no object yet, the form for a new object opens. After you save it,
  Flotiq switches to the editor of that object.

![Singleton object editor opened from the Content menu](images/singleton-editor.png){: .border .center}

If you cannot create objects of the type and it has no object yet, you see the empty
object list instead.

## Singletons in the API

A singleton content type has `"singleton": true` in its definition. You can set the
flag when you create or update the definition:

```bash
curl -X PUT "https://api.flotiq.com/api/v1/internal/contenttype/homepage" \
  -H "X-AUTH-TOKEN: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "name": "homepage", "label": "Homepage", "singleton": true, "schemaDefinition": { ... }, "metaDefinition": { ... } }'
```
{ data-search-exclude }

Flotiq enforces the limit on the API side:

- Creating a second object of a singleton type, also in a batch request, returns
  `400` with the message *Content type is a singleton, only one object can be created*.
- Setting `"singleton": true` on a type with more than one object returns `400`.

To read the object, list the objects of the type with `limit=1`:

```bash
curl "https://api.flotiq.com/api/v1/content/homepage?limit=1" \
  -H "X-AUTH-TOKEN: YOUR_API_KEY"
```
{ data-search-exclude }

## Moving from the Singleton Types plugin

Flotiq moved the settings of the Singleton Types plugin in every Space that used it:
the content types selected in the plugin got `"singleton": true`. You do not need the
plugin any more.

The plugin did not limit the number of objects. If a migrated content type already
had more than one object, Flotiq keeps them, but you cannot add new objects to that
type. The editor opens the oldest object.

## Related docs

- [Content types](content-types.md)
- [Content Translations](translations.md)
- [Content types API](../API/content-types.md)
