---
id: conexiones-externas
title: External connections
sidebar_label: External connections
sidebar_position: 6
description: How a ConsulPoint integrated app communicates with external services through the platform, without knowing the organization's credentials.
---

# External connections

An app can communicate with external services, for example the organization's order or billing system. It doesn't call them directly: it asks ConsulPoint to make the call, and ConsulPoint adds the organization's access details and sends it. The app never knows those details.

```mermaid
sequenceDiagram
    participant A as App
    participant P as ConsulPoint
    participant S as External service

    A->>P: Call to the orders connection
    P->>S: The same call, with the organization's access details
    S-->>P: Response
    P-->>A: Request result
```

The work is split like this:

| Who | What they do |
|---|---|
| Whoever develops the app | Declares the connection: the service, its address and the authentication type |
| The organization | Enters its access details in the **Connections** tab. See [Connections](/aplicaciones-integradas/administrar#conexiones) |
| The app | Requests the calls with its session |

## Declare a connection {#declarar-una-conexión}

In a **Custom** app, you declare connections in the app's **Connections** tab, with **Add connection**. In an app from the catalog, they're submitted when you publish it. See [Publish](/aplicaciones-integradas/publicar#publicar-en-el-catálogo).

<Screenshot src="/img/en/aplicaciones-integradas/conexion-declarar.png" alt="Add connection dialog of an app in ConsulPoint" caption="Add connection dialog, with a sample service" maxWidth={520} />

| Field | Content |
|---|---|
| **Service name** | Visible name, up to 100 characters |
| **Identifier** | The app uses it to call the service. Lowercase letters, numbers and hyphens, up to 64 characters. **It can't be changed later** |
| **Description** | What it's used for. Shown to whoever installs and sets up the app |
| **Authentication** | **No credentials needed**, **Username and password** or **API key** |
| **Address** | **Fixed address**, which you enter now, or **Configurable address**, which each organization enters along with its access details |
| **Service address** | With a fixed address. It must start with `https://` and have no user, parameters or `#` |
| **Key HTTP header** | With an API key. Name of the header the key is sent in, for example `X-Api-Key`. Reserved headers such as `Authorization` aren't allowed |
| **Path to test the connection** | Under **Advanced options**. Path used by **Test connection**, for example `/status`. If missing, the service address is tested |

A service with **No credentials needed** requires a fixed address.

:::warning Changing a connection that's already set up
Changing the authentication, the address or the key header deletes the access details saved by the organization, and pending calls fail. Deleting the connection also makes its pending calls fail.

In an app from the catalog, the same happens when updating to a version that changes the authentication, the address type or the header. If only the address changes, the details are kept and the organization has to confirm it.
:::

## Check the connections {#consultar-las-conexiones}

The paths on this page start from `{apiBaseUrl}/mini-app-runtime/external-connections` and carry the [session headers](/aplicaciones-integradas/desarrollar/api-y-sesion#cabeceras-obligatorias). They don't require any app permission.

```text
GET /mini-app-runtime/external-connections
```

```json
[
  { "key": "orders", "name": "Order system", "description": null, "authType": "BASIC", "status": "NOT_CONFIGURED" }
]
```

| `status` | Meaning | Can you call it? |
|---|---|---|
| `READY` | Ready to use. Also if the organization saved the access details and hasn't checked them yet | Yes |
| `NOT_CONFIGURED` | The organization hasn't entered its access details | No |
| `CREDENTIALS_INVALID` | The service rejected the access details | No |
| `URL_CHANGED` | The service's address changed and the organization must confirm it | No |

Check them when the app starts and, if a connection isn't ready, turn off the feature that uses it and offer a button that takes the user to set it up with the `OPEN_APP_SETTINGS` message. See [Communicating with the platform](/aplicaciones-integradas/desarrollar/comunicacion#abrir-la-configuración-de-la-aplicación).

## Request a call {#pedir-una-llamada}

```ts title="Send an order to the external service"
const request = await sessionFetch('/mini-app-runtime/external-connections/orders/requests', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    method: 'POST',
    path: '/orders',
    body: { customer: 'C-42', amount: 120 },
    idempotencyKey: 'order-P-1042-create',
  }),
}).then(r => r.json());
```

| Field | Content |
|---|---|
| `method` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| `path` | Path within the service address: with `https://api.ejemplo.com/v1`, `/orders` calls `/v1/orders`. Up to 2,048 characters, without `?` or `..` |
| `query` | Address parameters, up to 50. They go here, never in `path` |
| `headers` | Additional headers, up to 20 |
| `body` | JSON body, up to 1 MB. Not allowed with `GET` |
| `idempotencyKey` | Required. Unique key for the operation, up to 200 characters |

### How the result arrives {#cómo-llega-el-resultado}

| Method | Response | What to do |
|---|---|---|
| `GET` | `200` with the result already available | Check `status`: it can be `SENT` or `FAILED` |
| The others | `202` with the request in `PENDING` | Query `GET …/requests/{id}` every few seconds until it's no longer `PENDING` |

If the service doesn't respond or returns a temporary error, the platform retries on its own up to five times over a few minutes. After that, the request stays in `FAILED`. A `GET` isn't retried automatically.

The returned request includes:

| Field | Content |
|---|---|
| `id` | Request identifier |
| `status` | `PENDING`, `SENT` (the service responded successfully) or `FAILED` |
| `responseStatus` | HTTP code returned by the service |
| `responseBody` | The service's response, as JSON or text. Truncated to 1 MB |
| `responseFile` | If the service returned a file: a temporary link valid for 5 minutes, which opens without headers |
| `responseHeaders` | Some of the response headers, such as `content-type`, `location` or `etag` |
| `responseLocation` | The `location` header converted into `path` and `query`, ready for another call to the same connection |
| `failureCode` · `failureMessage` | Cause of the failure |
| `manualRetriesLeft` | Manual retries left |

### Send files {#enviar-archivos}

To send files, make the request as `multipart/form-data`: `method`, `path` and `idempotencyKey` as text fields, `query` and `headers` as JSON text, and the files under the field name the service expects. Up to 10 files of 10 MB, and 25 MB in total.

If the service expects the file's content directly as the body, and not a form, add the field `bodyMode: RAW` and send a single file.

### Headers you can't send {#cabeceras-que-no-se-pueden-enviar}

The platform rejects with `400` the headers that could impersonate the authentication or the address: `Authorization`, `Cookie`, `Host`, `X-Forwarded-*`, `Idempotency-Key`, the connection's key header and any whose name contains `auth`, `token`, `api-key`, `secret`, `password`, `session` or `signature`, among others.

### The operation key {#la-clave-de-la-operación}

The `idempotencyKey` prevents the same operation from being sent twice, for example after a network drop:

- If the same person repeats a key already used in the app, the platform returns the existing request and doesn't call the service again, **even if the content changes**.
- Use a different key for each operation, for example `order-P-1042-create`.
- The service receives it in the `Idempotency-Key` header, also on retries.

## History and retries {#historial-y-reintentos}

| Path | Used for |
|---|---|
| `GET …/requests?page=&limit=&status=&connectionKey=` | History, from most recent to oldest. Up to 100 per page |
| `GET …/requests/{id}` | Status of a request |
| `POST …/requests/{id}/retry` | Send a `FAILED` request again, with the same key |

Each person only sees and retries **their own requests**. Another person's request responds `404`.

A request allows up to **3 manual retries**. Once they're used up, the retry responds `409` with `failureCode: RETRY_LIMIT_REACHED` and you have to request a new call with another key. Turn off the retry button when `manualRetriesLeft` reaches `0`.

## Responses and failures {#respuestas-y-fallos}

| Response | Meaning | What to do |
|---|---|---|
| `400` | Invalid data, a header that isn't allowed or a path outside the service | Fix the request |
| `403` | The call wasn't made with the app's session | Use the session received in the context |
| `404` | There's no connection with that identifier, or the request doesn't belong to that person | Check the identifier |
| `409` | The connection isn't ready: the body includes `status` and `failureCode` | Turn off the feature and take the user to the settings |
| `413` | The body or the files exceed the allowed size | Warn before sending |
| `429` | Too many requests or pending requests. The `Retry-After` header says how many seconds to wait | Wait that long and retry |
| `503` | The request couldn't be queued | Retry in a few seconds |

When a request ends in `FAILED`, `failureCode` gives the cause:

| `failureCode` | Cause |
|---|---|
| `NOT_CONFIGURED` | The organization hasn't entered its access details, or deleted them |
| `CREDENTIALS_REJECTED` | The service rejected the access details |
| `URL_CHANGED` | The service's address changed and hasn't been confirmed yet |
| `URL_NOT_ALLOWED` | The path goes outside the service address |
| `REJECTED_BY_SERVICE` | The service responded with an error other than `401`, or with a redirect, which isn't followed. `responseStatus` and `responseBody` have the details |
| `SERVICE_UNAVAILABLE` | The service didn't respond after the retries |
| `REQUEST_TOO_LARGE` | The file sent as the body exceeds 10 MB |
| `RESPONSE_TOO_LARGE` | The service's response exceeds 10 MB |
| `CONNECTION_REMOVED` | The connection was deleted or the app was uninstalled |

Decide the texts the person sees by `failureCode`, not by `failureMessage`.

## Direct calls from the browser {#llamadas-directas-desde-el-navegador}

Only connections with **No credentials needed** and a **Fixed address** can be called directly with `fetch`, and only if the service accepts calls from the browser (CORS). The others always go through the platform.

Any other external address may be blocked by the browser. See [Content security](/aplicaciones-integradas/como-funcionan#seguridad-del-contenido).

## Limits {#límites}

Current values, the same for all organizations:

| Item | Limit |
|---|---|
| Pending requests per app | 50 |
| Pending requests per organization | 200 |
| Requests per minute from an app | 60 |
| Manual retries per request | 3 |
| JSON body | 1 MB |
| Files | 10 per request · 10 MB each · 25 MB in total |
| Service response | 10 MB. Up to 1 MB is stored in `responseBody` |

## Best practices {#buenas-prácticas}

:::tip One state for each case
Show "sending" while the request is `PENDING`, the result when it moves to `SENT` and a message with the cause when it ends in `FAILED`.
:::

:::warning Don't retry in a loop
On a `429`, wait as long as `Retry-After` says. On a `409`, retrying doesn't help: the organization has to review the connection.
:::
