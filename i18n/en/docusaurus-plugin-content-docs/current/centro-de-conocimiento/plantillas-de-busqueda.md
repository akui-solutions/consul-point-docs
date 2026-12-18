---
id: plantillas-de-busqueda
title: Search templates
sidebar_label: Search templates
sidebar_position: 7
description: What ConsulPoint Knowledge Hub search templates are, how to create them from a folder, link them to other folders, edit them and delete them.
---

# Search templates

<PageMeta route="/knowledge-hub">edit on **Knowledge Hub** to link them; create to create them; only the person who created a template can edit or delete it</PageMeta>

A **search template** is a named set of [search settings](/centro-de-conocimiento/busqueda-de-los-agentes) shared by several folders: document preparation, search results and the search agent. Folders linked to a template follow its changes.

**Use cases:** a "Product records" template for all the catalog folders; a "Regulations" template with long fragments and a search agent that knows the sector's acronyms.

## A template's journey {#el-recorrido-de-una-plantilla}

```mermaid
flowchart LR
    A["<b>Adjust a folder</b><br/><i>Custom, no template</i>"] --> B["<b>Save as template</b><br/><i>the folder is linked</i>"]
    B --> C["<b>Link other folders</b><br/><i>Custom, with the template</i>"]
    C --> D["<b>Edit it</b><br/><i>all its folders change</i>"]
```

Templates aren't created from scratch: they come from a folder that already has tested settings.

## Create a template {#crear-una-plantilla}

1. Open **Search settings** on the folder (**⋯** menu → **Search settings**).
2. Choose **Custom**, leave **No template** and adjust the values. It's a good idea to test them in Conversations first.
3. Click **Save as template**.
4. Fill in the window:

   | Field | Description |
   |---|---|
   | **Template name** | Required, up to 100 characters. It can't be repeated in the same workspace. For example: "Technical manuals" |
   | **Description (optional)** | Up to 500 characters. What kind of documents it suits |
   | **Availability** | **Current workspace** (the default option) or **All workspaces**. See below |

5. Click **Create template**.

<Screenshot src="/img/en/centro-de-conocimiento/plantilla-guardar.png" alt="Save as template window" caption="Save as template" maxWidth={560} />

The template is created with the values in the window, even if they haven't been saved, and the folder is linked to it (**Link with the current folder**): **Template created** (**The folder is now linked.**) If those values require updating documents, the review appears first, with **Create template** or **Create and update documents**. See [Update the documents](/centro-de-conocimiento/actualizar-los-documentos#revisar-la-actualización).

**Save as template** only appears to the person who created the folder and has create permission on the **Knowledge Hub**. If a setting has an error, the button stays disabled until you fix it.

## Link a template to a folder {#vincular-una-plantilla-a-una-carpeta}

1. Open **Search settings** on the folder.
2. Choose **Custom** and the template in **Search template**. Each template shows its description and where it's available. Below, you see its values as **Read-only settings**.
3. Click **Save changes**.

<Screenshot src="/img/en/centro-de-conocimiento/busqueda-plantilla.png" alt="Search settings window with a linked template" caption="Search settings → Custom → Search template" maxWidth={560} />

Linking a template can change how the documents are prepared; if so, the update review appears. See [Update the documents](/centro-de-conocimiento/actualizar-los-documentos).

A template applies as a whole. To adjust a value for one folder only, **Copy settings and customize** copies the template's values to the folder, which switches to **No template** and stops receiving its changes.

## The Search templates window {#la-ventana-plantillas-de-búsqueda}

<Screenshot src="/img/en/centro-de-conocimiento/plantillas-lista.png" alt="Search templates window with the list of templates" caption="Search templates" maxWidth={600} />

It opens with the **Search templates** button on the main page of **My documents**, or with the **Manage search templates** button, next to the **Search template** field in a folder's settings. **Search templates** filters by name and description.

Each template shows its name, its description and:

| Label | Means |
|---|---|
| **Owned** | You created it |
| **All workspaces** / **Current workspace** | Where it can be used |
| **… folders** / **Not linked** | How many folders use it |

Templates aren't created from this window: they're created from a folder's settings.

