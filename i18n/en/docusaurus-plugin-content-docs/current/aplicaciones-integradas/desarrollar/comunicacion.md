---
id: comunicacion
title: Communicating with the platform
sidebar_label: Communicating with the platform
sidebar_position: 6
description: Messages an integrated app exchanges with ConsulPoint to refresh data, navigate, open links, show an email, create contacts or follow the open conversation.
---

# Communicating with the platform

The app and ConsulPoint are on different domains, so they can only communicate through **messages** (`postMessage`). With them, the app asks the platform for actions it cannot do on its own.

## Four rules {#cuatro-reglas}

1. **Send to the parent window with target `'*'`**. The message only reaches ConsulPoint, which is what shows the app.
2. **Mark every message** with `source: 'aku-iframe'`. Without that mark, it is ignored.
3. **Accept a response only if** it comes from the parent window and carries `source: 'aku-parent'`.
4. **Send nothing outside ConsulPoint**: if the app is not inside the platform, there is no one to talk to.

```ts title="src/services/platform.ts"
const isEmbedded = () => window !== window.parent;

export function sendToPlatform(message: Record<string, unknown>) {
  if (!isEmbedded()) return;
  window.parent.postMessage({ source: 'aku-iframe', ...message }, '*');
}

export function onPlatformMessage(type: string, handler: (data: any) => void) {
  const listener = (event: MessageEvent) => {
    if (event.source !== window.parent) return;
    if (event.data?.source !== 'aku-parent' || event.data.type !== type) return;
    handler(event.data);
  };
  window.addEventListener('message', listener);
  return () => window.removeEventListener('message', listener);
}
```

:::warning The app's own domain
Do not use the app's own address (`window.location.origin`) as the target of a message or to validate a response: the platform is on another domain and the message would be lost without an error.
:::

## Available messages {#mensajes-disponibles}

| Message | What for | Response |
|---|---|---|
| `INVALIDATE_TAGS` | Report that the app changed data the platform also shows | — |
| `NAVIGATE` | Open a ConsulPoint page | — |
| `OPEN_APP_SETTINGS` | Open the app's own settings | — |
| `OPEN_URL` | Open an external link in a new tab | `OPEN_URL_RESULT` |
| `PREVIEW_EMAIL` | Show a Smart Inbox email over the app | `PREVIEW_EMAIL_RESULT` |
| `CREATE_CONTACT` | Open the platform's new contact form | `CREATE_CONTACT_RESULT` |
| `INSERT_MESSAGE_TEXT` | Write text in the message box of the open conversation | — |
| `REFRESH_SESSION` | Renew the session | `SESSION_REFRESHED` · `SESSION_REFRESH_FAILED` |

The fields of each message are in the [Reference](/aplicaciones-integradas/referencia).

### Refresh the platform's data {#actualizar-los-datos-de-la-plataforma}

```ts
sendToPlatform({
  type: 'INVALIDATE_TAGS',
  api: 'knowledgeHub',
  tags: [{ type: 'KnowledgeHub', id: folderId }],
});
```

### Open a ConsulPoint page {#abrir-una-página-de-consulpoint}

```ts
sendToPlatform({ type: 'NAVIGATE', path: '/contacts/<id>' });
```

Only paths that start with the Smart Inbox (`/smart-inbox`), Contacts (`/contacts`), Conversations (`/conversations`) or the Knowledge Hub (`/knowledge-hub`) are followed. Any other path is ignored. When navigating, the app closes. The destination page checks the person's access as usual.

### Open the app's settings {#abrir-la-configuración-de-la-aplicación}

```ts
sendToPlatform({ type: 'OPEN_APP_SETTINGS', section: 'connections' });
```

Opens the app in **Settings → Apps**: with `section: 'connections'`, on the **Connections** tab; without `section`, on **General**. It's useful, for example, to let a person set up an [external connection](/aplicaciones-integradas/desarrollar/conexiones-externas) that isn't ready. When navigating, the app closes.

Anyone without access to **Apps** sees an access denied notice, so offer this button with a text that explains it, for example "Ask an administrator to set up the connection".

### Open an external link {#abrir-un-enlace-externo}

An integrated app **cannot open windows or tabs**. To open a link, it asks the platform:

```ts
sendToPlatform({ type: 'OPEN_URL', url: 'https://example.com/document' });
```

- Only `https` addresses are opened.
- It must be sent directly from the user's click; otherwise, the browser may block the tab.
- It cannot be used to open the app's own pages: outside ConsulPoint they have no session.

### Show an email {#mostrar-un-correo}

```ts
sendToPlatform({ type: 'PREVIEW_EMAIL', integrationId, messageId });
```

The platform opens the email in a panel over the app, without leaving it.

### Create a contact {#crear-un-contacto}

The app can open ConsulPoint's new contact form over itself, with the data it already knows. The person reviews it and decides whether to save it.

```ts
sendToPlatform({
  type: 'CREATE_CONTACT',
  requestId: 'contact-1',
  prefill: { firstName: 'Laura', lastName: 'Méndez', phone: '+34600111222', email: 'laura.mendez@ejemplo.com' },
});
```

| Field | Content |
|---|---|
| `requestId` | Chosen by the app: letters, numbers, `-` and `_`, up to 64 characters. The response repeats it |
| `prefill` | Optional. `firstName` and `lastName` (up to 100 characters), `phone` (with the international prefix, for example `+34600111222`) and `email` |

The platform responds with several `CREATE_CONTACT_RESULT` messages with the same `requestId`:

| `status` | When |
|---|---|
| `opened` | The form opened |
| `created` | The person saved the contact. Includes `contact` with `id`, `name`, `phone` and `email` |
| `cancelled` | The person closed the form without saving |
| `rejected` | It didn't open. `reason`: `invalid` (invalid data), `forbidden` (the person can't create contacts) or `busy` (a form is already open) |

The contact is created with the person's permissions, not the app's. To create or update contacts without a form, see [Calling the API](/aplicaciones-integradas/desarrollar/api-y-sesion#crear-y-actualizar-contactos).

### Write in the conversation {#escribir-en-la-conversación}

Available when the app is opened in the side panel of Conversations:

```ts
sendToPlatform({ type: 'INSERT_MESSAGE_TEXT', chatId, text: 'Suggested text' });
```

The text replaces whatever was in the message box. The person decides whether to send it.

## Messages from the platform {#mensajes-desde-la-plataforma}

Besides the responses, in the side panel of Conversations the platform reports changes to the open conversation without reloading the app:

| Message | Fields | When it arrives |
|---|---|---|
| `CHAT_AI_RESPONSE_STATUS` | `chatId`, `aiResponseEnabled` | When automatic replies are turned on or off |
| `CHAT_CONTACT` | `chatId`, `contactId` | When the app loads and every time the linked contact changes. `contactId` is `null` if there is none |
| `CHAT_ACTIVITY` | `chatId`, `lastMessageAt` | When the app loads and with each new message. `lastMessageAt` is an ISO 8601 date, or `null` if there are no messages |

```ts
onPlatformMessage('CHAT_CONTACT', ({ chatId, contactId }) => {
  if (chatId === getConfig().chatId) showContact(contactId);
});
```

Check that `chatId` is the one of the conversation the app is showing.

## Best practices {#buenas-prácticas}

:::tip Wait with a limit
When waiting for a response, set a maximum time and remove the listener when the response arrives or the time runs out.
:::

:::info Frequency
The platform silently discards the messages of an app that sends more than 30 per second. Do not send messages in a loop.
:::
