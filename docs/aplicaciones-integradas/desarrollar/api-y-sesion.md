---
id: api-y-sesion
title: Llamar a la API
sidebar_label: Llamar a la API
sidebar_position: 3
description: Cómo una aplicación integrada llama a la API de ConsulPoint. Cabeceras, renovación de la sesión, identidad del usuario, permisos, contactos, actividad y recursos instalados.
---

# Llamar a la API

La aplicación consulta y guarda datos de la organización a través de la API de ConsulPoint. Cada petición se identifica con la sesión temporal que recibió en el contexto.

## Cabeceras obligatorias

```text
Authorization: Bearer {token}
X-Mini-App-Id: {miniAppId}
```

La dirección se construye siempre a partir de `apiBaseUrl`. Conviene concentrar todas las peticiones en una sola función:

```ts title="src/services/api.ts"
import { getConfig } from '../config';

export async function sessionFetch(path: string, init: RequestInit = {}) {
  const { token, apiBaseUrl, miniAppId } = getConfig();
  return fetch(`${apiBaseUrl}${path}`, {
    ...init,
    headers: {
      Authorization: `Bearer ${token}`,
      'X-Mini-App-Id': miniAppId,
      ...(init.headers ?? {}),
    },
  });
}
```

## Renovar la sesión

La sesión dura **30 minutos**, pero la aplicación puede permanecer abierta mucho más. Cuando una petición responde `401`, la aplicación pide una sesión nueva a la plataforma y repite la petición una sola vez.

```mermaid
sequenceDiagram
    participant A as Aplicación
    participant P as ConsulPoint
    participant API as API

    A->>API: Petición
    API-->>A: 401 (sesión vencida)
    A->>P: REFRESH_SESSION
    P-->>A: SESSION_REFRESHED (sesión nueva)
    A->>API: La misma petición, con la sesión nueva
    API-->>A: Respuesta
```

Reglas:

- Una respuesta `401` significa que el servidor no hizo nada, por lo que repetir la petición es seguro incluso al guardar.
- Varias peticiones vencidas a la vez comparten una única renovación. Si se pide otra renovación en los 30 segundos siguientes, la plataforma devuelve la misma sesión.
- Si la plataforma responde `SESSION_REFRESH_FAILED`, o no responde en unos 8 segundos, se muestra un estado propio de **sesión expirada** que invite a abrir de nuevo la aplicación.
- La sesión nueva se conserva en memoria, nunca en el almacenamiento del navegador.

El formato de los mensajes está en [Comunicarse con la plataforma](/aplicaciones-integradas/desarrollar/comunicacion).

## Quién está usando la aplicación

Para atribuir acciones o mostrar el nombre de la persona, la identidad se consulta a la plataforma:

```text
GET {apiBaseUrl}/mini-apps/v2/{miniAppId}/session
```

```json
{ "userId": "…", "userName": "Ana García", "tenantId": "…", "miniAppId": "…" }
```

`userName` puede ser `null`. No debe obtenerse la identidad descifrando el token ni leyéndola de la dirección: esos valores pueden alterarse en el navegador.

## Permisos

Una aplicación solo accede a los recursos que tenga concedidos:

| Recurso | Operaciones posibles |
|---|---|
| **Centro de conocimiento** | Lectura · Creación · Actualización · Eliminación |
| **Bandeja inteligente** | Lectura · Creación · Actualización (también para lanzar la extracción de una regla) · Eliminación |
| **Conversaciones** | Lectura (consultar el análisis de una conversación) · Creación (regenerarlo) |
| **Contactos** | Lectura de personas y entidades · Creación y actualización, por separado para **Personas** y **Entidades**. Nunca eliminación |
| **Mensajes de WhatsApp** | Enviar plantillas · Consultar su estado. Ver [Enviar plantillas de WhatsApp](/aplicaciones-integradas/desarrollar/whatsapp) |
| **Usuarios** | Solo lectura |

La aplicación actúa **en nombre de la persona que la usa**: además del permiso de la aplicación, esa persona necesita acceso al recurso por su rol. Las excepciones son **Contactos** y **Mensajes de WhatsApp**, donde basta el permiso de la aplicación.

Consultar el análisis de una conversación lo genera si no existe, y consume créditos de IA de la organización.

