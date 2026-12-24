---
id: compartir-y-permisos
title: Sharing and permissions
sidebar_label: Sharing and permissions
sidebar_position: 5
description: How to share ConsulPoint Knowledge Hub folders with people, workspaces and agents, and what each access level allows.
---

# Sharing and permissions

Folders are shared with people, with [workspaces](/modulos/espacios-de-trabajo) and with agents. You share folders, not individual files: to give access to a file, share the folder that contains it.

## Share a folder {#compartir-una-carpeta}

1. In the folder's menu, click **Share**.
2. In **Add people, workspaces or agents**, search for and choose the recipients. They appear grouped under **People**, **Workspaces** and **Agents**, and are collected under **To add**.
3. Choose each recipient's access level.
4. Click **Save changes**. Nothing is applied until then.

<Screenshot src="/img/en/centro-de-conocimiento/compartir.png" alt="Share window for a folder in the ConsulPoint Knowledge Hub" caption="Share a folder" maxWidth={640} />

A folder can be shared with up to 10 people and 5 agents. To share with a workspace you must be a member of that workspace.

## Access levels {#niveles-de-acceso}

| Level | What it allows |
|---|---|
| **Can view** | Open and download the content |
| **Can edit** | Also upload files and media resources, create subfolders, edit the folder, rename files, move them, prepare them for agents and run **Extract data** on the whole folder |
| **Can manage** | Also share, delete, manage apps and extract or delete the data of a specific file |

Agents can only have two levels:

| Agent level | What it allows |
|---|---|
| **Can view** | Use the folder's documents in its answers |
| **Can edit** | Also save in it the documents it generates. See [Generate documents](/control/estudio/agentes#generar-documentos) |

The folder access level adds to the person's role: to edit, they also need a role with edit permission on Knowledge Hub, and to delete, one with delete permission. See [Roles](/organizacion/roles).

Two cases give more access than the level:

- **What each person uploads.** Whoever uploads a file or adds a media resource can rename it, delete it, prepare it and extract its data, even if they only have **Can edit** on the folder.
- **The folder owner.** Has **Can manage** on everything others upload to it, including in its subfolders.

## Inheritance {#herencia}

Sharing a folder gives access to everything it contains, including its subfolders and anything added later. In a subfolder's **Share** window, that access appears as **Inherited**, with the folder it comes from (**From the "…" folder**), and it can only be changed from that folder.

## Remove access {#quitar-el-acceso}

In the **Share** window, click **Remove access** next to the recipient and then **Save changes**. Until you save, **Undo** reverts it.

When you remove an agent's access, it stops searching that folder.

## Where shared content appears {#dónde-se-ve-lo-compartido}

- Whoever receives a folder finds it in **Shared with me**.
- Members of a workspace find the folders shared with the workspace when working inside it.
- In **My documents**, the **Shared with** column and **View details** (**Who has access**) show who each folder is shared with.

A link to a folder that someone else has shared opens in **Shared with me**. If the folder has been deleted or you no longer have access, the platform shows **This folder couldn't be opened**, with a button to go back to the start of the workspace.
