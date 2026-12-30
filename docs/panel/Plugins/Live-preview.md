---
title: Live Preview Plugin
description: Use live preview plugin for real-time transmission of data from content object forms to display content changes live.
tags:
  - Developer
---

# Live Preview Plugin

The Live Preview Plugin is used for real-time transmission of data from content object forms, allowing the end application to display content changes live. The plugin generates links that let you open drafts of your pages directly from the editor with a live-streaming preview. It works best with Next.js-based sites.

## Live Preview vs Content Preview

Flotiq offers two preview plugins for different use cases:

| Feature              | Live Preview                        | Content Preview                            |
|----------------------|-------------------------------------|--------------------------------------------|
| **Preview type**     | Real-time websocket stream          | Static link to draft page                  |
| **Updates**          | Automatic - updates as you type     | Manual - refresh to see changes            |
| **Technology**       | WebSocket connection                | Static HTTP link                           |
| **Setup complexity** | Requires npm package integration    | Simple - just configure URL template       |
| **Use case**         | Real-time editing with live preview | Quick draft verification, simple workflows |
| **Performance**      | Continuous connection required      | Lower bandwidth, no ongoing connection     |

Choose **Live Preview** if you want real-time synchronization between your editor and website. Choose **Content Preview** if you need a simple way to preview your draft content.

## Requirements

- Live Preview plugin **0.8.1 or newer**. Older versions do not work with the current Flotiq collaboration server. Update the plugin in `Plugins` if your Space uses an older version.
- A site that uses [@flotiq/nextjs-live-preview](https://www.npmjs.com/package/@flotiq/nextjs-live-preview) **0.8.0 or newer**, with Next.js 15 or newer, React 19 or newer and the Flotiq API SDK 0.6 or newer. Versions before 0.8.0 do not work with the current collaboration server; see the migration notes in the package README.

## Installing Live Preview Plugin

Find in the right sidebar panel `Plugins` and select.

![Flotiq plugins](images/sidebar-plugins.png){: .center .width25 .border}

On the next screen, click the plus icon next to `Live Preview Plugin` to install and enable the plugin.

![Install Live Preview Plugin](images/live-preview/install.png){: .center .width75 .border}

Once the plugin is enabled, click Manage to open the modal with the form.

![Manage Live Preview Plugin](images/live-preview/manage.png){: .center .width75 .border}

Next, fill in the details and click `Save changes` to complete your plugin setup.

![Add config for Live Preview Plugin](images/live-preview/settings.png){: .center .width75 .border}

* **Page base URL** - To start, you may want to use `http://localhost:3000` to easily navigate between Flotiq and your local development environment. This will be accessible to all developers working on the site locally. Once you have your page deployed and publicly visible, you should change this URL.

* **Client Authorisation Key** - optional. A key you define yourself and store in your application's environment variables. The plugin adds it to the preview link as the `editor_key` URL parameter, and your site's live preview route compares it with its own value. Without this check, anyone who knows the preview route can see your draft content.

* **API key** - required. A read-only [scoped API key](../../API/index.md) for the content types you preview. Your site uses it to read the edited object and to connect to the Flotiq collaboration server.

* **Links configuration** - one or more entries, each with:

    * **Content types** - the content types for which the plugin generates links and shows the live preview.

    * **Page route template** - the URL template of your content pages. For example, you might use `/post/{slug}`, where `{slug}` corresponds to a field of your content type, such as the post's slug or ID. You can also use nested fields, like `{internal.createdAt}`, or list fields, such as `{addresses[0].city}`. The plugin also sends the fields used in the template to your site as `identifyingFields`, so the site can match list requests (for example a request by slug) to the edited object.

Now it's time to integrate your application with live preview plugin.

## Next.js integration

You can integrate live preview functionality into any project by responding to events sent by the Live Preview plugin during content editing.

We've prepared a Next.js integration that allows you to add live preview support to your project in just a few steps.
Documentation and setup instructions for integrating it into your Next.js project can be found in the [@flotiq/nextjs-live-preview](https://www.npmjs.com/package/@flotiq/nextjs-live-preview) package.

By default, the package connects to the public Flotiq collaboration server, `wss://collab-gateway.flotiq.com`. To use another server, for example on a dedicated Flotiq installation, set `NEXT_PUBLIC_WEBSOCKET_ENDPOINT` (and, for server-side reads, `WEBSOCKET_ENDPOINT`) in your application's environment variables.

![Live preview components](images/live-preview/live-preview-components.png){: .center .width50 .border}

## Usage

> **Note**: You must integrate your application with the Live Preview plugin to work properly.

Go to edit content object form and click `Preview` button in right sidebar.

![Live Preview button in Flotiq editor](images/live-preview/co-form-panel.png){: .center .width75 .border}

You will see the page is opened next to the form.

![Live Preview side by side view in Flotiq editor](images/live-preview/live-preview-side-by-side.png){: .border}

In this view you can:

- check the live preview status
- change the viewport of the application
- open application in the new tab
- close the preview

The preview needs a saved object. For a new object, save it first; until then, the plugin shows *Save the content to enable preview*.

If [real-time collaboration](../ContentObjects/collaboration-and-autosave.md) is turned on in the Space, the plugin does not open a second connection to the collaboration server. The preview uses the collaboration session of the form.

### Preview on localhost

When the `Page base URL` points to `localhost` (or `127.0.0.1`), the browser may ask for permission to let the Flotiq Panel connect to your computer's local network. Allow it. If the permission is blocked, the plugin shows *Live preview is unavailable*. Open the site settings next to the browser's address bar, allow the local network access, and refresh the preview.

## Related docs

- [Panel overview](../index.md)
- [API access & scoped keys](../../API/index.md)
- [Content Objects](../../API/content-objects.md)
- [Webhooks overview](../webhooks/index.md)

