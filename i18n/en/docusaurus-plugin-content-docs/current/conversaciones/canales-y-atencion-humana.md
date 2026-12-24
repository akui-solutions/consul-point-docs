---
id: canales-y-atencion-humana
title: Channels and human support
sidebar_label: Channels and human support
sidebar_position: 4
description: How ConsulPoint handles WhatsApp, Telegram and external app conversations, and how to take control of a conversation.
---

# Channels and human support

When an agent is connected to a channel (a WhatsApp number, a Telegram bot or an external app), conversations with contacts appear in Conversations. The agent answers on its own, and a person on the team can take control at any time.

To connect a channel, see [Integrations and channels](/modulos/integraciones).

## Who sees a channel's conversations {#quién-ve-las-conversaciones-de-un-canal}

The integration's owner and its team, set up in the integration, see them. If the team changes, who sees the conversations changes too.

In the header, the title is the contact's name, and below it you see the channel and the agent that answers. In a [Telegram group](#grupos-de-telegram), the title is the group's name.

## Taking control {#tomar-el-control}

In channel conversations, who is answering is shown above the message box:

| Status | Meaning | Button |
|---|---|---|
| **… is responding automatically** | The agent answers on its own | **Take control** |
| **Manual mode: you're responding directly to the channel** | What you write reaches the contact as is, without the agent | **Activate agent** |

The agent icon, next to the message box, does the same. Anyone taking part in the conversation can use it. While the agent is off, the header shows **Agent disabled**.

## Human support {#atención-humana}

A conversation is marked **Needs attention** when the agent detects that a person is needed: the contact asks to talk to someone, gets frustrated or the agent cannot help them. Also when the agent fails to answer.

```mermaid
flowchart LR
    A["<b>Needs attention</b><br/><i>the agent keeps answering</i>"] -->|Take this| B["<b>Handled</b><br/><i>by a person, agent off</i>"]
    B -->|Release| A
    B -->|Mark as resolved| C["<b>Resolved</b><br/><i>the agent answers again</i>"]
    C -.->|the contact writes again| A
```

| Action | What it does |
|---|---|
| **Take this** | The person takes over and the agent stops answering. Writing in a conversation that needs attention also takes it |
| **Release** | Returns the conversation to **Needs attention** so someone else can handle it. The agent stays off |
| **Mark as resolved** | Closes the support and the agent answers again |
| **Remove attention flag** | In **More options**. Removes the mark if it was not needed |

While a person is handling a conversation, the rest of the team sees **Handled by…** and cannot write in it.

### Replies from the phone {#respuestas-desde-el-móvil}

