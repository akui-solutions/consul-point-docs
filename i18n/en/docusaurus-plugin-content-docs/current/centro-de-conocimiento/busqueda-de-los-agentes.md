---
id: busqueda-de-los-agentes
title: Agents' search
sidebar_label: Agents' search
sidebar_position: 5
description: How to adjust the way ConsulPoint agents prepare and search the documents in a Knowledge Hub folder. Settings type, templates, each setting and the search agent.
---

# Agents' search

<PageMeta route="/knowledge-hub">edit on **Knowledge Hub** and being able to edit the folder</PageMeta>

When an agent answers with the documents in a folder, it first **searches** them for the fragments related to the question and then answers based on those fragments. **Agents' search** lets you adjust that process for each folder: how its documents are prepared and what information the agent receives in each search.

The platform's settings work well in most cases. Adjust them when the answers don't find what's in the documents: records that are very similar to each other, manuals with long procedures, complex tables or drawings with information in images.

**Use cases:** a folder of product records where the agent mixes them up; a folder of regulations where procedures arrive cut in half; a sector with its own acronyms that the agent doesn't recognize.

## How an agent searches {#cómo-busca-un-agente}

```mermaid
flowchart LR
    A["<b>Prepare</b><br/><i>convert to text and split into fragments</i>"] --> B["<b>Search</b><br/><i>the most related fragments</i>"]
    B --> C["<b>Answer</b><br/><i>the agent uses those fragments</i>"]
    P["<b>Document preparation</b>"] -.-> A
    R["<b>Search results</b>"] -.-> B
```

1. **Prepare.** When a document reaches a folder shared with an agent, the platform converts it to text and splits it into **fragments**: pieces of text of a similar size. Each fragment is stored so it can be searched by meaning, not only by exact words.
2. **Search.** For each question, a **search agent** looks for the most related fragments in the folders the agent has access to.
3. **Answer.** The agent writes the answer with those fragments. It doesn't read the full documents.

The settings are split into two tabs, one for each moment:

| Tab | What it adjusts | When you notice a change |
|---|---|---|
| **Document preparation** | How documents are split and how their tables and images are read | In documents prepared afterwards. The existing ones stay as they were until they're **updated**. See [Update the documents](/centro-de-conocimiento/actualizar-los-documentos) |
| **Search results** | How many fragments the agent receives and which search agent it uses | From the next message, without having to update anything |

## Which folders it applies to {#a-qué-carpetas-se-aplica}

