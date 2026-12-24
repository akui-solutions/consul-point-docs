---
id: datos-propios
title: Own data
sidebar_label: Own data
sidebar_position: 4
description: Data models of an integrated app in ConsulPoint. How to define them and how to read, search, count and save the app's own records.
---

# Own data

An app has no database of its own. To keep records (reviewed orders, incidents, settings) it uses **models**: data collections that ConsulPoint stores for it.

## What a model is {#qué-es-un-modelo}

| Element | Content |
|---|---|
| **Name** | Identifier of the collection, lowercase with hyphens (`reviewed-order`). Up to 60 characters. It cannot be changed later |
| **Label** | Human-readable name |
| **Description** | What the collection stores |
| **JSON Schema** | Shape of each record (optional) |
| **Strict validation** | If on, records that do not match the schema are rejected |
| **Access field** | Optional. Field of the record whose value decides who can see and modify it |

Models are defined in the app's **Data models** tab, with **Add model**. They must exist **before** the app tries to use them. How to define them from the screen is explained in [Models and data access](/aplicaciones-integradas/modelos-y-acceso-a-los-datos).

In a **From the catalog** app, the models are defined by whoever published it and cannot be modified.

## Who owns the data {#a-quién-pertenecen-los-datos}

- The data belongs to **each organization**: one organization never sees another's.
- If the model does **not** have an access field, everyone who uses the app sees the same records.
- If it has one, each person only reaches the records whose values an administrator granted them. See [Records with limited access](#registros-con-acceso-limitado).
- When you **uninstall** an app from the catalog, its data is deleted and is not recovered if you reinstall it.
- When you **delete a model**, all its records are deleted.

## Read and save {#leer-y-guardar}

All paths start from `/mini-apps/{miniAppId}/models/{name}/data`.

| Operation | Method and path | Notes |
|---|---|---|
| List | `GET …/data?limit=` | Up to 500 per page (25 by default). The response includes `bookmark` to request the next page |
| Search | `POST …/data/query` | Filter, sort and choose fields. See [Searching and counting](#buscar-y-contar) |
| Count | `POST …/data/count` | How many records meet some conditions |
| Read one | `GET …/data/{id}` | |
| Create | `POST …/data` | Body: `{ "data": { … } }` |
| Update | `PUT …/data/{id}` | Body: `{ "data": { … }, "_rev": "…" }`. The fields you send are merged with the saved ones |
| Delete | `DELETE …/data/{id}?rev=…` | |

```ts title="Create and update a record"
const base = `/mini-apps/${miniAppId}/models/reviewed-order/data`;

const created = await sessionFetch(base, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ data: { order: 'P-1042', status: 'confirmed' } }),
}).then(r => r.json());

await sessionFetch(`${base}/${created._id}`, {
  method: 'PUT',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ data: { status: 'exported' }, _rev: created._rev }),
});
```

Each record includes `_id` and `_rev`. `_rev` is the record's version and must be sent when updating or deleting.

### Fields set by the platform {#campos-que-pone-la-plataforma}

| Field | Content |
|---|---|
| `_id` · `_rev` | Identifier and version of the record |
| `createdAt` | Creation date |
| `updatedAt` | Date of the last change. Only present if the record was ever modified |

The app can't write these fields: if it sends them, they're ignored. It also shouldn't use the names `assistantMeta`, reserved for records created by an agent, or `publicOrigin`, reserved for those that arrive from a [public view](/aplicaciones-integradas/desarrollar/vistas-publicas#crear-un-registro).

## Searching and counting {#buscar-y-contar}

`POST …/data/query` returns the records that meet **all** the conditions in `where`:

```ts title="Open orders from this year, most recent first"
const page = await sessionFetch(`${base}/query`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    where: [
      { field: 'status', op: 'in', value: ['open', 'pending'] },
      { field: 'createdAt', op: 'gte', value: '2026-01-01' },
    ],
    sort: { field: 'createdAt', order: 'desc' },
    fields: ['order', 'status', 'createdAt'],
    limit: 50,
  }),
}).then(r => r.json()); // { docs: [...], bookmark: "…" }
```

| Field | Content |
|---|---|
| `where` | Up to 10 conditions `{ field, op, value }` |
| `sort` | A single field, with `order` `asc` (default) or `desc` |
| `fields` | Fields to return, from 1 to 100. `_id` and `_rev` are always included |
| `limit` | From 1 to 500 (25 by default) |
| `bookmark` | The one from the previous response, to request the next page with the same query |

| Operator | Meaning |
|---|---|
| `eq` · `ne` | Equal · not equal |
| `in` | Equal to any of the values (up to 50) |
| `gt` · `gte` · `lt` · `lte` | Greater than · greater than or equal · less than · less than or equal |
| `contains` | Contains the text, case-insensitive (up to 100 characters) |

`POST …/data/count` only takes `where` and responds `{ "count": 12, "capped": false }`. Counting stops at **10,000**: with more matches it responds `capped: true`, and you should show "more than 10,000".

Keep in mind:

- If the model has a JSON Schema with `properties`, you can only use those fields, plus `createdAt` and `updatedAt`.
- On fields that are lists, only `eq`, `in` and `contains` work, and you can't sort by them.
- A record that doesn't have the field doesn't meet any condition on it, not even `ne`. When you sort by a field, records without that field are left out.
- Dates are compared as text. To include all of December 31, 2026, use `lt` with `2027-01-01`, not `lte` with `2026-12-31`.

## Records with limited access {#registros-con-acceso-limitado}

If the model is **Restricted by user or role**, whoever manages the app assigns each user or role the values of the access field they can reach, in the **Data access** tab. See [Who sees each record](/aplicaciones-integradas/modelos-y-acceso-a-los-datos#quién-ve-cada-registro).

| Operation | Behavior |
|---|---|
| List, search and count | Only include records with some granted value. With none, the response is empty, without an error |
| Read one | A record with no granted values responds `404`, as if it didn't exist |
| Create, update and delete | The record must have a value in the field and **all** its values must be granted. Otherwise, `403` |

Anyone with update permission on **Apps** sees and modifies all records. The app can't change the grants.

A person with only some of a record's values can see it, but can't modify or delete it. Hide those actions instead of waiting for the error.

## Data used by agents {#datos-que-usan-los-agentes}

A model can declare which fields an agent can look up and which it can save data in, with one record per conversation or per contact. You set this up in the model's **Agent access** tab and assign it to the agent in the Studio. See [Data for agents](/aplicaciones-integradas/modelos-y-acceso-a-los-datos#datos-para-los-agentes) and [Data queries and writes](/control/estudio/agentes#consulta-y-escritura-de-datos).

Records created by an agent may not have all the schema's required fields and carry the `assistantMeta` field. The app must show them even if they're missing data.

An agent can also save fields that are objects or lists of objects, if the schema describes their shape. Each field is validated separately: an incorrect one doesn't prevent the others from being saved.

## Responses to handle {#respuestas-que-conviene-manejar}

In `409` responses and in some `400` and `403` responses, the response's `code` field gives the cause. Decide by `code`, not just by the number.

| Response | `code` | Meaning | What to do |
|---|---|---|---|
| `409` | `MINI_APP_RECORD_CONFLICT` | Someone else modified or deleted the record first | Read it again, apply the change again and retry |
| `409` | `MODEL_SCHEMA_UNUSABLE` | The model's schema has an error | Show a configuration message; retrying doesn't help |
| `422` | — | The record does not match the schema (with strict validation) | Check the fields listed in `errors` |
| `403` | `MINI_APP_RECORD_ACCESS_DENIED` | The record has access field values that weren't granted, or none | Explain that the person has no access to that record |
| `400` | `MINI_APP_FIELD_QUERY_INVALID` | The search uses an invalid field or operator | Fix the query; retrying doesn't help |
| `400` | — | `_rev` is missing on update, or the body doesn't have the expected shape | Send `{ "data": … }` and the version you read |
| `404` | — | The record doesn't exist or isn't accessible to that person | Treat it as nonexistent |

## Best practices {#buenas-prácticas}

:::warning Always use the identifier
Data paths use the app identifier received in `miniAppId`, never its access path.
:::

:::tip Unexpected fields
To reject fields that are not in the schema, declare `"additionalProperties": false` in the JSON Schema itself.
:::

:::info Large collections
To show a filtered list, use `query` with `limit` instead of reading every page and filtering in the app. To show totals, use `count`.
:::
