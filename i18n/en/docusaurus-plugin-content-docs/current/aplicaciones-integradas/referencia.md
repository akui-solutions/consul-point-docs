---
id: referencia
title: Reference
sidebar_label: Technical reference
sidebar_position: 7
description: Technical reference for ConsulPoint integrated apps. Context parameters, messages, API paths, external connections, limits and response codes.
---

# Reference

Lookup tables for developers. Each topic is explained on its own page; here you only find the exact data.

## Context (`window.MINI_APP_PARAMS`) {#contexto-windowmini_app_params}

| Parameter | Present in | Value |
|---|---|---|
| `language` | Always | `es` · `en` |
| `theme` | Always | `light` · `dark` |
| `token` | Always | Temporary session |
| `apiBaseUrl` | Always | API base |
| `miniAppId` | Always, except in a public view | App identifier |
| `applicationId` | Home | App identifier |
| `folderId` | Knowledge Hub folder | Folder identifier |
| `id` | File preview | Extraction identifier |
| `chatId` | Conversations | Conversation identifier |
| `aiResponseEnabled` | Conversations | `"true"` · `"false"` |
| `contactId` | Conversations, if a contact is linked | Contact identifier |
| `lastMessageAt` | Conversations, if there are messages | Date of the last message (ISO 8601) |
| `publicView` | Public view | Object with `key`, `route`, `params` and `trackingUrlBase` |

## Messages to the platform {#mensajes-hacia-la-plataforma}

All of them carry `source: 'aku-iframe'` and are sent with target `'*'`.

| `type` | Fields | Response |
|---|---|---|
| `INVALIDATE_TAGS` | `api`, `tags[]` | — |
| `NAVIGATE` | `path`: under `/smart-inbox`, `/contacts`, `/conversations` or `/knowledge-hub` | — |
| `OPEN_APP_SETTINGS` | `section` (optional): `connections` | — |
| `OPEN_URL` | `url` (`https` only) | `OPEN_URL_RESULT` |
| `PREVIEW_EMAIL` | `integrationId`, `messageId` | `PREVIEW_EMAIL_RESULT` |
| `CREATE_CONTACT` | `requestId`, `prefill` (`firstName`, `lastName`, `phone`, `email`) | `CREATE_CONTACT_RESULT` |
| `INSERT_MESSAGE_TEXT` | `chatId`, `text` | — |
| `REFRESH_SESSION` | — | `SESSION_REFRESHED` · `SESSION_REFRESH_FAILED` |

### Values of `api` in `INVALIDATE_TAGS` {#valores-de-api-en-invalidate_tags}

| Value | When to use it |
|---|---|
| `knowledgeHub` | Files or folders were created, modified or deleted |
| `conversations` | Conversations changed |
| `applications` | The list of apps changed |
| `dashboard` | The Home widgets changed |
| `studio` · `agentContent` | Studio agents changed |
| `workspaces` | Workspaces changed |
| `posts` | Articles or news changed |
| `users` · `roles` · `organization` | Users, roles or organization data changed |
| `notifications` | Notifications were generated |

## Messages from the platform {#mensajes-desde-la-plataforma}

All of them carry `source: 'aku-parent'`.

| `type` | Fields | When it arrives |
|---|---|---|
| `SESSION_REFRESHED` | `token` | After requesting a renewal |
| `SESSION_REFRESH_FAILED` | — | The session could not be renewed |
| `OPEN_URL_RESULT` | `ok`, `reason` | After `OPEN_URL` |
| `PREVIEW_EMAIL_RESULT` | `ok`, `reason` | After `PREVIEW_EMAIL` |
| `CREATE_CONTACT_RESULT` | `requestId`, `status` (`opened` · `created` · `cancelled` · `rejected`), `contact`, `reason` | After `CREATE_CONTACT`, several times |
| `CHAT_AI_RESPONSE_STATUS` | `chatId`, `aiResponseEnabled` | When the conversation's automatic replies are turned on or off |
| `CHAT_CONTACT` | `chatId`, `contactId` | On load and when the contact linked to the conversation changes |
| `CHAT_ACTIVITY` | `chatId`, `lastMessageAt` | On load and with each new message in the conversation |

In responses, `ok: true` means the platform accepted the request; `ok: false` with `reason: 'invalid'` means the data was not valid.

## API paths {#rutas-de-la-api}

All are relative to `apiBaseUrl` and require the `Authorization` and `X-Mini-App-Id` headers.

