---
id: vistas-publicas
title: Public views
sidebar_label: Public views
sidebar_position: 8
description: How to share screens of an integrated app with people without an account in ConsulPoint. Turn on a view, create links, notify your team and track the record.
---

# Public views

<PageMeta route="/settings/applications">read on **Apps**; turning views on and managing links require update</PageMeta>

A **public view** is a screen of an integrated app that anyone can open from a link, without a ConsulPoint account: for example, a registration form or a catalog of services. Whatever is sent from it is saved in the app.

This page doesn't require programming knowledge.

The app's publisher defines the views (see [Develop a public view](/aplicaciones-integradas/desarrollar/vistas-publicas)). Your organization decides which ones are turned on and which links are shared. You manage them in **Settings → Apps**, in the **Public views** tab of the app's detail. The tab only appears in apps **From the catalog** that have at least one.

<Screenshot src="/img/en/aplicaciones-integradas/vistas-publicas.png" alt="Public views tab of an app in ConsulPoint" caption="Public views tab of a sample app" />

## Turn on a view {#activar-una-vista}

All views start turned off.

1. In the view, check **Data it uses**. **View permissions** details the fields.
2. Turn on the switch.
3. Review the **View permissions** and click **Turn on view**.

| Permission | What a visitor can do |
|---|---|
| **See** | Read the fields listed. **Allowed records** tells you whether it's all of them or only some |
| **Count** | Know how many records there are, without seeing their content. It's useful, for example, to show how many places are taken |
| **Create** | Send new records, filling in only the fields listed |

Visitors can't change or delete records, or see anything else of your organization.

:::warning Anyone with the link can get in
While the view is on, anyone who has an active link can open it without signing in. Check the visible fields before turning it on.
:::

To close it, turn off the switch: its links stop opening right away and are kept for when you turn it on again.

## Create a link {#crear-un-enlace}

A view can have several links, for example one per branch or per campaign. That way you know where each record came from.

1. Under **Links**, click **Create link**.
2. Enter an **Internal name**. Visitors don't see it.
3. If the view has them, fill in the **Automatic data**.
4. Optional: under **Notifications**, choose the roles and teams that will get a notification.
5. Click **Create link** and, in the notice, **Copy link**.

<Screenshot src="/img/en/aplicaciones-integradas/crear-enlace-publico.png" alt="Create link dialog of a public view" caption="Creating a link with automatic data and notifications" maxWidth={560} />

| Field | What it's for |
|---|---|
| **Internal name** | Recognizing the link in the list and in notifications. Up to 100 characters |
| **Automatic data** | Values saved in every record created from the link, such as the branch. Visitors can't change them |
| **Notifications** | Roles and teams told about each record. Up to 10 roles and 10 teams |

You can create and share the link while the view is off, but it doesn't open until you turn the view on. Each view allows up to 50 links.

:::info Who can choose the notifications
Only an administrator sees the roles; teams are seen by those with read access to **Teams**. Without either permission, the **Notifications** field doesn't appear.
:::

## Manage links {#gestionar-los-enlaces}

Each link shows its address, its automatic data and who it notifies. The copy button is always at hand; the rest is in its **⋮** menu:

| Action | Effect |
|---|---|
| **Open link** | Opens the view in another tab, as visitors will see it |
| **Edit link** | Changes the name, the automatic data and the notifications. The address doesn't change. New data applies to records created from then on |
| **Turn off link** or **Turn on link** | Closes or opens only that link |
| **Delete link** | It stops opening and its address can't be recovered |

## What visitors see {#qué-ve-quien-abre-el-enlace}

The app's screen, full size and without the ConsulPoint menu. Search engines don't index these pages.

| Message | What it means |
|---|---|
| **This link isn't available** | The link or the view is off, the link was deleted, or the app or your organization's subscription isn't active. The message doesn't give the reason |
| **The page couldn't be opened** | A temporary problem. **Try again** retries it |

### Tracking a record {#seguimiento-del-registro}

After sending, some apps give the person a **tracking** link to check the current details of their record whenever they like, for example the status of their request. It only shows the fields the app's publisher chose.

<Screenshot src="/img/en/aplicaciones-integradas/seguimiento-publico.png" alt="Tracking page of a record sent from a public view" caption="Tracking page of a sample record" maxWidth={640} />

- The tracking link doesn't expire. Anyone who has it sees those details.
- It stops working if the link it was sent from is turned off or deleted, if the view is turned off or if the record is deleted. It shows **This tracking is not available**.

## Notifying your team {#avisos-al-equipo}

When a record comes in, the people in the chosen roles and teams get the **New record from a public view** notification, with the name of the app, the view and the link. It doesn't include the data sent.

- Each link notifies up to 20 records every 10 minutes. Any others are still saved, but not notified.
- Each notification reaches up to 100 people.
- The notification doesn't give access to the app: to see the record, the person must be able to open it.

## Rejected attempts {#intentos-rechazados}

ConsulPoint limits submissions to protect forms. If a link rejects any, it shows them with the reason:

| Reason | What happened |
|---|---|
| **Too many submissions** | The same visit sent many records in a row |
| **Failed security check** | The visit didn't pass the check against automated submissions |
| **Submission too large** | The form sent exceeded the allowed size |
| **Too many tracking lookups** | The same tracking was checked many times in a row |

The link keeps working. If attempts grow for no reason, create a new link, share it and turn off the old one.

## When you update the app {#al-actualizar-la-aplicación}

- A new view starts turned off.
- If the new version changes a view's permissions or automatic data, the view **is turned off** and keeps its links. You need to review it and turn it on again.
- If the new version no longer includes a view, its links are deleted.
- Uninstalling the app deletes all its links.

:::tip After each update
Check in **Public views** that the views you share are still on.
:::
