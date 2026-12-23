---
description: Use the Flotiq API SDK with generated types in Next.js projects, benefit from TypeScript support and code autocompletion in your IDE.
tags:
  - Developer
---

# Use data from Flotiq in React and TypeScript projects

!!! info
    This page demonstrates a TypeScript-based approach to React components hydrated with data coming from Flotiq

## Introduction

In this short article we will show how to set up a Flotiq content type and use the [Flotiq API SDK](/docs/SDK/sdk-js-ts/) with types generated for your account in your Next.js project. As a result, you will be able to consume any data you store in Flotiq in Next.js with benefits like code completion in your IDE.

## Prerequisites

* Flotiq account
* basic TypeScript and React knowledge.

## Create a content type in Flotiq

Start with a simple content type, for example one that represents a Hero section in your website.

 ![Content type definition for a Hero section component](images/nextjs-react-typescript-openapi/ctd-preview.png){: .center .border .width75}

Once you create the content type definition - go ahead and add some objects too.

## Create Next.js project

Next, use the `create-next-app` to set up a fresh Next.js project

```bash
npx create-next-app@latest flotiq-component-demo --typescript --eslint
cd flotiq-component-demo
```
{ data-search-exclude }

Read more about [create-next-app here](https://nextjs.org/docs/api-reference/create-next-app).

## Get Flotiq API Key

To access your Flotiq data in your app, you need to obtain your Flotiq API key.
There are two ways of doing that:

### Flotiq Setup

We can use `flotiq-setup` to import API keys to variable files like `.env`.

Simply run `npx flotiq-setup` to automatically import your API keys to variable files.
After running the `flotiq-setup` script, your browser will pop up with a prompt to select which space the app will be able to access.
 ![](images/nextjs-react-typescript-openapi/flotiq-setup-prompt.png)

### Flotiq Dashboard

If you want to manually get your API key for your application, you can do so by visiting Flotiq Dashboard.
API Keys can be accessed via the API Keys page in the Flotiq Panel.
For our purpose, the Read-only key is sufficient.
![](/docs/API/images/api-keys-menu.png){: .center .width25 .border}
![](/docs/API/images/api-keys_1.png){: .center .border}


After you obtain your API key, you need to provide it to the type generator and your app.
To do so, just create `.env` file in the app folder with the following content:
```
FLOTIQ_API_KEY=<YOUR_API_KEY>
```
{ data-search-exclude }

Now that you added the API key, you can proceed with the next steps.

!!! note
    You can read more about [API Keys here.](/docs/API/)

## Flotiq API SDK

The [Flotiq API SDK](https://github.com/flotiq/flotiq-api-js-sdk) (`@flotiq/flotiq-api-sdk`) is a type-safe client for the Flotiq API.
Together with types generated from your content type definitions, it gives you type checking and code completion for your Flotiq data.

To set it up, you can use the flotiq-nextjs-setup CLI. It will not only install the SDK and generate types for your Next.js project, but will also add a content cache revalidation endpoint, handle draft mode for unpublished content on Flotiq, and more. To use the flotiq-nextjs-setup CLI simply run the setup:

```bash
npx flotiq-nextjs-setup
```
{ data-search-exclude }

If you want to read more about our flotiq-nextjs-setup CLI, refer to our [Flotiq Next.js docs](/docs/CLI/starting-new-project-nextjs/).

If instead you prefer to install only the Flotiq SDK manually, do the following steps:

```bash
npm install @flotiq/flotiq-api-sdk
npx flotiq-api-typegen
```
{ data-search-exclude }

`flotiq-api-typegen` reads `FLOTIQ_API_KEY` from your `.env` file and writes the types for your content types to `flotiq-api.d.ts`.

!!! note
    If you make any changes (additions or deletions) to the content type definitions in your Flotiq account,
    you will need to rerun the `npx flotiq-api-typegen` command.

!!! note
    You can use `npx flotiq-api-typegen --watch` to detect changes to your `Content definitions` automatically.
    This will regenerate `flotiq-api.d.ts` to reflect the current state of your `Content definitions`.

## Use the API

We’re almost done! Now you have to edit 2 files in the Next.js repo: 1. `src/app/page.tsx` and 2. `src/app/components/hero.tsx` (new file) to start using the API.

Let’s start with `page.tsx`. First, we need to connect to Flotiq API, add the following lines to your file

```typescript
// add this at the beginning of the file, with other imports
import { Flotiq } from '@flotiq/flotiq-api-sdk';
import HeroComponent from './components/hero';

// reads the API key from process.env.FLOTIQ_API_KEY
const api = new Flotiq();

async function getData(page = 1, limit = 10) {
  // let's fetch all sections and make sure we hydrate them
  return api.content.hero.list({
    page,
    limit,
    orderBy: 'internal.createdAt',
    orderDirection: 'asc',
    hydrate: 1,
  });
}
```
{ data-search-exclude }

next, let’s update the `Home()` component to display all the sections found:

```tsx
export default async function Home() {
  const list = await getData();
  return (
    <main>
      <div className="bg-white py-24 sm:py-32">
        {list.data.map((section) => (
          <HeroComponent key={section.id} hero={section} />
        ))}
      </div>
    </main>
  );
}
```
{ data-search-exclude }

now, let’s create that HeroComponent in the `src/app/components/hero.tsx` file:

```tsx
import type { HeroHydrated } from '@flotiq/flotiq-api-sdk';

interface HeroProps {
  hero: HeroHydrated;
}

export default function HeroComponent({ hero }: HeroProps) {
  return (
    <div>
      <h3>{hero.lead_text}</h3>
    </div>
  );
}
```
{ data-search-exclude }


That’s it! Start using TypeScript with Flotiq data. By now you probably noticed how convenient it is to have explicit typing and code completion in your editor:

 ![IDE autocompleting property names of your objects](images/nextjs-react-typescript-openapi/ide-code-completion.png){: .center .border}

## Related docs

- [Deep Dives overview](./index.md)
- [Get Started with API](../API/get-started.md)
- [SDK overview](../SDK/overview.md)
- [Universe overview](../Universe/overview.md)

