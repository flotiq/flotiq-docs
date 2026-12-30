---
title: Data model diagram plugin
description: See all Content Types of a Space, their fields and relations on one interactive diagram, and export it to PNG, SVG or print.
tags:
  - Developer
  - Administrator
---

# Data model diagram plugin

The Data model diagram plugin draws the Content Type Definitions of your Space as an interactive diagram. Each Content
Type is a card with its fields, and relation fields are lines that connect the cards. Use it to understand an unfamiliar
Space, to plan changes to your data model, or to share the structure of your content with your team.

<!-- screenshot: the Data model page with several Content Type cards, relation lines, the type list on the left and the toolbar on top -->

## Installing the Data model diagram plugin

Find `Plugins` in the sidebar and select it.

![Flotiq plugins](images/sidebar-plugins.png){: .center .width25 .border}

On the next screen, find `Data model diagram` in the plugin library and click the plus icon next to it to install and
enable the plugin.

<!-- screenshot: Data model diagram in the plugin library with the install (plus) icon -->

After installation, a new **Data model** item appears in the sidebar, below **Plugins**. Click it to open the diagram.
The diagram opens on its own page in the editor.

<!-- screenshot: sidebar with the Data model item below Plugins -->

The plugin needs the following permissions, which you accept when you install it:

| Permission                                         | Used for                                                       |
|----------------------------------------------------|----------------------------------------------------------------|
| Read all Content Type Definitions                  | Drawing the Content Types and their fields                     |
| Read all Content Objects                           | Showing the number of objects of each Content Type             |
| Read and update `_plugin_settings`                 | Saving a shared layout with **Save layout**                    |

If the plugin cannot read objects of a Content Type, the card shows `–` instead of the number of objects.

## What the diagram shows

* **Content Types as cards.** Every Content Type in your Space is a card. The card lists its fields with their types.
  Fields inside a list field are indented.
* **Media and tags.** The system types for media and tags are shown like your own Content Types. Other system types,
  such as plugin settings or webhooks, are left out.
* **Field badges.** `req` marks a required field, `UK` a unique field and `T` a field that is part of the object title.
* **Relations.** A relation field shows its target, for example `→ author`. A relation that accepts many objects ends
  with `[]`, for example `→ category[]`. A line connects the relation field with the target Content Type. Hover over a
  card to highlight its relations.
* **Object counts.** Each card shows how many objects the Content Type has.

Click the title of a card to open the Content Type Definition. Click the object count to open the list of objects.

## Arranging the diagram

* **Drag cards** to change their position.
* **Auto layout** in the toolbar arranges all visible cards automatically.
* **Zoom and fit view** are in the controls in the corner of the canvas. A minimap helps you move around large diagrams.
* **Fullscreen** (the button with four corner arrows) shows the diagram on the whole screen.
* **Show fields** switches between full cards and cards with titles only.
* **Refresh** (the `⟳` button) loads the Content Types and object counts again, for example after you change a
  definition in another tab.

### Hiding and finding Content Types

Click **List types** in the toolbar to show the list of Content Types on the left side of the diagram. In the list you
can:

* search Content Types and fields by name; press `Enter` to move the diagram to the first result,
* hide or show a Content Type with its checkbox,
* hide or show all Content Types with **Hide all** and **Show all**,
* click a Content Type to move the diagram to its card.

You can also hide a Content Type with the `×` button on its card.

## Saving the layout

The plugin keeps your card positions and hidden Content Types in your browser automatically, so the diagram looks the
same the next time you open it on the same computer.

To share a layout with everyone in the Space, use the buttons in the toolbar:

* **Save layout** stores the current positions and hidden Content Types in the plugin settings of the Space.
* **Load layout** applies the saved layout. The button is inactive until someone saves a layout.
* **Reset** shows all Content Types and arranges them with auto layout. It does not remove the saved layout.

!!! note
    To save a layout, you need permission to edit plugin settings in the Space. If you do not have it, the plugin shows
    an error message and the layout stays only in your browser.

## Exporting and printing

Open the **Export** menu in the toolbar and choose:

* **PNG image** - downloads `data-model.png`,
* **SVG image** - downloads `data-model.svg`,
* **Print…** - opens the print dialog of your browser.

The export always contains the whole diagram with all visible Content Types, not only the part that is on the screen.
Hidden Content Types are not exported. A spinner shows while the image is being prepared, which can take a moment for
large data models.

<!-- screenshot: the Export menu open with PNG image, SVG image and Print… -->

## Plugin settings

The gear button in the toolbar opens the Plugins page. Click **Manage** next to `Data model diagram` to see:

* a short description of the plugin and where to find it,
* information about the saved layout: when it was saved, how many card positions it holds and how many Content Types it
  hides,
* **Remove saved layout**, which deletes the shared layout from the plugin settings.

<!-- screenshot: the Manage modal of the Data model diagram plugin with the saved layout information -->

The plugin follows the light and dark mode of the editor.

## Related docs

- [Plugins overview](../plugins-overview.md)
- [Content Types](../content-types.md)
- [Content Objects](../ContentObjects/index.md)
- [Field types](../ContentObjects/field-types.md)
