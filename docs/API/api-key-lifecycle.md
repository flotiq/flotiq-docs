---
title: API key lifecycle
description: Best practices for creating, rotating, and revoking API keys in Flotiq.
tags:
  - Developer
---

# API key lifecycle

This page explains how to safely manage API keys from creation to revocation.

## Key types

Flotiq supports:

- **Application keys** for broad access to one Space,
- **Scoped API keys** for integration-specific access.

For basic set up, see [API access & scoped keys](./index.md).

## Lifecycle stages

### 1. Create

Create a dedicated key per integration.
Do not share one key across multiple systems.

### 2. Scope

Apply the least privilege:

- grant only required content types,
- grant only required actions (`read`, `create`, `update`, `delete`),
- prefer read-only keys for frontend delivery.

### 3. Store

Store keys in a secrets manager or environment variables.
Do not commit keys to source control.

### 4. Monitor

Track key usage in your operational dashboards.
Investigate unusual request spikes, unknown origins, or repeated authorization failures.

### 5. Rotate

Rotate keys on schedule and after personnel or integration changes.
During rotation:

1. Create a replacement key.
2. Deploy integration updates.
3. Verify successful traffic with new key.
4. Remove or regenerate old key.

#### Regenerate a key in the Panel

Regenerating a key replaces its value with a new one. The old value stops working immediately, so every application that uses it loses access to the API until you update it.

To prevent accidental regeneration, Flotiq asks you to type the name of the key:

1. Go to `API Keys` in the left menu.
2. Click the regenerate button next to the key.
3. In the confirmation window, type the key name in the `Type the API key name` field, exactly as it is shown on the list. Leading and trailing spaces are ignored.
4. Click `Regenerate`.

<!-- screenshot: Regenerate API key confirmation window with the "Type the API key name" field -->

If the name does not match, Flotiq shows `The entered key name does not match.` and does not regenerate the key. The same confirmation applies to application keys and scoped API keys.

After you regenerate a key, copy the new value and update all applications that use the key.

### 6. Revoke

Revoke keys immediately when compromised or no longer needed.

## Environment strategy

Use separate keys for:

- local development,
- staging,
- production.

This limits the impact of a leaked key and simplifies incident response.

## Incident response checklist

If a key is exposed:

1. Regenerate or remove the key immediately.
2. Replace the key in all affected services.
3. Review recent API activity for suspicious access.
4. Restrict scopes further where possible.

## Related docs

- [API access & scoped keys](./index.md)
- [Rate limits and API usage](./rate-limits.md)
- [Access control](../panel/access-control.md)

