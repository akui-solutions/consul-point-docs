---
id: vistas-publicas
title: Desarrollar una vista pública
sidebar_label: Vistas públicas
sidebar_position: 8
description: Cómo preparar una pantalla de una aplicación integrada de ConsulPoint para que la abran personas sin cuenta. Declaración, contexto, lectura y creación de registros, seguimiento, límites y errores.
---

# Desarrollar una vista pública

Una vista pública es una pantalla de la aplicación que se abre desde un enlace, sin cuenta en ConsulPoint: un formulario, un catálogo o una reserva. Esta página explica cómo prepararla. Para activarla y crear enlaces, ver [Vistas públicas](/aplicaciones-integradas/vistas-publicas).

Solo las tienen las aplicaciones **Del catálogo**. Hoy no permiten subir ni descargar archivos, ni incrustar la pantalla en otra web.

```mermaid
sequenceDiagram
    participant V as Visitante
    participant P as Página pública
    participant A as Aplicación
    participant API as API

    V->>P: Abre el enlace
    P->>A: Carga la aplicación con el contexto público
    A->>API: Lee lo que la vista permite
    V->>A: Envía el formulario
    A->>API: Crea el registro
    API-->>A: Campos permitidos y código de seguimiento
```

## Declarar la vista

Las vistas se entregan al [publicar en el catálogo](/aplicaciones-integradas/publicar#publicar-en-el-catálogo). Hasta 10 por aplicación. Cada una dice qué pantalla abre y qué puede hacer quien la visita:

```json title="Declaración de una vista"
{
  "key": "inscripcion",
  "name": "Inscripción a cursos",
  "description": "Formulario para elegir una convocatoria y pedir plaza",
  "route": "/publico/inscripcion",
  "linkFields": [
    { "key": "sede", "label": "Sede", "required": true }
  ],
  "permissions": {
    "read": [
      {
        "model": "convocatorias",
        "fields": ["curso", "fecha", "plazas"],
        "filter": [{ "field": "publicada", "op": "eq", "value": true }]
      }
    ],
    "count": [{ "model": "inscripciones", "fields": ["convocatoria"] }],
    "create": [
      {
        "model": "inscripciones",
        "fields": ["convocatoria", "nombre", "correo"],
        "returnFields": ["convocatoria"],
        "trackingFields": ["convocatoria", "estado"]
      }
    ]
  }
}
```

| Campo | Contenido |
|---|---|
| `key` | Identificador, en minúsculas, con números y guiones. Hasta 50 caracteres |
| `name` · `description` | Lo que ve la organización. `name`, hasta 100 caracteres; `description`, opcional, hasta 500 |
| `route` | Ruta de la pantalla dentro de la aplicación. Empieza por `/`, hasta 255 caracteres |
| `linkFields` | Opcional. Hasta 10 campos que rellena cada enlace, como la sede. La organización los ve como **Datos automáticos** |
| `permissions` | Qué se puede leer (`read`), contar (`count`) y crear (`create`), modelo a modelo. Al menos una entrada |

Dentro de `permissions`:

| Campo | Contenido |
|---|---|
| `read[].fields` · `count[].fields` | Hasta 30 campos del modelo que la consulta puede devolver o usar en sus condiciones |
| `read[].filter` · `count[].filter` | Opcional. Hasta 10 condiciones fijas (`eq`, `ne` o `in`) que se aplican siempre |
| `create[].fields` | Obligatorio. Hasta 30 campos que puede rellenar quien visita la vista. Lo demás que envíe se descarta |
| `create[].returnFields` | Opcional. Campos del registro que se devuelven al crearlo |
| `create[].trackingFields` | Opcional. Campos que la persona podrá consultar después. Ver [Seguimiento](#seguimiento-del-registro) |

Los campos de `linkFields` deben existir en todos los modelos de `create` y no pueden estar en `create[].fields`: solo los rellena el enlace.

:::warning Todo lo declarado es público
Cualquiera con el enlace puede leer los campos de `read`. No declarar datos internos ni personales, y limitar los registros con `filter`.
:::

## Reconocer el modo público

La aplicación es la misma. En una vista pública, `window.MINI_APP_PARAMS` trae `publicView`:

| Parámetro | Contenido |
|---|---|
| `publicView.key` | Vista abierta |
| `publicView.route` | Pantalla que hay que mostrar al iniciar. La aplicación navega a ella con su propio enrutador |
| `publicView.params` | Parámetros que llevaba el enlace, por ejemplo `?ref=boletin` |
| `publicView.trackingUrlBase` | Dirección base de los enlaces de [seguimiento](#seguimiento-del-registro) |
| `token` | Sesión pública. No es la de una persona usuaria |
| `apiBaseUrl` · `language` · `theme` | Igual que en la plataforma |

No llegan `miniAppId` ni los parámetros de carpeta, archivo o conversación.

```ts title="src/config.ts"
const { publicView } = window.MINI_APP_PARAMS ?? {};

export const isPublic = Boolean(publicView);
export const initialRoute = publicView?.route ?? '/';
```

`publicView.params` lo controla quien abre el enlace. Sirve para preseleccionar una opción, nunca para decidir permisos ni valores importantes: para eso están los `linkFields`.

## Llamar a la API

Las rutas parten de `{apiBaseUrl}/mini-app-public-runtime` y solo llevan una cabecera:

```text
Authorization: Bearer {token}
```

No se envía `X-Mini-App-Id`. Con la sesión pública no funciona ninguna otra ruta de la API.

| Ruta | Para qué |
|---|---|
| `GET /session` | Qué vista está abierta: `{ view, miniApp }` |
| `POST /models/{nombre}/query` | Leer registros |
| `POST /models/{nombre}/count` | Contar registros |
| `POST /models/{nombre}/records` | Crear un registro |

### Leer y contar

El cuerpo y la respuesta son los de [Buscar y contar](/aplicaciones-integradas/desarrollar/datos-propios#buscar-y-contar), con dos diferencias:

- Solo se pueden usar los campos declarados en la vista, también en `where` y `sort`.
- Las condiciones de `filter` se suman siempre a las de la consulta.

### Crear un registro

```ts title="Enviar el formulario"
const { token, apiBaseUrl, publicView } = window.MINI_APP_PARAMS;

const respuesta = await fetch(
  `${apiBaseUrl}/mini-app-public-runtime/models/inscripciones/records`,
  {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${token}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      data: { convocatoria: 'excel-enero', nombre: 'Laura', correo: 'laura@example.com' },
    }),
  },
);
```

La respuesta es `201`, solo con los `returnFields` y, si la vista declara `trackingFields`, el código de seguimiento:

```json
{ "convocatoria": "excel-enero", "_trackingCode": "…" }
```

- De `data` solo se guardan los campos de `create[].fields`. El resto se descarta sin error.
- Después se añaden los datos automáticos del enlace.
- Con **Validación estricta**, el registro completo debe cumplir el esquema. Los campos obligatorios que no rellena el formulario tienen que venir del enlace.
- El identificador del registro no se devuelve.

La plataforma añade a cada registro `publicOrigin`, con la vista (`viewKey`) y el enlace (`linkId`) de los que llegó. La aplicación puede leerlo dentro de la plataforma para distinguir esos registros, pero no puede escribirlo.

## Seguimiento del registro

Con `trackingFields`, la respuesta trae `_trackingCode`. La aplicación compone con él un enlace y se lo muestra a la persona, que podrá abrirlo cuando quiera sin cuenta:

```ts
const { _trackingCode } = await respuesta.json();
const enlace = `${publicView.trackingUrlBase}/${encodeURIComponent(_trackingCode)}`;
```

- La página muestra el valor **actual** de los `trackingFields`, también de los que rellena después la organización, como el estado.
- El código no caduca y no se puede anular uno solo. Declarar únicamente lo que pueda ver cualquiera que tenga el enlace.
- El código se trata como un texto cerrado: no hay que interpretarlo ni guardarlo en el navegador.

## Renovar la sesión

La sesión pública dura **30 minutos**. Ante un `401`, la aplicación pide otra con `REFRESH_SESSION`, igual que [dentro de la plataforma](/aplicaciones-integradas/desarrollar/api-y-sesion#renovar-la-sesión).

## Límites

| Concepto | Límite |
|---|---|
| Envíos por visita y vista | 5 cada 10 minutos |
| Lecturas y conteos por visita y vista | 60 por minuto |
| Tamaño de un envío | 64 KB |
| Consultas de un mismo código de seguimiento | 30 por minuto |
| Parámetros del enlace | 20, de hasta 500 caracteres |

Los tres primeros son los valores actuales y pueden cambiar. Todo intento de envío cuenta, aunque después falle: conviene validar el formulario antes de enviarlo.

## Respuestas que conviene manejar

| Respuesta | `code` | Significado | Qué hacer |
|---|---|---|---|
| `400` | `MINI_APP_FIELD_QUERY_INVALID` | La consulta usa un campo no declarado | Corregir la consulta; reintentar no sirve |
| `401` | — | La sesión venció | Renovarla y repetir la petición una vez |
| `403` | `MINI_APP_PUBLIC_VIEW_FORBIDDEN` | La vista no permite esa operación sobre ese modelo | Revisar la declaración |
| `404` | — | El enlace dejó de estar disponible, o el modelo no existe | Mostrar que el enlace no está disponible |
| `409` | `MODEL_SCHEMA_UNUSABLE` | El esquema del modelo tiene un error | Mostrar un mensaje general; reintentar no sirve |
| `413` | `MINI_APP_PUBLIC_PAYLOAD_TOO_LARGE` | El envío supera el tamaño permitido (`maxBytes`) | Pedir que se acorte |
| `422` | — | El registro no cumple el esquema | Revisar los datos del formulario |
| `429` | `MINI_APP_PUBLIC_SUBMIT_LIMIT_REACHED` · `MINI_APP_PUBLIC_READ_LIMIT_REACHED` | Demasiados envíos o lecturas | Esperar los segundos de `retryAfterSeconds` |

## Al publicar una versión nueva

- Si cambian `permissions` o `linkFields`, la vista **se desactiva** en cada organización al actualizar, hasta que alguien la revise y la active.
- Si la vista desaparece, sus enlaces se eliminan.
- Si se quitan los `trackingFields`, los códigos ya entregados dejan de funcionar.

## Buenas prácticas

:::tip Dos pantallas en una aplicación
Separar la parte pública de la interna desde el inicio: con `publicView` presente, no cargar menús ni consultas que necesiten la sesión normal.
:::

:::warning Nada en el navegador
No guardar el `token`, el código de seguimiento ni los datos del formulario en el almacenamiento del navegador: el equipo puede ser compartido.
:::
