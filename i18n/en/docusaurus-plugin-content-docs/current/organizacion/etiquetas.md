---
id: etiquetas
title: Tags
sidebar_label: Tags
sidebar_position: 11
description: ConsulPoint tags, shared across the whole organization, to classify people, entities and skills.
---

# Tags

<PageMeta route="/settings/tags">permission on **Tags**</PageMeta>

Tags are words shared across the whole organization to classify items and find them later. You create them in **Settings → Tags**.

<Screenshot src="/img/en/configuracion/etiquetas.png" alt="Tags in Settings" caption="Settings → Tags (sample data)" />

The table shows each tag's **Name**, who created it and when (**Created**) and its **Last updated** date. **Search by name** finds tags regardless of capitalisation or accents.

## Where they are used {#dónde-se-usan}

| Item | Where you add them | Where you filter |
|---|---|---|
| People and entities in [Contacts](/modulos/contactos) | The record's **Tags** field | The **Tag** filter of each list |
| [Skills](/control/estudio/habilidades) | The skill's **Tags** field (up to 20) | The library's **Search by name or tag** search |

To see and choose tags you need the view permission on **Tags**.

[Integrated apps](/aplicaciones-integradas) with permission on Contacts only assign the tags your organization allows them. See [Contact types and tags](/aplicaciones-integradas/administrar#tipos-de-contacto-y-etiquetas).

## Create, edit and delete {#crear-editar-y-eliminar}

- **New tag**: it only asks for a **Name**, 2 to 30 characters long. If another tag already has that name, the field warns you with **A tag with that name already exists.**
- **Edit**, from the row's menu, changes the name everywhere it is assigned.
- **Delete**, from the same menu, asks for confirmation: **Delete the tag?** The tag is removed from the contacts, entities and skills that have it; those items are not deleted. It cannot be undone.

Each action requires the matching permission on **Tags**, and the row's menu only shows the allowed ones. Without an active subscription you cannot create tags. The subscription sets the maximum number of tags. See [Credits and limits](/organizacion/creditos-y-limites#límites-de-la-suscripción).
