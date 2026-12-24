---
id: integraciones
title: Integrations and channels
sidebar_label: Integrations and channels
sidebar_position: 5
description: "Channels you connect to ConsulPoint (WhatsApp, Telegram, email, external apps, Google Calendar): statuses, actions and wait timing."
---

# Integrations and channels

<PageMeta route="/settings/connectors">permission to view **Integrations** or **Connectors**</PageMeta>

An **integration** connects a channel to ConsulPoint: a WhatsApp number, a Telegram bot, an email account, an external app or Google Calendar. Conversations from the channels arrive in [Conversations](/modulos/conversaciones), and email arrives in the [Smart Inbox](/modulos/bandeja-inteligente).

<Screenshot src="/img/en/configuracion/conectores-e-integraciones.png" alt="Connectors & integrations screen in ConsulPoint Settings" caption="Settings → Connectors" />

## The screen {#la-pantalla}

In **Settings → Connectors**, the **Connectors & integrations** screen shows a card for each integration, labeled **Integration**, and for each [connector](/organizacion/conectores), labeled **Connector**. You can search and filter by **Connection status** and by **Service type**.

| Status | Meaning |
|---|---|
| **Connected** | The channel is working |
| **Not connected** | The connection isn't complete yet, for example the email account hasn't been authorized |
| **Expires soon** | WhatsApp only: the authorization expires in the next few days. **Reconnect** before that date |
| **Expired** | WhatsApp only: the authorization expired and the line doesn't send or receive messages until you click **Reconnect**. See [When the connection expires](/organizacion/canales/whatsapp#cuando-la-conexión-caduca) |

## Channels {#canales}

You add them with **Add integration**:

| Channel | What it's for | Where it arrives | How to connect it |
|---|---|---|---|
| **WhatsApp** | Handling a WhatsApp Business number with an agent and with people from the team | Conversations | [WhatsApp](/organizacion/canales/whatsapp) |
| **Telegram** | Handling a Telegram bot | Conversations | [Telegram](/organizacion/canales/telegram) |
| **Email** | Gmail and Microsoft Outlook (with account authorization) or any IMAP email | Smart Inbox | [Connect an email account](/bandeja-inteligente/conectar-una-cuenta) |
| **External app** | Letting your own system send and receive messages through an API | Conversations | [External app](/organizacion/canales/aplicacion-externa) |
| **Google Calendar** | Letting agents check availability and book appointments | — | [Google Calendar](/organizacion/canales/google-calendar) |

## Actions {#acciones}

Each card has its own actions depending on the channel. Only the ones your role allows appear: **Create**, **Edit** or **Delete** on **Integrations**.

| Action | Channels | What it does |
|---|---|---|
| **Edit** | All | Changes the name, the description and the channel details |
| **Manage team** | WhatsApp, Telegram, external app | Assigns the owner, the agent and the [team](/organizacion/equipos) that handle the conversations |
| **Who can write** | WhatsApp, Telegram, external app | Blocks or allows contacts. See [Who can write](#quién-puede-escribir) |
| **Reconnect** | WhatsApp with guided connection | Renews a line that has expired or is about to. See [When the connection expires](/organizacion/canales/whatsapp#cuando-la-conexión-caduca) |
| **Connect account** / **Reconnect account** | Email | Authorizes (or re-authorizes) the account |
| **Regenerate API key** / **Regenerate signing secret** | External app | Creates new credentials; the previous ones stop working |
| **Connect Google Calendar** / **Disconnect** | Google Calendar | After disconnecting, agents can no longer check availability or book appointments |
| **Delete** | All | Deletes the integration. It can't be undone |

## Details of each integration {#datos-de-cada-integración}

The details requested depend on the channel:

| Channel | Details | Owner and agent |
|---|---|---|
| **WhatsApp** | Through Meta (guided) or manual. Manual: **WhatsApp number**, **Your WhatsApp Business account ID**, **Your number ID** and **Access key**. Name and description, optional | In **Who will handle this number?**: **Person in charge** and **AI agent**. Optional, but without an agent the channel doesn't reply |
| **Telegram** | **Integration name**, **Description** (optional) and **Bot token** | **Owner** and **AI agent**, required |
| **Gmail and Microsoft** | **Integration name**, **Description** (optional) and **Visibility**: **Private** or **Global**. The account is authorized with the provider | Not assigned |
| **IMAP** | **Integration name**, **Description** (optional), **Email provider**, **Email address**, **Password**, **IMAP server**, **Port** and **Secure connection** | Not assigned |
| **External app** | **Integration name**, **Description** (optional), **Time without activity before starting a new conversation (minutes)** (30 by default) and **Require partner signature**. Optionally, in **Connection**: **Reply delivery URL** and **Delivery API key** | In the **Team** step: **Owner**, **AI agent** and team or people. Optional |

The name can be up to 50 characters long and the description, if filled in, between 10 and 255.

To change the owner, the agent or the team later, use **Manage team** on the integration's card.

## Who can write {#quién-puede-escribir}

On WhatsApp, Telegram and external apps, **Who can write** decides whose messages are accepted. Open it from the card's menu, or from the integration's details with **View contacts**.

<Screenshot src="/img/en/canales/quien-puede-escribir.png" alt="Who can write window of a WhatsApp integration in ConsulPoint" caption="Who can write to a WhatsApp line" maxWidth={600} />

- **Blocked**: their new messages are always discarded.
- **Allowed**: it only matters if you turn on **Only allowed contacts**. With that option, messages from anyone else are discarded. You need at least one allowed contact to turn it on.

A contact is in one list or the other, not in both. To add one, use **Block contact** or **Allow contact**, and choose an **Existing contact** or a **New identifier**, even if they have never written:

| Channel | Identifier |
|---|---|
| WhatsApp | The number, with its country |
| Telegram | The numeric chat ID, negative for groups. An @username won't work |
| External app | The same user ID the application sends, unchanged |

Each contact's menu lets you move them to the other list or remove them. In a Telegram group, besides the group, the platform checks who is writing: messages from a blocked person are also discarded inside the group.

:::warning Discarded messages are lost
They don't reach the platform and aren't recovered when you unblock. The person gets no notice. Blocking doesn't stop the team from writing to them.
:::

## Wait timing {#tiempos-de-espera}

In WhatsApp, Telegram and external apps, **Edit** includes **Wait timing**, which applies when a conversation is waiting for a person from the team (see [Channels and human support](/conversaciones/canales-y-atencion-humana#mensajes-al-contacto-mientras-espera)):

| Field | Meaning |
|---|---|
| **Reminder (minutes)** | How often the contact is reminded they're still waiting. By default, every 10 minutes (from 1 to 1,440) |
| **Max wait (minutes)** | How long the contact can wait (from 1 to 10,080). Empty means automatic: 30 minutes in WhatsApp and Telegram; in external apps, it depends on the channel |

## Human support {#atención-humana}

Channel conversations appear in Conversations. There, a person can **Take control** of a conversation or handle the ones showing **Needs attention**, and the agent stops replying in the meantime. See [Channels and human support](/conversaciones/canales-y-atencion-humana).
