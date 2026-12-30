---
title: Singleton Types plugin (retired)
description: The Singleton Types plugin is retired. Singleton content types, built into Flotiq, replace it.
tags:
  - Developer
---

!!! warning "This plugin is retired"
    The Singleton Types plugin is no longer available in the plugin list, and it is not developed any more. Singletons
    are now built into the content type editor: see [Singleton content types](../singleton-types.md). Flotiq marked the
    content types selected in the plugin as singletons. See
    [Moving from the Singleton Types plugin](../singleton-types.md#moving-from-the-singleton-types-plugin).

    This page describes the old plugin and is kept for reference only. You can uninstall the plugin.

The plugin allows setting selected content types as singletons, redirecting object views to creation or editing skipping the content objects grid.

## Installing the Singleton Types plugin

Find in the right sidebar panel `Plugins` and select.

![Flotiq plugins](images/sidebar-plugins.png){: .center .width25 .border}

On the next screen, click the plus icon next to `Flotiq singleton types plugin` to install and enable the plugin.

![Install Singleton Types plugin](images/singleton-types/install.png){: .center .width75 .border}

Once the plugin is enabled, click `Manage` to open the modal with the form.

![Manage Singleton Types plugin](images/singleton-types/manage.png){: .center .width75 .border}

Next, fill in the details and click `Save changes` to complete your plugin setup.

![Setting up Singleton Types plugin in Flotiq](images/singleton-types/settings.png){: .center .width75 .border}

* Singleton types - Defines the type of objects that should only contain one record.

## Usage

Now when you click on the types selected in the plugin configuration you will be taken directly to the edit or add page of Content object

![Navigation in Singleton Types plugin](images/singleton-types/navigation.png){: .center .width5 .border}

## Related docs

- [Panel overview](../index.md)
- [API access & scoped keys](../../API/index.md)
- [Content Objects](../../API/content-objects.md)
- [Webhooks overview](../webhooks/index.md)



