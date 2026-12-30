---
title: Content Translations and DeepL
description: Edit content in several languages and translate text fields automatically with DeepL. Built into Flotiq, it replaces the Multilingual plugin.
tags:
  - Content Creator
  - Developer
---

# Content Translations

Content Translations let you edit content objects in several languages. Each
translated object keeps its main content in the default language and a translation
for every other language. With a DeepL API key, Flotiq can also fill the translations
automatically.

Content Translations are part of [Space Settings](SpaceSettings/index.md) and need no
plugin.

!!! note
    Content Translations replace the [Multilingual plugin](Plugins/Multilingual.md).
    Flotiq moved the plugin's settings to Content Translations, including languages,
    the DeepL API key and the selected content types. Translations saved with the
    plugin stay in your objects. See [Moving from the Multilingual plugin](#moving-from-the-multilingual-plugin).

## Set up translations

1. Go to `Space Settings` and find **Content Translations**.
2. Select **Configure**. The setup window has four steps:
    1. **Languages** - select at least two **Content Languages** and choose the
       **Default language**. The languages apply to the whole Space: every translated
       content type uses them.
    2. **Content types** - select the content types to translate.
    3. **DeepL** - paste your **DeepL API key**, or select **Skip and finish** to
       translate manually. You can add the key later.
    4. **DeepL fields** - choose which fields DeepL translates (see
       [Automatic translation with DeepL](#automatic-translation-with-deepl)).
3. Select **Save and finish**.
4. Select **Save** in the top bar of `Space Settings`.

![Set up Content Translations window, Languages step](images/translations-languages.png){: .border .center}

Choose as the default language the one most of your content is written in. The
default language is the language of the object's main fields. Changing it later does
not convert existing content.

After setup, the **Content Translations** section shows the languages, content types,
DeepL status and automatically translated fields. Use **Manage** to change them. The
**Manage Content Translations** window has two tabs:

- **Languages** - languages, default language and translated content types,
- **DeepL** - the API key and the fields DeepL translates.

![Content Translations section with the configuration tiles](images/translations-tiles.png){: .border .center}

### Turn translations on for one content type

You can also turn translations on or off in the content type definition editor. The
**Content Translations** panel next to the fields has a switch for the edited type.
Save the content type to apply the change.

The panel works only after you set up languages in `Space Settings`. Until then it
shows *Content translations are not configured in this space yet*.

When you turn translations on for a type that already has objects, the existing
objects stay in the default language and the other languages start empty.

## Edit translated content

In the object form of a translated content type, a bar with language tabs appears
above the fields. The default language is always the first tab.

![Content object form with language tabs](images/translations-object-tabs.png){: .border .center}

- The default language tab edits the main fields of the object.
- When you open another language for the first time, Flotiq creates the translation
  with a copy of the current values from the default language. Edit them and save
  the object.
- Later changes in the default language are not copied to translations that
  already exist. Use **Translate** or edit them yourself.
- A tab with a validation error is marked, so you can find the language that needs
  a fix.
- Relation fields in a translation have a **Sync values** button. It copies the
  value of the field from the default language.

Fields that must be filled in the default language must also be filled in every
translation. Unique fields are not checked for uniqueness in translations, because a
word can be spelled the same in different languages.

!!! warning
    If you remove a language from the Space settings, its translations stay in the
    objects until the next save. When you save an object, Flotiq keeps only the
    translations for languages that are still configured.

## Automatic translation with DeepL

Flotiq can send the text of an object to [DeepL](https://www.deepl.com/pro-api)
and put the result into the translations.

Flotiq does not provide a DeepL account. You need your own DeepL API plan and API key.
DeepL bills translation usage according to your plan. You can find the key in your
DeepL account, under **API Keys**.

To connect DeepL:

1. Go to `Space Settings -> Content Translations` and select **Manage**.
2. Open the **DeepL** tab and paste the key into **DeepL API key**.
3. Choose the fields to translate:
    - **All text fields** - DeepL translates every Text, Textarea, Rich text and
      Markdown field in all translated content types. Slug and password fields are
      skipped.
    - **Choose fields** - select the fields for each content type.
4. Save the window and the `Space Settings` page.

You can also change the fields for one content type with **Automatic translation**
in the **Content Translations** panel of the content type definition editor.

To translate an object:

1. Fill the fields in the default language.
2. Select **Translate** next to the language tabs.

DeepL translates the selected fields from the default language into all other
languages and replaces the values of these fields in the translations. Rich text
fields keep their formatting. Fields that are empty in the default language are not
sent. Review the result and save the object.

If DeepL does not support one of your languages, Flotiq shows *DeepL does not
translate to:* with the language names. The other languages are still translated.

!!! note
    Flotiq sends DeepL requests to the DeepL API Free endpoint. Use a DeepL API Free
    key.

## Turn translations off

- For one content type: remove it in `Space Settings -> Content Translations ->
  Manage`, or turn the switch off in the content type editor.
- For the whole Space: select **Turn off translations** in the **Manage Content
  Translations** window.

Flotiq asks whether to remove the translation fields:

- **Remove translation fields and data** - removes the `__translations` field from the
  content type and deletes all translations of its objects. This cannot be undone.
- **Keep translation fields** - cancels the change.

![Do you want to remove translation fields? window](images/translations-remove-fields.png){: .border .center}

## Translations in the API

A translated content type has `"translate": true` in its definition and an extra
field, `__translations`. Flotiq adds the field when you turn translations on and keeps
it in sync with the other fields when you change the content type. The field is
hidden in the content type editor. Do not edit it manually.

`__translations` is a list. Each item has the language code in `__language` and the
translated values of the object's fields. The default language is not in the list;
its values are the object's main fields. Language codes follow ISO 639-1, for example
`en`, `pl`, `de`.

For an object with `title` and `slug` fields, English as the default language and
Polish as a second language:

```json
{
  "id": "blogpost-1",
  "title": "My first blog post",
  "slug": "my-first-blog-post",
  "__translations": [
    {
      "__language": "pl",
      "title": "Mój pierwszy post na blogu",
      "slug": "moj-pierwszy-post"
    }
  ]
}
```
{ data-search-exclude }

Read and write `__translations` like any other field, with the
[Content API](../API/content-objects.md) or [GraphQL](../API/graph-ql.md).

### Settings object

The Space settings are stored in one object of the internal content type
`_multilingual_settings`, with the ID `flotiq.multilingual`:

```json
{
  "id": "flotiq.multilingual",
  "languages": ["en", "pl", "de"],
  "default_language": "en",
  "deepl_enabled": true,
  "deepl_api_key": "...",
  "deepl_config": [
    { "content_type": "blogpost", "fields": ["title", "content"] }
  ]
}
```
{ data-search-exclude }

### DeepL endpoint

`POST /api/v1/deepl/translate` sends text to DeepL with the API key from the Space
settings and returns the DeepL response unchanged. It requires an API key with update
access.

```bash
curl -X POST "https://api.flotiq.com/api/v1/deepl/translate" \
  -H "X-AUTH-TOKEN: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": ["Hello world"], "source_lang": "EN", "target_lang": "PL"}'
```
{ data-search-exclude }

The endpoint returns `400` when DeepL is not set up or the DeepL key is invalid, and
`502` when DeepL cannot be reached.

## Moving from the Multilingual plugin

Flotiq moved the settings of the Multilingual plugin to Content Translations in every
Space that used it:

- the plugin's languages and default language became the Space languages,
- the content types selected in the plugin got `"translate": true`,
- the DeepL API key and field selection moved to the DeepL settings.

The `__translations` field and the translations in your objects did not change, so
your front-end code that reads `__translations` keeps working. You do not need the
Multilingual plugin any more.

## Related docs

- [Space Settings](SpaceSettings/index.md)
- [Singleton content types](singleton-types.md)
- [Content types](content-types.md)
- [Content objects API](../API/content-objects.md)
