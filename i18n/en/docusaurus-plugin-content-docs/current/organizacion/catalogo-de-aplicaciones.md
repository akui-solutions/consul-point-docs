---
id: catalogo-de-aplicaciones
title: Integrations catalog
sidebar_label: Integrations catalog
sidebar_position: 3
description: The ConsulPoint Integrations catalog. Ready-made apps, connectors, skills and agents your organization can install, update and uninstall.
---

# Integrations catalog

<PageMeta route="/store">permission on **Apps**, **Connectors**, **Skills** or **Studio**</PageMeta>

The **Integrations catalog** gathers what your organization can install without building it from scratch: [integrated apps](/aplicaciones-integradas), [connectors](/organizacion/conectores) for the agents, [skills](/control/estudio/habilidades) and [agents](/control/estudio/agentes-del-catalogo). You open it from **Integrations catalog**, in the sidebar.

<Screenshot src="/img/en/catalogo/catalogo.png" alt="Applications tab of the Integrations catalog" caption="Integrations catalog → Applications (sample apps)" />

## Tabs {#pestañas}

| Tab | Path | Content | Visible with permission on |
|---|---|---|---|
| **Applications** | `/store/apps` | Integrated apps, with search and categories | **Apps** |
| **Connectors** | `/store/connectors` | Connectors for the agents, with search | **Connectors** |
| **Skills** | `/store/skills` | Skills for the Studio library, with search | **Skills** |
| **Agents** | `/store/agents` | Ready-made agents, with search. See [Catalog agents](/control/estudio/agentes-del-catalogo) | **Studio** |
| **Installed** | `/store/installed` | Everything installed in the organization | Any of the above |

`/store` opens the first tab you have access to.

In **Applications**, you pick categories with the tags below the search box (**All** and one category at a time); the ones that don't fit open from **… more categories**. Each tab shows how many items there are and loads 12 at a time, with **Load more**. Featured items appear first, followed by the ones not installed yet.

## The cards {#las-tarjetas}

Each card shows the icon, the name, a line that depends on the type, and a description:

| Type | Line below the name |
|---|---|
| App | Its type: **Extension**, **Viewer** or **Filter**. See [Where they appear](/aplicaciones-integradas/donde-aparecen) |
| Connector or skill | Its categories |
| Agent | Who publishes it (**By …**) and what it includes (specialists, micro-agents, skills…) |

Items featured by ConsulPoint carry a badge in the top-right corner.

The card footer shows the status and offers a single action:

| Status | Action |
|---|---|
| Not installed | **Install**, or **View details** if your role doesn't allow installing |
| **Installed** | **Open** (app or agent), **Configure** (connector), **View skill** (skill) or **View details** (viewer, which doesn't open on its own) |
| **Assigned** | Same as installed: ConsulPoint or the distributor activated it for the organization |
| **New version** | **Update**, if your role allows it |
| **Unavailable** | It was withdrawn from the catalog. See [Withdrawn items](#elementos-retirados) |

A skill that doesn't fit in the subscription shows **Install** disabled, with the reason when you hover over it.

## The details {#el-detalle}

Clicking a card opens its details:

- **Header**: the icon, the name, the status and the actions. The **⋯** menu has **Uninstall**.
- **Facts**: the version (or the **Installed version**, with **New: …** or **Up to date**), the **Installed on** date and who installed it, the number of organizations that use it (from 10 on) and the category.
- **Content**, depending on the type:

| Type | What it shows |
|---|---|
| App not installed | **What it includes**: the resources it creates (folders, micro-agents, data schemas, agents, skills), each one **Required** or **Optional** |
| Installed app | **App resources**: which ones were created on install and which were reused, and whether they were deleted or modified by the organization |
| Skill | **Instructions preview** and **Included files** |
| Agent | **To get started** (ideas for the first conversation) and **What's included** |
| Connector | The connection type |

If an installed app is missing resources, the details say so and offer **Complete resources**.

## Install, update and uninstall {#instalar-actualizar-y-desinstalar}

| | App | Connector | Skill |
|---|---|---|---|
| **Install** | A dialog summarizes the resources, the connections and the data access. See [Install, update and uninstall](/aplicaciones-integradas/instalar-y-administrar) | Direct. Then you configure it and assign it to agents. See [Connectors](/organizacion/conectores) | Direct. It goes to the Studio library; if the name already exists, it's saved under another one |
| **Update** | A dialog shows what changes before applying it | Direct, from the details | Asks for confirmation. Replaces instructions and files; keeps name, status and agents |
| **Uninstall** | A dialog tells you what's lost and which resources are deleted | Asks for confirmation. Those activated outside the catalog can't be uninstalled | Asks for confirmation. It's deleted from the library and from the agents that used it |

Agents are installed, updated and uninstalled as explained in [Catalog agents](/control/estudio/agentes-del-catalogo).

Installing, updating and completing resources require create permission on the corresponding module (for agents, **Studio**); uninstalling requires delete permission. The subscription sets how many folders, agents and micro-agents, data schemas, skills and connectors you can have: if an installation exceeds any limit, the dialog tells you and won't let you continue. See [Credits and limits](/organizacion/creditos-y-limites#límites-de-la-suscripción).

## Installed {#instaladas}

A table with everything installed in the organization.

| Column | Content |
|---|---|
| **Name** | Icon, name and type. If ConsulPoint or the distributor activated it for the organization, it says so (**Assigned to your organization** or **Assigned by your distributor**) |
| **Version** | The installed version |
| **Installation** | Date and who installed it. Sorted from newest to oldest |
| **Status** | **Up to date**, **New version**, **Updating…**, **Incomplete installation** or **Unavailable** |
| **Actions** | The card's action and the **⋯** menu with **View details**, **Complete resources** (if the installation is incomplete) and **Uninstall** |

You can search and filter by **Type** and by **Status** (**Up to date**, **New version**, **Incomplete**, **Unavailable**). If there are pending updates, the **… updates available** link shows only those.

An installation becomes **incomplete** when it's missing a resource, for example because a folder it created was deleted. **Complete resources** opens a dialog to create it again or use one that already exists.

## Withdrawn items {#elementos-retirados}

If the publisher withdraws an item from the catalog, it disappears from the browsing tabs, but it stays in **Installed** with the **Unavailable** status:

| Situation | Effect |
|---|---|
| Withdrawn from the catalog | It stays installed and working. You can uninstall it, but you can no longer reinstall or update it |
| Withdrawn and deactivated | An app can no longer be opened and an agent stops answering. The details offer **Uninstall**; what it created in the organization is kept, unless you choose to delete it |

Catalog items are published by ConsulPoint. Agents can also be published by distributors for their organizations. See [Publish agents to the catalog](/control/estudio/publicar-agentes).
