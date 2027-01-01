---
title: Flotiq MCP Server in Automatio
description: Add the Flotiq MCP Server to Automatio.
tags:
  - Content Creator
---

# Flotiq MCP Server in Automatio

This guide shows how to add the [Flotiq MCP Server](index.md) to [Automatio](https://automatio.ai){:target="_blank"},
an AI agent for automation, coding and research, in one chat.

## Prerequisites

1. [Flotiq account](https://editor.flotiq.com){:target="_blank"}
2. Automatio account

## Setup

### 1. Add the server

In Automatio, open **Integrations > MCP > Add by URL** and fill in the form:

| Field   | Value                                |
|---------|--------------------------------------|
| Name    | `Flotiq`                             |
| URL     | `https://mcp.flotiq.com/mcp`         |
| Sign-in | `Sign in with the provider (OAuth)`  |

Press **Save and continue**.

### 2. Authorize

Automatio opens the Flotiq [authorization flow](index.md#authentication), where you pick the Space and the access scope.

## Check the configuration

Start a chat and ask about your content, for example:

```
How many content types do I have in Flotiq?
```
{ data-search-exclude }

## Related docs

- [Flotiq MCP Server overview](index.md)
- [Universe overview](../overview.md)
