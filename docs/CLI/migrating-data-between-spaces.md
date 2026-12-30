---
title: Migrating Flotiq data between Spaces
description: "How to migrate data using CLI export&import through JSON features"
tags:
  - Developer
---

# Migrating Flotiq data between Spaces

Flotiq CLI provides a convenient way to export and import data from your Flotiq account, including Content Types, Content Objects, and media files. This process allows for backup, migration, or sharing of data across environments.

!!! note
    To export, import, or synchronize a Space from the Flotiq Panel instead of the CLI, see [Export, import and synchronization](../panel/SpaceSettings/export-import-sync.md).

## Exporting Data to JSON Files

You can export your data from Flotiq into local JSON files using the following command:

```
flotiq export [directory] [flotiqApiKey]
```
{ data-search-exclude }

This command exports data from your Flotiq account to the specified directory. If the API key is limited to specific Content Types, only the data available for that key will be exported.

**Parameters:**

- `directory`: The path to the directory where the exported files will be saved.
- `flotiqApiKey`: A read-only or read-and-write API key for your Flotiq account.

**Flags:**

- `--only-definitions`: Export only the Content Type Definitions, without Content Objects.
- `--ctd`: A comma-separated list of Content Type names to export, for example `--ctd=blog_post,author`. Without it, the command exports all Content Types the API key can read.
- `--with-internal`: Save the publication status of each Content Object in the exported files. Use it together with `flotiq import --publish` to keep published objects published after the import.

The exported files will include JSON representations of your Content Types and Content Objects, allowing easy access and further processing.

## Importing Data from JSON Files

To import previously exported data back into your Flotiq account, or migrate data between accounts, use the following command:

```
flotiq import [directory] [flotiqApiKey]
```
{ data-search-exclude }

**Flags:**

- `--publish`: After the import, publish the objects that were published in the source Space. The exported files must contain the publication status, so export them with `--with-internal`.


This command reads Content Types and Content Objects from the specified directory and imports them into your Flotiq account. The directory structure must include folders such as `ContentType[Name]` containing `ContentTypeDefinition.json` files and `contentObject[Name].json` file.

Additionally, a `InternalContentTypeMedia` directory within the project should store any images that will be imported into your Flotiq Media Library.

The `flotiq import` command ensures that your data is correctly structured and imported into Flotiq without data loss or corruption. It also guarantees the correct order of data and media import, so users do not have to worry about relationships between content types.
In practice, import order is handled automatically as: Content Type Definitions first, then Content Objects, then media.

## Drafts and published content

If your Content Types use [Draft & Public](../panel/ContentObjects/draft-public.md), `flotiq export` and `flotiq import` work on the current version of every object, including drafts and unpublished changes. The CLI sends the [`X-MODE: preview`](../API/draft-public/draft-public.md#x-mode-header) header with its requests, so the export contains:

- objects with the `draft` status, which were never published,
- objects with the `modified` status, in their latest saved version, not in the published one,
- published objects,
- archived objects.

The import creates objects in the target Space as drafts in Content Types with Draft & Public enabled. To publish again the objects that were published in the source Space, export with `--with-internal` and import with `--publish`:

```
flotiq export ./my-export SOURCE_API_KEY --with-internal
flotiq import ./my-export TARGET_API_KEY --publish
```
{ data-search-exclude }

With `--publish`, the CLI publishes objects that had the `public` status in the source Space. Objects with any other status, including `modified` and `archived`, stay drafts. A `modified` object is imported with its latest saved version. The version that was public in the source Space is not copied, so publish such objects in the target Space when their changes are ready.

!!! note
    Exporting drafts requires flotiq-cli 2.12.3 or later. `--with-internal` and `--publish` require 2.12.0 or later. Run `npm install -g flotiq-cli@latest` to update.

## Manual Import/Export via API

While the CLI provides a straightforward way to handle data export and import, you can also perform these operations manually using the Flotiq API. When choosing this approach, however, be aware that image URLs in your Content Objects will need to be updated manually. This is because images will receive new IDs during the import process, which can result in broken links if not handled properly.

---

Using Flotiq CLI simplifies the management of your data, enabling efficient migrations and backups. However, if your project requires more custom handling, the manual API method provides flexibility, with the caveat of manually updating image references.

## Related docs

- [CLI overview](./index.md)
- [Get Started with API](../API/get-started.md)
- [SDK overview](../SDK/overview.md)
- [Universe overview](../Universe/overview.md)

