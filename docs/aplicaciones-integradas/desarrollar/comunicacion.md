---
id: comunicacion
title: Comunicarse con la plataforma
sidebar_label: Comunicarse con la plataforma
sidebar_position: 6
description: Mensajes que una aplicación integrada intercambia con ConsulPoint para actualizar datos, navegar, abrir enlaces, mostrar un correo, crear contactos o seguir la conversación abierta.
---

# Comunicarse con la plataforma

La aplicación y ConsulPoint están en dominios distintos, por lo que solo se comunican mediante **mensajes** (`postMessage`). Con ellos la aplicación pide a la plataforma acciones que no puede hacer por sí misma.

## Cuatro reglas

1. **Enviar a la ventana contenedora con destino `'*'`**. El mensaje solo llega a ConsulPoint, que es quien muestra la aplicación.
2. **Marcar cada mensaje** con `source: 'aku-iframe'`. Sin esa marca, se ignora.
3. **Aceptar una respuesta solo si** viene de la ventana contenedora y lleva `source: 'aku-parent'`.
4. **No enviar nada fuera de ConsulPoint**: si la aplicación no está dentro de la plataforma, no hay a quién hablarle.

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

:::warning Dominio propio de la aplicación
No utilizar la dirección de la propia aplicación (`window.location.origin`) como destino de un mensaje ni para validar una respuesta: la plataforma está en otro dominio y el mensaje se perdería sin dar error.
:::

## Mensajes disponibles

| Mensaje | Para qué | Respuesta |
|---|---|---|
| `INVALIDATE_TAGS` | Avisar de que la aplicación cambió datos que la plataforma también muestra | — |
| `NAVIGATE` | Abrir una página de ConsulPoint | — |
| `OPEN_APP_SETTINGS` | Abrir la configuración de la propia aplicación | — |
| `OPEN_URL` | Abrir un enlace externo en una pestaña nueva | `OPEN_URL_RESULT` |
| `PREVIEW_EMAIL` | Mostrar un correo de la Bandeja Inteligente sobre la aplicación | `PREVIEW_EMAIL_RESULT` |
| `CREATE_CONTACT` | Abrir el formulario de nuevo contacto de la plataforma | `CREATE_CONTACT_RESULT` |
| `INSERT_MESSAGE_TEXT` | Escribir un texto en el cuadro de mensaje de la conversación abierta | — |
| `REFRESH_SESSION` | Renovar la sesión | `SESSION_REFRESHED` · `SESSION_REFRESH_FAILED` |

Los campos de cada mensaje están en la [Referencia](/aplicaciones-integradas/referencia).

### Actualizar los datos de la plataforma

```ts
sendToPlatform({
  type: 'INVALIDATE_TAGS',
  api: 'knowledgeHub',
  tags: [{ type: 'KnowledgeHub', id: folderId }],
});
```

### Abrir una página de ConsulPoint

```ts
sendToPlatform({ type: 'NAVIGATE', path: '/contacts/<id>' });
```

Solo se siguen las rutas que empiezan por la Bandeja Inteligente (`/smart-inbox`), Contactos (`/contacts`), Conversaciones (`/conversations`) o el Centro de Conocimiento (`/knowledge-hub`). Cualquier otra ruta se ignora. Al navegar, la aplicación se cierra. La página de destino comprueba el acceso de la persona como siempre.

### Abrir la configuración de la aplicación

```ts
sendToPlatform({ type: 'OPEN_APP_SETTINGS', section: 'connections' });
```

Abre la aplicación en **Configuración → Aplicaciones**: con `section: 'connections'`, en la pestaña **Conexiones**; sin `section`, en **General**. Sirve, por ejemplo, para que una persona configure una [conexión externa](/aplicaciones-integradas/desarrollar/conexiones-externas) que no está lista. Al navegar, la aplicación se cierra.

Quien no tiene acceso a **Aplicaciones** ve un aviso de acceso denegado, así que conviene ofrecer este botón con un texto que lo explique, por ejemplo «Pedir a un administrador que configure la conexión».

### Abrir un enlace externo

