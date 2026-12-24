---
id: agentes
title: Agents
sidebar_label: Agents
sidebar_position: 3
description: What an agent is in ConsulPoint and how to manage it from its Studio detail. Documents, specialists, connectors, access, editing, deleting.
---

# Agents

<PageMeta route="/studio/assistant/details/general/:id" />

An **agent** talks with people: in [Conversations](/modulos/conversaciones), in a connected channel such as WhatsApp, or through the API. It answers using its instructions, the documents it has access to and, if it has any, by consulting its [specialists](/control/estudio/especialistas).

To create one, see [Create an agent](/control/estudio/crear-un-agente). To install a ready-made one, see [Catalog agents](/control/estudio/agentes-del-catalogo).

**Use cases:** customer service, support, internal documentation lookup, assistance for a specific team.

## An agent's detail {#el-detalle-de-un-agente}

You open it from the Studio list with **View detail**. In the header, **Edit** opens the form, and the more actions menu has **Delete** (see below).

| Tab | Contents |
|---|---|
| **General** | Basic information, behavior and personalization |
| **Capabilities** | What the agent can do: its built-in functions and its skills. See below |
| **Memory** | Whether it remembers what matters about each person across conversations, and what it should remember. See [Agent memory](/control/estudio/memoria) |
| **Documents** | The agent's own documents and their preparation status |
| **Connectors** | External tools the agent can use. See below |
| **Specialists** | The specialists it can consult. See [Specialists](/control/estudio/especialistas#asignar-especialistas-a-un-agente) |
| **Access** | Who can use the agent and at what level |
| **API queries** | History of the queries made to the agent with an [API key](/organizacion/claves-de-api), with filters by status and date, and the detail of each one |

Specialists have fewer tabs: **General**, **Capabilities**, **Documents** and **Access**.

### Capabilities {#capacidades}

Brings together what the agent can do, in a list of sections on the left, each with how many items it has:

- **Built-in functions**: the platform functions turned on for the agent, such as **Web search** or **Attach files**. Memory doesn't appear here: it has its own tab. You change them with **Manage functions** (or **Enable functions**, if it has none), with permission to edit **Studio**. The full list is in [Create an agent](/control/estudio/crear-un-agente#funciones-integradas).
- **Skills**: the procedures the agent applies when it needs them. You assign them with **Manage skills**. See [Skills](/control/estudio/habilidades#asignar-habilidades-a-un-agente).
- **Data queries**: the data models of [integrated apps](/aplicaciones-integradas) the agent can read to answer. See below.
- **Data writes**: the models where the agent can save information from the conversation. See below.

<Screenshot src="/img/en/estudio/capacidades-agente.png" alt="Capabilities tab in an agent's detail" caption="Agent detail → Capabilities" />

#### Generate documents {#generar-documentos}

With the **Generate documents** function, the agent creates PDF, Word or Excel files when asked and delivers them in the conversation (see [Documents the agent generates](/conversaciones/conversar-con-un-agente#documentos-que-genera-el-agente)). It can also save a copy of each one in a Knowledge Hub folder.

To choose the folder:

1. On the **Generate documents** card, click the gear (**Set up**).
2. In **Destination folder for documents**, choose one of your folders or one shared with you.
3. If the agent doesn't have edit permission on the folder, the window says so. **Give edit permission** grants it right away.
4. Click **Save changes**.

<Screenshot src="/img/en/estudio/generar-documentos.png" alt="Generate documents window of an agent, with the destination folder" caption="Destination folder for documents" maxWidth={560} />

The folder is optional: without it, documents stay only in the chat. To set it up you need permission to edit **Studio** and access to the **Knowledge Hub**. It can't be chosen for catalog agents.

| What the card shows | What it means |
|---|---|
| **Documents stay only in the chat** | There is no destination folder |
| **Saved in "…"** | A copy is saved in that folder |
| **The destination folder is no longer available** | It was deleted. Choose another one or remove it |
| **The agent can't save in this folder** | The agent lost its edit permission. Give it again or choose another folder |

- If the agent gets its access from a parent folder, the permission is changed on that folder. If you can't share it, ask its owner.
- The copy is just another file in the folder: the agent doesn't use it in its answers until it is [prepared for agents](/centro-de-conocimiento/conocimiento-de-los-agentes).
- If a copy can't be saved, the document is still delivered in the chat and whoever created the agent gets the **Document not saved in the folder** notification.

:::warning The permission also opens the folder to the agent
With permission on the folder, the agent can use the prepared documents it contains in its answers. A folder used only for generated documents works best.
:::

#### Data queries and writes {#consulta-y-escritura-de-datos}

An agent can work with the records of your organization's integrated apps: for example, look up the status of an order or save the delivery address a customer gives. Each data model first decides which fields agents can read or fill in (see [Data for agents](/aplicaciones-integradas/modelos-y-acceso-a-los-datos#datos-para-los-agentes)); then, in these sections, you choose which agents use them.

1. In **Data queries** or **Data writes**, click **Manage access**.
2. Search by model or app. Results are grouped by app; only models that allow queries, or writes, from agents appear.
3. Add the models and click **Save changes**. **Remove access** takes one off the list.

<Screenshot src="/img/en/estudio/datos-agente.png" alt="Data queries section on an agent's Capabilities tab" caption="Capabilities → Data queries, with sample models" />

Each assigned model shows its app, how many fields the agent can look up or fill in and, for writes, whether it keeps **One record per conversation** or **One record per contact**. An agent can have up to 50 models in each section.

| Notice on a model | What it means |
|---|---|
| **Needs setup** | Something in the model stops the agent from using it, with the reason. You fix it on the model, in **Settings → Apps** |
| **Unavailable** | The model no longer allows queries or writes from agents, or it was deleted. It stays assigned, but the agent can't use it |

Changing these sections requires edit permission on **Studio** and view and edit permission on **Apps**. Without it, you see the assigned models, without **Manage access**. The sections only appear if your role has access to **Apps** or the agent already uses a model.

:::warning What the agent looks up, it can tell
The agent looks up the data to answer anyone who talks to it, including channel contacts. It doesn't apply the restrictions on [who sees each record](/aplicaciones-integradas/modelos-y-acceso-a-los-datos#quién-ve-cada-registro). Only assign models whose fields anyone talking to the agent may know.
:::

### Documents {#documentos}

The documents uploaded when the agent was created, or with **Add document**. Each one shows whether it's **Vectorized** (ready for the agent to read) or **Not vectorized**, and you can prepare it again or remove it. While it's being prepared it goes through **Preparing…** and **Vectorizing…**; if it fails, it shows **Couldn't vectorize** with the reason.

These documents belong to the agent only. Documents shared between several agents are managed in the [Knowledge Hub](/centro-de-conocimiento/conocimiento-de-los-agentes).

### Connectors {#conectores}

External tools the agent can use during a conversation, connected by the organization. **Manage connectors** is reserved for administrators. For each connector you set whether it's **On at start** of each conversation.

### Access {#acceso}

| Option | Who uses it |
|---|---|
| **Only me** | Only the person who created it, not even administrators |
| **Whole organization** | Everyone uses it; administrators edit it |
| **Specific people and roles** | Only the people you add, with their level: **Can use**, **Can edit** or **Can manage** |

Anyone who can open the agent sees its access. Only administrators change it with **Edit access**, and only the person who created the agent can switch it to **Only me**.

People only see, in the Studio and in Conversations, the agents they have access to.

## Edit {#editar}

**Edit** opens the form with the current configuration, except the type, which can't be changed. It requires edit permission on the Studio and, on the agent, the **Can edit** level or higher.

## Delete {#eliminar}

:::danger Permanent deletion
A deleted agent can't be recovered. Its own documents and its image are deleted too.
:::

- You can't delete an agent that already has conversations: the button appears disabled and shows how many it has.
- Nor one published in the catalog, until it's withdrawn. See [Delete a published agent](/control/estudio/publicar-agentes#eliminar-un-agente-publicado).
- If the agent has documents or specialists assigned, you have to type its name to confirm.
- With the default roles, only administrators can delete agents.

## Test an agent {#probar-un-agente}

The Studio doesn't have its own test area: agents are tested in [Conversations](/modulos/conversaciones).

- Ask the most common real questions.
- Check the sources of each answer to make sure it uses the right documents.
- Also test what it must **not** do, to see that it respects its limits.
