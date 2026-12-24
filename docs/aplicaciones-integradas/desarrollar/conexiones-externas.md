---
id: conexiones-externas
title: Conexiones externas
sidebar_label: Conexiones externas
sidebar_position: 6
description: Cómo una aplicación integrada de ConsulPoint se comunica con servicios externos a través de la plataforma, sin conocer las credenciales de la organización.
---

# Conexiones externas

Una aplicación puede comunicarse con servicios externos, por ejemplo el sistema de pedidos o de facturación de la organización. No los llama directamente: le pide la llamada a ConsulPoint, que añade los datos de acceso de la organización y la envía. La aplicación nunca conoce esos datos.

```mermaid
sequenceDiagram
    participant A as Aplicación
    participant P as ConsulPoint
    participant S as Servicio externo

    A->>P: Llamada a la conexión «pedidos»
    P->>S: La misma llamada, con los datos de acceso de la organización
    S-->>P: Respuesta
    P-->>A: Resultado de la petición
```

El trabajo se reparte así:

| Quién | Qué hace |
|---|---|
| Quien desarrolla la aplicación | Declara la conexión: el servicio, su dirección y el tipo de autenticación |
| La organización | Introduce sus datos de acceso en la pestaña **Conexiones**. Ver [Conexiones](/aplicaciones-integradas/administrar#conexiones) |
| La aplicación | Pide las llamadas con su sesión |

## Declarar una conexión

En una aplicación **Propia**, las conexiones se declaran en la pestaña **Conexiones** de la aplicación, con **Añadir conexión**. En una aplicación del catálogo, se entregan al publicarla. Ver [Publicar](/aplicaciones-integradas/publicar#publicar-en-el-catálogo).

<Screenshot src="/img/aplicaciones-integradas/conexion-declarar.png" alt="Diálogo Añadir conexión de una aplicación en ConsulPoint" caption="Diálogo Añadir conexión, con un servicio de ejemplo" maxWidth={520} />

| Campo | Contenido |
|---|---|
| **Nombre del servicio** | Nombre visible, hasta 100 caracteres |
| **Identificador** | Lo usa la aplicación para llamar al servicio. Minúsculas, números y guiones, hasta 64 caracteres. **No se puede cambiar después** |
| **Descripción** | Para qué se usa. Se muestra a quien instala y configura la aplicación |
| **Autenticación** | **Sin credenciales**, **Usuario y contraseña** o **Clave de API** |
| **Dirección** | **Dirección fija**, que se escribe ahora, o **Dirección configurable**, que cada organización indica al introducir sus datos de acceso |
| **Dirección del servicio** | Con dirección fija. Debe empezar por `https://` y no llevar usuario, parámetros ni `#` |
| **Cabecera HTTP de la clave** | Con clave de API. Nombre de la cabecera en la que se envía, por ejemplo `X-Api-Key`. No se admiten cabeceras reservadas como `Authorization` |
| **Ruta para probar la conexión** | En **Opciones avanzadas**. Ruta que usa **Probar conexión**, por ejemplo `/status`. Si falta, se prueba la dirección del servicio |

Un servicio **Sin credenciales** necesita una dirección fija.

:::warning Cambiar una conexión ya configurada
Cambiar la autenticación, la dirección o la cabecera de la clave borra los datos de acceso guardados por la organización, y las llamadas pendientes fallan. Eliminar la conexión también hace fallar sus llamadas pendientes.

En una aplicación del catálogo ocurre lo mismo al actualizar a una versión que cambia la autenticación, el tipo de dirección o la cabecera. Si solo cambia la dirección, los datos se conservan y la organización tiene que confirmarla.
:::

## Consultar las conexiones

Las rutas de esta página parten de `{apiBaseUrl}/mini-app-runtime/external-connections` y llevan las [cabeceras de la sesión](/aplicaciones-integradas/desarrollar/api-y-sesion#cabeceras-obligatorias). No requieren ningún permiso de la aplicación.

```text
GET /mini-app-runtime/external-connections
```

```json
[
  { "key": "pedidos", "name": "Sistema de pedidos", "description": null, "authType": "BASIC", "status": "NOT_CONFIGURED" }
]
```

| `status` | Significado | ¿Se puede llamar? |
|---|---|---|
| `READY` | Lista para usar. También si la organización guardó los datos de acceso y todavía no los comprobó | Sí |
| `NOT_CONFIGURED` | La organización no introdujo sus datos de acceso | No |
| `CREDENTIALS_INVALID` | El servicio rechazó los datos de acceso | No |
| `URL_CHANGED` | La dirección del servicio cambió y la organización debe confirmarla | No |

Conviene consultarlas al iniciar y, si una conexión no está lista, desactivar la función que la usa y ofrecer un botón que lleve a configurarla con el mensaje `OPEN_APP_SETTINGS`. Ver [Comunicarse con la plataforma](/aplicaciones-integradas/desarrollar/comunicacion#abrir-la-configuración-de-la-aplicación).

## Pedir una llamada

```ts title="Enviar un pedido al servicio externo"
const peticion = await sessionFetch('/mini-app-runtime/external-connections/pedidos/requests', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    method: 'POST',
    path: '/orders',
    body: { cliente: 'C-42', importe: 120 },
    idempotencyKey: 'pedido-P-1042-alta',
  }),
}).then(r => r.json());
```

| Campo | Contenido |
|---|---|
| `method` | `GET`, `POST`, `PUT`, `PATCH` o `DELETE` |
| `path` | Ruta dentro de la dirección del servicio: con `https://api.ejemplo.com/v1`, `/orders` llama a `/v1/orders`. Hasta 2.048 caracteres, sin `?` ni `..` |
| `query` | Parámetros de la dirección, hasta 50. Van aquí, nunca en `path` |
| `headers` | Cabeceras adicionales, hasta 20 |
| `body` | Cuerpo JSON, hasta 1 MB. No se admite con `GET` |
| `idempotencyKey` | Obligatorio. Clave única de la operación, hasta 200 caracteres |

### Cómo llega el resultado

| Método | Respuesta | Qué hacer |
|---|---|---|
| `GET` | `200` con el resultado ya disponible | Revisar `status`: puede ser `SENT` o `FAILED` |
| Los demás | `202` con la petición en `PENDING` | Consultar `GET …/requests/{id}` cada pocos segundos hasta que deje de estar en `PENDING` |

Si el servicio no responde o devuelve un error temporal, la plataforma reintenta sola hasta cinco veces durante unos minutos. Después, la petición queda en `FAILED`. Un `GET` no se reintenta solo.

La petición devuelta incluye:

| Campo | Contenido |
|---|---|
| `id` | Identificador de la petición |
| `status` | `PENDING`, `SENT` (el servicio respondió correctamente) o `FAILED` |
| `responseStatus` | Código HTTP que devolvió el servicio |
| `responseBody` | Respuesta del servicio, en JSON o texto. Se recorta a 1 MB |
| `responseFile` | Si el servicio devolvió un archivo: enlace temporal de 5 minutos, que se abre sin cabeceras |
| `responseHeaders` | Algunas cabeceras de la respuesta, como `content-type`, `location` o `etag` |
| `responseLocation` | La cabecera `location` convertida en `path` y `query`, lista para otra llamada a la misma conexión |
| `failureCode` · `failureMessage` | Causa del fallo |
| `manualRetriesLeft` | Reintentos manuales que quedan |

### Enviar archivos

Para enviar archivos, la petición se hace como `multipart/form-data`: `method`, `path` e `idempotencyKey` como campos de texto, `query` y `headers` como texto JSON, y los archivos con el nombre de campo que espera el servicio. Hasta 10 archivos de 10 MB, y 25 MB entre todos.

Si el servicio espera el contenido del archivo directamente como cuerpo, y no un formulario, se añade el campo `bodyMode: RAW` y se envía un único archivo.

### Cabeceras que no se pueden enviar

La plataforma rechaza con `400` las cabeceras que pueden suplantar la autenticación o la dirección: `Authorization`, `Cookie`, `Host`, `X-Forwarded-*`, `Idempotency-Key`, la cabecera de la clave de la conexión y cualquiera cuyo nombre contenga `auth`, `token`, `api-key`, `secret`, `password`, `session` o `signature`, entre otras.

### La clave de la operación

La `idempotencyKey` evita enviar dos veces la misma operación, por ejemplo tras un corte de red:

- Si la misma persona repite una clave ya usada en la aplicación, la plataforma devuelve la petición existente y no vuelve a llamar al servicio, **aunque cambie el contenido**.
- Hay que usar una clave distinta para cada operación, por ejemplo `pedido-P-1042-alta`.
- El servicio la recibe en la cabecera `Idempotency-Key`, también en los reintentos.

## Historial y reintentos

| Ruta | Para qué |
|---|---|
| `GET …/requests?page=&limit=&status=&connectionKey=` | Historial, de la más reciente a la más antigua. Hasta 100 por página |
| `GET …/requests/{id}` | Estado de una petición |
| `POST …/requests/{id}/retry` | Volver a enviar una petición en `FAILED`, con la misma clave |

Cada persona solo ve y reintenta **sus propias peticiones**. Una petición de otra persona responde `404`.

Una petición admite hasta **3 reintentos manuales**. Agotados, el reintento responde `409` con `failureCode: RETRY_LIMIT_REACHED` y hay que pedir una llamada nueva con otra clave. Conviene desactivar el botón de reintento cuando `manualRetriesLeft` llegue a `0`.

## Respuestas y fallos

| Respuesta | Significado | Qué hacer |
|---|---|---|
| `400` | Datos no válidos, una cabecera no permitida o una ruta fuera del servicio | Corregir la petición |
| `403` | La llamada no se hizo con la sesión de la aplicación | Usar la sesión recibida en el contexto |
| `404` | No existe una conexión con ese identificador, o la petición no es de esa persona | Revisar el identificador |
| `409` | La conexión no está lista: el cuerpo trae `status` y `failureCode` | Desactivar la función y llevar a la configuración |
| `413` | El cuerpo o los archivos superan el tamaño permitido | Avisar antes de enviar |
| `429` | Demasiadas peticiones o pendientes. La cabecera `Retry-After` indica cuántos segundos esperar | Esperar ese tiempo y reintentar |
| `503` | La petición no se pudo poner en cola | Reintentar en unos segundos |

Cuando una petición termina en `FAILED`, `failureCode` indica la causa:

| `failureCode` | Causa |
|---|---|
| `NOT_CONFIGURED` | La organización no introdujo sus datos de acceso, o los borró |
| `CREDENTIALS_REJECTED` | El servicio rechazó los datos de acceso |
| `URL_CHANGED` | La dirección del servicio cambió y falta confirmarla |
| `URL_NOT_ALLOWED` | La ruta sale de la dirección del servicio |
| `REJECTED_BY_SERVICE` | El servicio respondió con un error distinto de `401`, o con una redirección, que no se sigue. `responseStatus` y `responseBody` traen el detalle |
| `SERVICE_UNAVAILABLE` | El servicio no respondió tras los reintentos |
| `REQUEST_TOO_LARGE` | El archivo enviado como cuerpo supera 10 MB |
| `RESPONSE_TOO_LARGE` | La respuesta del servicio supera 10 MB |
| `CONNECTION_REMOVED` | La conexión se eliminó o la aplicación se desinstaló |

Los textos que ve la persona deben decidirse por `failureCode`, no por `failureMessage`.

## Llamadas directas desde el navegador

Solo las conexiones **Sin credenciales** y con **Dirección fija** se pueden llamar directamente con `fetch`, y solo si el servicio acepta llamadas desde el navegador (CORS). Las demás pasan siempre por la plataforma.

Cualquier otra dirección externa puede quedar bloqueada por el navegador. Ver [Seguridad del contenido](/aplicaciones-integradas/como-funcionan#seguridad-del-contenido).

## Límites

Valores actuales, iguales para todas las organizaciones:

| Concepto | Límite |
|---|---|
| Peticiones pendientes por aplicación | 50 |
| Peticiones pendientes por organización | 200 |
| Peticiones por minuto de una aplicación | 60 |
| Reintentos manuales por petición | 3 |
| Cuerpo JSON | 1 MB |
| Archivos | 10 por petición · 10 MB cada uno · 25 MB en total |
| Respuesta del servicio | 10 MB. En `responseBody` se guarda hasta 1 MB |

## Buenas prácticas

:::tip Un estado para cada caso
Mostrar «enviando» mientras la petición está en `PENDING`, el resultado cuando pasa a `SENT` y un mensaje con la causa cuando queda en `FAILED`.
:::

:::warning No reintentar en bucle
Ante un `429`, esperar lo que indica `Retry-After`. Ante un `409`, reintentar no sirve: la organización tiene que revisar la conexión.
:::