Una aplicación integrada **no puede abrir ventanas ni pestañas**. Para abrir un enlace, lo pide a la plataforma:

```ts
sendToPlatform({ type: 'OPEN_URL', url: 'https://ejemplo.com/documento' });
```

- Solo se abren direcciones `https`.
- Debe enviarse directamente desde el clic del usuario; de lo contrario, el navegador puede bloquear la pestaña.
- No sirve para abrir páginas de la propia aplicación: fuera de ConsulPoint no tienen sesión.

### Mostrar un correo

```ts
sendToPlatform({ type: 'PREVIEW_EMAIL', integrationId, messageId });
```

La plataforma abre el correo en un panel sobre la aplicación, sin salir de ella.

### Crear un contacto

La aplicación puede abrir el formulario de nuevo contacto de ConsulPoint sobre ella misma, con los datos que ya conoce. La persona los revisa y decide si lo guarda.

```ts
sendToPlatform({
  type: 'CREATE_CONTACT',
  requestId: 'contacto-1',
  prefill: { firstName: 'Laura', lastName: 'Méndez', phone: '+34600111222', email: 'laura.mendez@ejemplo.com' },
});
```

| Campo | Contenido |
|---|---|
| `requestId` | Lo elige la aplicación: letras, números, `-` y `_`, hasta 64 caracteres. La respuesta lo repite |
| `prefill` | Opcional. `firstName` y `lastName` (hasta 100 caracteres), `phone` (con prefijo internacional, por ejemplo `+34600111222`) y `email` |

La plataforma responde con varios `CREATE_CONTACT_RESULT` con el mismo `requestId`:

| `status` | Cuándo |
|---|---|
| `opened` | El formulario se abrió |
| `created` | La persona guardó el contacto. Incluye `contact` con `id`, `name`, `phone` y `email` |
| `cancelled` | La persona cerró el formulario sin guardar |
| `rejected` | No se abrió. `reason`: `invalid` (datos no válidos), `forbidden` (la persona no puede crear contactos) o `busy` (ya hay un formulario abierto) |

El contacto se crea con los permisos de la persona, no con los de la aplicación. Para crear o actualizar contactos sin formulario, ver [Llamar a la API](/aplicaciones-integradas/desarrollar/api-y-sesion#crear-y-actualizar-contactos).

### Escribir en la conversación

Disponible cuando la aplicación se abre en el panel lateral de Conversaciones:

```ts
sendToPlatform({ type: 'INSERT_MESSAGE_TEXT', chatId, text: 'Texto sugerido' });
```

El texto sustituye lo que hubiera en el cuadro de mensaje. La persona decide si lo envía.

## Mensajes desde la plataforma

Además de las respuestas, en el panel lateral de Conversaciones la plataforma avisa de los cambios de la conversación abierta sin recargar la aplicación:

| Mensaje | Campos | Cuándo llega |
|---|---|---|
| `CHAT_AI_RESPONSE_STATUS` | `chatId`, `aiResponseEnabled` | Al activar o desactivar las respuestas automáticas |
| `CHAT_CONTACT` | `chatId`, `contactId` | Al cargar la aplicación y cada vez que cambia el contacto vinculado. `contactId` es `null` si no hay ninguno |
| `CHAT_ACTIVITY` | `chatId`, `lastMessageAt` | Al cargar la aplicación y con cada mensaje nuevo. `lastMessageAt` es una fecha ISO 8601, o `null` si no hay mensajes |

```ts
onPlatformMessage('CHAT_CONTACT', ({ chatId, contactId }) => {
  if (chatId === getConfig().chatId) mostrarContacto(contactId);
});
```

Conviene comprobar que `chatId` es el de la conversación que muestra la aplicación.

## Buenas prácticas

:::tip Esperar con límite
Al esperar una respuesta, fijar un tiempo máximo y retirar la escucha cuando llegue la respuesta o se agote el tiempo.
:::

:::info Frecuencia
La plataforma descarta sin aviso los mensajes de una aplicación que envíe más de 30 por segundo. No enviar mensajes en bucle.
:::
