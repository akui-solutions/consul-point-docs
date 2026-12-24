---
id: instalar-y-administrar
title: Install, update and uninstall
sidebar_label: Install and update
sidebar_position: 6
description: How to install, update and uninstall integrated apps from the Integrations catalog in ConsulPoint, with their resources, connections and data access.
---

# Install, update and uninstall

<PageMeta route="/store/apps · /store/installed">create (install, update) or delete (uninstall) on **Apps**</PageMeta>

You install apps from the [Integrations catalog](/organizacion/catalogo-de-aplicaciones) in your organization from their card or their details. Before anything is applied, a dialog summarizes what will happen: the resources that will be created, the external services the app connects to, and who will see its data. Afterwards you manage them from **Settings → Apps**. See [Manage an app](/aplicaciones-integradas/administrar).

This page doesn't require any programming knowledge.

## Install {#instalar}

1. Open **Integrations catalog → Applications**.
2. Click **Install** on the app's card or in its details.
3. Review the **Install application** dialog and confirm.

If the app doesn't bring any resources, the dialog is a short confirmation. If it does, it shows each part that applies:

<Screenshot src="/img/en/aplicaciones-integradas/instalar-aplicacion.png" alt="Install application dialog in the Integrations catalog" caption="Installing a sample app with its resources" maxWidth={640} />

| Part | What it shows |
|---|---|
| **Included resources** | The folders, micro-agents, data schemas, agents or skills the app needs. See [Resources](#recursos) |
| **Connections** | The external services the app communicates with. The ones marked **Needs setup** need access credentials. See [Connections](#conexiones) |
| **This application limits who sees its data** | Some data models only show each user the records assigned to them. See [Data access](#acceso-a-los-datos) |
| **Quick access** | **Pin to the sidebar**, checked by default. Admins choose **Only for me** or **Whole organization**. Only offered for **Extension** apps |

### Resources {#recursos}

Required resources have a lock; optional ones have a checkbox to include them or not (with three or more, **Select optional** or **Clear optional** changes them all at once). Below each resource you see what will happen: **Will be created on install**, **An existing one will be used**, **The previous one will be restored** or **Will not be installed**.

**Configure** opens a resource's options:

- **Create new** or **Use existing**, when your organization already has one that works.
- **Name**. If one with the same name already exists, another name is suggested, and you can change it.
- For folders, the **Location** (**Change**) and **Who can see it**.
- For micro-agents and agents, the **AI model**. Only an admin can choose it.

The first resource that needs attention opens on its own. Nothing is created until you confirm the installation.

:::info Subscription limits
The resources that are created count toward the subscription limits. If any limit is exceeded, the dialog shows **This exceeds your subscription limit** with the details, and won't let you install until you clear optional resources or use existing ones. Agents and micro-agents share the same limit; the folder limit is counted per user. See [Credits and limits](/organizacion/creditos-y-limites#límites-de-la-suscripción).
:::

### Connections {#conexiones}

An app can communicate with external services, for example your organization's order system. Public services don't need anything; the ones that ask for a username and password or an API key stay pending until someone with permission to edit apps enters the access credentials.

When the installation finishes, the notice offers **Set up connection**, which takes you to the app's **Connections** tab. Until then, the app can't use that service. See [Connections](/aplicaciones-integradas/administrar#conexiones).

### Data access {#acceso-a-los-datos}

If any of the app's data models limits who sees its records, only people who can edit apps will see them until access is assigned. The installation notice offers **Assign access**, which takes you to the **Data access** tab. See [Models and data access](/aplicaciones-integradas/modelos-y-acceso-a-los-datos).

### When it can't be installed {#cuando-no-se-puede-instalar}

If one of the app's data models has an error, the dialog shows **This application can't be installed** with the list of **Affected models**. There's nothing to fix in your organization: let support know.

## Update {#actualizar}

When there's a new version, the card, **Installed** and the app's **General** tab show **New version**. When you click **Update**:

- If the new version only changes the app's code, it updates right away.
- If it changes anything else, the **Update application** dialog shows **From version … to …** and what changes.

| Change | What you decide |
|---|---|
| **New** resources | Whether to include them. Optional ones start unchecked |
| **Changed** resources | **Keep current** or **Apply changes**. If your organization modified the resource, keeping it is suggested |
| Resources the version no longer includes | Nothing: they're kept in the organization |
| **New connections** | After updating, you need to set up their access credentials |
| **Connections that change how they are accessed** | The saved access details stop working. After updating, you need to set them up again |
| **Connections to be removed** | They're deleted along with their saved access credentials |
| **Changes in data access** | For each model, the current and the new field or access, and how many access assignments will be deleted. You must check **I understand the consequences of the changes in data access** |

The records the app has already saved are kept. If a model in the new version has an error, the dialog shows **This application can't be updated** and the app stays on the installed version.

:::tip After updating
If data access changed, the final notice offers **Review access**. It's a good idea to review the assignments: the ones for models whose field changed are deleted.

If the app has [public views](/aplicaciones-integradas/vistas-publicas#al-actualizar-la-aplicación), check that they're still on.
:::

## Configure {#configurar}

**Configure**, in the details of an installed app or in the **⋯** menu in **Installed**, opens its settings: permissions, connections, data and public views. It requires read permission on **Apps**. See [Manage an app](/aplicaciones-integradas/administrar).

## Complete resources {#completar-recursos}

If a resource the app created is deleted, for example a folder, the installation becomes **Incomplete**. **Complete resources**, in the details or in the **⋯** menu in **Installed**, opens a dialog to create it again or use one that already exists.

## Uninstall {#desinstalar}

In **Installed** or in the details, open the **⋯** menu and click **Uninstall**. The dialog separates what's always lost from what you can choose:

| What | When uninstalling |
|---|---|
| Data model records | **Always deleted** and not recovered if you reinstall. You must check **I understand I will lose these records** |
| Configuration, permissions, connections, access assignments and public view links | Deleted |
| Activity history | Kept, unless you check **Also delete the activity history**. If kept, you'll see it again when you reinstall |
| **Associated resources** | They start unchecked. Only the ones you check are deleted; if a folder has documents, you must confirm it |
| **Resources that will be kept** | The ones that existed before installing, the ones other items use, and agents with conversations |

The dialog footer shows how many confirmations are left.

:::danger App data
Uninstalling permanently deletes the records the app saved. Export them first if you'll need them.
:::

## Best practices {#buenas-prácticas}

:::tip Review before installing
Check **What it includes** in the details and, after installing, the app's permissions: they should match what the app claims to do.
:::
