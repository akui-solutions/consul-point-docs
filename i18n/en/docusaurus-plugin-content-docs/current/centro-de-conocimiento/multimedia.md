---
id: multimedia
title: Multimedia
sidebar_label: Multimedia
sidebar_position: 7
description: ConsulPoint Knowledge Hub multimedia folders, to gather YouTube videos and audio and get their transcripts.
---

# Multimedia

A **Multimedia** folder gathers YouTube videos and audio. The platform gets the transcript of each one and splits it into segments, which you can view and copy.

These folders do not accept files: each resource is a link.

## Add a resource {#agregar-un-recurso}

1. Create a **Multimedia** folder (see [Create a folder](/centro-de-conocimiento/carpetas-y-archivos#crear-una-carpeta)).
2. Inside it, click **Upload audio or video** (if you can also create subfolders, it is inside the **New** menu).
3. Fill in the **Add media resource** window:

   | Field | Description |
   |---|---|
   | **Name** | Required, between 2 and 100 characters |
   | **URL** | Required. Only YouTube links (`youtube.com` or `youtu.be`). The video must be public |
   | **Original title** | Filled in automatically from YouTube |
   | **Type** | **Video** or **Audio** |
   | **Source** | **YouTube** |
   | **Description** | Optional |

4. Click **Save**.

When you save, the platform starts getting the resource's transcript. It can take a few minutes.

## Transcript and segments {#transcripción-y-segmentos}

When you open a resource you see the player and, below it, **Latest extraction**, with the number of extractions made (**Extractions: N**) and two tabs:

- **Transcript**: the full text, with **Copy transcription**.
- **Segments**: the transcript split into chunks.

**Extract data** gets the transcript if it does not exist yet, and **Extract again** creates a new extraction, after you confirm. Both use credits. When you start them, the platform shows **Request sent**: the result can take a few minutes to appear and, meanwhile, the button shows **Extracting data…**. With the window open, the status changes on its own:

| Message | What it means |
|---|---|
| **Queued…** | The extraction is waiting its turn |
| **An extraction is already running** | Someone else, or the platform itself when the resource was added, already started it. The result will show up in the window |
| **The data could not be extracted. Try again.** | It failed and there is no previous data |
| **The new extraction failed. The previous one is shown.** | It failed, but the data from the last one that finished is kept |

If the extraction doesn't load, the window offers **Retry**; if the resource has no extraction available, it says so. **Open original** opens the video on YouTube.

## Edit and delete a resource {#editar-y-eliminar-un-recurso}

Each resource's menu has **Edit** and **Delete**:

| Action | Who can |
|---|---|
| **Edit** | Whoever added the resource, the folder owner, or anyone with **Can edit** or **Can manage** on it |
| **Delete** | Whoever added the resource, the folder owner, or anyone with **Can manage** on it |
| **Extract data** and **Extract again** (inside the resource) | The same people who can delete it |

Your role also needs edit or delete permission on the Knowledge Hub. With **Can view**, you can open and consult the resource, but the menu doesn't appear. This also applies to multimedia folders that arrive through **Shared with me**.
