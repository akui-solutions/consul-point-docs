---
id: fast-etl
title: Fast ETL
sidebar_label: Fast ETL
sidebar_position: 6
description: ConsulPoint Knowledge Hub folders that extract structured data from each document, such as invoices, delivery notes or forms.
---

# Fast ETL

A **Fast ETL** folder pulls data from each document uploaded to it and stores it in a structured way: for example, the supplier, date and amount of each invoice. The extraction is done by an agent, following a schema that defines which data matters.

**Use cases:** invoices, delivery notes, orders, forms and any recurring documentation with a stable structure.

```mermaid
flowchart LR
    A["<b>Document</b><br/><i>uploaded to the folder</i>"] --> B["<b>Agent</b><br/><i>reads the document</i>"]
    B --> C["<b>Data</b><br/><i>according to the schema</i>"]
    C --> D["<b>App</b><br/><i>optional, displays it</i>"]
```

## Before you start {#antes-de-empezar}

At a minimum, you need an **OCR micro-agent** created in Studio: it is the agent that reads the documents. See [Micro-agents](/control/estudio/microagentes).

Optionally:

- A **data schema**, to set which data is extracted and check that it is met. See [Data schemas](/control/estudio/esquemas-de-datos).
- A viewer-type **integrated app**, to see the data with its own design. See [Integrated apps](/aplicaciones-integradas).

## Set up the folder {#configurar-la-carpeta}

