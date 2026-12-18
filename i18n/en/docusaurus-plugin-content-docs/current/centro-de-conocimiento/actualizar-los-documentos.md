---
id: actualizar-los-documentos
title: Update the documents
sidebar_label: Update the documents
sidebar_position: 6
description: What happens to the documents in a ConsulPoint Knowledge Hub folder when its preparation or its PDF conversion changes. Reviewing the update, sending the documents, credits and pending documents.
---

# Update the documents

<PageMeta route="/knowledge-hub">edit on **Knowledge Hub** and being able to edit the folder; create to calculate the impact and update</PageMeta>

When the way a folder's documents are prepared changes, the ones already prepared **aren't redone on their own**: agents keep reading them as before. That way a change doesn't use credits or leave agents without documents unless someone decides so.

This page explains how to see which documents are pending and how to update them.

## What leaves documents pending {#qué-deja-documentos-pendientes}

| Change | Where it's made |
|---|---|
| Any **Document preparation** setting: content type, table extraction, PDF images, advanced options | [Agents' search](/centro-de-conocimiento/busqueda-de-los-agentes#preparación-de-documentos) |
| Changing the folder's settings type or template | [Agents' search](/centro-de-conocimiento/busqueda-de-los-agentes#tipo-de-configuración) |
| Editing the preparation of a template linked to the folder | [Search templates](/centro-de-conocimiento/plantillas-de-busqueda#editar-una-plantilla) |
| Changing the folder's **PDF conversion** service or **Image describer** | [Folders and files](/centro-de-conocimiento/carpetas-y-archivos#conversión-de-pdf) |
| Redoing or editing a PDF's text version | [Upload documents](/centro-de-conocimiento/subir-documentos#versión-en-texto-de-los-pdf) |

Changes to **Search results** and to the search agent don't leave anything pending: they apply from the next message.

While a document is pending, agents **keep reading it** with the previous preparation. It doesn't disappear from the answers.

Documents uploaded after the change are already prepared with the new settings.

## Review the update {#revisar-la-actualización}

Before updating, the **Review update** window works out which documents are affected. It appears when you save a change that affects preparation (if there are affected documents) and every time you click **Update documents**: the calculation is always redone, so it reflects the current state.

<Screenshot src="/img/en/centro-de-conocimiento/busqueda-revisar-actualizacion.png" alt="Review update window with the documents that need updating" caption="Review update" maxWidth={480} />

| Item | Means |
|---|---|
| **Need updating** | The number of documents in the folder and its subfolders that will be sent |
| **Waiting to be sent** and **Already in progress** | If some are already being updated, they're shown separately and aren't sent again |
| **Billable pages identified** | The pages of the PDFs converted again with the **Advanced** service. If they can't be calculated: **Not available** |
| **AI credit usage** | A notice that the update uses credits and that the total can't be calculated in advance. It also says whether scanned pages or image descriptions add to the usage |
| **Processing needed** | A collapsible breakdown: how many documents need to **Prepare again** (with the content already extracted) and how many PDFs need to **Convert to text again**, with the conversion service |

With the figures in front of you, you choose:

| Button | What it does |
|---|---|
| **Save and update** | Saves the settings and sends the documents. When saving a change |
| **Just save** | Saves the settings. The documents stay pending until they're updated. When saving a change |
| **Update documents** | Sends the pending documents. When the settings were already saved |
| **Back** | Closes the review without sending anything |

If no document needs updating, the window says so (**No document needs updating.**); if they're all already in progress, it shows **Update in progress**. If the impact can't be calculated, it offers **Retry** (and **Just save**, if you were saving a change).

Calculating the impact and updating require create permission on the **Knowledge Hub**, the same one you need to upload documents. If your role doesn't have it, the window says so.

## Send the documents {#enviar-los-documentos}

<Screenshot src="/img/en/centro-de-conocimiento/busqueda-enviando.png" alt="Sending documents window with the sending progress" caption="Sending documents" maxWidth={480} />

When you confirm, **Sending documents** shows the progress (**Documents sent**, … of …). The platform sends the documents in batches until it finishes, without you having to do anything. If the service asks to wait, the progress shows **Waiting to continue…** and resumes on its own.

- **Leave sending** stops the sending, after you confirm. Documents already sent keep processing; the rest stay waiting to be sent and you continue later from the search settings (**Sending incomplete** → **Continue updating**).
- When it finishes, **Documents sent** confirms how many were sent. **Got it** closes the window. The update continues in the background.

If someone changes the settings between the review and the sending, the platform doesn't send anything: **The settings have changed**. **Review again** recalculates the impact. That way nobody pays for a change they didn't see.

If the sending fails, the window explains why. If some had been sent (**Sending incomplete**), it offers **Continue updating**; if none were sent, **Retry update**. The possible reasons:

| Message | What to do |
|---|---|
| **There are not enough AI credits to update the documents.** | Add credits. Organization administrators have the **Manage AI credits** button. See [Credits and limits](/organizacion/creditos-y-limites) |
| **You don't have permission to update the documents in this folder.** | Ask someone with edit permission on the folder to update the documents |
| **The folder no longer exists or isn't available in this workspace.** | Check that the folder still exists and the workspace |
| **The service is receiving too many requests. Try again in a few minutes.** | Wait and continue |

## Update the pending documents {#actualizar-los-documentos-pendientes}

<Screenshot src="/img/en/centro-de-conocimiento/busqueda-pendientes.png" alt="Update pending notice in the Search settings window" caption="Search settings with pending documents" maxWidth={560} />

If you chose **Just save**, or if the documents were left pending for another reason, the **Search settings** window shows a notice at the top, with its action:

| Notice | Means | Action |
|---|---|---|
| **Update pending** | There are documents that still use the previous settings | **Update documents** |
| **Partial update** | There are pending documents and others in progress | **Update pending** |
| **Update in progress** | The documents are being updated | **Check status** |
| **Sending incomplete** | The sending was left before it finished | **Continue updating** |
| **Documents with errors** | Some documents couldn't be updated; agents keep using their previous version | **Review update** |

If there are unsaved changes, you have to save them first. When everything is up to date, the notice disappears.

The documents are updated in the background. Meanwhile, agents keep reading the previous version of each document and switch to the new one as each finishes. The platform sends a notification if any of them fails; there's no notice for the ones that finish successfully.

:::info Sending incomplete and errors
**Sending incomplete** and **Documents with errors** are only seen by the person who did the sending, during the session. Documents that failed count as pending again, so anyone who can edit the folder sees **Update pending**.
:::

## Credits {#créditos}

Every update uses AI credits: preparing a document again uses credits, and converting PDFs again adds the cost of the conversion:

| What is updated | Cost |
|---|---|
| Preparing any document again | Credits based on the document's size |
| PDFs with the **Essential** conversion service | In addition, scanned pages use credits when their text is recognized |
| PDFs with the **Advanced** service | In addition, credits per page. **Review update** shows the billable pages |
| Image descriptions | In addition, credits for each image described |

Without credits, the platform doesn't let you update. See [Credits and limits](/organizacion/creditos-y-limites).

## Pending documents in the list {#documentos-pendientes-en-la-lista}

<Screenshot src="/img/en/centro-de-conocimiento/busqueda-marcas.png" alt="A folder's list with documents pending an update marked" caption="Pending documents in a folder's list" maxWidth={1166} />

- **Folder**: an amber mark with a clock next to the name: **Update pending**. If you can edit the folder, click it to open the settings. The folder's other marks are explained in [Agents' search](/centro-de-conocimiento/busqueda-de-los-agentes#dónde-se-ve-la-configuración-de-una-carpeta).
- **Document**: a clock next to the name: **Document needs updating**. Hovering over it shows the reason and what to do.

| Reason | What to do |
|---|---|
| **It needs updating to use its folder's current search settings.** | Open it and click **Prepare again**, or update the whole folder |
| **Its folder's PDF conversion changed.** | Open it, click **Redo text version** and, when it finishes, **Prepare again**. Or update the whole folder, which does both steps |
| No reason (its text version changed) | Open it and click **Prepare again** |

### In the document's details {#en-la-ficha-del-documento}

<Screenshot src="/img/en/centro-de-conocimiento/archivo-actualizacion-pendiente.png" alt="Document details with Availability for agents: Available, update pending" caption="Details of a document pending an update" maxWidth={360} />

**Availability for agents** shows the status of each document:

| Status | Means |
|---|---|
| **Available** | Agents read its current content |
| **Available · Update pending** | Agents can read it, but with the previous preparation or content. The reason is explained below it |
| **Preparing…** | It's being prepared |
| **Couldn't be prepared** | Preparation failed. The reason is shown below it. See [Agent knowledge](/centro-de-conocimiento/conocimiento-de-los-agentes#comprobar-si-un-archivo-está-disponible) |
| **Not available yet** | Agents can't read it yet |

:::warning PDFs take two steps
If the folder's PDF conversion changed, **Prepare again** isn't enough: the document would keep the previous text version. First you have to **Redo text version** (the button the details offer) and then **Prepare again**. Updating the whole folder from **Search settings** does both steps on its own.
:::

## Best practices {#buenas-prácticas}

:::tip Update outside working hours
In large folders, the update can take a while. Agents keep answering, but with a mix of updated and pending documents until it finishes.
:::

:::tip Check the billable pages
Before **Update documents** in folders with many PDFs and the **Advanced** service, check the billable pages in **Review update**.
:::
