---
id: datos-propios
title: Datos propios
sidebar_label: Datos propios
sidebar_position: 4
description: Modelos de datos de una aplicación integrada en ConsulPoint. Cómo definirlos y cómo leer, buscar, contar y guardar registros propios.
---

# Datos propios

Una aplicación no tiene base de datos propia. Para conservar registros (pedidos revisados, incidencias, ajustes) utiliza **modelos**: colecciones de datos que ConsulPoint guarda por ella.

## Qué es un modelo

| Elemento | Contenido |
|---|---|
| **Nombre** | Identificador de la colección, en minúsculas con guiones (`pedido-revisado`). Hasta 60 caracteres. No se puede cambiar después |
| **Etiqueta** | Nombre legible |
| **Descripción** | Qué guarda la colección |
| **JSON Schema** | Forma de cada registro (opcional) |
| **Validación estricta** | Si está activa, los registros que no cumplen el esquema se rechazan |
| **Campo de acceso** | Opcional. Campo del registro cuyo valor decide quién puede verlo y modificarlo |

Los modelos se definen en la pestaña **Modelos de datos** de la aplicación, con **Añadir modelo**. Deben existir **antes** de que la aplicación intente usarlos. La forma de definirlos desde la pantalla se explica en [Modelos y acceso a los datos](/aplicaciones-integradas/modelos-y-acceso-a-los-datos).

En una aplicación **Del catálogo**, los modelos los define quien la publicó y no se pueden modificar.

## A quién pertenecen los datos

