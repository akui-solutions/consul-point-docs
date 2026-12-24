---
id: administrar
title: Manage an app
sidebar_label: Manage an app
sidebar_position: 7
description: Settings → Apps in ConsulPoint. List of integrated apps and their detail - general information, permissions, connections, versions, activity and pinning to the sidebar.
---

# Manage an app

<PageMeta route="/settings/applications">read on **Apps**; editing and setting up require update</PageMeta>

**Settings → Apps** brings together your organization's integrated apps: the **custom** ones, created in the organization, and the ones installed **from the catalog**. From here you can review each one, set up its permissions and connections, and check its activity.

This page doesn't require any programming knowledge.

<Screenshot src="/img/en/aplicaciones-integradas/configuracion-aplicaciones.png" alt="Integrated apps screen in ConsulPoint Settings" caption="Settings → Apps, with sample apps" />

## The list {#el-listado}

Each row shows the icon, the name, the type and the origin (for example **Extension · From the catalog**), the **Status**, the **Categories** and the **Updated** date.

| Status | Meaning |
|---|---|
| **Active** | Available to users |
| **Inactive** | Turned off: nobody can open it, but it keeps its configuration |
| **Draft** | Custom and not activated yet |
| **Suspended** | Blocked by the platform |

- **Search applications** filters by name once you type 2 letters.
- The filters are **Status**, **Origin** (**From the catalog** or **Custom**), **Type** and **Category**. Those that don't fit in the row go under **More filters**.
- The buttons on the right switch between list and grid. Your choice is remembered in that browser.
- **Create application** only appears if you have create permission on **Apps**. See [Publish](/aplicaciones-integradas/publicar).

Each row's **⋮** menu offers **Open app** (if it's active) and **View details**. For custom apps it adds **Edit**, **Activate** or **Deactivate**, and **Delete**, which you can only use once the app is deactivated.

## The detail {#el-detalle}

