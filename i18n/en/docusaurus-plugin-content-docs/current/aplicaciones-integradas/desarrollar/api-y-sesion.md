---
id: api-y-sesion
title: Calling the API
sidebar_label: Calling the API
sidebar_position: 3
description: How an integrated app calls the ConsulPoint API. Headers, session renewal, user identity, permissions, contacts, activity and installed resources.
---

# Calling the API

The app queries and saves organization data through the ConsulPoint API. Each request is identified with the temporary session it received in the context.

## Required headers {#cabeceras-obligatorias}

```text
Authorization: Bearer {token}
X-Mini-App-Id: {miniAppId}
```

Always build the address from `apiBaseUrl`. Keep all requests in a single function:

```ts title="src/services/api.ts"
import { getConfig } from '../config';

export async function sessionFetch(path: string, init: RequestInit = {}) {
  const { token, apiBaseUrl, miniAppId } = getConfig();
  return fetch(`${apiBaseUrl}${path}`, {
    ...init,
    headers: {
      Authorization: `Bearer ${token}`,
      'X-Mini-App-Id': miniAppId,
      ...(init.headers ?? {}),
    },
  });
}
```

## Renew the session {#renovar-la-sesión}

The session lasts **30 minutes**, but the app can stay open much longer. When a request returns `401`, the app asks the platform for a new session and retries the request once.

```mermaid
sequenceDiagram
    participant A as App
    participant P as ConsulPoint
    participant API as API

    A->>API: Request
    API-->>A: 401 (session expired)
    A->>P: REFRESH_SESSION
    P-->>A: SESSION_REFRESHED (new session)
    A->>API: The same request, with the new session
    API-->>A: Response
```

Rules:

- A `401` response means the server did nothing, so retrying the request is safe even when saving.
- Several expired requests at once share a single renewal. If another renewal is requested within the next 30 seconds, the platform returns the same session.
- If the platform responds `SESSION_REFRESH_FAILED`, or doesn't respond within about 8 seconds, show your own **session expired** state that invites the user to open the app again.
- Keep the new session in memory, never in browser storage.

The message format is in [Communicating with the platform](/aplicaciones-integradas/desarrollar/comunicacion).

## Who is using the app {#quién-está-usando-la-aplicación}

To attribute actions or show the person's name, ask the platform for the identity:

```text
GET {apiBaseUrl}/mini-apps/v2/{miniAppId}/session
```

```json
{ "userId": "…", "userName": "Ana García", "tenantId": "…", "miniAppId": "…" }
```

`userName` can be `null`. Don't get the identity by decoding the token or reading it from the address: those values can be tampered with in the browser.

## Permissions {#permisos}

An app only accesses the resources it has been granted:

