---
id: problemas-frecuentes
title: Common issues in Conversations
sidebar_label: Common issues
sidebar_position: 5
description: Solutions to the most common issues in ConsulPoint Conversations.
---

# Common issues

## The agent {#el-agente}

| Symptom | Cause and solution |
|---|---|
| It answers generically, without using the documents | Check **View sources**. If there are no sources, see [Common issues in Studio](/control/estudio/problemas-frecuentes#el-agente-responde-de-forma-genérica-sin-usar-los-documentos) |
| An agent does not appear when starting the conversation | You do not have access to it. An administrator grants it, in the agent's **Access** tab |
| **Read-only conversation** or **Unavailable** next to the agent | It's a catalog agent its publisher withdrew, or that your organization uninstalled or deactivated. The conversation can only be read; **New conversation** opens another one with an available agent. See [If the agent is no longer available](/conversaciones/conversar-con-un-agente#si-el-agente-ya-no-está-disponible) |
| **Agents could not be loaded** or **The other channels could not be loaded.** | Loading failed on the start screen. Click the retry button |
| You cannot switch agents | **Change agent** is only available before the first message. After that, open a new conversation |
| A message is marked **Not sent** | It couldn't be sent. **Retry** sends it again. If **Retry** doesn't appear, the agent is no longer available: open a new conversation with another agent |
| **Web search**, **Attach files** or **Dictate** does not appear | The agent does not have that built-in function. It is turned on in Studio, in the agent's **Capabilities** tab |
| **The response was interrupted** | Send the message again. If the model failed, the answer shows why: see [Model errors](#errores-del-modelo) |
| **Context window is almost full** | Open a new conversation |
| Agents stop answering | The organization has run out of credits. Check the usage |
| An image in the answer shows **External image from…** | It comes from another website and doesn't load on its own. Click **Show** |
| **Delete fragment** doesn't appear in the sources | You need edit permission on the Knowledge Hub or Studio, depending on where the document comes from |
| The sources show **This agent doesn't show the content of its documents** | It's a catalog agent: you can see which documents it consulted, but not their content |
| **Agent memory** doesn't appear | The agent has no memory, or the conversation is shared with other people. See [What the agent remembers](/conversaciones/conversar-con-un-agente#lo-que-recuerda-el-agente) |
| **Memory full** on an answer | What the agent remembers reached its limit. In **Agent memory**, **Edit** and delete what's no longer useful |
| **Memory not updated** on an answer | The agent couldn't save something. Ask again later |
| **Agent memory isn't available right now** | Try again later |
| **This agent has memory turned off, so it can't be edited** | Whoever manages the agent turned it off. You can still see and delete what it remembers |

## Model errors {#errores-del-modelo}

When the agent's model can't answer, the response says why:

| Message | What to do |
|---|---|
| **The provider received too many requests.** | Try again in a few minutes |
| **The model took too long to respond.** or **Couldn't reach the model.** | Try again |
| **The model's provider is unavailable right now.** | Try again later |
| **The conversation is too long for this model.** | Open a new conversation or reduce the content |
| **This model doesn't support the tools the agent uses.** or **The model doesn't support one of the options configured in the agent.** | Whoever manages the agent must change its model or its capabilities in [Studio](/control/estudio/agentes) |
| **The model couldn't authenticate with its provider.** or **The configured model is not available.** | Contact support |

If the agent uses [your organization's own model](/organizacion/proveedores-de-ia), the message refers to that model: a rejected API key, a model ID the provider doesn't recognize or a server that doesn't respond. Administrators also see **Review model**, which takes them to **AI providers**.

## Files {#archivos}

| Symptom | Cause and solution |
|---|---|
| A file **can't be attached in this conversation** | Its type is not supported in that channel |
| **Is larger than allowed** | In internal conversations, up to 10 MB per file |
| It won't let you attach more | Up to 5 files per message |
| **This model doesn't support the type of content sent, such as images or files.** | The agent's model cannot read that file type. Convert it to PDF or text, or use an agent with another model |

## Conversations {#conversaciones}

| Symptom | Cause and solution |
|---|---|
| **The conversations couldn't be loaded.** | Loading failed. Click **Retry** |
| **No conversation matches your search.** | The search or the agent filter finds nothing. **Clear filters** shows the full list |
| The tabs by channel don't appear | The organization's subscription doesn't include integrations |
| The **New conversation** button is disabled | The organization has no active subscription, or your role does not allow creating conversations |
| **Share conversation** does not appear | The conversation has no messages yet, or your role does not allow editing it |
| You cannot find a person when sharing | They do not have access to the conversation's agent |
| A conversation disappeared from the list | It was deleted, or it is no longer shared with you |
| Inside a workspace you cannot see other conversations | You only see that workspace's conversations |

## Channels {#canales}

| Symptom | Cause and solution |
|---|---|
| You cannot see the conversations of a WhatsApp or Telegram | You are not part of that integration's team |
| **Connect … to see its conversations here.** | There is no integration for that channel. **Go to Connectors** takes you to create it. See [Integrations and channels](/modulos/integraciones) |
| **WhatsApp** or **Telegram** doesn't appear in **New conversation** | There is no active connection for that channel (or the WhatsApp one expired), or your role has no permission on the integrations |
| A WhatsApp template is disabled with **Can't be sent from here** | It uses a format the platform doesn't send; the reason appears next to the notice. See [Starting a conversation on WhatsApp or Telegram](/conversaciones/canales-y-atencion-humana#iniciar-una-conversación-por-whatsapp-o-telegram) |
| **This connection has no approved templates.** | Create and approve a template in Meta Business Manager |
| **This connection has no agent assigned.** or **…has no user or team…** | Complete the integration in [Integrations and channels](/modulos/integraciones) |
| **Assign contact** or **Remove assigned contact** doesn't appear | You need permission to create or delete in **Contacts**, and the subscription has to include it. In Telegram groups no contact is assigned |
| The agent doesn't answer in a Telegram group | By default, Telegram only delivers to the bot the messages that mention it or reply to it. See [Telegram groups](/conversaciones/canales-y-atencion-humana#grupos-de-telegram) |
| You cannot write in a conversation | Someone else is handling it, from the platform or from the phone |
| A contact's messages don't arrive | The contact may be blocked, or the integration only accepts allowed contacts. See [Who can write](/modulos/integraciones#quién-puede-escribir) |
| A template shows **Not delivered** | Hover over it to see the reason WhatsApp gave. If the contact doesn't accept promotional messages, they are [opted out](/conversaciones/canales-y-atencion-humana#baja-de-las-plantillas-de-whatsapp) |
| **Automatic reply** in a conversation | A voice note couldn't be transcribed and the contact was asked to write instead. See [Voice notes](/conversaciones/canales-y-atencion-humana#notas-de-voz) |
| The agent does not answer on a channel | Someone took control or the conversation is being handled. **Activate agent** or **Mark as resolved** |
