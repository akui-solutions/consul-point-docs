---
id: modelos-y-acceso-a-los-datos
title: Modelos y acceso a los datos
sidebar_label: Modelos y acceso a los datos
sidebar_position: 8
description: Modelos de datos de una aplicación integrada en ConsulPoint - campos, validación, qué registros ve cada usuario o rol y qué pueden consultar y guardar los agentes.
---

# Modelos y acceso a los datos

<PageMeta route="/settings/applications">lectura sobre **Aplicaciones**; asignar accesos requiere actualizar</PageMeta>

Una aplicación integrada guarda sus registros en **modelos de datos**: por ejemplo, una aplicación de pedidos tendrá un modelo de pedidos y otro de clientes. Cada modelo define tres cosas: qué campos tiene cada registro, qué registros ve cada usuario y qué pueden hacer los agentes con ellos.

Se consultan en las pestañas **Modelos de datos** y **Acceso a los datos** del detalle de la aplicación, en **Configuración → Aplicaciones**. Ver [Administrar una aplicación](/aplicaciones-integradas/administrar).

Esta página no requiere conocimientos de programación.

## La pestaña Modelos de datos

Una tabla con cada modelo:

| Columna | Contenido |
|---|---|
| **Modelo** | Nombre e identificador |
| **Esquema** | Cuántos campos tiene, o **Sin esquema** |
| **Validación** | **Estricta** (rechaza registros que no cumplen el esquema), **Flexible** o **Sin esquema** |
| **Acceso de usuarios** | **Todos los registros**, o **Acceso restringido** según un campo |
| **Acceso de agentes** | **Consulta** y **Escritura**, con cuántos campos, o **Sin acceso**. **Ignora el acceso restringido** avisa de que la consulta de los agentes no aplica las restricciones por usuario o rol |

<Screenshot src="/img/aplicaciones-integradas/modelo-de-datos.png" alt="Pestaña Modelos de datos de una aplicación en ConsulPoint" caption="Modelos de datos de una aplicación de ejemplo" />

Al pulsar un modelo se abre **Detalles del modelo**, con las pestañas **General**, **Esquema**, **Acceso de usuarios** y **Acceso de agentes**.

En las aplicaciones del catálogo, los modelos solo se consultan: los define quien publica la aplicación. En las propias, **Añadir modelo**, **Editar modelo** y **Eliminar modelo** permiten cambiarlos.

## Crear o editar un modelo

En una aplicación propia, **Añadir modelo** abre un diálogo con las mismas cuatro pestañas:

| Pestaña | Qué se define |
|---|---|
| **General** | **Nombre del modelo**, **Identificador** (se genera del nombre y no se puede cambiar después) y **Descripción** |
| **Esquema** | Los campos de cada registro y la **Validación estricta** |
| **Acceso de usuarios** | Qué registros ve cada usuario. Ver [Quién ve cada registro](#quién-ve-cada-registro) |
| **Acceso de agentes** | Qué pueden consultar y guardar los agentes. Ver [Datos para los agentes](#datos-para-los-agentes) |

### Campos

**Añadir campo** pide el **Nombre del campo** (el identificador se genera solo) y el **Tipo de dato**:

| Tipo de dato | Para |
|---|---|
| **Texto** | Nombres, correos electrónicos o descripciones |
| **Número** | Importes, medidas o cantidades con decimales |
| **Número entero** | Cantidades sin decimales, como edades o unidades |
| **Sí/No** | Valores como activo o archivado |
| **Lista** | Varios valores, como una lista de etiquetas |
| **Grupo de campos** | Varios campos agrupados, como una dirección |

En **Reglas del campo** se marca si es **Campo obligatorio**. En **Opciones adicionales**, un texto puede exigir un formato (correo electrónico, enlace, fecha…) o limitarse a unos **Valores permitidos**. Quien prefiera escribir el esquema directamente puede cambiar a la vista de código.

El esquema es opcional, salvo para restringir el acceso a los registros o para que los agentes trabajen con ellos. Con **Validación estricta**, la plataforma rechaza los registros que no cumplen las reglas; los ya guardados no se vuelven a validar.

:::danger Eliminar un modelo
**Eliminar modelo** borra el modelo con todos sus registros y los accesos asignados. Pide escribir su identificador para confirmar.
:::

## Quién ve cada registro

Por defecto, cualquier usuario que pueda abrir la aplicación ve **Todos los registros** de un modelo. En **Acceso de usuarios** se puede elegir **Restringido por usuario o rol**: cada usuario solo ve los registros que tiene autorizados, según el valor de un campo del registro. Por ejemplo, en un modelo de pedidos restringido por el campo **Zona**, quien tenga asignada la zona Norte solo ve los pedidos del Norte.

| Quién | Qué registros ve |
|---|---|
| Quien puede editar aplicaciones | Todos (acceso completo) |
| Un usuario o rol con acceso a **Todos los registros** | Todos |
| Un usuario o rol con acceso por valores | Los registros cuyo campo de acceso tiene alguno de esos valores. Si tiene acceso por su usuario y por su rol, ve la suma de los dos |
| Sin acceso asignado | Ninguno |

:::warning Cambiar el campo de acceso
Cambiar el campo por el que se restringe un modelo, o dejar de restringirlo, borra todos los accesos asignados de ese modelo. El diálogo pide confirmarlo.
:::

## La pestaña Acceso a los datos

Aparece cuando algún modelo restringe sus registros, y solo para quien puede editar aplicaciones. Sirve para asignar qué registros ve cada usuario o rol.

<Screenshot src="/img/aplicaciones-integradas/acceso-a-los-datos.png" alt="Pestaña Acceso a los datos de una aplicación en ConsulPoint" caption="Acceso a los datos de un modelo de ejemplo" />

1. Elegir el **Modelo de datos**. Se muestra su **Campo de acceso**.
2. Pulsar **Asignar acceso**.
3. Elegir el **Destinatario**: **Usuario** o **Rol**.
4. Elegir el **Alcance del acceso**:
   - **Todos los registros**: incluye los actuales y los futuros.
   - **Registros según valores**: escribir los **Valores permitidos**, tal como aparecen en el campo de acceso.
5. Guardar.

Cada usuario o rol tiene una sola asignación por modelo: asignar de nuevo la sustituye. El menú **⋮** de cada fila permite **Editar acceso** y **Revocar acceso**.

:::tip Asignar por rol
Asignar el acceso a un rol evita repetirlo para cada persona, y las personas nuevas lo reciben al tener ese rol. Elegir usuarios requiere que el rol de quien asigna pueda ver la lista de usuarios.
:::

## Datos para los agentes

La pestaña **Acceso de agentes** define qué pueden hacer los agentes con los registros del modelo. Es independiente del acceso de los usuarios: las restricciones por usuario o rol no se aplican a los agentes.

| Opción | Qué permite |
|---|---|
| **Consultar datos** | Elegir hasta 30 campos que los agentes pueden leer y, si se quiere, limitar los registros con condiciones (hasta 10, que deben cumplirse todas) |
| **Guardar datos** | Que el agente guarde información en un registro, **Un registro por conversación** o **Un registro por contacto**, con hasta 30 campos. Los valores que una persona escribió o corrigió nunca se sobrescriben |

Ampliar lo que pueden consultar o guardar los agentes pide confirmación. Después, en el Estudio, se elige qué agentes usan cada modelo, en la pestaña **Capacidades** del agente. Ver [Consulta y escritura de datos](/control/estudio/agentes#consulta-y-escritura-de-datos).