The settings are defined on the **folder that is shared with the agent** (or an agent's own folder) and apply to it and all its subfolders. If there's another folder inside that is shared with an agent separately, that one uses its own settings.

That's why the option only appears on folders shared with some agent.

If you open the settings of a subfolder, or of a folder that no agent reads yet, the window warns you: whatever you save will only take effect when that folder is shared on its own with an agent.

## Open the settings {#abrir-la-configuración}

<Screenshot src="/img/en/centro-de-conocimiento/busqueda-menu.png" alt="Menu of a Knowledge Hub folder with the Search settings option" caption="Menu of a folder shared with an agent" maxWidth={520} />

You can open the **Search settings** window from several places:

- In the folder's **⋯** menu, or in the menu next to the folder's name inside it: **Search settings**.
- In **Edit folder**, under **Advanced options**: the **Search settings** row, which shows the settings in use (**Default**, **Custom** or the template) and how many documents need updating.
- In the folder's information (**View details**), with **Review and update**, when there are documents pending an update.
- By clicking the update mark next to the folder's name (see [Where to see the settings](#dónde-se-ve-la-configuración-de-una-carpeta)).
- From a [template](/centro-de-conocimiento/plantillas-de-busqueda)'s list of folders. In that case, **Back to the template** takes you back to it.

You need edit permission on the **Knowledge Hub** and to be able to edit the folder: be the person who created it, or have **Can edit** or **Can manage** if it's shared. If you can only view it, you can check the settings in the folder's information.

## Settings type {#tipo-de-configuración}

The first thing in the window is the **Settings type**:

| Type | What it means | When to choose it |
|---|---|---|
| **Default** | General ConsulPoint settings. They're shown for reference, but you can't change them | For most folders |
| **Custom** | Settings tailored to this folder: its own or a template's | For a folder with particular needs, or when several folders share the same kind of documents |

With **Custom**, **Search template** appears:

- **No template**: the settings belong only to the folder and you edit them in the tabs.
- **A template**: the folder is linked and follows the template's changes (**Linked template**). Its settings are shown as **Read-only settings**. See [Search templates](/centro-de-conocimiento/plantillas-de-busqueda).

A template applies as a whole: you can't change a single setting for one folder. For that, **Copy settings and customize** copies the template's values to the folder, which switches to **No template** and can then be adjusted. If you had already changed settings by hand and then choose a template, the platform asks first (**Use this template?**), because those changes are replaced.

If there are no templates yet, the field says so: **No templates in this workspace yet.**

## Document preparation {#preparación-de-documentos}

<Screenshot src="/img/en/centro-de-conocimiento/busqueda-preparacion.png" alt="Document preparation tab in the Search settings window" caption="Search settings → Custom → Document preparation" maxWidth={560} />

Sets how the folder's documents are prepared. On mobile, the tab is called **Preparation**.

:::warning Changes aren't applied on their own
Documents that were already prepared keep the previous settings until they're updated. When you save a change in this tab, the platform shows how many documents it affects and offers to update them. See [Update the documents](/centro-de-conocimiento/actualizar-los-documentos).
:::

### Information extraction {#extracción-de-información}

**Table extraction**:

| Option | What it does |
|---|---|
| **Fast** | Prioritizes speed. Suited to simple tables. This is the default option |
| **Accurate** | Keeps the detail of complex tables or tables with merged cells better. Slower |

It applies to documents that aren't PDFs and to PDFs converted with the **Essential** service (see [PDF conversion](/centro-de-conocimiento/carpetas-y-archivos#conversión-de-pdf)).

PDF images:

| Setting | What it does |
|---|---|
| **Describe PDF images** | The platform uses AI to describe charts, photos and diagrams, so agents find what they show. Uses credits |
| **Skip irrelevant images** | Logos, icons and ornaments aren't described. Only with the previous one turned on. On by default |
| **Maximum description length** | From 100 to 1,000 characters; 300 by default. Raise it if the images contain data, such as charts or tables saved as images |

Only available if the folder converts PDFs with the **Advanced** service and keeps the images. Otherwise, the setting appears disabled with the reason and **Change PDF conversion**, which opens **Edit folder**.

### Document splitting {#fragmentación-de-documentos}

**Content type** is the size of the fragments the documents are split into. Pick the one closest to the folder's documents:

| Option | For | What it does |
|---|---|---|
| **General (recommended)** | Most documents | Medium-sized fragments. This is the default option |
| **Records and short entries** | Many brief documents: records, FAQs, catalogs, directories | Small fragments, so each record gets its own fragment and doesn't get mixed with the next one |
| **Long documents** | Manuals, contracts, regulations and long reports | Large fragments, so a long procedure arrives whole |
| **Custom** | Cases that don't fit the previous ones | You set the sizes by hand |

Technical detail: sizes are measured in **tokens**, the unit models use to count text (100 tokens are about 75 words).

| Option | Maximum fragment size | Overlap | Join threshold |
|---|---|---|---|
| **General** | 1,000 | 100 | 200 |
| **Records and short entries** | 400 | 0 | 80 |
| **Long documents** | 1,500 | 150 | 500 |

With **Custom**, the three values appear, starting from the option that was selected:

| Field | What it does | Values |
|---|---|---|
| **Maximum fragment size** | The maximum amount of content in each fragment | From 200 to 1,800 tokens |
| **Overlap** | Text repeated between consecutive fragments, so an idea isn't cut in two | From 0 to a quarter of the size |
| **Join threshold** | Shorter fragments are joined to the next one | From 50 to the fragment size |

### Advanced options {#opciones-avanzadas}

| Setting | What it does | When to turn it on |
|---|---|---|
| **Include section titles** | Each fragment is also searched by the document's name and its section's headings | Records that are very similar to each other: that way "9 am to 6 pm" stays linked to "Museum X > Opening hours" |
| **Repeat table headers** | If a long table is split into several fragments, each one repeats the header row | Documents with long tables |

## Search results {#resultados-de-búsqueda}

<Screenshot src="/img/en/centro-de-conocimiento/busqueda-resultados.png" alt="Search results tab in the Search settings window" caption="Search settings → Custom → Search results" maxWidth={560} />

Sets what information the agent receives in each search. Changes apply from the next message. On mobile, the tab is called **Search**.

| Setting | What it does | Values | Default |
|---|---|---|---|
| **Search agent** | The agent that searches the documents. See below | Active search agents | **Default agent** |
| **Fragments per search** | How many fragments the agent receives in each search, unless it asks for a different number | From 1 to the **Fragment limit** | 8 |
| **Fragment limit** | The maximum it can receive if it asks for more results | From 1 to 30 | 20 |

Under **Advanced options**:

| Setting | What it does | Values | Default |
|---|---|---|---|
| **Context fragments** | Each fragment found comes with the ones around it in the same document. With 2, the 2 before and the 2 after. The window shows a preview | From 0 to 2 | 0 |
| **Maximum fragments per document** | How many fragments a single document can contribute to the results | From 1 to the **Fragment limit**, or **No limit** | **No limit** |

More fragments give the agent more context, but each answer uses more [credits](/organizacion/creditos-y-limites). Some guidelines:

- **Procedures arrive cut in half**: raise **Context fragments** to 1.
- **A very long document takes over the results**: set a **Maximum fragments per document**, to leave room for other documents.
- **Many similar records and the agent doesn't find the right one**: raise **Fragments per search**.

If a value is out of range, the field says so and the tab stays marked until you fix it.

### Search agent {#agente-de-búsqueda}

The search agent is what searches the documents and picks the fragments. The platform's **Default agent** works for most cases.

A search agent of your own adds the organization's **criteria and terminology**: what is relevant, synonyms and acronyms. For example: "in contracts, *addendum* and *amendment* are the same thing; always prioritize the version currently in force". You create it in the Studio as a micro-agent of type **Search agent** and assign it to folders, not to agents. See [Micro-agents](/control/estudio/microagentes#agente-de-búsqueda).

When you save, the platform checks that the selected agent can be used: if it no longer exists, is disabled, doesn't have a valid model or its model isn't included in the subscription, the field says so and you pick another one. If it stops being available later, agents keep answering with the **Default agent**.

## Save {#guardar}

**Save changes** saves the settings. Only the folder's search changes; the rest of the folder stays the same.

- If the change only affects **Search results**, it's saved directly: **Search saved**.
- If the change affects **Document preparation**, or changes the type or the template, the platform works out how many documents it affects. If there are any, **Review update** appears so you can save and update them, or just save. See [Update the documents](/centro-de-conocimiento/actualizar-los-documentos).

If documents are still left to update, the window stays open and shows the **Update pending** notice.

**Save as template**, at the bottom left, turns the folder's settings into a template for other folders. See [Search templates](/centro-de-conocimiento/plantillas-de-busqueda#crear-una-plantilla).

If you close the window with unsaved changes, it asks whether to discard them.

## Where to see a folder's settings {#dónde-se-ve-la-configuración-de-una-carpeta}

<Screenshot src="/img/en/centro-de-conocimiento/carpeta-informacion.png" alt="Folder information with the Processing and search section" caption="Folder information → Processing and search" maxWidth={720} />

- **In the folder list**, a mark next to the name:

  <Screenshot src="/img/en/centro-de-conocimiento/busqueda-marcas-carpetas.png" alt="Knowledge Hub list with each folder's search mark" caption="Search marks in the folder list" maxWidth={1166} />

  | Mark | Means |
  |---|---|
  | Amber, with a clock: **Update pending** | There are documents that need updating to use the current settings |
  | Amber, with a clock: **Partial update** | There are documents pending and others being updated |
  | Blue, with arrows: **Update in progress** | The documents are being updated in the background |
  | Red: **Documents with errors** | Some documents couldn't be updated |
  | Gray: **Template applied** | The folder uses a template |
  | Gray: **Custom settings** | The folder uses its own settings |
  | No mark | It uses the default settings |

  If you can edit the settings, the update marks show **Open search settings**: clicking the mark opens the window.

- **In the folder's information** (**View details**), **Processing and search** section: the **Search settings** (**Default**, **Custom** or the template), the **Search agent** and, if any, the documents pending an update.

## Best practices {#buenas-prácticas}

:::tip Change one thing at a time
Change one setting, test with the same questions in Conversations and compare. If you change several at once, you won't know which one helped.
:::

:::tip Describe the folder well
The search agent reads the folder's **Description** to decide where to search. A clear description ("Technical sheets for the plant's equipment") improves the results when the agent has several folders.
:::

:::tip One template per kind of document
If several folders have the same kind of documents, a [template](/centro-de-conocimiento/plantillas-de-busqueda) saves you from repeating the settings and keeps them the same in all of them.
:::