On a WhatsApp number in [Coexistence](/organizacion/canales/whatsapp#modo-del-número) mode, if someone replies from the WhatsApp Business app to a conversation that **Needs attention**, the platform treats it as handled and assigns it to the person in charge of the line:

- The list shows **Taken from the phone**.
- The conversation shows **Taken from the phone and assigned to you** or **…assigned to** someone else. The person it's assigned to keeps **Release** and **Mark as resolved**.
- For the rest of the team, the message box is locked with **This conversation is being handled from the phone**.

<Screenshot src="/img/en/conversaciones/tomada-desde-el-movil.png" alt="WhatsApp conversation handled from the phone, in ConsulPoint" caption="A conversation taken from the phone" />

### Notices to the team {#avisos-al-equipo}

- When a conversation is marked, the integration's team gets a notice.
- If nobody takes it within a while (30 minutes by default), the team gets another notice, also by email.

### Messages to the contact while waiting {#mensajes-al-contacto-mientras-espera}

While nobody is handling it, the contact gets an initial message, periodic reminders and, if the wait runs out, a notice that nobody is available. The texts and times are set up in each integration.

## Starting a conversation on WhatsApp or Telegram {#iniciar-una-conversación-por-whatsapp-o-telegram}

On the **New conversation** start screen, the **WhatsApp** or **Telegram** **Conversation channel** lets you write to a contact first:

| Channel | What you need |
|---|---|
| **WhatsApp** | **WhatsApp connection**, **Phone number**, **Contact name (optional)** and an **Approved template**, with its variables. WhatsApp only allows starting conversations with approved templates. See [WhatsApp templates](/organizacion/canales/whatsapp#iniciar-una-conversación) |
| **Telegram** | An **Existing contact** or their **Telegram chat ID**, and the **Message** |

Each option only appears with permission on the integrations and with at least one active connection for that channel (on WhatsApp, also not expired). All active connections for that channel are offered, and you can search the connection field by name. On Telegram, the contact is searched among all the contacts in your address book.

If the contact has [opted out](#baja-de-las-plantillas-de-whatsapp), the form says so, with the date and the reason, and doesn't let you send the template.

## Channel messages {#los-mensajes-del-canal}

Messages are grouped by author. Each group shows who is writing and the time. The ones sent by an [integrated app](/aplicaciones-integradas/administrar#conexión-de-whatsapp) show **Sent from** and its name.

### Delivery status {#estado-de-entrega}

Each WhatsApp template sent shows its status next to the time. Hover over it to see the date or, if it failed, the reason WhatsApp gave:

| Status | Meaning |
|---|---|
| **Sent** | WhatsApp accepted it |
| **Delivered** | It reached the contact's phone |
| **Read** | The contact opened it |
| **Not delivered** | It didn't arrive |

### Voice notes {#notas-de-voz}

Voice notes from the contact are kept and can be played in the conversation. Below the player, **Show transcript** shows the text the agent read. Conversations from before this feature only keep the text.

If a voice note can't be transcribed, the contact gets a message asking them to write it instead, marked **Automatic reply** because it didn't go through the agent. If a person is handling the conversation, nothing is sent: the voice note stays in the conversation so you can listen to it.

### Messages that aren't shown {#mensajes-que-no-se-muestran}

A sticker, a location, a shared contact, a poll or an order shows as a line with the type of message, without its content, and a reaction shows as **Reacted with 👍**. The agent doesn't answer these messages.

## Who can write {#quién-puede-escribir}

On WhatsApp, Telegram and external apps you can block a contact or a group, so their new messages reach neither the agent nor the team. In **Conversation details**, the **Channel access** section shows where they stand and offers the matching action:

| Situation | Meaning | Action |
|---|---|---|
| **Can write** | Messages come through as usual | **Block** |
| **Blocked** | New messages are discarded | **Unblock** |
| **Allowed** | In the allowed list | **Remove from allowed** or **Block** |
| **Not allowed** | The integration only accepts allowed contacts and this one isn't among them | **Allow** |

Blocking doesn't close the conversation: you can still write to them. Discarded messages aren't recovered when you unblock. The actions require permission to edit **Integrations**. You manage the full lists from the integration: see [Who can write](/modulos/integraciones#quién-puede-escribir).

## Opting out of WhatsApp templates {#baja-de-las-plantillas-de-whatsapp}

A contact who has opted out doesn't receive templates, but can write and get answers. In **Conversation details**, the **WhatsApp templates** section shows **Active** or **Opted out**, with the date and the reason:

| Reason | When |
|---|---|
| **The contact asked** or **An advisor decided** | Someone on the team used **Opt out** and chose the reason |
| **WhatsApp rejected a send** | The contact doesn't accept marketing messages and the platform opted them out on its own |

**Remove opt-out** lets you send them templates again, although WhatsApp may reject them again if the contact doesn't accept them. Both actions require permission to edit **Contacts** and are also in the channels of their [record](/modulos/contactos).

## Contacts {#contactos}

When a conversation comes in from someone who isn't linked to any contact, the platform looks for a similar one. If it finds one, the conversation shows **Is this …?**, with the detail that matches, and the buttons **Yes, that is them** or **Not now**.

In **More options**, **Assign contact** links the conversation to a contact in your directory, and **Remove assigned contact** unlinks it.

| Action | What you need |
|---|---|
| See the **Is this …?** suggestion | Permission to view and create in **Contacts** |
| **Assign contact** | Permission to create in **Contacts** |
| **Remove assigned contact** | Permission to delete in **Contacts** |

In every case, the subscription has to include Contacts. In Telegram groups, no contact is suggested or assigned.

## Telegram groups {#grupos-de-telegram}

A connected Telegram bot can also be added to a group. Each group is a single conversation in the platform:

- In the list, on Home and in the header it shows with the group's name and the **Group** badge. If the group has no name, it shows **Telegram group**.
- The agent answers the group messages the bot receives. By default, Telegram only delivers the messages that mention the bot or reply to it; for it to receive all of them, turn off the bot's privacy mode in @BotFather or make it an administrator of the group.
- A group isn't linked to a contact, because several people write in it. In **Conversation details**, the **Group name** appears under **Conversation information**. If the group was linked to a contact before, it shows as **Assigned contact** and you can remove it with **Remove assigned contact**.
- The agent doesn't keep [memory](/control/estudio/memoria) of a group.

## Contact memory {#memoria-del-contacto}

If the agent has [memory](/control/estudio/memoria), it remembers what matters about each WhatsApp, Telegram or external app contact: their name, language, previous requests and what's pending. It uses it every time the contact writes to it.

Administrators can check it from the conversation: in **More options**, **Agent memory**, in **Conversation details**, **See what it remembers**, or by clicking an answer's memory mark, which names the contact. Also from their record in Contacts, on the [Activity](/modulos/contactos#actividad) tab. The **What it remembers about this contact** window shows the text and the date of the last update.

If the agent couldn't save something, the answer's mark (**Memory full** or **Memory not updated**) explains why when you hover over it, and the memory window repeats it.

**Delete memory** makes the agent forget everything it saved about the contact and start from scratch in their next conversation. It can't be undone. A contact's memory can't be edited.

The agent only uses and updates memory when answering the contact, not with the team's messages.
