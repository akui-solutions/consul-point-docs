---
id: referencia
title: Referencia
sidebar_label: Referencia técnica
sidebar_position: 7
description: Referencia técnica de las aplicaciones integradas de ConsulPoint. Parámetros de contexto, mensajes, rutas de la API, conexiones externas, límites y códigos de respuesta.
---

# Referencia

Tablas de consulta para quien desarrolla. Cada tema se explica en su página; aquí están solo los datos exactos.

## Contexto (`window.MINI_APP_PARAMS`)

| Parámetro | Presente en | Valor |
|---|---|---|
| `language` | Siempre | `es` · `en` |
| `theme` | Siempre | `light` · `dark` |
| `token` | Siempre | Sesión temporal |
| `apiBaseUrl` | Siempre | Base de la API |
| `miniAppId` | Siempre, salvo en una vista pública | Identificador de la aplicación |
| `applicationId` | Inicio | Identificador de la aplicación |
| `folderId` | Carpeta del Centro de Conocimiento | Identificador de la carpeta |
| `id` | Vista previa de un archivo | Identificador de la extracción |
| `chatId` | Conversaciones | Identificador de la conversación |
| `aiResponseEnabled` | Conversaciones | `"true"` · `"false"` |
| `contactId` | Conversaciones, si hay contacto vinculado | Identificador del contacto |
| `lastMessageAt` | Conversaciones, si hay mensajes | Fecha del último mensaje (ISO 8601) |
| `publicView` | Vista pública | Objeto con `key`, `route`, `params` y `trackingUrlBase` |

## Mensajes hacia la plataforma

Todos llevan `source: 'aku-iframe'` y se envían con destino `'*'`.

| `type` | Campos | Respuesta |
|---|---|---|
| `INVALIDATE_TAGS` | `api`, `tags[]` | — |
| `NAVIGATE` | `path`: bajo `/smart-inbox`, `/contacts`, `/conversations` o `/knowledge-hub` | — |
| `OPEN_APP_SETTINGS` | `section` (opcional): `connections` | — |
| `OPEN_URL` | `url` (solo `https`) | `OPEN_URL_RESULT` |
| `PREVIEW_EMAIL` | `integrationId`, `messageId` | `PREVIEW_EMAIL_RESULT` |
| `CREATE_CONTACT` | `requestId`, `prefill` (`firstName`, `lastName`, `phone`, `email`) | `CREATE_CONTACT_RESULT` |
| `INSERT_MESSAGE_TEXT` | `chatId`, `text` | — |
| `REFRESH_SESSION` | — | `SESSION_REFRESHED` · `SESSION_REFRESH_FAILED` |

### Valores de `api` en `INVALIDATE_TAGS`

| Valor | Cuándo usarlo |
|---|---|
| `knowledgeHub` | Se crearon, modificaron o eliminaron archivos o carpetas |
| `conversations` | Cambiaron conversaciones |
| `applications` | Cambió la lista de aplicaciones |
| `dashboard` | Cambiaron los widgets de Inicio |
| `studio` · `agentContent` | Cambiaron agentes del Estudio |
| `workspaces` | Cambiaron espacios de trabajo |
| `posts` | Cambiaron artículos o novedades |
| `users` · `roles` · `organization` | Cambiaron usuarios, roles o datos de la organización |
| `notifications` | Se generaron notificaciones |

## Mensajes desde la plataforma

Todos llevan `source: 'aku-parent'`.

| `type` | Campos | Cuándo llega |
|---|---|---|
| `SESSION_REFRESHED` | `token` | Tras pedir una renovación |
| `SESSION_REFRESH_FAILED` | — | La sesión no se pudo renovar |
| `OPEN_URL_RESULT` | `ok`, `reason` | Tras `OPEN_URL` |
| `PREVIEW_EMAIL_RESULT` | `ok`, `reason` | Tras `PREVIEW_EMAIL` |
| `CREATE_CONTACT_RESULT` | `requestId`, `status` (`opened` · `created` · `cancelled` · `rejected`), `contact`, `reason` | Tras `CREATE_CONTACT`, varias veces |
| `CHAT_AI_RESPONSE_STATUS` | `chatId`, `aiResponseEnabled` | Al cambiar las respuestas automáticas de la conversación |
| `CHAT_CONTACT` | `chatId`, `contactId` | Al cargar y al cambiar el contacto vinculado a la conversación |
| `CHAT_ACTIVITY` | `chatId`, `lastMessageAt` | Al cargar y con cada mensaje nuevo de la conversación |

