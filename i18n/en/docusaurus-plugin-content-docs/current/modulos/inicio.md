---
id: inicio
title: Home
sidebar_label: Home
sidebar_position: 1
description: The ConsulPoint Home screen. Apps, shortcuts, recent conversations, articles and help guides.
---

# Home

<PageMeta route="/dashboard" />

The platform's main screen. It greets you by name and brings together in one place the apps and links you use every day, your latest conversations, the most recent articles and the help guides. It is always available in the sidebar, whatever your role.

<Screenshot src="/img/en/modulos/inicio.png" alt="Home screen in ConsulPoint" caption="Home screen" />

## What it shows {#qué-muestra}

The screen is split into two columns: on the left, what you work with; on the right, what you read. On a phone the columns stack in that same order.

| Column | Block | Content | Shown if… |
|---|---|---|---|
| Work | **My applications** | Launcher with the organization's apps and, below it, the user's **Shortcuts** | The user has access to the apps or to the shortcuts |
| Work | **Recent conversations** | The user's last 5 conversations | The user has access to Conversations |
| Reading | **Articles and news** | Carousel with the 3 most recent active articles | The user has access to Articles & updates and there are active articles |
| Reading | **Help center** | Guides from this documentation | Always |

Each user sees only the blocks for the modules they have access to. If they have none of the work column, the articles and help take the full width.

### Free trial {#periodo-de-prueba}

In organizations on a trial, a card above the blocks shows how many days are left. Administrators also see a button that takes them to the available subscriptions.

## My applications and shortcuts {#mis-aplicaciones-y-accesos-rápidos}

The block shows up to 6 apps and 6 shortcuts. **View all**, in the corner of the block, opens **Apps & Shortcuts** with every item, split into tabs and with a search box.

If the organization has no apps but you have shortcuts, the block is titled **Shortcuts** and shows only the links.

### Apps {#aplicaciones}

These are the [integrated apps](/aplicaciones-integradas) installed in the organization. Clicking one opens it in a window over Home, without leaving the screen.

### Shortcuts {#accesos-rápidos}

Links to sites you visit often, such as the intranet or a support portal. They open in a new browser tab.

Shortcuts are **personal**: each user sees only their own. They are also saved separately in the organization and in each workspace.

To create one, if your role allows creating shortcuts:

1. Click **Add shortcut** next to the **Shortcuts** title.
2. Fill in the **New shortcut** window:

   | Field | Description |
   |---|---|
   | **Name** | Between 2 and 100 characters |
   | **Link** | Full web address, for example `https://intranet.example.com` |
   | **Choose an icon** / **Upload a custom image** | One of the available icons or your own image |

3. Click **Save**.

Each shortcut's menu lets you **Edit** and **Delete** it, depending on what your role allows.

:::danger Deleting a shortcut
A deleted shortcut cannot be recovered; you have to create it again.
:::

## Recent conversations {#conversaciones-recientes}

Lists your last 5 conversations, with the agent or contact, the channel and when the last message was sent. Group conversations carry the **Group** or **Telegram group** badge, and those with an agent that no longer replies show **Unavailable** next to the agent name.

Clicking one opens it in [Conversations](/modulos/conversaciones). **View all** takes you to the full list.

## Articles and news {#artículos-y-novedades}

Carousel with the 3 most recent active articles from [Articles & updates](/modulos/articulos-y-novedades). It moves on by itself every 7 seconds; it stops while the pointer is over it and has a button to pause it. Clicking an article opens it in full, and **View all** takes you to the section.

## Help center {#centro-de-ayuda}

Gathers up to 4 guides from this documentation: **Getting started**, for every user, and the guides for the modules you have access to. The **All documentation** link opens the full site.

<Screenshot src="/img/en/modulos/inicio-centro-de-ayuda.png" alt="Help center block on the ConsulPoint Home screen" caption="Help center" />

## When a block is empty {#cuando-un-bloque-está-vacío}

If there is no content, each block says so, for example **No applications available** or **No recent conversations**. If a block cannot be loaded, it shows a message and a button to try again.
