---
id: barra-lateral
title: Sidebar
sidebar_label: Sidebar
sidebar_position: 12
description: How to pin integrated apps to the ConsulPoint sidebar, for one person or for the whole organization, and how to reorder and remove them.
---

# Sidebar

<PageMeta route="/settings/preferences">permission on **Pinned items** and **Apps**</PageMeta>

In **Settings → Sidebar** you choose the [integrated apps](/aplicaciones-integradas) that appear in the **Pinned** section of the sidebar, so they open with one click.

<Screenshot src="/img/en/configuracion/barra-lateral.png" alt="Pinned items in the sidebar settings" caption="Settings → Sidebar (sample data)" />

The **Pinned items** card lists what is pinned, in the order it appears in the menu. Each row shows who it is pinned for: **Whole organization** or **Only for me**.

Each person sees what is pinned for the whole organization plus their own, **up to 10 items** in total.

The gear icon in the **Pinned** section of the sidebar opens this same screen. See [Navigation](/introduccion/navegacion).

## Pin apps {#fijar-aplicaciones}

1. Click **Pin items**.
2. Administrators first choose under **Pin for**:
   - **Only for me**: only in their own sidebar. This is the only option for non-administrators;
   - **Whole organization**: in the sidebar of the whole organization. Pinning an app does not change who can use it.
3. Select one or more apps under **Available items**. The search box filters the list.
4. Click **Pin N items**.

<Screenshot src="/img/en/configuracion/fijar-elementos.png" alt="Dialog to pin several apps to the sidebar" caption="Pin items to the sidebar (sample data)" maxWidth={640} />

Only the organization's active apps can be pinned. If an app is deactivated, it disappears from the sidebar.

When you reach the limit of 10, the dialog warns you with **You've reached the limit of 10 pinned items** and does not let you select more. If an app cannot be pinned, the dialog names it and leaves it selected so you can try again. The others are pinned.

You can also pin an app from its details, in **Settings → Apps**, with **Pin to my sidebar**. From there it is always pinned only for yourself. If the organization already pinned it, the details show **Pinned by your organization**. See [Manage an app](/aplicaciones-integradas/administrar#fijar-en-la-barra-lateral).

## Reorder {#ordenar}

- On this screen, by **dragging** each row by its handle. Clicking the handle opens **Move up** and **Move down**, and with the handle selected you can also move it with the keyboard arrows.
- In the sidebar, by dragging or with **Alt + ↑ / ↓**.

Non-administrators only move their own items. Those for the whole organization stay where they are, and an administrator orders them.

## Remove {#quitar}

The **Unpin item** button on each row removes it from the sidebar.

- One of your own items is removed right away. The notice that appears offers **Undo** for a few seconds.
- One for the whole organization can only be removed by an administrator, from this screen, and asks for confirmation: **Unpin for the whole organization?** The app is still available to those who already had access.

## Permissions {#permisos}

Each action depends on the role's permission on **Pinned items**:

| Action | Permission |
|---|---|
| Pin | Create |
| Reorder | Edit |
| Remove | Delete |

Without permission to pin, the screen only shows what the organization has pinned. Pinning or removing items for the whole organization also requires being an administrator.
