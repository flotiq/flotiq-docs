---
title: Flotiq Sections for Next.js
description: Add ready website sections managed in Flotiq, such as hero, features, FAQ or footer, to an existing Next.js project with the flotiq-sections CLI.
tags:
  - Developer
---

# Flotiq Sections for Next.js

`@flotiq/flotiq-sections-next` is a library of website sections for Next.js, with a CLI called `flotiq-sections`. Each
section is a React component together with a Flotiq Content Type for its content. Editors build pages in Flotiq from
these sections, and your Next.js application renders them.

The CLI works on top of the [shadcn CLI](https://ui.shadcn.com/docs/cli){:target="_blank"}. When you add a section, it:

1. copies the section source files into your application and installs their npm dependencies,
2. imports the matching Content Type Definition into your Flotiq Space,
3. regenerates the TypeScript types of your Flotiq API client.

The copied files become part of your application, so you can change them like the rest of your code. The sections are
based on [Flowbite blocks](https://flowbite.com/blocks/){:target="_blank"}, adapted to Flotiq content, Base UI and shadcn
color tokens.

## Requirements

* A TypeScript Next.js application. The section source targets Next.js 16 and React 19.
* Tailwind CSS. The sections use Tailwind CSS utility classes and are developed against Tailwind CSS v4.
* A Flotiq Space in which you can create and update Content Types.
* Two Flotiq API keys for that Space:
    * `FLOTIQ_API_KEY` - a read-only key, used to compare Content Types and generate types,
    * `FLOTIQ_RW_API_KEY` - a read and write key, used to import Content Types.
* Node.js and pnpm.

If a key is not set in the environment of your project, the CLI asks for it.

## Installing the CLI

Install the package as a development dependency in your Next.js project:

```bash
pnpm add -D @flotiq/flotiq-sections-next
```
{ data-search-exclude }

## Initializing the project

Run this command in the root folder of your Next.js project:

```bash
pnpm flotiq-sections init
```
{ data-search-exclude }

The command:

* runs `shadcn init` for Next.js,
* copies the page rendering files (`page-render` and its dependencies) to `src/rendering`,
* imports the `page` Content Type into your Flotiq Space,
* generates Flotiq API types for your application,
* installs the `flotiq-sections-setup` skill for coding assistants in `.github/skills/flotiq-sections-setup/SKILL.md`.
  The command only installs the skill, it does not run it.

Useful options:

| Option             | Effect                                                                                                    |
|--------------------|-----------------------------------------------------------------------------------------------------------|
| `--no-skill`       | Do not install the coding assistant skill.                                                                |
| `--no-page-render` | Do not copy the page rendering files and do not import the `page` Content Type. Use it when you render pages yourself. |
| `--overwrite`, `-o`| Overwrite the `page` Content Type in Flotiq without asking if it differs from the packaged one.           |
| `--skip-typegen`   | Do not regenerate Flotiq API types after the import.                                                      |

Other options are passed to `shadcn init`. To run `init` without prompts, for example in a script, set both API keys in
the environment and add shadcn's `--yes --defaults` options:

```bash
FLOTIQ_API_KEY=... FLOTIQ_RW_API_KEY=... pnpm flotiq-sections init --yes --defaults --overwrite
```
{ data-search-exclude }

## Adding sections

Add a section by its name:

```bash
pnpm flotiq-sections add hero
```
{ data-search-exclude }

The CLI also accepts the Content Type name of a section, for example `ff_section_hero`. To add every section, component
and helper from the library, use `--all`:

```bash
pnpm flotiq-sections add --all
```
{ data-search-exclude }

Sections are copied to `src/sections/<section-name>/`. Components, hooks and helpers that a section needs are added
with it, to `src/components`, `src/hooks`, `src/lib` and `src/rendering`.

When a section has a Content Type, the CLI compares it with the definition in your Flotiq Space:

* a missing Content Type is imported,
* an identical Content Type is skipped,
* a changed Content Type is overwritten only after you confirm. The default answer is **No**, which keeps your
  definition.

If nothing needs to be imported, the CLI also skips type generation. Add `--overwrite` (or `-o`) to overwrite changed
files and Content Types without asking, and `--skip-typegen` to import without regenerating types.

!!! warning
    Overwriting replaces your changed file or Content Type with the packaged version. Review the changes first,
    especially when you use `--overwrite`.

To check a change before you apply it, use one of the preview options. They do not change files or Content Types:

```bash
pnpm flotiq-sections add hero --dry-run
pnpm flotiq-sections add hero --diff
pnpm flotiq-sections add hero --view
```
{ data-search-exclude }

`--diff` also compares the Content Type with the one in Flotiq, and `--view` prints the whole Content Type Definition.

## Content Types

The CLI creates these Content Types in your Space:

* **Page** (`page`) - created by `init`. It holds the page `slug`, SEO fields (`seo_title`, `seo_description`,
  `seo_image`, `seo_keywords`), structured data (`ld_schemas`) and `sections`, an ordered list of relations to section
  objects.
* **FF Section/...** (`ff_section_<name>`) - one Content Type for each section you add, for example
  `ff_section_hero` (**FF Section/Hero**). Most sections have a `heading`, a `description`, the content of the section
  and a `variant` field, which selects the visual version of the section.

Editors create section objects and add them to the `sections` field of a page in the order in which they should appear.

<!-- screenshot: a Page object form in Flotiq with several sections in the sections field -->

## Available sections

| Section          | Content Type                  | Use it for                                                      |
|------------------|-------------------------------|-----------------------------------------------------------------|
| `navbar`         | `ff_section_navbar`           | Site navigation with logo, links, languages and buttons         |
| `hero`           | `ff_section_hero`             | Page header with heading, description, images and buttons       |
| `features`       | `ff_section_features`         | List of features with an image and buttons                      |
| `content-block`  | `ff_section_content_block`    | Text with images and buttons                                    |
| `content-list`   | `ff_section_content_list`     | Items with image, text and buttons, as a list, accordion or cards |
| `timeline`       | `ff_section_timeline`         | Events in time order                                            |
| `team`           | `ff_section_team`             | Team members                                                    |
| `testimonials`   | `ff_section_testimonials`     | Customer quotes                                                 |
| `social-proof`   | `ff_section_social_proof`     | Numbers with short descriptions, for example customer counts    |
| `logotypes`      | `ff_section_logotypes`        | Logos of customers or partners                                  |
| `faq`            | `ff_section_faq`              | Questions and answers                                           |
| `table`          | `ff_section_table`            | Table with column headings and rows                             |
| `map`            | `ff_section_map`              | Map with a location                                             |
| `embed`          | `ff_section_embed`            | Another page, such as a video player, embedded in an iframe     |
| `contact-form`   | `ff_section_contact_form`     | Contact form loaded from a form script URL                      |
| `footer`         | `ff_section_footer`           | Footer with logo, links, social media and copyright             |
| `cookie-banner`  | `ff_section_cookie_banner`    | Cookie consent banner with Google Consent Mode v2               |

`cookie-banner` is not a page section. Its Content Type is a singleton, and you render the banner in the layout of your
application. The package README describes how to connect it with Google Tag Manager.

## Rendering pages

The CLI does not create the Flotiq API client, API routes or Next.js pages. To finish the setup:

1. Run the [Flotiq Next.js setup CLI](nextjs-setup.md) to create the API client, the draft mode and revalidation routes,
   and the [Content Preview](../../panel/SpaceSettings/content-preview.md) settings. Choose the `Page` Content Type
   when it asks.

    ```bash
    npx flotiq-nextjs-setup
    ```
    { data-search-exclude }

2. Allow images from Flotiq in `next.config.ts`, because the sections use `next/image`:

    ```ts
    images: {
      remotePatterns: [
        { protocol: "https", hostname: "api.flotiq.com", pathname: "/image/**" },
      ],
    },
    ```
    { data-search-exclude }

3. Set `compilerOptions.target` in `tsconfig.json` to `"ES2018"`.
4. Create a catch-all route, for example `src/app/[...slug]/page.tsx`. Fetch the page with the matching `slug` and
   `hydrate: 2`, then pass it to the `PageRender` component from `src/rendering/page-render.tsx`. For the home page,
   fetch the page with an empty `slug`.
5. Add `SPACE_SLUG` to the environment of your application. The editing controls shown in draft mode need it.

`PageRender` renders the sections of a page in order and skips archived sections. To add your own section, create a
Content Type named `ff_section_<name>` and a component in `src/sections/<name>/<name>.tsx`.

!!! note
    Instead of steps 2-4, you can ask your coding assistant to run the `flotiq-sections-setup` skill that `init`
    installed. The skill asks which sections to add and configures Tailwind, images, routes and Content Preview. You
    still run `npx flotiq-nextjs-setup` yourself when the assistant asks, add `SPACE_SLUG`, and create the first page in
    Flotiq.

The package README on [npm](https://www.npmjs.com/package/@flotiq/flotiq-sections-next){:target="_blank"} contains the
full code of the catch-all route, the dark mode setup and the cookie banner setup.

## Creating the first page

1. Start your application with `pnpm dev`.
2. In the Flotiq editor, open **Page** and click **Edit Definition**. In **Content preview settings**, set the route
   template to `/{slug}`.
3. Add a Page object, fill in its fields and add a section, for example a hero.
4. Click **Save Draft and Preview** to open the page in your local application.
5. When the page looks correct, publish it.

## Related docs

- [Flotiq Next.js Setup CLI](nextjs-setup.md)
- [Flotiq Next.js starters](nextjs-starters.md)
- [Content Preview](../../panel/SpaceSettings/content-preview.md)
- [Flotiq SDK](../../SDK/overview.md)
