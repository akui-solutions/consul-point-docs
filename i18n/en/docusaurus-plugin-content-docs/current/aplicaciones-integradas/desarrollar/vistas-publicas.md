---
id: vistas-publicas
title: Develop a public view
sidebar_label: Public views
sidebar_position: 8
description: How to prepare a screen of a ConsulPoint integrated app so that people without an account can open it. Declaration, context, reading and creating records, tracking, limits and errors.
---

# Develop a public view

A public view is a screen of the app that opens from a link, without a ConsulPoint account: a form, a catalog or a booking. This page explains how to prepare it. To turn it on and create links, see [Public views](/aplicaciones-integradas/vistas-publicas).

Only apps **From the catalog** have them. For now, they can't upload or download files, and the screen can't be embedded in another website.

```mermaid
sequenceDiagram
    participant V as Visitor
    participant P as Public page
    participant A as App
    participant API as API

    V->>P: Opens the link
    P->>A: Loads the app with the public context
    A->>API: Reads what the view allows
    V->>A: Submits the form
    A->>API: Creates the record
    API-->>A: Allowed fields and tracking code
```

## Declare the view {#declarar-la-vista}

You provide the views when you [publish in the catalog](/aplicaciones-integradas/publicar#publicar-en-el-catálogo). Up to 10 per app. Each one says which screen it opens and what visitors can do:

```json title="Declaration of a view"
{
  "key": "registration",
  "name": "Course registration",
  "description": "Form to choose a session and request a place",
  "route": "/public/registration",
  "linkFields": [
    { "key": "branch", "label": "Branch", "required": true }
  ],
  "permissions": {
    "read": [
      {
        "model": "sessions",
        "fields": ["course", "date", "places"],
        "filter": [{ "field": "published", "op": "eq", "value": true }]
      }
    ],
    "count": [{ "model": "registrations", "fields": ["session"] }],
    "create": [
      {
        "model": "registrations",
        "fields": ["session", "name", "email"],
        "returnFields": ["session"],
        "trackingFields": ["session", "status"]
      }
    ]
  }
}
```

| Field | Content |
|---|---|
| `key` | Identifier, in lowercase, with numbers and hyphens. Up to 50 characters |
| `name` · `description` | What the organization sees. `name`, up to 100 characters; `description`, optional, up to 500 |
| `route` | The screen's path inside the app. It starts with `/`, up to 255 characters |
| `linkFields` | Optional. Up to 10 fields filled in by each link, such as the branch. The organization sees them as **Automatic data** |
| `permissions` | What can be read (`read`), counted (`count`) and created (`create`), model by model. At least one entry |

Inside `permissions`:

| Field | Content |
|---|---|
| `read[].fields` · `count[].fields` | Up to 30 fields of the model that the query can return or use in its conditions |
| `read[].filter` · `count[].filter` | Optional. Up to 10 fixed conditions (`eq`, `ne` or `in`) that always apply |
| `create[].fields` | Required. Up to 30 fields that visitors can fill in. Anything else they send is discarded |
| `create[].returnFields` | Optional. Fields of the record returned when it's created |
| `create[].trackingFields` | Optional. Fields the person can look up later. See [Tracking](#seguimiento-del-registro) |

The `linkFields` fields must exist in every model under `create` and can't be in `create[].fields`: only the link fills them in.

:::warning Everything you declare is public
Anyone with the link can read the `read` fields. Don't declare internal or personal data, and limit the records with `filter`.
:::

## Recognize public mode {#reconocer-el-modo-público}

The app is the same one. In a public view, `window.MINI_APP_PARAMS` includes `publicView`:

| Parameter | Content |
|---|---|
| `publicView.key` | Open view |
| `publicView.route` | Screen to show on start. The app navigates to it with its own router |
| `publicView.params` | Parameters the link carried, for example `?ref=newsletter` |
| `publicView.trackingUrlBase` | Base address of the [tracking](#seguimiento-del-registro) links |
| `token` | Public session. It isn't a user's session |
| `apiBaseUrl` · `language` · `theme` | Same as in the platform |

`miniAppId` and the folder, file or conversation parameters aren't sent.

```ts title="src/config.ts"
const { publicView } = window.MINI_APP_PARAMS ?? {};

export const isPublic = Boolean(publicView);
export const initialRoute = publicView?.route ?? '/';
```

Whoever opens the link controls `publicView.params`. Use it to preselect an option, never to decide permissions or important values: that's what `linkFields` are for.

## Call the API {#llamar-a-la-api}

The paths start from `{apiBaseUrl}/mini-app-public-runtime` and carry a single header:

```text
Authorization: Bearer {token}
```

Don't send `X-Mini-App-Id`. No other API path works with the public session.

| Path | What for |
|---|---|
| `GET /session` | Which view is open: `{ view, miniApp }` |
| `POST /models/{name}/query` | Read records |
| `POST /models/{name}/count` | Count records |
| `POST /models/{name}/records` | Create a record |

### Read and count {#leer-y-contar}

The body and the response are those of [Search and count](/aplicaciones-integradas/desarrollar/datos-propios#buscar-y-contar), with two differences:

- You can only use the fields declared in the view, also in `where` and `sort`.
- The `filter` conditions are always added to those of the query.

### Create a record {#crear-un-registro}

```ts title="Submit the form"
const { token, apiBaseUrl, publicView } = window.MINI_APP_PARAMS;

const response = await fetch(
  `${apiBaseUrl}/mini-app-public-runtime/models/registrations/records`,
  {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${token}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      data: { session: 'excel-january', name: 'Laura', email: 'laura@example.com' },
    }),
  },
);
```

The response is `201`, with only the `returnFields` and, if the view declares `trackingFields`, the tracking code:

```json
{ "session": "excel-january", "_trackingCode": "…" }
```

- Only the `create[].fields` fields of `data` are saved. The rest are discarded without an error.
- The link's automatic data is added afterwards.
- With **Strict validation**, the full record must match the schema. Required fields that the form doesn't fill in have to come from the link.
- The record's identifier isn't returned.

The platform adds `publicOrigin` to each record, with the view (`viewKey`) and the link (`linkId`) it came from. The app can read it inside the platform to tell those records apart, but can't write it.

## Record tracking {#seguimiento-del-registro}

With `trackingFields`, the response includes `_trackingCode`. The app builds a link with it and shows it to the person, who can open it at any time without an account:

```ts
const { _trackingCode } = await response.json();
const link = `${publicView.trackingUrlBase}/${encodeURIComponent(_trackingCode)}`;
```

- The page shows the **current** value of the `trackingFields`, including those the organization fills in later, such as the status.
- The code doesn't expire and you can't cancel a single one. Declare only what anyone with the link may see.
- Treat the code as opaque text: don't interpret it or store it in the browser.

## Renew the session {#renovar-la-sesión}

The public session lasts **30 minutes**. On a `401`, the app asks for another one with `REFRESH_SESSION`, just like [inside the platform](/aplicaciones-integradas/desarrollar/api-y-sesion#renovar-la-sesión).

## Limits {#límites}

| Item | Limit |
|---|---|
| Submissions per visit and view | 5 every 10 minutes |
| Reads and counts per visit and view | 60 per minute |
| Size of a submission | 64 KB |
| Lookups of the same tracking code | 30 per minute |
| Link parameters | 20, up to 500 characters each |

The first three are the current values and may change. Every submission attempt counts, even if it then fails: validate the form before sending it.

## Responses to handle {#respuestas-que-conviene-manejar}

| Response | `code` | Meaning | What to do |
|---|---|---|---|
| `400` | `MINI_APP_FIELD_QUERY_INVALID` | The query uses a field that isn't declared | Fix the query; retrying doesn't help |
| `401` | — | The session expired | Renew it and repeat the request once |
| `403` | `MINI_APP_PUBLIC_VIEW_FORBIDDEN` | The view doesn't allow that operation on that model | Check the declaration |
| `404` | — | The link is no longer available, or the model doesn't exist | Show that the link isn't available |
| `409` | `MODEL_SCHEMA_UNUSABLE` | The model's schema has an error | Show a general message; retrying doesn't help |
| `413` | `MINI_APP_PUBLIC_PAYLOAD_TOO_LARGE` | The submission exceeds the allowed size (`maxBytes`) | Ask the person to shorten it |
| `422` | — | The record doesn't match the schema | Check the form's data |
| `429` | `MINI_APP_PUBLIC_SUBMIT_LIMIT_REACHED` · `MINI_APP_PUBLIC_READ_LIMIT_REACHED` | Too many submissions or reads | Wait the seconds in `retryAfterSeconds` |

## When you publish a new version {#al-publicar-una-versión-nueva}

- If `permissions` or `linkFields` change, the view **is turned off** in each organization when it updates, until someone reviews it and turns it on.
- If the view disappears, its links are deleted.
- If you remove the `trackingFields`, the codes already handed out stop working.

## Best practices {#buenas-prácticas}

:::tip Two screens in one app
Separate the public part from the internal one from the start: when `publicView` is present, don't load menus or queries that need the normal session.
:::

:::warning Nothing in the browser
Don't store the `token`, the tracking code or the form's data in the browser: the computer may be shared.
:::
