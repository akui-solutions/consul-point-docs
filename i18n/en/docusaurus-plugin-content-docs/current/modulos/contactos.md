---
id: contactos
title: Contacts
sidebar_label: Contacts
sidebar_position: 4
description: The ConsulPoint Contacts module. People and entities your organization deals with, their record, their conversation activity and how to classify them.
---

# Contacts

<PageMeta route="/contacts">the relevant one on **Contacts**</PageMeta>

**Contacts** brings together the people and entities (companies or organizations) your organization deals with: customers, suppliers, partners… Each contact has a record with their details, their messaging channels and the conversations they have had.

<Screenshot src="/img/en/contactos/contactos.png" alt="List of people in ConsulPoint Contacts" caption="Contacts → People" />

## People and entities {#personas-y-entidades}

The module has two tabs:

| Tab | Content | Filters |
|---|---|---|
| **People** | Name, email, phone, entity, contact types, tags and owner. People who are also platform users carry the **User** badge | Search by name, email or phone; **Contact type**, **Entity**, **Owner**, **Card type** (**Users** or **Contacts**) and **Tag** |
| **Entities** | Legal name, tax ID, number of members, contact types, tags and owner | Search by legal name, trade name or tax ID; **Contact type**, **Owner** and **Tag** |

If some filters don't fit in the bar, **More filters** shows the rest. If a filter finds nothing, the table offers to clear them.

In each table, **Columns** chooses which columns are shown and **Density** switches between **Comfortable** and **Compact**. Your choice is saved in the browser, for each table. On a phone, the columns adjust to the screen size on their own.

Contact types and tags are managed in Settings. See [Contact types](/organizacion/tipos-de-contacto) and [Tags](/organizacion/etiquetas).

## Creating a contact {#crear-un-contacto}

**Create** offers three options. It only appears with permission to create in **Contacts**.

- **New contact**: a person. A first name or last name is enough; you can also add an ID document, entities, contact details (email, phone, WhatsApp, Telegram…), addresses, contact types, tags, owner and notes.
- **Contact from a user**: creates the record from a platform user.
- **New entity**: a company or organization, to which people are then linked.

When you create a contact, if it looks like an existing one, the platform warns you with **This may already exist**.

## The record {#la-ficha}

When you open a contact you see three tabs: **Details**, **Activity** and **History**. The header shows their name, **Edit contact** and, in the more actions menu, **Delete**. Deleting a contact also deletes what agents remember about that person.

### Details {#datos}

The details are arranged in cards, in two columns:

| Column | Cards |
|---|---|
| Left | **General information** (ID document, contact types, tags and owner), **Messaging channels** (each channel with its number of conversations and its latest activity), the **Entities** they belong to, with their role, and **Teams**, if the contact is a platform user |
| Right | **Contact details**, **Addresses** and **Notes** |

Each card is edited separately. An empty card says so in one line and offers to add what is missing (**Add detail**, **Add address**, **Add note**). Fields without a value say what is missing, such as **Not set** or **Unassigned**. In **Entities**, **Add entity** links another one, and each one's menu offers **Edit relationship** and **Unlink**: neither the contact nor the entity is deleted. Editing requires edit permission on **Contacts**.

<Screenshot src="/img/en/contactos/ficha.png" alt="A contact's record" caption="A contact's record → Details" />

### Activity {#actividad}

- **Conversations**: the contact's conversations on every channel, 10 at a time (**Load more**). Each one shows its channel's icon and the connection's name (or **Internal** and **External app**), with **· Group** if it is a Telegram group, the agent that handled it, the date and the status (**Pending**, **In progress** or **Resolved**).
- **Agent memory**, for administrators only: the agents with [memory](/control/estudio/memoria) that handled the contact, by channel. Each one shows **Has data** or **No data**, the date of the last update and, if the agent was deactivated or withdrawn, **Deactivated**. Open one to see what that agent remembers about the contact; **Delete memory** deletes it after you confirm. What an agent remembers is deleted on its own after a long time without messages with it.

<Screenshot src="/img/en/contactos/ficha-actividad.png" alt="Activity tab of a contact's record" caption="A contact's record → Activity" />

### History {#historial}

The changes [integrated apps](/aplicaciones-integradas) made to the contact, newest first: **Created from "…"** or **Updated from "…"**, who did it (**By …**), when and what changed (name, contact details, **Contact types added** or **removed**, **Tags added** or **removed**). Edits made by hand in the record are not listed here.

<Screenshot src="/img/en/contactos/ficha-historial.png" alt="History tab of a contact's record" caption="A contact's record → History" />

Apps only fill in details that were empty, and only assign the contact types and tags your organization allows them. See [Contact types and tags](/aplicaciones-integradas/administrar#tipos-de-contacto-y-etiquetas).

### An entity's record {#la-ficha-de-una-entidad}

It has two tabs:

- **Details**: **General information** on the left, and its contact details, addresses and notes on the right.
- **Members**: a table of the linked contacts and their role, with a search box. Each name opens their record. With edit permission, **Link contact** adds one, and each row's menu offers **Edit role** and **Unlink**: neither the contact nor the entity is deleted.

<Screenshot src="/img/en/contactos/entidad-miembros.png" alt="Members tab of an entity's record" caption="An entity's record → Members" />

When you delete an entity, its people remain.

## Contacts and conversations {#contactos-y-conversaciones}

When a conversation arrives through WhatsApp, Telegram or an external app, the platform tries to recognize the contact. If it finds a similar one, the conversation shows **Is this …?** with **Yes, that is them** or **Not now**. You can also link it with **Assign contact**, in **More options** in the conversation header. Telegram groups are not linked to any contact. See [Channels and human support](/conversaciones/canales-y-atencion-humana#contactos).

## Limits {#límites}

The subscription sets the maximum number of people and entities. See [Credits and limits](/organizacion/creditos-y-limites#límites-de-la-suscripción).
