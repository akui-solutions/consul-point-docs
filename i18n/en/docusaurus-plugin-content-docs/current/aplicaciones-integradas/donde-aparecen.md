---
id: donde-aparecen
title: Where they appear
sidebar_label: Where they appear
sidebar_position: 3
description: Places in ConsulPoint where an integrated app is shown depending on its type, and what to set up in each one.
---

# Where they appear

The same app can be opened from several places in ConsulPoint. The app's **type** determines where it is offered, and each place hands it a different context.

## App types {#tipos-de-aplicación}

| Type | Meant for | Offered in |
|---|---|---|
| **Extension** | General-purpose work tools | Home, Knowledge Hub folders and the Conversations side panel |
| **Viewer** | Showing the data extracted from a file | Knowledge Hub file preview |
| **Filter** | Processing or filtering content | Its own page and the sidebar |

Extensions and filters can also be opened on their own page and pinned to the sidebar. A viewer is only used from the file preview.

## Places {#lugares}

| Place | Which apps it shows | What to set up |
|---|---|---|
| **App page** | All except viewers | Nothing. It opens with **Open** from the catalog or with **Open app** from **Settings → Apps** |
| **Sidebar** | The pinned ones | When you install it from the catalog, with the pin button on its detail page (only for you) or in **Settings → Sidebar**, where administrators pin it for the **Whole organization**. Up to 10 items |
| **Home**, **My applications** widget | Extensions | Nothing |
| **Knowledge Hub folder**, side panel | Extensions assigned to the folder | In the folder, **Manage apps**. Up to 7 per folder |
| **File preview**, **App view** tab | The folder's viewer | In the folder, turn on **Fast ETL** and choose **App (optional)**. One per folder |
| **Conversations**, side panel | Active extensions | Nothing |

:::info App view tab
The tab only appears when the file already has a data extraction. See [Knowledge Hub](/modulos/centro-de-conocimiento).
:::

:::info Outside ConsulPoint
Some apps from the catalog also have [public views](/aplicaciones-integradas/vistas-publicas): screens that anyone can open from a link, without an account.
:::

## What the app receives in each place {#qué-recibe-la-aplicación-en-cada-lugar}

Besides the language, the theme and its session, the app receives data about the place where it was opened:

| Place | Additional data |
|---|---|
| App page and sidebar | None |
| Home | The app's identifier |
| Knowledge Hub folder | Open folder |
| File preview | Extraction of the file on screen |
| Conversations | Open conversation and whether automatic responses are on |

The technical details are in [Context it receives](/aplicaciones-integradas/desarrollar/contexto).

## Usage guidelines {#criterio-de-uso}

:::tip Choosing the type
Use **Extension** unless the app exists only to show the data extracted from a file, in which case **Viewer** is the right one.
:::

:::warning One app at a time
The platform shows only one integrated app at a time. If opening another screen closes the previous app, it loses anything not saved. If both are on the same screen, the second one shows **Another application is open** and opens on its own as soon as you close the first.
:::
