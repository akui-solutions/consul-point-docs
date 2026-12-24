---
id: whatsapp
title: Send WhatsApp templates
sidebar_label: Send WhatsApp
sidebar_position: 7
description: How a ConsulPoint integrated app sends an approved WhatsApp template to a person, checks whether it arrived and avoids sending it twice.
---

# Send WhatsApp templates

An app can send an [approved WhatsApp template](/conversaciones/canales-y-atencion-humana#iniciar-una-conversación-por-whatsapp-o-telegram) to a person: for example, to confirm a place or announce a delivery. The message stays in their conversation, with the name of the app that sent it.

Templates are sent one at a time: there are no list sends or messages without a template.

## What you need {#qué-hace-falta}

- The app's **WhatsApp messages** permission. The organization grants it; apps from the catalog never come with sending turned on. See [Permissions](/aplicaciones-integradas/administrar#permisos).
- An active WhatsApp connection, with an agent and a person in charge. If there are several, the organization chooses one in [WhatsApp connection](/aplicaciones-integradas/administrar#conexión-de-whatsapp).

The permission belongs to the app: anyone who can open it can send from it, even if their role doesn't include Integrations.

## Send {#enviar}

```ts title="Confirm a place"
const message = await sessionFetch('/mini-app-runtime/whatsapp/messages', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    phone: '+34600111222',
    contactName: 'Laura',
    templateName: 'place_confirmation',
    languageCode: 'en',
    variables: { '1': 'Laura', '2': 'Advanced Excel' },
    idempotencyKey: 'place-42-confirmed',
  }),
}).then(r => r.json());
```

| Field | Content |
|---|---|
| `phone` or `contactId` | Required, only one of the two. The phone number includes the country code. For a contact, their WhatsApp number is used or, if they have none, their phone |
| `templateName` · `languageCode` | Required. Exactly as approved in Meta |
| `idempotencyKey` | Required. Unique key of the notice, up to 200 characters. See [Avoid sending twice](#evitar-envíos-dobles) |
| `variables` | Values of the text, by position: `"1"`, `"2"`… |
| `headerVariables` | Values of the text header, by position |
| `buttonVariables` | End of each button's link, by position from `"0"` |
| `headerMediaLink` | Public `https` link to the header's image, video or document |
| `headerMediaFilename` | Optional. Document name the person sees |
| `contactName` | Optional. Name, if the person doesn't exist yet |
| `leaveForAgent` | Optional. `true` leaves the conversation to someone on the team, with automatic replies turned off |

The variables and the file are required when the template has them.

The response is `201`:

```json
{
  "id": "…",
  "status": "sent",
  "sentAt": "2026-12-23T10:00:00.000Z",
  "deliveredAt": null,
  "readAt": null,
  "failedAt": null,
  "failedReason": null
}
```

## Check whether it arrived {#consultar-si-llegó}

```text
GET {apiBaseUrl}/mini-app-runtime/whatsapp/messages/{id}
```

It returns the same, with the current status:

| `status` | Meaning |
|---|---|
| `sent` | WhatsApp accepted the message. It doesn't mean it has arrived yet |
| `delivered` | It reached the phone |
| `read` | The person read it |
| `failed` | It couldn't be delivered. The cause is in `failedReason` |

The app can only check the messages it sent. Any other responds `404`.

## If the person replies {#si-la-persona-responde}

- The connection's agent answers, if automatic replies are on.
- With `leaveForAgent: true`, the reply waits for someone on the team if it arrives within 24 hours of the last message. After that, a new conversation is opened and the agent handles it.

## Avoid sending twice {#evitar-envíos-dobles}

The `idempotencyKey` identifies the notice, not the request. It must be stable, such as `place-42-confirmed`, and not a different value on each attempt.

- Repeating the key with the same data within 24 hours returns the first message, without sending another.
- If the send was rejected, the key is free again: fix the problem and repeat it with the same key.
- With `SEND_UNCONFIRMED` it isn't known whether the message went out, and the key is locked for 24 hours. Before sending it with another one, check in the conversation whether it arrived.

## Why it isn't sent {#motivos-por-los-que-no-se-envía}

The reason comes in `failureCode`. Decide the texts people see from that value, not from `message`.

| Response | `failureCode` | What's happening |
|---|---|---|
| `400` | `INVALID_RECIPIENT` | Both `phone` and `contactId` were sent, or neither |
| `400` | `INVALID_PHONE` | The phone number isn't valid or has no country code |
| `400` | `CONTACT_WITHOUT_PHONE` | The contact has no phone number |
| `404` | — | The contact doesn't exist |
| `409` | `CONTACT_OPTED_OUT` | The person has [opted out](/conversaciones/canales-y-atencion-humana#baja-de-las-plantillas-de-whatsapp) of templates |
| `400` | `TEMPLATE_NOT_FOUND` | There's no approved template with that name and language |
| `400` | `TEMPLATE_NOT_SUPPORTED` | The template uses something the platform can't send. The detail is in `unsupported` |
| `400` | `TEMPLATE_INPUT_MISSING` | Template data is missing. `missing` says which, for example `body.2` |
| `400` | `INVALID_HEADER_MEDIA` | A file was sent and the template doesn't have one |
| `400` | `NO_CONNECTION` | There's no WhatsApp connection, or the chosen one was deleted |
| `400` | `CONNECTION_NOT_CHOSEN` | There are several connections and the organization hasn't chosen one |
| `400` | `CONNECTION_INACTIVE` | The chosen connection is deactivated |
| `400` | `CONNECTION_EXPIRED` | The connection expired and must be reconnected |
| `400` | `CONNECTION_NOT_READY` | The connection has no agent or person in charge |
| `403` | — | The app doesn't have the permission, or it's turned off |
| `409` | `IDEMPOTENCY_KEY_REUSED` | The key was already used for another message |
| `409` | `SEND_IN_PROGRESS` | That message is being sent |
| `502` · `409` | `SEND_UNCONFIRMED` | WhatsApp didn't confirm the send: it may or may not have gone out |
| `429` | — | Too many requests, or WhatsApp's message limit |
| `503` | — | Nothing was sent. You can retry with the same key |

The limit is **20 sends per minute** from the same internet connection.

## Best practices {#buenas-prácticas}

:::tip Say what's missing
When the failure depends on the organization (`NO_CONNECTION`, `CONNECTION_NOT_CHOSEN`, `CONNECTION_EXPIRED`…), tell the person that an administrator has to check the connection, instead of offering to retry.
:::

:::warning Expected messages only
Only send notices the person expects. If WhatsApp receives complaints, it may limit the organization's number.
:::
