---
id: permisos
title: Permissions matrix
sidebar_label: Permissions matrix
sidebar_position: 2
description: The modules each role controls in ConsulPoint, with their name on the roles screen, and the sections that require being an administrator.
---

# Permissions matrix

What each permission of a [role](/organizacion/roles) controls, and which sections also require being an administrator.

## Modules {#módulos}

On a role's permissions screen, each module has four permissions: **View**, **Create**, **Edit** and **Delete**. Without **View**, the module does not appear in the menu.

| Name on the roles screen | Corresponds to |
|---|---|
| **Home** | [Home](/modulos/inicio) |
| **Conversations** | [Conversations](/modulos/conversaciones) |
| **Resources** | [Articles & updates](/modulos/articulos-y-novedades) |
| **Knowledge Hub** | [Knowledge Hub](/modulos/centro-de-conocimiento) |
| **Smart Inbox** | [Smart Inbox](/modulos/bandeja-inteligente) and its [Email rules](/bandeja-inteligente/reglas-de-correo) |
| **Studio** | [Studio](/modulos/estudio): agents, specialists and micro-agents, and the **Agents** tab of the Integrations catalog |
| **Schema library** | The Studio's [Schema library](/control/estudio/esquemas-de-datos) |
| **Skills** | The Studio's [Skills](/control/estudio/habilidades) and their tab in the Integrations catalog |
| **Contacts** | [Contacts](/modulos/contactos) and [Contact types](/organizacion/tipos-de-contacto) |
| **Tags** | [Tags](/organizacion/etiquetas) |
| **Workspaces** | [Workspaces](/modulos/espacios-de-trabajo) |
| **Apps** | [Manage an app](/aplicaciones-integradas/administrar) |
| **Pinned items** | The apps pinned to the side menu. See [Sidebar](/organizacion/barra-lateral) |
| **Shortcuts** | The shortcuts on [Home](/modulos/inicio) |
| **Integrations** | The channels in [Integrations and channels](/modulos/integraciones) |
| **Connectors** | The [connectors](/organizacion/conectores): external tools for agents |
| **Webhooks** | [Webhooks](/control/webhooks) |
| **API keys** | [API keys](/organizacion/claves-de-api) |
| **Users** | [Users](/organizacion/usuarios) |
| **Teams** | [Teams](/organizacion/equipos) |
| **Organization** | [Organization](/organizacion/datos-de-la-organizacion) |
| **Audit & reports** | [Audit & reports](/control/auditoria-y-reportes) |

In **Studio**, some actions also require an [access](/control/estudio/agentes#acceso) level on the agent itself: editing it, turning a catalog agent on or off, and deleting a published agent from the catalog.

## Administrator-only sections {#secciones-solo-para-administradores}

Only the **Administrator** role sees these Settings sections, even if another role has permissions on the module:

| Section | Also requires |
|---|---|
| [Users](/organizacion/usuarios) | Permission to view **Users** |
| [Roles](/organizacion/roles) | — |
| [Teams](/organizacion/equipos) | Permission to view **Teams** |
| [Subscription](/organizacion/suscripcion) | — |
| [AI providers](/organizacion/proveedores-de-ia) | — |

[Connectors](/modulos/integraciones) is visible to any role with permission to view **Integrations** or **Connectors**. Adding, editing or deleting an integration also requires **Create**, **Edit** or **Delete** on **Integrations**.

The **Administrator** role has all permissions and cannot be edited.

:::note Effective availability
A permission only takes effect if the module is included in the organization's subscription. A person with permissions on a module the subscription does not include will not see it in the menu.
:::

## When a permission is missing {#cuando-falta-un-permiso}

Buttons and menu options the role has no permission for do not appear. If an action still reaches the platform without permission, for example from a saved link, the **Access denied** notice opens, with the error code and a link to contact support. **Return** closes it.

Some rejections have their own notice instead of this one:

| Reason | Notice |
|---|---|
| The organization has no active subscription | **An active subscription is required**. See [Credits and limits](/organizacion/creditos-y-limites#sin-suscripción-activa) |
| The subscription's maximum was reached | **You've reached your subscription's limit**. See [Credits and limits](/organizacion/creditos-y-limites#límites-de-la-suscripción) |
| The module is not included in the subscription | **This module is not available** |
