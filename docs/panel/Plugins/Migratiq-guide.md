---
title: Migratiq Guide plugin
description: After you move content to Flotiq with Migratiq, the Migratiq Guide plugin shows the steps left to finish the migration on the dashboard of your Space.
tags:
  - Content Creator
  - Developer
  - Administrator
---

# Migratiq Guide plugin

Migratiq moves content from another CMS, such as Contentful or Payload, to a Flotiq Space. When the import finishes,
some work is usually left: a few entries may need a manual fix, your website still reads from the old CMS, and the old
CMS is still running. The Migratiq Guide plugin shows these remaining steps as a checklist on the dashboard of the Space,
so your team can finish the migration in Flotiq.

<!-- screenshot: dashboard with the "After migration" section, title "Finish your move to Flotiq" and the three steps -->

## How the plugin is enabled

You do not need to install the plugin yourself. Migratiq enables it at the end of an import and saves the summary of the
migration in the plugin settings. The guide appears on the dashboard of the Space as a section called
**After migration**.

If the plugin settings do not contain a migration, the plugin shows nothing.

Progress is saved in the plugin settings, so everyone in the Space sees the same state. The settings do not contain API
keys or the content of your entries, and the plugin does not send data to any server other than Flotiq.

## The steps

The guide has up to three steps. The header shows how many steps are left, and each step shows its status, for example
`To do`, `12 left` or `Done`.

If your Space holds more objects than the << plan_names.free >> plan allows, the guide also shows a message with the number
of objects and asks you to choose a plan before your trial ends.

### 1. Check what needs a look

This step lists everything that Migratiq skipped or moved in a simpler form, grouped by Content Type, files and
webhooks. The step appears only when there is something to check.

* **Simplified** items are in Flotiq, but some data changed on the way. For example, a link points to a missing entry,
  some rich text formatting became plain text, or a value did not match the field type.
* **Skipped** items are not in Flotiq. For example, a file could not be downloaded or was larger than your plan allows.

Each row explains what happened and what to do about it. For simplified entries, **Edit in Flotiq** opens the object in a
new tab, so you can fix it. When an entry has the same problem in several languages, the row shows the language codes
next to the entry ID, with the main language first.

Tick off each item when you have checked it, or tick a whole group at once. **Show more** loads the next 50 items of a
long group. When you are done, click **I've checked everything**.

<!-- screenshot: step 1 expanded with a group of simplified entries, checkboxes and Edit in Flotiq links -->

### 2. Switch your website to Flotiq

This step helps you point your website or mobile app at Flotiq instead of the old CMS. Its title depends on what you
told Migratiq the content is used for: a website, a mobile app, or both.

For a website, the step guides you through:

1. **Download the AI kit.** The `migratiq-kit.zip` file contains a skill for your coding assistant and `mapping.json`,
   the list of old and new names of every Content Type and field. Unpack it in your project.
2. **Add a read-only key.** Copy the read-only API key of the Space from **API keys** in the Flotiq menu and set it as
   `FLOTIQ_API_KEY` in your project. Migratiq never sees this key.
3. **Give the prompt to your coding assistant.** The guide shows a ready prompt that tells the assistant to follow the
   skill and use the list of names. Click **Copy the prompt**. The kit is written for Next.js projects that switch to
   the [Flotiq SDK](../../SDK/overview.md).
4. **Deploy and check** that the pages of your website show content from Flotiq.

For a mobile app, there is no AI kit. The step lets you download the list of names, so your developers can switch the
app by hand, then asks you to release the new version of the app.

If the migration created webhooks, the step reminds you to turn them on. Migratiq creates webhooks switched off and
without secrets, so fill in the address and headers in [Webhooks](../webhooks/index.md), then enable them.

When your website or app reads from Flotiq, click the confirmation button at the end of the step, for example
**My website reads from Flotiq**.

<!-- screenshot: step 2 expanded with Download the AI kit, the prompt and Copy the prompt -->

### 3. Turn off the old CMS

This step becomes available after step 2. It reminds you that nothing needs the old CMS anymore, so you can downgrade or
cancel it (or shut down a self-hosted Payload instance). If some languages are still only in the old CMS, the step tells
you which ones, so you keep the old CMS until you copy them.

Migratiq deletes the access you gave it at the end of the migration. To be sure, remove Migratiq from the authorized
apps in Contentful, or delete the account you created for the migration in Payload.

Click **I've turned it off** to finish the guide.

## Hiding the guide

When all steps are done, the guide shows **You've moved to Flotiq** and a **Hide this guide** button. You can also hide
the guide at any time with the **Hide this guide** link at the bottom, for example when you already finished these steps
in Migratiq. Ticks made in Migratiq do not reach the guide in Flotiq.

After you hide it, the guide disappears from the dashboard when you reload the page. Until then you can bring it back
with **Show it again**.

## Related docs

- [Plugins overview](../plugins-overview.md)
- [Dashboard](../dashboard.md)
- [API keys](../../API/index.md)
- [Webhooks overview](../webhooks/index.md)