| Path | What for | Permission |
|---|---|---|
| `GET /mini-apps/v2/{miniAppId}/session` | Identity of the person using the app | — |
| `…/mini-apps/{miniAppId}/models/{name}/data` | Own records | — |
| `POST …/data/query` · `POST …/data/count` | Search and count own records | — |
| `GET` · `POST /mini-app-runtime/activity` | Activity | — |
| `GET /mini-app-runtime/pack-resources` | Resources installed with the app | — |
| `GET /mini-app-runtime/external-connections` | External connections and their status | — |
| `POST /mini-app-runtime/external-connections/{key}/requests` | Request a call to an external service | — |
| `GET /mini-app-runtime/external-connections/requests[/{id}]` · `POST …/requests/{id}/retry` | History, status and retry of calls | — |
| `GET /knowledge-hub/directories/own` · `/shared` | Folders | Knowledge Hub |
| `GET /knowledge-hub-api/documents/{folderId}/extractions` | Extractions of a folder, with or without subfolders | Knowledge Hub |
| `GET /knowledge-hub/documents/{folderId}/files/{fileId}` | Temporary link to a file | Knowledge Hub |
| `POST /knowledge-hub/documents/{folderId}/files` | Upload files | Knowledge Hub |
| `GET /inbox/integrations` | Connected email accounts | Smart Inbox |
| `GET` · `PUT` · `DELETE /inbox/filter-rules/{id}` · `POST /inbox/{integrationId}/filter-rules` | Rules that save emails to a folder | Smart Inbox |
| `GET` · `POST /inbox/filter-rules/{id}/process` | Process a rule's emails and check the progress | Smart Inbox |
| `GET /consult-point/chat-ai/{chatId}/analysis` | Analysis of a conversation | Conversations (read) |
| `POST /consult-point/chat-ai/{chatId}/analysis/regenerate` | Regenerate the analysis | Conversations (create) |
| `GET /contacts` · `/contacts/{id}` · `/contacts/{id}/image` | People | Contacts |
| `POST /contacts/mini-app/upsert` | Create or update people by phone number | Contacts (read, and create or update) |
| `GET /contacts/mini-app/allowed-options` | Tags and contact types it can assign | Contacts |
| `GET /companies` · `/companies/{id}` · `/companies/{id}/members` · `/companies/{id}/image` | Entities | Contacts |
| `POST /companies/mini-app/upsert` | Create or update entities by identifier | Entities (create or update) |
| `POST /mini-app-runtime/whatsapp/messages` | Send a WhatsApp template | WhatsApp messages (send) |
| `GET /mini-app-runtime/whatsapp/messages/{id}` | Status of a sent message | WhatsApp messages |
| `GET /users` · `/users/{id}` | The organization's users | Users |

### Paths of a public view {#rutas-de-una-vista-pública}

They only work with the session of a [public view](/aplicaciones-integradas/desarrollar/vistas-publicas) and carry `Authorization`, without `X-Mini-App-Id`. The paths above don't accept that session.

| Path | What for |
|---|---|
| `GET /mini-app-public-runtime/session` | Open view |
| `POST /mini-app-public-runtime/models/{name}/query` · `/count` | Read and count records |
| `POST /mini-app-public-runtime/models/{name}/records` | Create a record |

## Limits {#límites}

| Item | Limit |
|---|---|
| Session duration | 30 minutes |
| Validity of a file link | 5 minutes |
| ZIP package | 50 MB · 10 MB per file · 2,000 files |
| File upload | 150 MB per file · 6 per request |
| Extractions per page | 100 |
| Extractions with subfolders | 200 folders · 20,000 extractions |
| Own records per page | 500 (25 by default) |
| Conditions in a record search | 10 · 50 values in `in` · 100 characters in `contains` |
| Record count | Stops at 10,000 |
| People or entities per create or update request | 100 |
| WhatsApp templates | 20 sends per minute · unique key valid for 24 hours |
| Public views | 10 per app · 50 links per view |
| Visit to a public view | 5 submissions every 10 minutes · 60 reads per minute · 64 KB per submission |
| Calls to external services | 50 pending per app · 200 per organization · 60 per minute |
| Body of a call to an external service | 1 MB as JSON · 10 files of 10 MB, 25 MB in total |
| Manual retries of a call | 3 |
| Messages to the platform | 30 per second |
| Activity per query | 100 |
| Apps per folder | 7 |
| Pinned items in the sidebar | 10 |
| Text in the message box | 65,000 characters |

## Response codes {#códigos-de-respuesta}

| Code | Usual meaning | What to do |
|---|---|---|
| `401` | The session expired | Renew it and repeat the request once |
| `400` | Invalid data. With `code`, the specific cause | Fix the request; retrying it unchanged doesn't help |
| `403` | A permission is missing (`MINI_APP_PERMISSION_DENIED`), the path is not open to apps or the record has limited access (`MINI_APP_RECORD_ACCESS_DENIED`) | Show the feature as unavailable |
| `404` | The resource does not exist, does not belong to the organization or the person has no access to it | Treat it as nonexistent |
| `409` | Depending on `code`: someone else modified the record (`MINI_APP_RECORD_CONFLICT`), the model's schema has an error (`MODEL_SCHEMA_UNUSABLE`) or the external connection isn't ready (`failureCode`) | Read it again and retry only in the first case |
| `413` | The file or the body exceeds the allowed size | Warn before sending |
| `422` | The record does not match the model's schema | Fix the fields listed |
| `429` | Too many requests. On external connections, the `Retry-After` header says how long to wait | Wait and retry |
| `503` | A call to an external service couldn't be queued | Retry in a few seconds |

The response codes for each topic are in [Own data](/aplicaciones-integradas/desarrollar/datos-propios#respuestas-que-conviene-manejar), [External connections](/aplicaciones-integradas/desarrollar/conexiones-externas#respuestas-y-fallos), [Send WhatsApp templates](/aplicaciones-integradas/desarrollar/whatsapp#motivos-por-los-que-no-se-envía) and [Develop a public view](/aplicaciones-integradas/desarrollar/vistas-publicas#respuestas-que-conviene-manejar).