Clicking a template opens its **Template details**, with the **Availability**, the **Linked folders** and its values in the **Document preparation** and **Search results** tabs. The person who created it also sees the **Folders** tab, with the linked folders (clicking one opens its settings), and the **Edit** button and, in the **⋯** menu, **Delete**. Everyone else sees how many folders use it, but not which ones.

<Screenshot src="/img/en/centro-de-conocimiento/plantilla-detalle.png" alt="Details of a search template with its values" caption="Template details" maxWidth={560} />

## Edit a template {#editar-una-plantilla}

Only the person who created the template can edit it.

1. In the template details, click **Edit**.
2. Change the name, description or availability in the **General** tab; or the **Document preparation** and **Search results** settings, which are the same as in a folder's settings, including the search agent.
3. Click **Save changes**.

When you save, **all the linked folders** get the changes:

- Changes to **Search results** apply from the next message.
- Changes to **Document preparation** leave documents pending in each folder. They aren't applied on their own: you have to update each folder. That's why, if there are linked folders, the platform reminds you before saving (**Save changes to the template**): until you update, agents keep using the previous version of the documents.

<Screenshot src="/img/en/centro-de-conocimiento/plantilla-actualizacion-pendiente.png" alt="Notice of folders pending an update after editing a template" caption="Folders to update after editing a template" maxWidth={560} />

After saving, the details show **Update pending in … folders**, with **See pending folders**. The **Folders** tab groups them into **Need attention** and **Other linked folders**, each with its status and its action:

| Status | Action |
|---|---|
| **… affected documents** | **Review update** |
| **… pending documents** | **Update documents** |
| **Pending: … · In progress: …** | **Update pending** |
| **… documents in progress** | **Check status** |
| **Up to date** | — |
| **… documents could not be updated.** | **Review update** |
| **You can't update this folder from here.** | — You need to be able to edit that folder |

Each action opens the folder's settings, with **Back to the template** to return. See [Update the documents](/centro-de-conocimiento/actualizar-los-documentos#actualizar-los-documentos-pendientes).

:::info The notice lasts as long as the session
Only the person who edited the template sees the list of folders to update. It's kept when you switch workspaces, and lost when you reload the page, switch organizations or sign out. The folders stay marked with pending documents in the Knowledge Hub until they're updated.
:::

## Delete a template {#eliminar-una-plantilla}

Only the person who created the template can delete it, and only if **no folder uses it**: until then, **Delete** is disabled (**Unavailable: … linked folders.**). First switch those folders to another search option, from the **Folders** tab.

In the template details, **⋯** menu → **Delete** and confirm. It can't be undone.

## Search templates and workspaces {#plantillas-y-espacios-de-trabajo}

A template belongs to the place where it was created: a [workspace](/modulos/espacios-de-trabajo), or the Knowledge Hub outside workspaces.

| Availability | Where it can be used |
|---|---|
| **Current workspace** (when editing, **Original workspace**) | Only in the workspace where it was created |
| **All workspaces** | In all workspaces and outside them |

- If a folder is shared outside the workspace, the template created from it has to be available in all of them. The platform chooses **All workspaces** and asks you to create it again.
- You can't limit it to one workspace while a folder from another one uses it: the platform warns you (**Availability can't be limited**), says which ones, and the template stays available in all of them.
- A workspace can't be deleted while any folder uses one of its templates.

## Who can do what {#quién-puede-hacer-qué}

| Action | Who |
|---|---|
| View the templates and their values | Anyone who can edit a folder's settings, or has edit permission in **My documents**, in the workspace where the template is available |
| Create a template | The person who created the folder, with create permission on the **Knowledge Hub** |
| Link a template to a folder | Anyone who can edit the folder |
| Edit or delete a template, and see which folders use it | Only the person who created it, with edit or delete permission on the **Knowledge Hub** |

## Best practices {#buenas-prácticas}

:::tip Names that say what they're for
"Product records" or "Technical manuals" say more than "Template 1". The description helps whoever chooses the template for a new folder.
:::

:::tip Test before turning it into a template
A template is passed on to all its folders. Test the settings on one folder, with real questions, before saving them as a template.
:::
