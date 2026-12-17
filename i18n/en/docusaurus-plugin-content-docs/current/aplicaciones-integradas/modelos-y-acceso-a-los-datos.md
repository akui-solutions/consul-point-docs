---
id: modelos-y-acceso-a-los-datos
title: Models and data access
sidebar_label: Models and data access
sidebar_position: 8
description: Data models of an integrated app in ConsulPoint - fields, validation, which records each user or role sees and what agents can look up and save.
---

# Models and data access

<PageMeta route="/settings/applications">read on **Apps**; assigning access requires update</PageMeta>

An integrated app stores its records in **data models**: for example, an orders app will have a model for orders and another for customers. Each model defines three things: which fields each record has, which records each user sees and what agents can do with them.

You'll find them in the **Data models** and **Data access** tabs of the app's detail, in **Settings → Apps**. See [Manage an app](/aplicaciones-integradas/administrar).

This page doesn't require any programming knowledge.

## The Data models tab {#la-pestaña-modelos-de-datos}

A table with each model:

| Column | Content |
|---|---|
| **Model** | Name and identifier |
| **Schema** | How many fields it has, or **No schema** |
| **Validation** | **Strict** (rejects records that don't match the schema), **Lenient** or **No schema** |
| **User access** | **All records**, or **Restricted access** based on a field |
| **Agent access** | **Queries** and **Writes**, with how many fields, or **No access**. **Skips restricted access** warns that agent queries don't apply the per-user or per-role restrictions |

<Screenshot src="/img/en/aplicaciones-integradas/modelo-de-datos.png" alt="Data models tab of an app in ConsulPoint" caption="Data models of a sample app" />

Clicking a model opens **Model details**, with the **General**, **Schema**, **User access** and **Agent access** tabs.

In apps from the catalog, you can only view the models: they're defined by the app's publisher. In custom apps, **Add model**, **Edit model** and **Delete model** let you change them.

## Create or edit a model {#crear-o-editar-un-modelo}

In a custom app, **Add model** opens a dialog with the same four tabs:

| Tab | What you define |
|---|---|
| **General** | **Model name**, **Identifier** (generated from the name and can't be changed later) and **Description** |
| **Schema** | The fields of each record and **Strict validation** |
| **User access** | Which records each user sees. See [Who sees each record](#quién-ve-cada-registro) |
| **Agent access** | What agents can look up and save. See [Data for agents](#datos-para-los-agentes) |

### Fields {#campos}

**Add field** asks for the **Field name** (the identifier is generated automatically) and the **Data type**:

| Data type | For |
|---|---|
| **Text** | Names, emails or descriptions |
| **Number** | Amounts, measurements or quantities with decimals |
| **Whole number** | Quantities without decimals, such as ages or units |
| **Yes/No** | Values such as active or archived |
| **List** | Several values, such as a list of tags |
| **Group of fields** | Several fields grouped together, such as an address |

Under **Field rules** you mark whether it's a **Required field**. Under **More options**, a text field can require a format (email, link, date…) or be limited to a set of **Allowed values**. If you'd rather write the schema directly, you can switch to the code view.

The schema is optional, except to restrict access to the records or to let agents work with them. With **Strict validation**, the platform rejects records that don't follow the rules; records already saved aren't validated again.

:::danger Deleting a model
**Delete model** deletes the model along with all its records and assigned access. It asks you to type its identifier to confirm.
:::

## Who sees each record {#quién-ve-cada-registro}

By default, any user who can open the app sees **All records** of a model. In **User access** you can choose **Restricted by user or role**: each user only sees the records they're authorized for, based on the value of a field in the record. For example, in an orders model restricted by the **Zone** field, someone assigned the North zone only sees orders from the North.

| Who | Which records they see |
|---|---|
| Anyone who can edit apps | All (full access) |
| A user or role with access to **All records** | All |
| A user or role with access by values | The records whose access field has any of those values. If they have access through both their user and their role, they see both combined |
| No access assigned | None |

:::warning Changing the access field
Changing the field a model is restricted by, or removing the restriction, deletes all the access assigned for that model. The dialog asks you to confirm.
:::

## The Data access tab {#la-pestaña-acceso-a-los-datos}

It appears when any model restricts its records, and only for those who can edit apps. You use it to assign which records each user or role sees.

<Screenshot src="/img/en/aplicaciones-integradas/acceso-a-los-datos.png" alt="Data access tab of an app in ConsulPoint" caption="Data access for a sample model" />

1. Choose the **Data model**. Its **Access field** is shown.
2. Click **Assign access**.
3. Choose the **Recipient**: **User** or **Role**.
4. Choose the **Access scope**:
   - **All records**: includes current and future ones.
   - **Records by value**: type the **Allowed values**, exactly as they appear in the access field.
5. Save.

Each user or role has a single assignment per model: assigning again replaces it. Each row's **⋮** menu lets you **Edit access** and **Revoke access**.

:::tip Assign by role
Assigning access to a role saves you from repeating it for each person, and new people get it when they're given that role. Choosing users requires the role of the person assigning to be able to see the list of users.
:::

## Data for agents {#datos-para-los-agentes}

The **Agent access** tab defines what agents can do with the model's records. It's independent of user access: the per-user or per-role restrictions don't apply to agents.

| Option | What it allows |
|---|---|
| **Look up data** | Choose up to 30 fields that agents can read and, if you want, limit the records with conditions (up to 10, all of which must be met) |
| **Save data** | Let the agent save information in a record, **One record per conversation** or **One record per contact**, with up to 30 fields. Values that a person wrote or corrected are never overwritten |

Expanding what agents can look up or save asks for confirmation. Then, in the Studio, you choose which agents use each model, on the agent's **Capabilities** tab. See [Data queries and writes](/control/estudio/agentes#consulta-y-escritura-de-datos).
