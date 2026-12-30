---
title: Flotiq MCP server for ChatGPT, Claude, Copilot
description: "Connect ChatGPT, Claude, GitHub Copilot or Codex to your Flotiq content with the Model Context Protocol: server URL, authentication and tools."
tags:
  - Developer
  - Content Creator
---

# Flotiq MCP Server

The Flotiq MCP Server lets AI assistants - like ChatGPT, Claude, GitHub Copilot or Codex - read and modify content in
your Flotiq account. It implements the [Model Context Protocol](https://modelcontextprotocol.io){:target="_blank"}, an
open standard for connecting language models to external data sources and tools.

Instead of copying content between your CMS and a chat window, you can simply ask:

* *"How many products do I have in Flotiq?"*
* *"Create a blog post about our new pricing and leave it as a draft."*
* *"Find all events without a cover image."*
* *"Create an Author content type and link it to my blog posts."*

## Server URL

Use the following address wherever your client asks for an MCP server URL:

```
https://mcp.flotiq.com/mcp
```
{ data-search-exclude }

The server uses the **streamable HTTP** transport.

!!! note "Paid plans only"
    The Flotiq MCP Server works with Spaces on a paid plan. For Spaces on the << plan_names.free >> plan or on a trial,
    every tool returns an error with HTTP status 403 and the message
    `MCP is available on paid plans only. Upgrade your plan to use it`. See [Billing](../../panel/billing.md) to change
    the plan.

## Authentication

The server authenticates with **OAuth 2.1** by default - you do not need to create or paste an API key. You can also
[sign in with an API key](#signing-in-with-an-api-key). When you connect the server
for the first time, your client opens a Flotiq login page:

![](../images/mcp/oauth-login.png){: .center .width75 .border}

After signing in, Flotiq asks what the client may access:

![](../images/mcp/oauth-space-selection.png){: .center .width75 .border}

**Space** - pick the [Space](../../panel/spaces.md) the assistant will work with. The connection is bound to that one
Space.

**Permissions** - choose the access scope:

| Scope          | Available tools                                                                                                                                        |
|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Read`         | `data_efficient_list_ctd`, `get_content_type`, `list_objects`, `get_object`, `whoami`                                                                   |
| `Read & Write` | all tools, including `create_object`, `update_object`, `publish_object`, `create_content_type`, `update_content_type` and `create_media_upload_url`     |

Grant `Read` unless you actually want the assistant to change your content. This limit is enforced by Flotiq, so it
holds regardless of how your client is configured.

!!! Note
    To switch to a different Space or change the scope, reconnect the server in your client and go through the login flow
    again. You can also add the server twice under different names - for example a read-only connection to production and
    a read-write one to a test Space.

The assistant acts on your behalf and inherits your permissions within the selected Space.

Most clients support Dynamic Client Registration, so the OAuth Client ID and Client Secret fields can be left empty.

### Signing in with an API key

Instead of OAuth, you can connect with a Flotiq [API key](../../API/index.md). This is useful for clients that do not
support OAuth, or for scripts and agents that run without a browser. Send the key in the `Authorization` header, with
the `Apikey` prefix:

```
Authorization: Apikey YOUR_FLOTIQ_API_KEY
```
{ data-search-exclude }

The key decides what the assistant can do:

* The connection works in the Space of the key.
* A read-only key allows only the read tools. A read and write key allows all tools.
* A [scoped API key](../../API/index.md) limits the assistant to the Content Types and operations you selected for that
  key.

Use a read-only key unless the assistant needs to change content. Store the key in your client's secret or environment
variable settings, not in a file you share or commit to a repository. See [Cursor](cursor.md#sign-in-with-an-api-key)
for an example configuration.

## Available tools

| Tool                      | Access | Description                                                     |
|---------------------------|--------|-----------------------------------------------------------------|
| `data_efficient_list_ctd` | read   | Lists all Content Type Definitions in your Flotiq account       |
| `get_content_type`        | read   | Fetches a single Content Type                                   |
| `list_objects`            | read   | Lists Content Objects of a given Content Type                   |
| `get_object`              | read   | Fetches a single Content Object by its ID                       |
| `create_object`           | write  | Creates a new Content Object of a given Content Type            |
| `update_object`           | write  | Updates an existing Content Object                              |
| `publish_object`          | write  | Publishes a draft object so it becomes publicly visible         |
| `create_content_type`     | write  | Creates a new Content Type Definition                           |
| `update_content_type`     | write  | Changes fields and settings of an existing Content Type         |
| `whoami`                  | read   | Returns the Space (ID, name, slug and plan) and the organization (ID and name) the connection works in |
| `create_media_upload_url` | write  | Creates a one-time URL for uploading one file to the Media Library                              |

## Managing content

With the `Read` scope the assistant can browse and search your [Content Objects](../../panel/ContentObjects/index.md).
With the `Read & Write` scope it can also create, update and publish them. You can describe what you need in plain
language, for example:

* *"List all blog posts published this month."*
* *"Create a draft blog post about our new pricing."*
* *"Fix typos in the description of the 'Summer sale' product and publish it."*

Objects created through `create_object` follow the same [Draft & Public](../../panel/ContentObjects/draft-public.md)
rules as objects created in the Flotiq editor.

![](../images/mcp/mcp-manage-content.png){: .center .width50 .border}

## Managing Content Types

With the `Read & Write` scope the assistant can also design your data model - create new
[Content Types](../../panel/content-types.md) and change existing ones. You can describe what you need in plain
language, for example:

* *"Create a Product content type with a name, price, description, gallery and a unique slug generated from the
  name."*
* *"Add a required 'Reading time' number field to Blog post."*
* *"Enable Draft & Public on the Event content type."*

![](../images/mcp/mcp-create-update-content-type.png){: .center .width50 .border}

## Checking the connected Space

The `whoami` tool tells the assistant which Space and organization it works in, and which plan the Space uses. Ask, for
example:

* *"Which Flotiq Space are you connected to?"*

This is useful when you connect several Spaces, for example a test Space and a production Space, and want to make sure
the assistant changes the right one.

## Uploading media

With the `Read & Write` scope, the assistant can add images and other files to the
[Media Library](../../panel/media-library.md) and use them in your content. Ask, for example:

* *"Upload hero.png from this folder and set it as the cover image of the 'Summer sale' blog post."*

The file does not go through the MCP connection. The upload has three steps, which the assistant performs on its own:

1. The assistant calls `create_media_upload_url`. The tool returns an upload URL that works once and expires after 5
   minutes.
2. The assistant sends the file to that URL with an HTTP `POST` request (`multipart/form-data`, field `file`), for
   example:

    ```bash
    curl -F file=@hero.png https://mcp.flotiq.com/upload/...
    ```
    { data-search-exclude }

    For files that are not images, such as PDF or ZIP files, it also sends `-F type=file`.

3. Flotiq returns the new media object. The assistant puts its `dataUrl` in a media field of a Content Object.

The upload uses the same credentials as the connection, so the same permissions and plan limits apply. The maximum file
size is 10 MB.

!!! note
    Your client must be able to send HTTP requests from your computer or from its code sandbox, for example
    [Cursor](cursor.md) or Claude Code. In the Claude app and on claude.ai, allow the code sandbox to reach the
    `mcp.flotiq.com` domain in **Settings &rarr; Capabilities**. On Claude Team and Enterprise plans, an administrator
    changes this setting. If the upload fails with a network error or HTTP 403 from a proxy, the client is blocking the
    domain.

## Setting up your client

* [ChatGPT](chatgpt.md)
* [Claude](claude.md)
* [VS Code Copilot](copilot.md)
* [Codex](codex.md)
* [GitHub Copilot CLI](copilot-cli.md)
* [Cursor](cursor.md)

Any other MCP-compatible client will work as well - point it at the server URL above and complete the OAuth flow.

## Working safely with write tools

The write tools are available only if you granted the `Read & Write` scope, and they change content in your Flotiq
account immediately - Flotiq does not ask for a second confirmation. Before you start:

1. **Require confirmation for write tools.** Most clients let you decide per tool whether the model may run it
   automatically. Allow `data_efficient_list_ctd`, `get_content_type`, `list_objects`, `get_object` and `whoami`, and require
   confirmation for `create_object`, `update_object`, `publish_object`, `create_content_type`, `update_content_type` and
   `create_media_upload_url`.
2. **Test on a separate Space.** [Spaces](../../panel/spaces.md) are isolated, so you can experiment without touching
   production content - just pick the test Space on the login screen when connecting. This is especially important
   for Content Type changes, which affect every object of that type.
3. **Review the diff.** Assistants can misread your data model. Check changed objects and Content Types in the Flotiq
   editor.

## Related docs

- [Universe overview](../overview.md)
- [Get Started with API](../../API/get-started.md)
- [Content Types](../../panel/content-types.md)
- [Spaces and Organization](../../panel/spaces.md)
