---
id: whatsapp
title: WhatsApp
sidebar_label: WhatsApp
sidebar_position: 1
description: How to connect a WhatsApp Business number to ConsulPoint, with Meta's guided connection or manually, and start conversations with templates.
---

# WhatsApp

<PageMeta route="/settings/connectors/whatsapp/new">the one to create **Integrations**</PageMeta>

Connecting a WhatsApp Business number lets an agent reply to the messages that reach that number and lets the team handle them from [Conversations](/modulos/conversaciones). You start in **Settings → Connectors**, with **Add integration → WhatsApp**.

<Screenshot src="/img/en/canales/whatsapp-conectar.png" alt="Connect a WhatsApp number screen" caption="Connect a WhatsApp number" />

The screen asks for two things: **how to connect the number** and, in **Who will handle this number?**, the **Person in charge** (who supervises the number) and the **AI agent** (which replies to the messages). Both are required.

## Guided connection (recommended) {#conexión-asistida-recomendada}

You sign in with Facebook and follow Meta's steps; ConsulPoint sets up the connection.

1. Choose **Guided connection**, the person in charge and the agent.
2. Click **Connect with WhatsApp**. A Meta window opens.
3. In the Meta window, choose the business and the number (or register a new one) and finish the steps.
4. When you return, the platform shows **Number connected** and the number's card appears in **Connectors** as **Connected**.

If the number already had a **two-step verification PIN** (for example, from a previous provider), you're asked for it at the end: enter the **6-digit PIN** and click **Register number**. Until then, the number doesn't send or receive messages. If you don't remember the PIN, you can change or turn it off in WhatsApp Manager and try again; in the meantime, the integration details offer **Enter PIN**.

### Number mode {#modo-del-número}

It's determined by how you finish the connection in the Meta window, and you can see it in the integration details:

| Mode | What it means |
|---|---|
| **Coexistence (WhatsApp Business app)** | The number is still used from the WhatsApp Business app as well. If someone replies from the app, the AI turns off in that conversation |
| **Cloud API** | The number only works in ConsulPoint |

In coexistence, WhatsApp can share the **conversation history** when connecting. The details show its status (**Requested**, **Importing…**, **Imported**, **Not shared** or **Error**); the history is only sent once, and to retry you have to connect the number again.

### If something goes wrong {#si-algo-falla}

| Message | What to do |
|---|---|
| The Meta window was closed before finishing | Click **Connect with WhatsApp** again |
| The account was shared without a phone number | Repeat, choosing or registering a number |
| This number is already connected | The number is in another account or connected manually; if it's your own manual connection, delete it first |
| The chosen person in charge or agent isn't valid | Choose others: the person must have permission to use the agent |
| Your subscription reached the integrations limit | Upgrade the subscription. See [Credits and limits](/organizacion/creditos-y-limites) |
| Meta only allows connecting from a secure page | Connect from the published platform, not from a local copy |

### When the connection expires {#cuando-la-conexión-caduca}

The guided connection's authorization expires after 60 days. Seven days before, administrators receive the **Connection about to expire** notice, which opens the line that has to be renewed, and the card changes to **Expires soon** with the date. Once it has expired the card shows **Expired**: the line doesn't send or receive messages.

To renew it:

1. Click **Reconnect** on the line's card or in its details. You need permission to edit **Integrations**; without it, the line tells you to ask an administrator.
2. Click **Continue with Meta** and, in the Meta window, choose the number the platform shows.
3. When it's done you see **Line reconnected**. The name, the agent and the conversations are kept.

| Notice | What to do |
|---|---|
| **You chose another number and the line hasn't changed** | Repeat it, choosing the number shown |
| **Another number was connected and this line hasn't been renewed** | Repeat it with the number shown. The other number stays connected as a separate integration |
| **Assign an agent and a person in charge before reconnecting the line.** or **The person in charge or the agent is no longer valid** | Assign them in **Manage team** and reconnect again |
| **It isn't receiving messages yet.** | Wait a few minutes and try again without closing the window |
| **The PIN is still needed to send and receive messages.** | Register the number with its PIN |

An expired line doesn't send or receive messages, and can't be chosen to start conversations, until it's reconnected. Numbers connected manually don't expire.

## Manual connection {#conexión-manual}

For those who already have their own app and business account in Meta.

1. Choose **Manual connection** and fill in:

   | Field | Content |
   |---|---|
   | **Name (optional)** | If left empty, the number is used |
   | **Description (optional)** | Up to 500 characters |
   | **WhatsApp number** | Required, with its country code |
   | **Your WhatsApp Business account ID** | Required, 10 to 20 digits |
   | **Your number ID** | Required, 10 to 20 digits |
   | **Access key** | Required. Use a permanent key: the temporary one Meta shows expires shortly |

   You can find the three Meta values at developers.facebook.com: open the app and go to **WhatsApp → API Setup**.

2. Choose the person in charge and the agent, and click **Connect number**.
3. The platform shows two values: **Callback URL** and **Verify token**. **Copy them right then**: they aren't shown again.
4. At developers.facebook.com, in the app, go to **WhatsApp → Configuration**:
   - in **Webhook**, paste the URL and the token and save;
   - in the same section, subscribe to the **messages** field.
5. Click **Finish**. Once Meta starts sending the messages, the agent will reply to them.

## Start a conversation {#iniciar-una-conversación}

WhatsApp only lets a business write first with a **template approved** by Meta. Templates are created and approved in Meta Business Manager; ConsulPoint shows the approved ones for each number.

In [Conversations](/modulos/conversaciones), choose **WhatsApp** and **New WhatsApp conversation**:

1. Choose the **WhatsApp connection** and enter the **Phone number** (and, if the contact doesn't exist, their name).
2. Choose the **Approved template** and fill in what it asks for: see [What a template can include](#qué-puede-llevar-una-plantilla). The **Message preview** shows how it will arrive.
3. Click **Start conversation**.

If the connection has no approved templates, you have to create and approve one in Meta Business Manager. See [Channels and human support](/conversaciones/canales-y-atencion-humana#iniciar-una-conversación-por-whatsapp-o-telegram).

### What a template can include {#qué-puede-llevar-una-plantilla}

| Part | What you fill in when sending it |
|---|---|
| **Header image** | A JPG or PNG file, up to 5 MB |
| **Header video** | An MP4 or 3GP file, up to 16 MB |
| **Header document** | A PDF, up to 16 MB. The contact sees the file name |
| Header and text variables | The value of each one |
| Button with a variable link | **End of the "…" link**: the last part of the address the button opens |

Templates with a GIF or a location in the header, with variables that have a name instead of a number, or with buttons to copy a code, for a verification code, for a catalog or for several products can't be sent from the platform. They are disabled and show the reason.

### If it can't be sent {#si-no-se-puede-enviar}

| Notice | What to do |
|---|---|
| **This contact has opted out and can't receive templates.** | See [Opting out of templates](/conversaciones/canales-y-atencion-humana#baja-de-las-plantillas-de-whatsapp) |
| **The WhatsApp connection has expired.** | [Reconnect the line](#cuando-la-conexión-caduca) |
| **The WhatsApp connection is turned off.** | Turn it on in **Connectors** |
| **This connection has no agent assigned or no one to handle its conversations.** | Complete it in **Manage team** |
| **This template is no longer approved in this language.** | Choose another one |
| **We don't know if the message was sent** | WhatsApp didn't respond. Check with the contact whether it arrived before sending it again, so it isn't repeated |
