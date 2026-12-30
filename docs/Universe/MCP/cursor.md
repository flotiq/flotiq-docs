---
title: Flotiq MCP Server in Cursor
description: Add the Flotiq MCP Server to Cursor and work with your Flotiq content from the Cursor agent.
tags:
  - Developer
---

# Flotiq MCP Server in Cursor

This guide shows how to add the [Flotiq MCP Server](index.md) to the Cursor code editor. After the setup, the Cursor
agent can read and change content in your Flotiq Space and upload files to the Media Library.

## Prerequisites

1. [Flotiq account](https://editor.flotiq.com){:target="_blank"} with a Space on a paid plan
2. Cursor installed

## Setup

### 1. Add the server

Cursor keeps MCP servers in an `mcp.json` file:

* `~/.cursor/mcp.json` in your home folder makes the server available in all projects,
* `.cursor/mcp.json` in a project folder makes it available in that project only.

You can also open the global file from **Cursor Settings &rarr; MCP** (in some versions **Tools & MCP**) by clicking
**Add new MCP server** (or **New MCP Server**).

Add the Flotiq server to the file:

```json
{
  "mcpServers": {
    "flotiq": {
      "url": "https://mcp.flotiq.com/mcp"
    }
  }
}
```
{ data-search-exclude }

<!-- screenshot: Cursor Settings, MCP section with the flotiq server listed -->

### 2. Sign in

Open **Cursor Settings &rarr; MCP**. The `flotiq` server shows that it needs a login. Click **Connect** (or **Login**).
Cursor opens the Flotiq [authorization flow](index.md#authentication) in your browser, where you pick the Space and the
access scope.

<!-- screenshot: the flotiq server in Cursor Settings with the Connect / Needs login button -->

After you sign in, the server shows a green status and the list of Flotiq tools.

### Sign in with an API key

Instead of OAuth, you can use a Flotiq API key. Cursor then connects without the browser login, and the connection works
in the Space of the key. Keep the key in an environment variable, for example `FLOTIQ_API_KEY`, and refer to it in
`mcp.json`:

```json
{
  "mcpServers": {
    "flotiq": {
      "url": "https://mcp.flotiq.com/mcp",
      "headers": {
        "Authorization": "Apikey ${env:FLOTIQ_API_KEY}"
      }
    }
  }
}
```
{ data-search-exclude }

Use a read-only key unless the agent needs to change content. See
[Signing in with an API key](index.md#signing-in-with-an-api-key) for details.

## Adjust tool permissions

In **Cursor Settings &rarr; MCP**, open the `flotiq` server to see its tools. Turn off the tools you do not want the
agent to use. To work in read-only mode, leave only `data_efficient_list_ctd`, `get_content_type`, `list_objects`,
`get_object` and `whoami` turned on.

Cursor asks before it runs an MCP tool, unless you turned on automatic running of tools. Keep the confirmation on for the
write tools, as described in [Working safely with write tools](index.md#working-safely-with-write-tools).

## Check the configuration

Open the agent chat and ask about your content, for example:

```
which flotiq space are you connected to, and how many content types does it have?
```
{ data-search-exclude }

The agent should call `whoami` and `data_efficient_list_ctd` and answer with the name of the Space and the number of
Content Types.

## Uploading files

Cursor can run terminal commands, so the agent can upload files from your project to the Flotiq Media Library. Ask, for
example:

```
upload public/images/hero.png to flotiq and use it as the image of the "Summer sale" product
```
{ data-search-exclude }

The agent calls `create_media_upload_url` and sends the file with `curl`. Cursor asks you to approve the terminal command
first. See [Uploading media](index.md#uploading-media) for how it works.

## Related docs

- [Flotiq MCP Server overview](index.md)
- [VS Code Copilot](copilot.md)
- [Universe overview](../overview.md)
- [Get Started with API](../../API/get-started.md)
