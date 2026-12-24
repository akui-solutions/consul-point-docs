---
id: whatsapp
title: Enviar plantillas de WhatsApp
sidebar_label: Enviar WhatsApp
sidebar_position: 7
description: Cómo una aplicación integrada de ConsulPoint envía una plantilla aprobada de WhatsApp a una persona, consulta si le llegó y evita envíos dobles.
---

# Enviar plantillas de WhatsApp

Una aplicación puede enviar una [plantilla aprobada](/conversaciones/canales-y-atencion-humana#iniciar-una-conversación-por-whatsapp-o-telegram) de WhatsApp a una persona: por ejemplo, para confirmar una plaza o avisar de una entrega. El mensaje queda en su conversación, con el nombre de la aplicación que lo envió.

Se envía de una en una: no hay envíos a una lista ni mensajes sin plantilla.

## Qué hace falta

- El permiso **Mensajes de WhatsApp** de la aplicación. Lo concede la organización; las aplicaciones del catálogo nunca lo traen con el envío activado. Ver [Permisos](/aplicaciones-integradas/administrar#permisos).
- Una conexión de WhatsApp activa, con agente y persona responsable. Si hay varias, la organización elige una en [Conexión de WhatsApp](/aplicaciones-integradas/administrar#conexión-de-whatsapp).

El permiso es de la aplicación: cualquier persona que pueda abrirla puede enviar desde ella, aunque su rol no incluya Integraciones.

## Enviar

```ts title="Confirmar una plaza"
const mensaje = await sessionFetch('/mini-app-runtime/whatsapp/messages', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    phone: '+34600111222',
    contactName: 'Laura',
    templateName: 'confirmacion_plaza',
    languageCode: 'es',
    variables: { '1': 'Laura', '2': 'Excel avanzado' },
    idempotencyKey: 'plaza-42-confirmada',
  }),
}).then(r => r.json());
```

| Campo | Contenido |
|---|---|
| `phone` o `contactId` | Obligatorio, solo uno de los dos. El teléfono lleva el prefijo del país. De un contacto se usa su WhatsApp y, si no tiene, su teléfono |
| `templateName` · `languageCode` | Obligatorios. Tal como están aprobados en Meta |
| `idempotencyKey` | Obligatorio. Clave única del aviso, hasta 200 caracteres. Ver [Evitar envíos dobles](#evitar-envíos-dobles) |
| `variables` | Valores del texto, por posición: `"1"`, `"2"`… |
| `headerVariables` | Valores del encabezado de texto, por posición |
| `buttonVariables` | Final del enlace de cada botón, por posición desde `"0"` |
| `headerMediaLink` | Enlace `https` público a la imagen, el vídeo o el documento del encabezado |
| `headerMediaFilename` | Opcional. Nombre del documento que ve la persona |
| `contactName` | Opcional. Nombre, si la persona todavía no existe |
| `leaveForAgent` | Opcional. `true` deja la conversación para una persona del equipo, con las respuestas automáticas apagadas |

Las variables y el archivo son obligatorios cuando la plantilla los lleva.

La respuesta es `201`:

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

## Consultar si llegó

```text
GET {apiBaseUrl}/mini-app-runtime/whatsapp/messages/{id}
```

Devuelve lo mismo, con el estado actual:

| `status` | Significado |
|---|---|
| `sent` | WhatsApp aceptó el mensaje. Todavía no significa que haya llegado |
| `delivered` | Llegó al teléfono |
| `read` | La persona lo leyó |
| `failed` | No se pudo entregar. La causa está en `failedReason` |

La aplicación solo puede consultar los mensajes que envió ella. Los demás responden `404`.

## Si la persona responde

- Contesta el agente de la conexión, si tiene activas las respuestas automáticas.
- Con `leaveForAgent: true`, la respuesta espera a una persona del equipo si llega en las 24 horas siguientes al último mensaje. Más tarde se abre una conversación nueva, que atiende el agente.

## Evitar envíos dobles

La `idempotencyKey` identifica el aviso, no la petición. Debe ser estable, como `plaza-42-confirmada`, y no un valor distinto en cada intento.

- Repetir la clave con los mismos datos durante 24 horas devuelve el primer mensaje, sin enviar otro.
- Si el envío se rechazó, la clave queda libre: se corrige el problema y se repite con la misma.
- Con `SEND_UNCONFIRMED` no se sabe si el mensaje salió, y la clave queda bloqueada 24 horas. Antes de enviarlo con otra, comprobar en la conversación si llegó.

## Motivos por los que no se envía

El motivo llega en `failureCode`. Los textos que ve la persona deben decidirse por ese valor, no por `message`.

| Respuesta | `failureCode` | Qué pasa |
|---|---|---|
| `400` | `INVALID_RECIPIENT` | Se enviaron `phone` y `contactId` a la vez, o ninguno |
| `400` | `INVALID_PHONE` | El teléfono no es válido o le falta el prefijo |
| `400` | `CONTACT_WITHOUT_PHONE` | El contacto no tiene teléfono |
| `404` | — | El contacto no existe |
| `409` | `CONTACT_OPTED_OUT` | La persona está [dada de baja](/conversaciones/canales-y-atencion-humana#baja-de-las-plantillas-de-whatsapp) de las plantillas |
| `400` | `TEMPLATE_NOT_FOUND` | No hay una plantilla aprobada con ese nombre e idioma |
| `400` | `TEMPLATE_NOT_SUPPORTED` | La plantilla usa algo que la plataforma no puede enviar. El detalle está en `unsupported` |
| `400` | `TEMPLATE_INPUT_MISSING` | Faltan datos de la plantilla. `missing` dice cuáles, por ejemplo `body.2` |
| `400` | `INVALID_HEADER_MEDIA` | Se envió un archivo y la plantilla no lo lleva |
| `400` | `NO_CONNECTION` | No hay conexión de WhatsApp, o se eliminó la elegida |
| `400` | `CONNECTION_NOT_CHOSEN` | Hay varias conexiones y la organización no eligió ninguna |
| `400` | `CONNECTION_INACTIVE` | La conexión elegida está desactivada |
| `400` | `CONNECTION_EXPIRED` | La conexión caducó y hay que reconectarla |
| `400` | `CONNECTION_NOT_READY` | La conexión no tiene agente o persona responsable |
| `403` | — | La aplicación no tiene el permiso, o está desactivado |
| `409` | `IDEMPOTENCY_KEY_REUSED` | La clave ya se usó para otro mensaje |
| `409` | `SEND_IN_PROGRESS` | Ese mensaje se está enviando |
| `502` · `409` | `SEND_UNCONFIRMED` | WhatsApp no confirmó el envío: pudo salir o no |
| `429` | — | Demasiadas peticiones, o el límite de mensajes de WhatsApp |
| `503` | — | No se envió nada. Se puede reintentar con la misma clave |

El límite es de **20 envíos por minuto** desde una misma conexión a internet.

## Buenas prácticas

:::tip Avisar de lo que falta
Cuando el fallo depende de la organización (`NO_CONNECTION`, `CONNECTION_NOT_CHOSEN`, `CONNECTION_EXPIRED`…), decir a la persona que un administrador tiene que revisar la conexión, en lugar de ofrecer reintentar.
:::

:::warning Solo mensajes esperados
Enviar únicamente avisos que la persona espera. Si WhatsApp recibe quejas, puede limitar el número de la organización.
:::