En las respuestas, `ok: true` indica que la plataforma aceptó la petición; `ok: false` con `reason: 'invalid'`, que los datos no eran válidos.

## Rutas de la API

Todas son relativas a `apiBaseUrl` y requieren las cabeceras `Authorization` y `X-Mini-App-Id`.

| Ruta | Para qué | Permiso |
|---|---|---|
| `GET /mini-apps/v2/{miniAppId}/session` | Identidad de quien usa la aplicación | — |
| `…/mini-apps/{miniAppId}/models/{nombre}/data` | Registros propios | — |
| `POST …/data/query` · `POST …/data/count` | Buscar y contar registros propios | — |
| `GET` · `POST /mini-app-runtime/activity` | Actividad | — |
| `GET /mini-app-runtime/pack-resources` | Recursos instalados con la aplicación | — |
| `GET /mini-app-runtime/external-connections` | Conexiones externas y su estado | — |
| `POST /mini-app-runtime/external-connections/{key}/requests` | Pedir una llamada a un servicio externo | — |
| `GET /mini-app-runtime/external-connections/requests[/{id}]` · `POST …/requests/{id}/retry` | Historial, estado y reintento de las llamadas | — |
| `GET /knowledge-hub/directories/own` · `/shared` | Carpetas | Centro de conocimiento |
| `GET /knowledge-hub-api/documents/{folderId}/extractions` | Extracciones de una carpeta, con o sin subcarpetas | Centro de conocimiento |
| `GET /knowledge-hub/documents/{folderId}/files/{fileId}` | Enlace temporal a un archivo | Centro de conocimiento |
| `POST /knowledge-hub/documents/{folderId}/files` | Subir archivos | Centro de conocimiento |
| `GET /inbox/integrations` | Cuentas de correo conectadas | Bandeja Inteligente |
| `GET` · `PUT` · `DELETE /inbox/filter-rules/{id}` · `POST /inbox/{integrationId}/filter-rules` | Reglas que guardan correos en una carpeta | Bandeja Inteligente |
| `GET` · `POST /inbox/filter-rules/{id}/process` | Procesar los correos de una regla y consultar el avance | Bandeja Inteligente |
| `GET /consult-point/chat-ai/{chatId}/analysis` | Análisis de una conversación | Conversaciones (lectura) |
| `POST /consult-point/chat-ai/{chatId}/analysis/regenerate` | Regenerar el análisis | Conversaciones (creación) |
| `GET /contacts` · `/contacts/{id}` · `/contacts/{id}/image` | Personas | Contactos |
| `POST /contacts/mini-app/upsert` | Crear o actualizar personas por teléfono | Contactos (lectura y creación o actualización) |
| `GET /contacts/mini-app/allowed-options` | Etiquetas y tipos de contacto que puede asignar | Contactos |
| `GET /companies` · `/companies/{id}` · `/companies/{id}/members` · `/companies/{id}/image` | Entidades | Contactos |
| `POST /companies/mini-app/upsert` | Crear o actualizar entidades por identificador | Entidades (creación o actualización) |
| `POST /mini-app-runtime/whatsapp/messages` | Enviar una plantilla de WhatsApp | Mensajes de WhatsApp (envío) |
| `GET /mini-app-runtime/whatsapp/messages/{id}` | Estado de un mensaje enviado | Mensajes de WhatsApp |
| `GET /users` · `/users/{id}` | Usuarios de la organización | Usuarios |

### Rutas de una vista pública

