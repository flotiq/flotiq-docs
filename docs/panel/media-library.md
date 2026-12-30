---
title: "Media Library & Unsplash"
description: How to use Flotiq Media Library and Unsplash integration.
tags:
  - Content Creator
  - Developer
---

# Media Library

The Media Library has these sections:

* `Uploaded files` - shows files uploaded by users of the Space, as well as images downloaded from Unsplash.
* `Stock photos` - lets you browse and download images from Unsplash. This tab is available only when the Unsplash integration is turned on for your Flotiq installation.

## Uploaded files :fontawesome-solid-triangle-exclamation:{ .pricing-info title="Limits apply" }[^1]

This section of the Media Library gives you access to all of your files that you're storing in Flotiq. You can upload, search, sort, and remove files from the library in this screen.

![Flotiq Media Library](./images/MediaLibrary-home.png){: .border}

### Filter uploaded files

Use the filters above the file list to narrow it down:

- `Search by name...` - finds files by name.
- `Search by tag...` - shows files with the selected [media tags](#media-tags).
- `Search by extension...` - shows files with the selected extensions. Use the presets in the `Check all` group to select a whole group of extensions at once:
    - `Images` - gif, png, jpg, jpeg, bmp, webp, svg, ico, cur, tiff,
    - `Videos and audio` - midi, mp3, webm, ogg, ogv, oga, ogx, spx, wav, mp4,
    - `Documents` - txt, pdf, json, doc, docx, xls, xlsx, odt, ods, ppt, pptx,
    - `Archives` - zip, gzip.
- `Sort by...` and `Order...` - change the order of the list.

Click a preset again to clear all extensions from that group.

### Title and ALT properties for images

When editing an image, you can now add an optional `title` and `alt` text fields, which you can later use to provide the value for `title` or `alt` attributes for images in your project. You can modify both fields in the media editing screen for each uploaded image.

### Edit a media file

To edit a file, click the edit button on the file in `Uploaded files`. The `Edit Media` screen opens. There you can:

- change the file name, `title`, and `alt` text,
- create [variants](#variants) of an image,
- replace the file with a new version,
- see where the file is used. The list of content objects that reference the file is shown under the file details.

Save the form to keep changes to the name, `title`, `alt`, and variants. Replacing the file is saved separately, as described below.

<!-- screenshot: Edit Media screen with the file details panel and the Replace file button -->

### Replace a file

Replace a file when you need a new version of it, for example a corrected image or an updated PDF. The media object keeps its ID and its URL, so every content object, website, and application that uses the file shows the new version. You do not need to update any references.

To replace a file:

1. Open the file in `Edit Media`.
2. In the file details on the right, click `Replace file`.
3. Select or drop the new file.
4. Click `Replace`.
5. Flotiq asks you to confirm and shows in how many places the file is used. Click `Replace` again to confirm.

<!-- screenshot: Replace file modal with the accepted extension hint -->

The new file must have the same extension and the same file type (MIME type) as the current file. For example, you can replace a `.png` file only with another PNG image. To change the file type, upload a new file instead.

When you replace a file:

- the `title`, `alt` text, and tags stay unchanged,
- all variants of the image are removed, because they were created for the old image. Create them again if you need them,
- the used storage of the Space is updated with the size of the new file.

!!! warning
    Replacing a file cannot be undone. The previous version of the file is not kept.

You need a role that can both create and update media to replace a file. Without these permissions, the `Replace file` button is disabled.

To replace a file with the API, send a `PUT` multipart request with the new file in the `file` field to `/api/media/{mediaId}`. See [Working with media using API](../API/media-library.md).

## Stock photos

This section gives you access to the Unsplash library of images.
All Unsplash images are available to use for free and Flotiq takes care of the necessary attributions.

In order to use images from Unsplash - you need to download them to your library first. This is a very simple operation - once you select an image you like, simply click the download icon on that image, and it will momentarily appear in your `Uploaded files`.

![Downloading from Unsplash](./images/MediaLibraryUnsplash.png){: .border}

### Filter stock photos

Use the filters above the Unsplash images to narrow down the results:

- `Search by tag...` - searches Unsplash images by keyword.
- `Search by orientation...` - `Landscape`, `Portrait`, or `Squarish`.
- `Search by dominant color...` - `Black and white`, `Black`, `White`, `Yellow`, `Orange`, `Red`, `Purple`, `Magenta`, `Green`, `Teal`, or `Blue`.

You can combine the filters.

!!! note
    The `Stock photos` tab is optional. The Unsplash integration can be turned off for a whole Flotiq installation, for example a dedicated deployment. When it is off, the Media Library does not show the `Stock photos` tab.

## Variants

Variants allow you to create transformed versions of images. A variant consists of a name and a number of modifications offered by Flotiq.

In order to create a variant through dashboard, simply press the edit button on any of your images in media library, and select `Add new variant` option.

![Editing media](./images/Edit-Media.png){: .border .width50 .center}

A window will pop up with a WYSIWYG editor, that will allow you to easily modify the image according to your needs.

![Editing media](./images/Create-variant.png){.center .width75 .border}

After you are done with modifying the image, press `Save changes` button and a variant with this set of transformations will be added to your media data.

!!! Note
    After adding variants, remember that you also have to save the media edit for saving variants in the media object data.

!!! Note
    Flotiq variants currently do not support creating transformations for animated GIF files.

## Media tags

You can add tags to your media files to help categorize and find them.

To add tag to the file, use the `add tags` button on the media listing:

![Add tags](./images/AddTags.png){: .border .width50 .center}

It will open a modal where you can choose existing tags or create new ones.

![Add tags modal](./images/AddTagsModal.png){: .border .width50 .center}

When you finish editing, click the `Save` button.

You can manage your tags on the Tags page:

![Listing tags](./images/ListingTags.png){: .border .width50 .center}

The tag contains only name field.

Tag editing is compatible with standard content object editing. See more in the [editing content object description](/docs/panel/ContentObjects/).

Mass edit is not enabled for tags, as it has only unique fields.

## API Endpoints

Media library is accessible via `/api/v1/media/` endpoints. Visit your API docs to learn more.

!!! note
    See also: [Working with media using API](/docs/API/media-library/)

## Related docs

- [Panel overview](./index.md)
- [API access & scoped keys](../API/index.md)
- [Content Objects](../API/content-objects.md)
- [Webhooks overview](./webhooks/index.md)


[^1]: Number of available Content Objects and available disk space depends on the chosen subscription plan. Check pricing and limits on the [Flotiq Pricing page](https://flotiq.com/pricing){:target="_blank"}