Clicking an app opens its detail. The header shows the status, the type and the origin, the button to [pin it to the sidebar](#fijar-en-la-barra-lateral) and the actions: **Open app** and, for custom apps, **Edit application** and, in the **⋯** menu, **Activate** or **Deactivate** and **Delete**.

| Tab | Content | Shown… |
|---|---|---|
| **General** | General information, version and linked folders | Always |
| **Permissions** | Which of the organization's resources the app accesses | Always |
| **Connections** | External services it communicates with | If it has any, or if it's custom and your role can create apps |
| **Data models** | Where it stores its records and who can see them | Always |
| **Data access** | Which records each user or role sees | If any model restricts its records and your role can edit apps |
| **Public views** | Screens that can be opened without an account from a link. See [Public views](/aplicaciones-integradas/vistas-publicas) | If it's from the catalog and has any |
| **Versions** | Version in use and history | Always |
| **Activity** | What was done in the app and by whom | Always |

In apps from the catalog, permissions, connections, models and versions are defined by the publisher: you can view them, but not change them. Your organization does decide the **Contacts** and **WhatsApp messages** permissions, the connections' access details and which public views are turned on.

Data models and data access are explained in [Models and data access](/aplicaciones-integradas/modelos-y-acceso-a-los-datos).

### General {#general}

- **General information**: description, type, visibility, categories, data schema and dates. For custom apps, also the **Access path**, which you can copy.
- **Installation** (apps from the catalog): the installed version, the date and whether it's **Up to date**. If there's a new version, **New version** with the **Update application** button. See [Install, update and uninstall](/aplicaciones-integradas/instalar-y-administrar#actualizar).
- **Current version** (custom apps): the latest published version and its date.
- **Linked folders**: the Knowledge Hub folders the app has access to. You link them from the folder itself.

## Permissions {#permisos}

Permissions state which of the organization's resources the app can access and with which operations, not who can use it.

<Screenshot src="/img/en/aplicaciones-integradas/aplicacion-permisos.png" alt="Permissions tab of an app in ConsulPoint" caption="Permissions tab of a sample custom app" />

The table shows each **Resource**, its **Status** (**Active** or **Inactive**), the **Allowed operations** (**Read**, **Create**, **Update**, **Delete**) and the date. In custom apps, **Add permission** opens a dialog: you choose the resource and then the operations, each with what it allows.

| Resource | Possible operations |
|---|---|
| **Knowledge Hub** | View, create folders and upload files, move and rename, delete |
| **Contacts** | View people and entities (always included) and, separately under **People** and **Entities**, create and modify. Apps can't delete either |
| **Smart Inbox** | View rules and extractions, create rules, modify them and run extractions, delete rules |
| **Conversations** | View a conversation's analysis (if it doesn't exist, it's generated and uses credits) and regenerate it |
| **WhatsApp messages** | **Send** approved templates and **Check status** of what was sent (always included) |
| **Users** | View only |

- The app never does more than the role of the person using it allows, except in **Contacts** and **WhatsApp messages**: with those permissions, anyone using the app can view or modify contacts, or send messages, from it even if their role doesn't give them access to Contacts or Integrations. The dialog reminds you of this under **Permission scope**.
- To grant **Contacts** or **Users** you need to be an administrator or have read access to that module. For **WhatsApp messages**, read access to **Integrations**.
- Permission changes apply immediately.

In apps from the catalog, permissions come predefined. You can only manage the **Contacts** and **WhatsApp messages** ones: the catalog never lets an app create or modify people and entities, or send messages, by default. Each organization decides it, and updating the app doesn't change it.

### Contact types and tags {#tipos-de-contacto-y-etiquetas}

If the app has permission on **Contacts**, the **Contact types and tags** card shows which ones it can assign when creating or updating people and entities. You set it up with **Edit** (up to 200 of each), and it requires the Contacts permission to be active and to include creating or modifying people or entities. Those that already have a type or tag you remove keep it, but the app can no longer assign or remove it.

### WhatsApp connection {#conexión-de-whatsapp}

If the app can send messages, the **WhatsApp connection** card shows which line they go out from. **Choose connection** or **Change** opens the list of available connections.

| Situation | What happens |
|---|---|
| One is chosen | Messages go out from it |
| **None chosen**, with only one available | That one is used |
| **None chosen**, with several available | The app can't send until you choose one |
| The chosen one is no longer available | The app can't send. Choose another one or check it in **Connectors** |

- To change it you need update permission on **Apps** and read access to **Integrations**.
- The connection needs an agent and a responsible person. See [WhatsApp](/organizacion/canales/whatsapp).
- The app only sends [approved templates](/conversaciones/canales-y-atencion-humana#iniciar-una-conversación-por-whatsapp-o-telegram), and never to anyone who has [opted out](/conversaciones/canales-y-atencion-humana#baja-de-las-plantillas-de-whatsapp).
- The message stays in the contact's conversation, with the text **Sent from** and the app's name.

## Connections {#conexiones}

Connections are the external services the app communicates with, for example your organization's order system.

<Screenshot src="/img/en/aplicaciones-integradas/aplicacion-conexiones.png" alt="Connections tab of an app in ConsulPoint" caption="Connections tab, with sample services" />

Each row shows the service, its authentication (**No credentials needed**, **Username and password** or **API key**) and its status:

| Status | What to do |
|---|---|
| **Active** | Nothing. **Edit access details** lets you change them |
| **Not tested yet** | The details are saved, but nobody has checked that they work. **Test connection**. The app can already use it |
| **Not set up** | **Set up connection**: enter the access details |
| **Check the credentials** | The service rejected the saved details. **Review credentials** |
| **Confirm the address** | The service's address changed. **Confirm address**, after comparing the **Previous address** with the **New address**. If it belongs to another service, you need to enter the access details again |

To set up a connection:

1. Click **Set up connection** in the row.
2. Enter the **Username** and **Password** or the **API key** and, if the service asks for it, the **Service address** (`https` only).
3. Optional: **Test connection** checks the details before saving them.
4. Click **Connect**. The connection becomes **Not tested yet**.
5. Open it again and click **Test connection**. If the service responds correctly, it becomes **Active**. This also happens the first time the app uses it successfully.

Access details are stored encrypted and are never shown again. When editing them, leaving the fields empty keeps the saved ones. **Disconnect**, in the **⋮** menu, deletes the access details and the app can no longer use the service.

Setting up and testing require update permission on **Apps**; disconnecting requires delete permission. In custom apps, **Add connection** also declares a new service. See [External connections](/aplicaciones-integradas/desarrollar/conexiones-externas).

:::warning Changing a connection's definition
Changing the authentication method, the address or the key header of a custom connection deletes the saved access details. The dialog asks you to confirm with **Save and delete access details**.
:::

## Versions {#versiones}

Shows the **Current version** and the **Version history**, with each version's status (**Pending**, **Publishing**, **Published** or **Failed**) and date. In apps from the catalog, the one marked **Installed** is the one your organization has; versions are managed by the publisher. In custom apps, **Publish version** uploads a new one. See [Publish](/aplicaciones-integradas/publicar).

## Activity {#actividad}

The **Activity history** records the actions taken in the app and the changes to its records: **Date and time**, **User**, **Action and changes** and **Record**. Some actions are recorded by the platform itself, such as **Agent query** or **Email sent**.

- You can filter by **Record** (its full, exact ID), by **User** (name or email) and by date (**From**, **To**).
- When you open an event, the **Activity detail** shows the **Changes made**, with the **Before** and **After** value of each field, and the technical details.
- If the app restricts who sees its records, only those who can edit apps see the history.

:::warning Delete activity
**Delete activity**, in the tab's menu, removes the app's entire history. It requires delete permission on **Apps**, can't be used with filters applied and asks you to type the app's name. Who deleted it and when is recorded, but not the content.
:::

## Pin to the sidebar {#fijar-en-la-barra-lateral}

The pin button, in the detail header, pins the app to **your** sidebar (**Pin to my sidebar**) or removes it. If your organization pinned it, it shows a lock: you change it from [Sidebar](/organizacion/barra-lateral), where administrators pin items for the **Whole organization**. Up to 10 pinned items fit in total.

## Activate, deactivate and delete {#activar-desactivar-y-eliminar}

Only custom apps are activated, deactivated or deleted from here; apps from the catalog are [uninstalled](/aplicaciones-integradas/instalar-y-administrar#desinstalar).

- **Deactivate** takes the app out of use without losing its configuration.
- **Delete** is only offered once the app is deactivated. From the detail, it also lets you delete its activity history.

:::danger Deleting an app
Deleting a custom app removes its versions, its configuration, its permissions and its connections along with their access details. It can't be undone.
:::
