---
id: contexto
title: Contexto que recibe
sidebar_label: Contexto que recibe
sidebar_position: 2
description: Parámetros que ConsulPoint entrega a una aplicación integrada al abrirla, según el lugar desde el que se abre.
---

# Contexto que recibe

Al abrir una aplicación, ConsulPoint le entrega un objeto con todo lo que necesita saber: `window.MINI_APP_PARAMS`. Es la única fuente de contexto, y está disponible antes de que se ejecute el código de la aplicación.

## Parámetros comunes

| Parámetro | Valores | Contenido |
|---|---|---|
| `language` | `es` · `en` | Idioma del usuario |
| `theme` | `light` · `dark` | Tema visual activo |
| `token` | texto | Sesión temporal para llamar a la API |
| `apiBaseUrl` | dirección | Base de la API. No debe escribirse fija en el código |
| `miniAppId` | identificador | Identificador de la aplicación. No llega en una [vista pública](/aplicaciones-integradas/desarrollar/vistas-publicas#reconocer-el-modo-público) |

## Parámetros según el lugar

| Lugar donde se abre | Parámetro | Contenido |
|---|---|---|
| Inicio | `applicationId` | Identificador de la aplicación |
| Carpeta del Centro de Conocimiento | `folderId` | Carpeta abierta |
| Vista previa de un archivo | `id` | Extracción del archivo en pantalla |
| Conversaciones | `chatId` | Conversación abierta |
| Conversaciones | `aiResponseEnabled` | `"true"` o `"false"`, según estén activas las respuestas automáticas |
| Conversaciones | `contactId` | Contacto vinculado a la conversación, si lo hay |
| Conversaciones | `lastMessageAt` | Fecha del último mensaje (ISO 8601), si hay mensajes |
| Vista pública | `publicView` | Vista abierta desde un enlace, sin cuenta. Ver [Desarrollar una vista pública](/aplicaciones-integradas/desarrollar/vistas-publicas#reconocer-el-modo-público) |

Todos los valores son texto, salvo `publicView`, que es un objeto. Un parámetro que no corresponde al lugar no está presente.

## Cómo leerlo

Se recomienda centralizar la lectura en un único módulo y no acceder al objeto desde componentes o servicios:

```ts title="src/config.ts"
export function getConfig() {
  const params = window.MINI_APP_PARAMS ?? {};
  return {
    language: params.language ?? 'es',
    theme: params.theme ?? 'light',
    token: params.token ?? null,
    apiBaseUrl: params.apiBaseUrl ?? null,
    miniAppId: params.miniAppId ?? null,
    folderId: params.folderId ?? null,
    chatId: params.chatId ?? null,
  };
}
```

## Cuándo cambia

Si el usuario cambia de idioma, de tema, de carpeta o de conversación, ConsulPoint **vuelve a cargar la aplicación** con el contexto nuevo. Si la plataforma envía un contexto nuevo sin recargar, se dispara el evento opcional `mini-app-context` en `window`.

En el panel de Conversaciones, `aiResponseEnabled`, `contactId` y `lastMessageAt` son los valores **al abrir** la aplicación. Si cambian mientras está abierta (se activan las respuestas automáticas, se vincula un contacto o llega un mensaje), la aplicación no se recarga: recibe los mensajes `CHAT_AI_RESPONSE_STATUS`, `CHAT_CONTACT` y `CHAT_ACTIVITY`. Ver [Mensajes desde la plataforma](/aplicaciones-integradas/desarrollar/comunicacion#mensajes-desde-la-plataforma).

### Cómo llega el contexto

La aplicación se sirve desde un dominio propio, separado del de la plataforma. Al cargarse, avisa a ConsulPoint de que está lista y recibe el contexto; mientras tanto, sus scripts esperan, y se ejecutan en orden cuando `window.MINI_APP_PARAMS` ya existe. Por eso conviene evitar en el código:

- `document.write`;
- depender de que `document.readyState` sea `loading`;
- atributos `on…` en el HTML que llamen a funciones del propio código.

Por eso la aplicación no debe dar por hecho que su estado en memoria se conserva: lo que importe se guarda en la plataforma.

## Los cuatro estados de una pantalla

Toda pantalla debe contemplar estas situaciones y no quedar en blanco en ninguna:

| Estado | Cuándo ocurre |
|---|---|
| **Cargando** | Mientras se inicia o se consultan datos |
| **Sin contexto** | Falta un parámetro necesario, por ejemplo la carpeta |
| **Error** | Falló una consulta |
| **Vacío** | La consulta respondió, pero no hay datos |

El estado **Sin contexto** no es un error: es una situación normal que se explica con un mensaje claro, por ejemplo pidiendo elegir una carpeta.

## Buenas prácticas

:::warning El token
No guardar el `token` en el almacenamiento del navegador, no escribirlo en la consola y no incluirlo en direcciones.
:::

:::tip Idioma y tema
Aplicar el tema al iniciar y ofrecer todos los textos en español e inglés.
:::
