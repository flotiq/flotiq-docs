---
title: Content object tables
description: Filter, sort and customize the table of content objects in the Flotiq Panel, and preview images directly in the table.
tags:
  - Content Creator
---

# Content object tables

When you open a content type in the `Content` section, Flotiq lists its objects in a table.
This page explains how to find objects with filters and how to adjust the table to your needs.

![Objects table with a filter, a thumbnail column and the column settings gear](../images/object-table-filters.png){: .border .center}

## Filter objects

Filters are shown in a row above the table.

1. Click `Add filter`.
2. Choose the field to filter by. The list contains the table columns that support filtering.
3. Choose an operator, for example `contains` or `equals`.
4. Enter or choose the value.

The table updates as you type. To remove a filter, click the `x` icon on the filter.

You can add one filter per field. When you add filters for several fields, the table shows only the objects that match all of them.

### Operators

The available operators depend on the field type:

| Field type | Operators |
|---|---|
| Text, email, ID | `equals`, `not equal`, `contains`, `does not contain`, `starts with`, `ends with`, `is empty`, `is not empty` |
| Number, date, `Created at`, `Updated at`, publication date | all text operators, plus `less than`, `less than or equal`, `greater than`, `greater than or equal`, `in range` |
| Checkbox, select, radio, `Status` | `equals`, `not equal`, `is empty`, `is not empty` |
| Relation, list, geolocation, object | `contains`, `does not contain`, `is empty`, `is not empty` |

Notes on specific operators and values:

- `in range` shows two value fields: the start and the end of the range.
- `is empty` and `is not empty` do not need a value.
- For checkbox, select, radio and `Status` filters, you choose the value from a list. The `Status` filter is useful in content types with [Draft & Public](draft-public.md) mode, for example to list all `modified` objects.
- For relation filters, you search for and choose the related object.
- For dates, you choose a day in a date picker.

### Share and keep filters

Filters are part of the page address (URL). You can bookmark the page or send the link to another user, and they see the same filtered list.
When you open an object and return to the list with the form back or `Cancel` button, Flotiq restores the filters you used, until you close the browser tab.

To query objects with the same filters from your code, see [Listing content objects](../../API/content-type/listing-co.md).

## Sort, resize and arrange columns

- **Sort** - click a column header. Click it again to change the sort direction.
- **Resize** - drag the right edge of a column header.
- **Show, hide and reorder columns** - click the gear icon at the right end of the table header. In the `Show in table` list, turn columns on or off, and drag them to change their order.
- **Rows per page** - choose 10, 20, 50, 100 or 200 in `Results per page` above the table.

Flotiq remembers the column settings and sort order for each content type in your browser.
To go back to the default table, click `Reset grid`. It also removes all filters.

## Image thumbnails

If a content type has a media field, the table shows the image thumbnail in that column. You do not need a plugin for this.

- Click the thumbnail to see a larger version of the image. Below the image, the file name links to the original file, which opens in a new tab.
- For files that are not images, the table shows the file extension, for example `pdf`.
- If a field holds more than one media item, the table shows the number of items instead of thumbnails.

![Thumbnails in Flotiq content object grid](../images/thumbnails/grid.png){: .center .width75 .border}

![Thumbnail modal in Flotiq](../images/thumbnails/modal.png){: .center .width75 .border}

## Related docs

- [Content objects](index.md)
- [Draft & Public](draft-public.md)
- [Content Objects API](../../API/content-objects.md)
