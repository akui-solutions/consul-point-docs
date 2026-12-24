---
id: conversar-con-un-agente
title: Talking to an agent
sidebar_label: Talking to an agent
sidebar_position: 2
description: How to start a conversation with a ConsulPoint agent, attach files, dictate, use web search, see each answer's sources, see what the agent remembers and test it.
---

# Talking to an agent

How to start a conversation, write, attach files, use the agent's tools and understand its answers.

## Starting a conversation {#iniciar-una-conversación}

When you open Conversations, or click **New conversation** in the list, you see the start screen: **Hi, …** and **Start a new conversation**.

1. Under **Conversation channel**, leave **Internal conversation**. **WhatsApp** and **Telegram** start a conversation with an external contact; see [Channels and human support](/conversaciones/canales-y-atencion-humana#iniciar-una-conversación-por-whatsapp-o-telegram).
2. Under **Which agent do you want to talk to?**, click an agent's card, with its name and description. **See all agents** opens **Select agent**, with a search box and the cards of every agent you have access to.
3. Write your first question, or click one of the **Ideas to get started** the agent offers (**Show more ideas** shows the rest).

Until you send the first message, **Change agent** takes you back to the list of agents. Once you send it, the agent is fixed: to talk to another one, open a new conversation.

### If the agent is no longer available {#si-el-agente-ya-no-está-disponible}

An agent from the [catalog](/control/estudio/agentes-del-catalogo) stops being available when its publisher withdraws it, or when your organization uninstalls or deactivates it. Its conversations become read-only:

- In the list, they are marked **Unavailable** next to the agent.
- Instead of the message box, you see **Read-only conversation**: **The agent is no longer available. You can read the history, but not send messages.**
- **New conversation** opens the start screen so you can choose another agent.

If a message was sent just as the agent stopped being available, it is marked **Not sent**, with no option to retry, and you are told that **Your message wasn't sent because the agent is no longer available.**

## Writing {#escribir}

- **Enter** sends and **Shift + Enter** adds a line break.
- A message can be up to 65,000 characters. A counter appears as you get close to the limit.
- **Dictate** turns your voice into text, up to 5 minutes per recording. It only appears if the agent has the **Speech to text** built-in function.

### Attaching files {#adjuntar-archivos}

**Attach files**, drag or paste. It only appears if the agent has the **Attach files** built-in function.

| | In an internal conversation |
|---|---|
| Files per message | Up to 5 |
| Images | JPG, PNG, WEBP, up to 10 MB |
| Documents | PDF, DOCX, XLS, XLSX, TXT, up to 10 MB |

PDF, Word and Excel documents in the conversation open when you click them, in a panel next to the chat and without downloading them. The preview supports PDFs up to 15 MB, and Word (`.docx`) and Excel up to 5 MB. Larger ones, `.doc` files and those that can't be read are opened with **Download**.

Attached files are sent to the model so it can read them in that conversation. They are not saved in the Knowledge Hub and other agents do not consult them.

### Tools {#herramientas}

The **Tools** menu in the message box turns on options for the next messages:

| Tool | What it does | Appears if… |
|---|---|---|
| **Web search** | The agent can look up current information on the internet | The agent has **Web search** |
| **Certified sources** | The agent can consult verified information sources (Cala AI) | The agent has **Certified sources** |
| **Connectors** | Choose which of the agent's external tools are used in this conversation | The agent has connectors |

Active tools are shown as chips above the message box and are removed by clicking them. Each web search uses credits.

## The answers {#las-respuestas}

Answers can include formatted text, tables, diagrams (with **Download SVG** and **View fullscreen**), images and figures from the Knowledge Hub documents.

Above each table, **Download** saves it as **Excel of this table** or **CSV of this table**. If the answer has several, **Excel with every table** puts them in one file, each on its own sheet. It doesn't use credits. You can download them once the answer is finished.

Click an image to enlarge it (**View larger image**) and download it with **Download image**. Images from other websites don't load on their own: you see **External image from…** with the site's name, and they show when you click **Show**.

### Documents the agent generates {#documentos-que-genera-el-agente}

If the agent has the **Generate documents** function, you can ask it for a file: for example, "Make me a PDF with the meeting summary" or "Put that data in Excel".

| Format | What it's for |
|---|---|
| **PDF** | Reading, sending or printing |
| **Word** | Continuing to edit the text |
| **Excel** | Data in tables. Each table goes on its own sheet; the rest of the text isn't included |

While it prepares it you see **Generating a document…**, and when it's done the file appears in the conversation, with its title and the date in the name. It opens when you click it, like any other [document](#adjuntar-archivos), and you can download it. On WhatsApp and Telegram, the contact receives it as a file.

- The agent generates up to 3 documents per answer, each up to 100,000 characters and 10 MB. For something longer, ask for it in several parts.
- Documents have headings, paragraphs, lists and tables. They don't include images, and emojis don't appear in PDFs.
- If it can't create the document, the agent explains why.

<Screenshot src="/img/en/conversaciones/documento-generado.png" alt="PDF document generated by an agent in ConsulPoint Conversations" caption="A document generated by the agent" />

### What the agent did {#qué-hizo-el-agente}

Above each answer, a line sums up what the agent did to answer: **Took 3 actions**, or the action itself if there was only one. While it answers, the line shows live what it is doing (**Searching the documents…**), and below it the stage is shown: **Thinking...**, **Reviewing sources…** while it reads what it found, **Generating image...** or **Generating audio...**. Clicking it shows the steps and, for each one, what the agent asked for (**Query** or **Input**) and the **Result**; for web searches, the **Pages consulted**.

| Action | When it appears |
|---|---|
| **Searched the documents** | It consulted the Knowledge Hub |
| **Searched the web for "…"** / **Read a web page** | It used web search |
| **Searched certified sources** | It used certified sources |
| **Looked up the data extracted from the documents** | It consulted data from [Fast ETL](/centro-de-conocimiento/fast-etl) folders |
| **Looked up the audio and video transcripts** | It consulted media files |
| **Searched the documents for images** / **Shared images from the documents** | It used images from the documents |
| **Generated an image** | It created a new image for the answer |
| **Looked up "…" in "…"** | It consulted the data of an [integrated app](/control/estudio/agentes#consulta-y-escritura-de-datos). The steps show the **Data consulted** |
| **Saved data in an app** / **Saved no data in the app** | It tried to save data in an integrated app. The details say which fields it saved, or that it saved none because someone had already changed those values or they couldn't be saved |
| **Consulted "…"** | It consulted a [specialist](/control/estudio/especialistas) |
| **Used the skill "…"**, **Read "…" from the skill "…"**, **Ran "…" from the skill "…"** | It used a [skill](/control/estudio/habilidades) |
| **Checked the calendar availability** / **Scheduled "…"** | It used Google Calendar |
| **Saved something to remember** | It updated its [memory](#lo-que-recuerda-el-agente) |
| **Handed the conversation to a person** | It asked for human support (see [Channels and human support](/conversaciones/canales-y-atencion-humana)) |
| **Used a tool** | It used a [connector](/organizacion/conectores) or another tool |

If an action fails, it is marked **Failed**. Everyone in the conversation sees this line.

Actions on each answer:

| Action | What it does |
|---|---|
| **Copy response** | Copies the text |
| **Generate audio** | Reads the answer aloud. Uses credits |
| **Translate message** | Translates the answer; **Show original** goes back to the original text |
| **View sources** | Opens the message sources. Only if the agent consulted any |

If a message can't be sent, it stays in the conversation marked **Not sent**, and **Retry** sends it again.

### Message sources {#fuentes-del-mensaje}

**View sources** opens **Sources consulted**, with the information the agent consulted for that answer, grouped by type. If there is more than one type, filters at the top (**All**, **Documents**, **Folders**…) show just one, with the number of sources of each.

<Screenshot src="/img/en/conversaciones/fuentes-del-mensaje.png" alt="Sources consulted window in ConsulPoint Conversations" caption="Sources consulted" maxWidth={560} />

| Group | What it shows |
|---|---|
| **Documents** | Each document consulted, with how many fragments were used and the highest relevance. Open it to see the fragments, each with its relevance; **Search details** shows **The agent searched for:**, with the search that found it |
| **Folders** | Data extracted from [Fast ETL](/centro-de-conocimiento/fast-etl) folders, with the number of files |
| **Multimedia** | Video or audio transcripts, by folder and resource |
| **App data** | Data from [integrated apps](/control/estudio/agentes#consulta-y-escritura-de-datos), with the number of records found |
| **Web sources** | Internet pages consulted. They open in a new tab |
| **Certified sources from Cala AI** | Certified sources |

**Relevance** shows how close the fragment is to what the agent searched for. It doesn't measure whether the information is correct.

[Catalog agents](/control/estudio/agentes-del-catalogo) don't show their documents: you see the document's name with **This agent doesn't show the content of its documents**.

It is the best way to check that the agent answers with your organization's documents and not with the model's general knowledge.

:::danger Deleting a fragment
**Delete fragment** removes that fragment from the knowledge, for everyone and every conversation. If it comes from the Knowledge Hub, any agent that consults that document stops using it. It cannot be undone. Use it only to remove incorrect information. The original document does not change.
:::

**Delete fragment** is in each fragment's **⋮** menu and only appears with edit permission on the module the fragment comes from: the **Knowledge Hub** for Knowledge Hub documents, and **Studio** for the agent's own documents.

## What the agent remembers {#lo-que-recuerda-el-agente}

If the agent has [memory](/control/estudio/memoria), it remembers what matters about each person from one conversation to the next. Only in conversations alone with it: in a shared conversation it neither uses nor saves anything.

When it saves something, the answer shows it underneath:

| Mark | What it means |
|---|---|
| **Memory updated** | It saved something for the next conversations |
| **Memory full** | It couldn't save it because the memory reached its limit. Delete what's no longer useful and ask again |
| **Memory not updated** | It tried to save something and couldn't. Ask again later |

### What it remembers about you {#qué-recuerda-de-ti}

Each person can see what the agent saved about them, correct it or delete it. You open it in three ways:

- In the header menu, **Agent memory**.
- In **Conversation details**, under **Capabilities**, **What it remembers about you**.
- By clicking an answer's memory mark.

If it doesn't remember anything yet, **Add what it should remember** lets you write it yourself.

<Screenshot src="/img/en/conversaciones/que-recuerda-de-ti.png" alt="What it remembers about you window in ConsulPoint Conversations" caption="What it remembers about you" maxWidth={560} />

| Action | What it does |
|---|---|
| **Edit** | Correct the text, up to 8,000 characters. The agent uses the changes in the next conversations |
| **Delete memory** | The agent forgets everything it saved about that person and starts from scratch. It can't be undone |

While the agent is answering, **Edit** and **Delete memory** wait for it to finish, so nothing it saves in that answer is lost. If the agent saves something new while you're editing, the window tells you and offers **Load new version**.

To make it forget just one thing, you can also ask it in the conversation.

What the agent remembers about a person isn't visible to anyone else. An administrator can delete it, but not read it. See [Who can see and delete memory](/control/estudio/memoria#quién-puede-ver-y-borrar-la-memoria).

## Context window {#ventana-de-contexto}

Each model can take into account a limited amount of conversation. When the conversation uses 80% of that space, an indicator appears in the message box; at 90%, a warning: **Context window is almost full**.

Past the limit, the model can no longer answer with the whole conversation and the platform says so. At that point it is best to open a new conversation.

:::tip One conversation per topic
Opening a new conversation when you change subject improves the accuracy of the answers and reduces usage.
:::

## Credits {#créditos}

Each answer uses the organization's credits, except with the organization's own models. If they run out, after a short grace period the agents stop answering until they are topped up.

## Testing an agent {#probar-un-agente}

Before opening an agent to more people or connecting it to a channel, it is a good idea to test it here:

| Test | Expected behavior |
|---|---|
| Question covered by the documentation | It answers correctly and **View sources** shows the expected documents |
| Question not covered | It says it does not have that information, without making it up |
| Question outside its role | It redirects as its instructions say |
| Ambiguous question | It asks for clarification |
| Question for a specialist | **What the agent did** shows **Consulted "…"** |
