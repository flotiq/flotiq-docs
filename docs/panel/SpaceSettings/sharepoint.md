---
title: SharePoint integration
description: Browse files from Microsoft SharePoint and import them into the Flotiq Media Library.
tags:
  - Administrator
  - Content Creator
---

# SharePoint integration

With the SharePoint integration you can browse files stored in Microsoft SharePoint
and import them into the [Media Library](../media-library.md) of a Space, without
downloading them to your computer first.

The integration is available in every Space. It is turned off by default.

## Turn on SharePoint browsing

An `Organization Admin` turns the integration on for each Space:

1. Go to `Space Settings`.
2. In the top section, next to the Space name and ID, turn on **SharePoint browsing**.
3. Select **Save**.

![Space Settings with the SharePoint browsing switch](../images/space-settings/space-settings-top.png){: .border .center}

The Media Library of the Space now has a **SharePoint files** tab.

Turning the switch off hides the tab again. It does not disconnect the Microsoft
accounts of users who signed in before.

## Connect your Microsoft account

Each user connects their own Microsoft account. The connection belongs to your Flotiq
user, not to the Space.

1. Go to `Media Library` and open the **SharePoint files** tab.
2. Select **Log in to SharePoint**.
3. Sign in with your Microsoft account and accept the requested permissions.

![SharePoint files tab with the Connect your SharePoint account message](../images/space-settings/sharepoint-connect.png){: .border .center}

After you sign in, Microsoft sends you back to the **SharePoint files** tab.

Flotiq asks Microsoft for read-only access:

- read your files (`Files.Read`),
- read SharePoint sites you have access to (`Sites.Read.All`),
- stay signed in between sessions (`offline_access`).

Flotiq never changes or deletes files in SharePoint.

!!! note
    Your organization's Microsoft 365 settings can require an administrator to approve
    the Flotiq app before users can sign in. If the sign-in shows that approval is
    needed, contact your Microsoft 365 administrator.

## Import files

1. In **SharePoint site**, select a site. If you have many sites, select
   **Load more sites**.
2. In **Document library**, select a library.
3. Find the file. Use **Search SharePoint files...** to filter by name.
4. Select **Import file** on the file card.

Flotiq downloads the file and adds it to the Media Library. Images are saved as images,
other files as files. The same upload rules and plan limits apply as for files you
upload from your computer. The imported file appears in the **Uploaded files** tab and
can be used in content objects like any other media.

Each file card shows the file name, type, size and a link to open the file in
SharePoint.

## Disconnect

Select **Disconnect SharePoint** on the **SharePoint files** tab. Flotiq removes the
stored Microsoft sign-in for your user. Files that you already imported stay in the
Media Library.

Flotiq also removes the Microsoft sign-in when you log out of Flotiq.

## Related docs

- [Media Library](../media-library.md)
- [Space Settings](index.md)
- [User roles](../user-roles.md)
