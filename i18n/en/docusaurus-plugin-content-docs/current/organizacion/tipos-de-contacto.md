---
id: tipos-de-contacto
title: Contact types
sidebar_label: Contact types
sidebar_position: 10
description: The types that classify people and entities in ConsulPoint Contacts. Built-in types and your own.
---

# Contact types

<PageMeta route="/settings/contacts/types">permission on **Contacts**</PageMeta>

Types classify the people and entities in [Contacts](/modulos/contactos): **Client**, **Supplier**, **Partner**… A contact can have several types, and you can filter by them in Contacts. You manage them in **Settings → Contact types**.

<Screenshot src="/img/en/configuracion/tipos-de-contacto.png" alt="Contact types in Settings" caption="Settings → Contact types" />

## Built-in and custom {#predefinidos-y-propios}

| Origin | Types |
|---|---|
| **Built-in** | **Client**, **Lead**, **Supplier**, **Partner** and **Collaborator**. They are always available and cannot be edited or deleted: they show a padlock instead of the menu. Their name is shown in the platform's language |
| **Custom** | The ones your organization creates. They keep the name you gave them, in any language |

## Create a type {#crear-un-tipo}

Click **New type** and fill in:

| Field | Content |
|---|---|
| **Name** | Required, up to 100 characters, and not the same as another type's |
| **Color** | One from the palette or a **Custom color**. It identifies the type in lists and records |
| **Position in the list** | Under **More options**: **Before "…"** another type or **At the end**. This is how it appears in selectors and in the table |

The **Preview** shows how the type will look. **Create type** saves it. Your own types are edited from their row's menu, with the same fields.

The table shows each type's **Name**, **Preview** and **Origin**.

## Delete a type {#eliminar-un-tipo}

**Delete**, from the row's menu, asks for confirmation. You can use it even if the type is in use: the contacts and entities that had it lose it and keep their other types. If you later create a type with the same name, it is restored.

## Permissions {#permisos}

Creating, editing and deleting types depends on the role's permissions on **Contacts**, and each button only appears with the matching permission.

[Integrated apps](/aplicaciones-integradas) with permission on Contacts only assign the types your organization allows them. See [Contact types and tags](/aplicaciones-integradas/administrar#tipos-de-contacto-y-etiquetas).