Solo funcionan con la sesión de una [vista pública](/aplicaciones-integradas/desarrollar/vistas-publicas) y llevan `Authorization`, sin `X-Mini-App-Id`. Las rutas anteriores no aceptan esa sesión.

| Ruta | Para qué |
|---|---|
| `GET /mini-app-public-runtime/session` | Vista abierta |
| `POST /mini-app-public-runtime/models/{nombre}/query` · `/count` | Leer y contar registros |
| `POST /mini-app-public-runtime/models/{nombre}/records` | Crear un registro |

## Límites

| Concepto | Límite |
|---|---|
| Duración de la sesión | 30 minutos |
| Validez de un enlace a un archivo | 5 minutos |
| Paquete ZIP | 50 MB · 10 MB por archivo · 2.000 archivos |
| Subida de archivos | 150 MB por archivo · 6 por petición |
| Extracciones por página | 100 |
| Extracciones con subcarpetas | 200 carpetas · 20.000 extracciones |
| Registros propios por página | 500 (25 por defecto) |
| Condiciones de una búsqueda de registros | 10 · 50 valores en `in` · 100 caracteres en `contains` |
| Conteo de registros | Se detiene en 10.000 |
| Personas o entidades por petición de alta o actualización | 100 |
| Plantillas de WhatsApp | 20 envíos por minuto · clave única válida 24 horas |
| Vistas públicas | 10 por aplicación · 50 enlaces por vista |
| Visita a una vista pública | 5 envíos cada 10 minutos · 60 lecturas por minuto · 64 KB por envío |
| Llamadas a servicios externos | 50 pendientes por aplicación · 200 por organización · 60 por minuto |
| Cuerpo de una llamada a un servicio externo | 1 MB en JSON · 10 archivos de 10 MB, 25 MB en total |
| Reintentos manuales de una llamada | 3 |
| Mensajes a la plataforma | 30 por segundo |
| Actividad por consulta | 100 |
| Aplicaciones por carpeta | 7 |
| Elementos fijados en la barra lateral | 10 |
| Texto en el cuadro de mensaje | 65.000 caracteres |

## Códigos de respuesta

| Código | Significado habitual | Qué hacer |
|---|---|---|
| `401` | La sesión venció | Renovarla y repetir la petición una vez |
| `400` | Datos no válidos. Con `code`, la causa concreta | Corregir la petición; reintentar igual no sirve |
| `403` | Falta un permiso (`MINI_APP_PERMISSION_DENIED`), la ruta no está abierta a aplicaciones o el registro tiene acceso limitado (`MINI_APP_RECORD_ACCESS_DENIED`) | Mostrar la función como no disponible |
| `404` | El recurso no existe, no pertenece a la organización o la persona no tiene acceso a él | Tratarlo como inexistente |
| `409` | Según `code`: otra persona modificó el registro (`MINI_APP_RECORD_CONFLICT`), el esquema del modelo tiene un error (`MODEL_SCHEMA_UNUSABLE`) o la conexión externa no está lista (`failureCode`) | Releer y reintentar solo en el primer caso |
| `413` | El archivo o el cuerpo supera el tamaño permitido | Avisar antes de enviar |
| `422` | El registro no cumple el esquema del modelo | Corregir los campos indicados |
| `429` | Demasiadas peticiones. En las conexiones externas, la cabecera `Retry-After` indica cuánto esperar | Esperar y reintentar |
| `503` | Una llamada a un servicio externo no se pudo poner en cola | Reintentar en unos segundos |

Los códigos de las respuestas de cada tema están en [Datos propios](/aplicaciones-integradas/desarrollar/datos-propios#respuestas-que-conviene-manejar), [Conexiones externas](/aplicaciones-integradas/desarrollar/conexiones-externas#respuestas-y-fallos), [Enviar plantillas de WhatsApp](/aplicaciones-integradas/desarrollar/whatsapp#motivos-por-los-que-no-se-envía) y [Desarrollar una vista pública](/aplicaciones-integradas/desarrollar/vistas-publicas#respuestas-que-conviene-manejar).