Sin permiso, la API responde `403` con `code: MINI_APP_PERMISSION_DENIED`. Conviene tratarlo como «no disponible» y seguir funcionando con el resto, no como un error de pantalla completa.

Los permisos se conceden al [publicar](/aplicaciones-integradas/publicar) o al [administrar](/aplicaciones-integradas/administrar#permisos) la aplicación. Las [conexiones externas](/aplicaciones-integradas/desarrollar/conexiones-externas) y los [datos propios](/aplicaciones-integradas/desarrollar/datos-propios) no requieren ningún permiso.

## Crear y actualizar contactos

Con los permisos de creación o actualización sobre **Contactos**, la aplicación puede guardar personas identificadas por su teléfono. Las aplicaciones del catálogo nunca traen esos permisos activados: los activa quien administra la aplicación.

```text
POST {apiBaseUrl}/contacts/mini-app/upsert
```

```json
{
  "defaultCallingCode": "+34",
  "contacts": [
    { "phone": "600111222", "firstName": "Laura", "lastName": "Méndez", "tagIds": ["…"] }
  ]
}
```

| Campo | Contenido |
|---|---|
| `defaultCallingCode` | Opcional. Prefijo que se aplica a los teléfonos que no lo llevan |
| `contacts` | De 1 a 100 contactos. Cada uno con `phone` y, opcionalmente, `firstName`, `lastName`, `email`, `tagIds`, `contactTypeIds`, `removeTagIds` y `removeContactTypeIds` |

Reglas:

- Si el teléfono no es de nadie, se **crea** una persona: necesita permiso de creación y nombre o apellidos.
- Si es de una persona, se **actualiza** su ficha: necesita permiso de actualización. El nombre y el correo solo se rellenan si estaban vacíos; nunca se sobrescriben.
- Las etiquetas y los tipos se añaden sin quitar los que ya tiene; solo se quitan los indicados en `removeTagIds` y `removeContactTypeIds`.
- Solo se admiten las etiquetas y los tipos permitidos a la aplicación, que se consultan con `GET {apiBaseUrl}/contacts/mini-app/allowed-options`. Ver [Tipos de contacto y etiquetas](/aplicaciones-integradas/administrar#tipos-de-contacto-y-etiquetas).
- Si los contactos nuevos no caben en el límite de la suscripción, no se crea ninguno; las actualizaciones sí se aplican.

La respuesta es `200` aunque falle algún contacto, con `created`, `updated` y `failed`. Cada fallo indica su posición (`index`) y un `code`, por ejemplo `INVALID_PHONE`, `CANNOT_CREATE`, `TAG_NOT_ALLOWED`, `EMAIL_TAKEN` o `PLAN_LIMIT_REACHED`.

Contactos no está disponible dentro de un espacio de trabajo.

### Crear y actualizar entidades

Con los permisos de creación o actualización sobre **Entidades**, la aplicación puede guardar empresas u organizaciones, por ejemplo las de un ERP o una hoja de cálculo.

```text
POST {apiBaseUrl}/companies/mini-app/upsert
```

```json
{
  "defaultCallingCode": "+34",
  "companies": [
    { "externalId": "00123", "legalName": "Distribuciones Norte S.L.", "phone": "983000112" }
  ]
}
```

| Campo de cada entidad | Contenido |
|---|---|
| `companyId` | Identificador en ConsulPoint. Si se envía, se actualiza esa entidad; nunca se crea |
| `externalId` | Identificador en el sistema de la organización, siempre como texto y hasta 100 caracteres. Distingue mayúsculas y no se puede repetir |
| `legalName` | Nombre legal. Obligatorio para crear |
| `tradeName` · `email` · `phone` | Nombre comercial, correo y teléfono principales |
| `address` | Dirección principal: `label`, `street`, `city`, `state`, `postalCode` y `countryCode` (dos letras, como `ES`) |
| `contactTypeIds` · `tagIds` | Tipos y etiquetas permitidos a la aplicación. La lista enviada sustituye a la actual, sin tocar los que la aplicación no puede asignar |
| `allowDuplicate` | `true` crea la entidad aunque se parezca a otra |

De 1 a 100 entidades por petición. La plataforma busca primero por `companyId` y después por `externalId`; si no la encuentra por `externalId`, la crea.

:::warning Aquí los datos sí se sustituyen
A diferencia de las personas, un valor nuevo reemplaza al guardado, y `null` o un texto vacío **lo borra**. Los campos que no se envían no cambian. Al importar una hoja de cálculo, omitir las celdas vacías. La dirección se sustituye entera.
:::

La respuesta tiene la misma forma que la de personas. Estos son los fallos más habituales en `failed`:

| `code` | Qué pasa | Qué hacer |
|---|---|---|
| `POSSIBLE_DUPLICATE` | Ya hay una entidad con el mismo nombre legal y sin identificador externo. Suele venir en `detail` | Preguntar a la persona. Si es la misma, repetir con `companyId`; si es otra, con `allowDuplicate: true` |
| `NAME_REQUIRED` | Habría que crearla y falta `legalName` | Completar el nombre |
| `EXTERNAL_ID_TAKEN` | Otra entidad ya usa ese identificador externo | Revisar el identificador |
| `EMAIL_TAKEN` · `PHONE_TAKEN` | El correo o el teléfono son de otra ficha | Revisar el dato |
| `CANNOT_CREATE` · `CANNOT_UPDATE` | Falta ese permiso | Mostrar la acción como no disponible |
| `TAKEN_CONCURRENTLY` | Otra petición guardó el mismo dato a la vez | Reintentar esa entidad |

Un formato no válido, como un `externalId` numérico o un país que no existe, rechaza la petición **entera** con `400`. Conviene validar las filas antes de enviarlas.

Para que sea la persona quien revise y guarde el contacto, ver el mensaje [`CREATE_CONTACT`](/aplicaciones-integradas/desarrollar/comunicacion#crear-un-contacto).

## Registrar actividad

La aplicación puede dejar constancia de quién hizo qué. La fecha y la persona las pone el servidor.

```text
POST {apiBaseUrl}/mini-app-runtime/activity
```

```json
{
  "recordId": "pedido-1042",
  "modelName": "pedido-revisado",
  "action": "ORDER_CONFIRMED",
  "changes": [{ "field": "estado", "before": "pendiente", "after": "confirmado" }]
}
```

| Campo | Contenido |
|---|---|
| `recordId` | Registro al que se refiere, hasta 200 caracteres |
| `modelName` | Modelo del registro. Obligatorio si la aplicación tiene algún modelo con acceso limitado; recomendable siempre |
| `action` | Qué pasó: letras, números y `_ . : -`, hasta 100 caracteres |
| `changes` | Opcional. Hasta 50 cambios `{ field, before, after }`, con valores de texto, número, booleano o `null` |

La actividad de un registro se consulta con `GET {apiBaseUrl}/mini-app-runtime/activity?recordId=…&modelName=…`, hasta 100 por página. Un administrador la revisa en la pestaña **Actividad** de la aplicación.

Si el modelo tiene [acceso limitado](/aplicaciones-integradas/desarrollar/datos-propios#registros-con-acceso-limitado), la persona solo puede registrar y consultar la actividad de los registros que ve; si no, la respuesta es `404`. Si la aplicación tiene algún modelo con acceso limitado y falta `modelName`, la respuesta es `400` con `code: MINI_APP_ACTIVITY_MODEL_REQUIRED`, salvo para quien administra aplicaciones.

Las entradas no se pueden modificar. Conviene registrar solo los datos necesarios para entender el cambio.

## Recursos instalados con la aplicación

Una aplicación del catálogo puede crear carpetas, extractores y esquemas al instalarse. Para conocer su identificador actual en la organización, sin pedirlo a la persona:

```text
GET {apiBaseUrl}/mini-app-runtime/pack-resources
```

Cada recurso trae su `packResourceId` (estable entre versiones), su `type` (`FOLDER`, `MICROAGENT` o `SCHEMA`), su `status` y, si está disponible, `resource` con el `id` y el `name` actuales. Un recurso no disponible trae el motivo en `reason`: `DELETED` (se eliminó), `UNLINKED` (la carpeta se desvinculó de la aplicación o el esquema cambió) o `NOT_INSTALLED`. En una aplicación propia, la lista está vacía.

## Buenas prácticas

:::warning Frecuencia de las peticiones
La API limita el número de peticiones por intervalo. Ante una respuesta `429`, esperar y reintentar; evitar consultas en bucle.
:::
