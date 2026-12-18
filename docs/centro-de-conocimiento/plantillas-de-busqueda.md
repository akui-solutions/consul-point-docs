---
id: plantillas-de-busqueda
title: Plantillas de búsqueda
sidebar_label: Plantillas de búsqueda
sidebar_position: 7
description: Qué son las plantillas de búsqueda del Centro de Conocimiento de ConsulPoint, cómo crearlas desde una carpeta, vincularlas a otras, editarlas y eliminarlas.
---

# Plantillas de búsqueda

<PageMeta route="/knowledge-hub">editar sobre **Centro de conocimiento** para vincularlas; crear para crearlas; solo quien creó una plantilla la edita o elimina</PageMeta>

Una **plantilla de búsqueda** es una [configuración de búsqueda](/centro-de-conocimiento/busqueda-de-los-agentes) con nombre que comparten varias carpetas: la preparación de los documentos, los resultados de búsqueda y el agente de búsqueda. Las carpetas vinculadas a una plantilla siguen sus cambios.

**Casos de uso:** una plantilla "Fichas de producto" para todas las carpetas de catálogos; una plantilla "Normativa" con fragmentos largos y un agente de búsqueda que conoce las siglas del sector.

## El recorrido de una plantilla

```mermaid
flowchart LR
    A["<b>Ajustar una carpeta</b><br/><i>Personalizada, sin plantilla</i>"] --> B["<b>Guardar como plantilla</b><br/><i>la carpeta queda vinculada</i>"]
    B --> C["<b>Vincular otras carpetas</b><br/><i>Personalizada, con la plantilla</i>"]
    C --> D["<b>Editarla</b><br/><i>cambian todas sus carpetas</i>"]
```

Las plantillas no se crean en blanco: nacen de una carpeta que ya tiene una configuración probada.

## Crear una plantilla

1. Abrir **Configuración de búsqueda** en la carpeta (menú **⋯** → **Configuración de búsqueda**).
2. Elegir **Personalizada**, dejar **Sin plantilla** y ajustar los valores. Conviene probarlos antes en Conversaciones.
3. Pulsar **Guardar como plantilla**.
4. Completar la ventana:

   | Campo | Descripción |
   |---|---|
   | **Nombre de la plantilla** | Obligatorio, hasta 100 caracteres. No puede repetirse en el mismo espacio de trabajo. Por ejemplo: "Manuales técnicos" |
   | **Descripción (opcional)** | Hasta 500 caracteres. Para qué tipo de documentos es adecuada |
   | **Disponibilidad** | **Espacio de trabajo actual** (opción por defecto) o **Todos los espacios de trabajo**. Ver más abajo |

5. Pulsar **Crear plantilla**.

<Screenshot src="/img/centro-de-conocimiento/plantilla-guardar.png" alt="Ventana Guardar como plantilla" caption="Guardar como plantilla" maxWidth={560} />