- Los datos son de **cada organización**: una organización nunca ve los de otra.
- Si el modelo **no** tiene campo de acceso, todas las personas que usan la aplicación ven los mismos registros.
- Si lo tiene, cada persona solo alcanza los registros cuyos valores le concedió un administrador. Ver [Registros con acceso limitado](#registros-con-acceso-limitado).
- Al **desinstalar** una aplicación del catálogo, sus datos se eliminan y no se recuperan al reinstalarla.
- Al **eliminar un modelo**, se eliminan todos sus registros.

## Leer y guardar

Todas las rutas parten de `/mini-apps/{miniAppId}/models/{nombre}/data`.

| Operación | Método y ruta | Notas |
|---|---|---|
| Listar | `GET …/data?limit=` | Hasta 500 por página (25 por defecto). La respuesta trae `bookmark` para pedir la página siguiente |
| Buscar | `POST …/data/query` | Filtrar, ordenar y elegir campos. Ver [Buscar y contar](#buscar-y-contar) |
| Contar | `POST …/data/count` | Cuántos registros cumplen unas condiciones |
| Leer uno | `GET …/data/{id}` | |
| Crear | `POST …/data` | Cuerpo: `{ "data": { … } }` |
| Actualizar | `PUT …/data/{id}` | Cuerpo: `{ "data": { … }, "_rev": "…" }`. Los campos enviados se combinan con los guardados |
| Eliminar | `DELETE …/data/{id}?rev=…` | |

```ts title="Crear y actualizar un registro"
const base = `/mini-apps/${miniAppId}/models/pedido-revisado/data`;

const creado = await sessionFetch(base, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ data: { pedido: 'P-1042', estado: 'confirmado' } }),
}).then(r => r.json());

await sessionFetch(`${base}/${creado._id}`, {
  method: 'PUT',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ data: { estado: 'exportado' }, _rev: creado._rev }),
});
```

Cada registro incluye `_id` y `_rev`. El `_rev` es la versión del registro y hay que enviarlo al actualizar o eliminar.

### Campos que pone la plataforma

| Campo | Contenido |
|---|---|
| `_id` · `_rev` | Identificador y versión del registro |
| `createdAt` | Fecha de creación |
| `updatedAt` | Fecha de la última modificación. Solo existe si el registro se modificó alguna vez |

La aplicación no puede escribir estos campos: si los envía, se ignoran. Tampoco debe usar los nombres `assistantMeta`, reservado para los registros creados por un agente, ni `publicOrigin`, reservado para los que llegan desde una [vista pública](/aplicaciones-integradas/desarrollar/vistas-publicas#crear-un-registro).

## Buscar y contar

`POST …/data/query` devuelve los registros que cumplen **todas** las condiciones de `where`:

```ts title="Pedidos abiertos de este año, los más recientes primero"
const pagina = await sessionFetch(`${base}/query`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    where: [
      { field: 'estado', op: 'in', value: ['abierto', 'pendiente'] },
      { field: 'createdAt', op: 'gte', value: '2026-01-01' },
    ],
    sort: { field: 'createdAt', order: 'desc' },
    fields: ['pedido', 'estado', 'createdAt'],
    limit: 50,
  }),
}).then(r => r.json()); // { docs: [...], bookmark: "…" }
```

| Campo | Contenido |
|---|---|
| `where` | Hasta 10 condiciones `{ field, op, value }` |
| `sort` | Un solo campo, con `order` `asc` (por defecto) o `desc` |
| `fields` | Campos que se devuelven, de 1 a 100. `_id` y `_rev` se incluyen siempre |
| `limit` | De 1 a 500 (25 por defecto) |
| `bookmark` | El de la respuesta anterior, para pedir la página siguiente con la misma consulta |

| Operador | Significado |
|---|---|
| `eq` · `ne` | Igual · distinto |
| `in` | Igual a alguno de los valores (hasta 50) |
| `gt` · `gte` · `lt` · `lte` | Mayor · mayor o igual · menor · menor o igual |
| `contains` | Contiene el texto, sin distinguir mayúsculas (hasta 100 caracteres) |

`POST …/data/count` recibe solo `where` y responde `{ "count": 12, "capped": false }`. El conteo se detiene en **10.000**: con más coincidencias responde `capped: true`, y conviene mostrar «más de 10.000».

A tener en cuenta:

- Si el modelo tiene JSON Schema con `properties`, solo se pueden usar esos campos, más `createdAt` y `updatedAt`.
- En los campos que son listas solo valen `eq`, `in` y `contains`, y no se puede ordenar por ellos.
- Un registro que no tiene el campo no cumple ninguna condición sobre él, tampoco `ne`. Al ordenar por un campo, los registros sin ese campo quedan fuera.
- Las fechas se comparan como texto. Para incluir todo el 31 de diciembre de 2026, usar `lt` con `2027-01-01`, no `lte` con `2026-12-31`.

## Registros con acceso limitado

Si el modelo está **Restringido por usuario o rol**, quien administra la aplicación asigna a cada usuario o rol los valores del campo de acceso que puede alcanzar, en la pestaña **Acceso a los datos**. Ver [Quién ve cada registro](/aplicaciones-integradas/modelos-y-acceso-a-los-datos#quién-ve-cada-registro).

| Operación | Comportamiento |
|---|---|
| Listar, buscar y contar | Solo incluyen los registros con algún valor concedido. Sin ninguno, la respuesta está vacía, sin error |
| Leer uno | Un registro sin valores concedidos responde `404`, igual que si no existiera |
| Crear, actualizar y eliminar | El registro debe tener valor en el campo y **todos** sus valores deben estar concedidos. Si no, `403` |

Quien tiene permiso de actualizar sobre **Aplicaciones** ve y modifica todos los registros. La aplicación no puede cambiar las concesiones.

Una persona con solo parte de los valores de un registro puede verlo, pero no modificarlo ni eliminarlo. Conviene ocultar esas acciones en lugar de esperar el error.

## Datos que usan los agentes

Un modelo puede declarar qué campos puede consultar un agente y en cuáles puede guardar datos, con un registro por conversación o por contacto. Se configura en la pestaña **Acceso de agentes** del modelo y se asigna al agente en el Estudio. Ver [Datos para los agentes](/aplicaciones-integradas/modelos-y-acceso-a-los-datos#datos-para-los-agentes) y [Consulta y escritura de datos](/control/estudio/agentes#consulta-y-escritura-de-datos).

Los registros que crea un agente pueden no tener todos los campos obligatorios del esquema y llevan el campo `assistantMeta`. La aplicación debe mostrarlos aunque les falten datos.

Un agente también puede guardar campos que son objetos o listas de objetos, si el esquema describe su forma. Cada campo se valida por separado: uno incorrecto no impide guardar los demás.

## Respuestas que conviene manejar

En los `409` y en algunos `400` y `403`, el campo `code` de la respuesta indica la causa. Hay que decidir por `code`, no solo por el número.

| Respuesta | `code` | Significado | Qué hacer |
|---|---|---|---|
| `409` | `MINI_APP_RECORD_CONFLICT` | Otra persona modificó o eliminó el registro antes | Volver a leerlo, aplicar de nuevo el cambio y reintentar |
| `409` | `MODEL_SCHEMA_UNUSABLE` | El esquema del modelo tiene un error | Mostrar un mensaje de configuración; reintentar no sirve |
| `422` | — | El registro no cumple el esquema (con validación estricta) | Revisar los campos indicados en `errors` |
| `403` | `MINI_APP_RECORD_ACCESS_DENIED` | El registro tiene valores del campo de acceso no concedidos, o ninguno | Explicar que no tiene acceso a ese registro |
| `400` | `MINI_APP_FIELD_QUERY_INVALID` | La búsqueda usa un campo u operador no válido | Corregir la consulta; reintentar no sirve |
| `400` | — | Falta `_rev` al actualizar, o el cuerpo no tiene la forma esperada | Enviar `{ "data": … }` y la versión leída |
| `404` | — | El registro no existe o no es accesible para esa persona | Tratarlo como inexistente |

## Buenas prácticas

:::warning Usar siempre el identificador
En las rutas de datos se utiliza el identificador de la aplicación recibido en `miniAppId`, nunca su ruta de acceso.
:::

:::tip Campos no previstos
Para rechazar campos que no estén en el esquema, declarar `"additionalProperties": false` en el propio JSON Schema.
:::

:::info Colecciones grandes
Para mostrar un listado filtrado, usar `query` con `limit` en lugar de leer todas las páginas y filtrar en la aplicación. Para mostrar totales, usar `count`.
:::