1. Create a folder and choose the **Fast ETL** type (see [Create a folder](/centro-de-conocimiento/carpetas-y-archivos#crear-una-carpeta)).
2. In **Fast ETL settings**, fill in:

   | Field | Description |
   |---|---|
   | **Extraction agent** | Required. The OCR micro-agent that extracts the data |
   | **Data schema (optional)** | Defines which data is stored from each document |
   | **App (optional)** | Shows a preview of the extracted data. It appears after you choose the agent |

3. Click **Create folder**.

If the lists of agents or apps don't load, the field says so, with **Retry**.

These folders accept PDF, PNG and JPG images, and Markdown. Every file you upload is processed and uses credits.

### Subfolders {#subcarpetas}

A new folder inside an extraction folder suggests the same type and copies its settings: **Copied from "…": changes in one folder don't affect the other.** If you choose **Standard**, the platform warns you that no data will be extracted from its files. If the parent folder's agent is no longer available, you have to choose another one.

### Turn on extraction in an existing folder {#activar-la-extracción-en-una-carpeta-existente}

You can convert a **Standard** folder into an extraction folder from **Edit folder**, with the **Fast ETL** switch. When you save, **Turn on Fast ETL?** asks you to confirm because:

- It can't be turned off later.
- Only PDF, PNG, JPG and Markdown files can be uploaded.
- Every file uploaded will be processed and will use credits.
- The files already in the folder aren't processed on their own: you extract them with [Extract data](#extraer-los-datos-de-toda-la-carpeta), in the menu next to the folder's name.
- [Smart Inbox](/bandeja-inteligente/reglas-de-correo) rules that save results to that folder will no longer be able to.

**Multimedia** and **Fast ETL** folders don't change type.

### Change the settings {#cambiar-la-configuración}

**Edit folder** lets you change the agent, the schema or the app. When you replace the agent or the schema, **Change the Fast ETL settings?** reminds you that documents already extracted keep their data: new ones will use the new settings and, to update the earlier ones, you have to use **Extract data** with **All documents**.

## Extraction statuses {#estados-de-la-extracción}

In list view, the **Fast ETL** column shows each document's status:

| Status | Meaning |
|---|---|
| **Queued** | Waiting for the data to be extracted |
| **Extracting data** | In progress |
| **Data extracted** | Finished |
| **Extracted with warnings** | Finished, but the data does not match the data schema |
| **Couldn't extract** | It failed. You can retry from the file preview, or with **Extract data** on the folder |
| **Duplicate** | The file repeats the content of another file in the folder that was already extracted, so it was not extracted again |

When an extraction fails, hover over **Couldn't extract**, or look at the **Reason** row in the preview, to see the cause:

| Cause | What to do |
|---|---|
| The extraction agent has no instructions | Add them in its settings and retry |
| The extraction agent is not set up correctly | Check its type and model, and retry |
| The subscription does not include the agent's AI model | Choose another model or upgrade the subscription |
| The file is too long | Try a shorter one |
| The cause could not be identified | Retry and, if it keeps failing, contact support |

Anyone without permission to extract sees the cause along with a note to ask an administrator for help.

## Extract the data from the whole folder {#extraer-los-datos-de-toda-la-carpeta}

**Extract data**, in the menu next to the name of the open folder, processes its documents in one go with the folder's agent. Use it for files that were there before extraction was turned on, to retry the ones that failed or to extract everything again after changing the settings.

In **Extract data from documents** you choose what to process:

<Screenshot src="/img/en/centro-de-conocimiento/extraer-datos.png" alt="Extract data from documents window of a Fast ETL folder" caption="Extract data from documents" maxWidth={560} />

| Option | What it includes |
|---|---|
| **Pending only** | Documents without extracted data or whose extraction failed. This is the default option |
| **All documents** | Also the ones that already have data. The previous data is replaced by the new data |

Subfolders aren't included, nor are documents already queued or being extracted. Extraction uses credits.

If everything goes well, the platform confirms **Extraction requested** with the number of documents queued, and their status updates in the folder. If anything is skipped, the window shows the result:

| Result | What it means |
|---|---|
| **Extraction partly requested** | Some documents were sent and others were skipped. It details how many were sent, how many already had data, how many were in progress and which ones have an unsupported format |
| **No pending documents** | All supported documents already have extracted data (or are being extracted). To repeat them, choose **All documents** |
| **Extraction already in progress** | The documents are already queued or being extracted |
| **No supported documents** | No document has a format that can be extracted. You have to upload it in a supported format |
| **Folder without documents** | The folder is empty |

If nothing was sent, no credits are used. **Extract data** appears with edit permission on the Knowledge Hub, in extraction folders with an agent, for the folder owner or anyone with **Can edit** or **Can manage** on it.

## View and manage the data {#ver-y-gestionar-los-datos}

When you open a file, the **Fast ETL** section shows the status, the **Reason** if it failed, the result (**View the data**), the **First extracted** date and, if it changed later, the **Last modified** date (it also changes when you edit the note or move the file). The preview also has the **Extracted data** tab and, if the folder has an app, **App view**.

If the file hasn't been extracted yet, the section says so (**This file has no extracted data yet.**) and, if you can't extract it, tells you that the person who uploaded it can. If the data doesn't load, it offers **Retry**.

| Action | What it does |
|---|---|
| **Extract data** / **Retry** | Starts the extraction if it was not done or it failed |
| **Extract again** | Extracts again and replaces the current data, after you confirm. Uses credits. The note is kept |
| **Notes** | A free-text note about the extraction, up to 500 characters |
| **Delete extraction** | Deletes the extracted data. The file is not affected |

If the file is already being extracted, the platform shows **An extraction is already running** and the result appears right there when it finishes.

These actions, and the note, only appear to the file's owner or to anyone with **Can manage** on the folder (the folder owner has it on what others upload to it).

If the data does not match the schema, the section says so (**The data does not match the schema**) and lists the problems with **View issues**. Review them before using that data in another application.

## Best practices {#buenas-prácticas}

:::tip Reliable extractions
- One folder per document type: invoices in one, delivery notes in another. Each with its own agent and schema.
- Define a data schema. Without it, the platform cannot warn you when a piece of data is missing or has the wrong format.
- Test with a few real documents before uploading a large batch, and adjust the micro-agent's instructions if needed.
:::