| Resource | Possible operations |
|---|---|
| **Knowledge Hub** | Read · Create · Update · Delete |
| **Smart Inbox** | Read · Create · Update (also to run a rule's extraction) · Delete |
| **Conversations** | Read (view a conversation's analysis) · Create (regenerate it) |
| **Contacts** | Read · Create · Update. Never delete |
| **Users** | Read only |

The app acts **on behalf of the person using it**: besides the app's permission, that person needs access to the resource through their role. The exception is **Contacts**, where the app's permission is enough.

Viewing a conversation's analysis generates it if it doesn't exist, and uses the organization's AI credits.

Without permission, the API responds `403`. Treat it as "unavailable" and keep the rest working, not as a full-screen error.

Permissions are granted when you [publish](/aplicaciones-integradas/publicar) or [manage](/aplicaciones-integradas/administrar#permisos) the app. [External connections](/aplicaciones-integradas/desarrollar/conexiones-externas) and [own data](/aplicaciones-integradas/desarrollar/datos-propios) don't require any permission.

## Create and update contacts {#crear-y-actualizar-contactos}

With create or update permission on **Contacts**, the app can save people identified by their phone number. Apps from the catalog never come with those permissions turned on: whoever manages the app turns them on.

```text
POST {apiBaseUrl}/contacts/mini-app/upsert
```

```json
{
  "defaultCallingCode": "+34",
  "contacts": [
    { "phone": "600111222", "firstName": "Laura", "lastName": "Méndez", "tagIds": ["…"] }
  ]
}
```

| Field | Content |
|---|---|
| `defaultCallingCode` | Optional. Country code applied to phone numbers that don't include one |
| `contacts` | From 1 to 100 contacts. Each one with `phone` and, optionally, `firstName`, `lastName`, `email`, `tagIds`, `contactTypeIds`, `removeTagIds` and `removeContactTypeIds` |

Rules:

- If the phone number doesn't belong to anyone, a person is **created**: this needs create permission and a first or last name.
- If it belongs to a person, their record is **updated**: this needs update permission. The name and email are only filled in if they were empty; they're never overwritten.
- Tags and types are added without removing the ones the person already has; only those listed in `removeTagIds` and `removeContactTypeIds` are removed.
- Only the tags and types allowed for the app are accepted. You get them with `GET {apiBaseUrl}/contacts/mini-app/allowed-options`. See [Contact types and tags](/aplicaciones-integradas/administrar#tipos-de-contacto-y-etiquetas).
- If the new contacts don't fit within the subscription limit, none is created; updates are still applied.

The response is `200` even if some contact fails, with `created`, `updated` and `failed`. Each failure gives its position (`index`) and a `code`, for example `INVALID_PHONE`, `CANNOT_CREATE`, `TAG_NOT_ALLOWED`, `EMAIL_TAKEN` or `PLAN_LIMIT_REACHED`.

To let the person review and save the contact themselves, see the [`CREATE_CONTACT`](/aplicaciones-integradas/desarrollar/comunicacion#crear-un-contacto) message.

## Record activity {#registrar-actividad}

The app can keep a record of who did what. The server sets the date and the person.

```text
POST {apiBaseUrl}/mini-app-runtime/activity
```

```json
{
  "recordId": "order-1042",
  "modelName": "reviewed-order",
  "action": "ORDER_CONFIRMED",
  "changes": [{ "field": "status", "before": "pending", "after": "confirmed" }]
}
```

| Field | Content |
|---|---|
| `recordId` | The record it refers to, up to 200 characters |
| `modelName` | The record's model. Required if the app has any model with limited access; always recommended |
| `action` | What happened: letters, numbers and `_ . : -`, up to 100 characters |
| `changes` | Optional. Up to 50 changes `{ field, before, after }`, with text, number, boolean or `null` values |

You query a record's activity with `GET {apiBaseUrl}/mini-app-runtime/activity?recordId=…&modelName=…`, up to 100 per page. An administrator reviews it in the app's **Activity** tab.

If the model has [limited access](/aplicaciones-integradas/desarrollar/datos-propios#registros-con-acceso-limitado), the person can only record and query the activity of the records they see; otherwise the response is `404`. If the app has any model with limited access and `modelName` is missing, the response is `400` with `code: MINI_APP_ACTIVITY_MODEL_REQUIRED`, except for whoever manages apps.

Entries can't be modified. Record only the data needed to understand the change.

## Resources installed with the app {#recursos-instalados-con-la-aplicación}

An app from the catalog can create folders, extractors and schemas when it's installed. To find out their current identifier in the organization, without asking the person:

```text
GET {apiBaseUrl}/mini-app-runtime/pack-resources
```

Each resource comes with its `packResourceId` (stable across versions), its `type` (`FOLDER`, `MICROAGENT` or `SCHEMA`), its `status` and, if available, `resource` with the current `id` and `name`. An unavailable resource gives the reason in `reason`: `DELETED` (it was deleted), `UNLINKED` (the folder was unlinked from the app or the schema changed) or `NOT_INSTALLED`. In a custom app, the list is empty.

## Best practices {#buenas-prácticas}

:::warning Request rate
The API limits the number of requests per interval. On a `429` response, wait and retry; avoid querying in a loop.
:::