La plantilla se crea con los valores que hay en la ventana, aunque no se hayan guardado, y la carpeta queda vinculada (**Vinculación con la carpeta actual**): **Plantilla creada** (**La carpeta ya está vinculada.**) Si esos valores obligan a actualizar documentos, antes aparece la revisión, con **Crear plantilla** o **Crear y actualizar documentos**. Ver [Actualizar los documentos](/centro-de-conocimiento/actualizar-los-documentos#revisar-la-actualización).

**Guardar como plantilla** solo aparece a quien creó la carpeta y tiene permiso de crear sobre el **Centro de conocimiento**. Si algún ajuste tiene un error, el botón queda desactivado hasta corregirlo.

## Vincular una plantilla a una carpeta

1. Abrir **Configuración de búsqueda** en la carpeta.
2. Elegir **Personalizada** y la plantilla en **Plantilla de búsqueda**. Cada plantilla indica su descripción y dónde está disponible. Debajo se ven sus valores, como **Ajustes de solo lectura**.
3. Pulsar **Guardar cambios**.

<Screenshot src="/img/centro-de-conocimiento/busqueda-plantilla.png" alt="Ventana Configuración de búsqueda con una plantilla vinculada" caption="Configuración de búsqueda → Personalizada → Plantilla de búsqueda" maxWidth={560} />

Vincular una plantilla puede cambiar la preparación de los documentos; si es así, aparece la revisión de la actualización. Ver [Actualizar los documentos](/centro-de-conocimiento/actualizar-los-documentos).

Una plantilla se aplica entera. Para ajustar un valor solo en una carpeta, **Copiar ajustes y personalizar** copia los valores de la plantilla a la carpeta, que pasa a **Sin plantilla** y deja de recibir sus cambios.

## La ventana Plantillas de búsqueda

<Screenshot src="/img/centro-de-conocimiento/plantillas-lista.png" alt="Ventana Plantillas de búsqueda con la lista de plantillas" caption="Plantillas de búsqueda" maxWidth={600} />

Se abre con el botón **Plantillas de búsqueda** de la página principal de **Mis documentos**, o con el botón **Gestionar plantillas de búsqueda**, junto al campo **Plantilla de búsqueda** de la configuración de una carpeta. **Buscar plantillas** filtra por nombre y descripción.

Cada plantilla muestra su nombre, su descripción y:

| Indicación | Significa |
|---|---|
| **Propia** | La creó quien mira la pantalla |
| **Todos los espacios** / **Espacio actual** | Dónde se puede usar |
| **… carpetas** / **Sin vincular** | Cuántas carpetas la usan |

Las plantillas no se crean desde esta ventana: se crean desde la configuración de una carpeta.

Al pulsar una plantilla se abre su **Detalle de la plantilla**, con la **Disponibilidad**, las **Carpetas vinculadas** y sus valores en las pestañas **Preparación de documentos** y **Resultados de búsqueda**. Quien la creó ve además la pestaña **Carpetas**, con las carpetas vinculadas (pulsar una abre su configuración), y los botones **Editar** y, en el menú **⋯**, **Eliminar**. Los demás ven cuántas carpetas la usan, pero no cuáles.

<Screenshot src="/img/centro-de-conocimiento/plantilla-detalle.png" alt="Detalle de una plantilla de búsqueda con sus valores" caption="Detalle de la plantilla" maxWidth={560} />

## Editar una plantilla

Solo quien creó la plantilla puede editarla.

1. En el detalle de la plantilla, pulsar **Editar**.
2. Cambiar, en la pestaña **General**, el nombre, la descripción o la disponibilidad; o los ajustes de **Preparación de documentos** y **Resultados de búsqueda**, que son los mismos de la configuración de una carpeta, incluido el agente de búsqueda.
3. Pulsar **Guardar cambios**.

Al guardar, **todas las carpetas vinculadas** reciben los cambios:

- Los cambios en **Resultados de búsqueda** rigen desde el siguiente mensaje.
- Los cambios en la **Preparación de documentos** dejan documentos pendientes en cada carpeta. No se aplican solos: hay que actualizar cada carpeta. Por eso, si hay carpetas vinculadas, la plataforma lo recuerda antes de guardar (**Guardar cambios en la plantilla**): hasta actualizar, los agentes siguen usando la versión anterior de los documentos.

<Screenshot src="/img/centro-de-conocimiento/plantilla-actualizacion-pendiente.png" alt="Aviso de carpetas con actualización pendiente después de editar una plantilla" caption="Carpetas por actualizar después de editar una plantilla" maxWidth={560} />

Después de guardar, el detalle avisa **Actualización pendiente en … carpetas**, con **Ver carpetas pendientes**. La pestaña **Carpetas** las agrupa en **Requieren atención** y **Otras carpetas vinculadas**, cada una con su estado y su acción:

| Estado | Acción |
|---|---|
| **… documentos afectados** | **Revisar actualización** |
| **… documentos pendientes** | **Actualizar documentos** |
| **Pendientes: … · En curso: …** | **Actualizar pendientes** |
| **… documentos en curso** | **Comprobar estado** |
| **Actualizada** | — |
| **… documentos no se pudieron actualizar.** | **Revisar actualización** |
| **No puedes actualizar esta carpeta desde aquí.** | — Hace falta poder editar esa carpeta |

Cada acción abre la configuración de la carpeta, con **Volver a la plantilla** para regresar. Ver [Actualizar los documentos](/centro-de-conocimiento/actualizar-los-documentos#actualizar-los-documentos-pendientes).

:::info El aviso dura lo que dura la sesión
La lista de carpetas por actualizar solo la ve quien editó la plantilla. Se mantiene al cambiar de espacio de trabajo, y se pierde al recargar la página, cambiar de organización o cerrar la sesión. Las carpetas siguen marcadas con documentos pendientes en el Centro de Conocimiento hasta que se actualizan.
:::

## Eliminar una plantilla

Solo quien creó la plantilla puede eliminarla, y solo si **ninguna carpeta la usa**: mientras tanto, **Eliminar** aparece desactivado (**No disponible: … carpetas vinculadas.**). Hay que pasar esas carpetas a otra opción de búsqueda primero, desde la pestaña **Carpetas**.

En el detalle de la plantilla, menú **⋯** → **Eliminar** y confirmar. No se puede deshacer.

## Plantillas y espacios de trabajo

Una plantilla pertenece al lugar donde se creó: un [espacio de trabajo](/modulos/espacios-de-trabajo), o el Centro de Conocimiento fuera de los espacios de trabajo.

| Disponibilidad | Dónde se puede usar |
|---|---|
| **Espacio de trabajo actual** (al editar, **Espacio de trabajo de origen**) | Solo en el espacio de trabajo donde se creó |
| **Todos los espacios de trabajo** | En todos los espacios de trabajo y fuera de ellos |

- Si una carpeta está compartida fuera del espacio de trabajo, la plantilla que se crea desde ella tiene que estar disponible en todos. La plataforma elige **Todos los espacios de trabajo** y pide volver a crearla.
- No se puede limitar a un espacio mientras la use una carpeta de otro: la plataforma avisa (**No se puede limitar la disponibilidad**), indica cuáles y la plantilla sigue disponible en todos.
- Un espacio de trabajo no se puede eliminar mientras alguna carpeta use una de sus plantillas.

## Quién puede hacer qué

| Acción | Quién |
|---|---|
| Ver las plantillas y sus valores | Quien puede editar la configuración de una carpeta, o quien tiene permiso de editar en **Mis documentos**, en el espacio de trabajo donde la plantilla está disponible |
| Crear una plantilla | Quien creó la carpeta, con permiso de crear sobre el **Centro de conocimiento** |
| Vincular una plantilla a una carpeta | Quien puede editar la carpeta |
| Editar o eliminar una plantilla, y ver qué carpetas la usan | Solo quien la creó, con permiso de editar o de eliminar sobre el **Centro de conocimiento** |

## Buenas prácticas

:::tip Nombres que digan para qué sirven
"Fichas de producto" o "Manuales técnicos" dicen más que "Plantilla 1". La descripción ayuda a quien elige la plantilla para una carpeta nueva.
:::

:::tip Probar antes de convertir en plantilla
Una plantilla se reparte a todas sus carpetas. Conviene probar la configuración en una carpeta, con preguntas reales, antes de guardarla como plantilla.
:::
