---
id: administrar
title: Administrar una aplicación
sidebar_label: Administrar una aplicación
sidebar_position: 7
description: Configuración → Aplicaciones en ConsulPoint. Listado de aplicaciones integradas y su detalle - información general, permisos, conexiones, versiones, actividad y fijar en la barra lateral.
---

# Administrar una aplicación

<PageMeta route="/settings/applications">lectura sobre **Aplicaciones**; editar y configurar requieren actualizar</PageMeta>

**Configuración → Aplicaciones** reúne las aplicaciones integradas de la organización: las **propias**, creadas en la organización, y las instaladas **del catálogo**. Desde aquí se revisa cada una, se configuran sus permisos y conexiones, y se consulta su actividad.

Esta página no requiere conocimientos de programación.

<Screenshot src="/img/aplicaciones-integradas/configuracion-aplicaciones.png" alt="Pantalla Aplicaciones integradas en la Configuración de ConsulPoint" caption="Configuración → Aplicaciones, con aplicaciones de ejemplo" />

## El listado

Cada fila muestra el icono, el nombre, el tipo y el origen (por ejemplo **Extensión · Del catálogo**), el **Estado**, las **Categorías** y la fecha de **Actualización**.

| Estado | Significado |
|---|---|
| **Activa** | Disponible para los usuarios |
| **Inactiva** | Desactivada: nadie la puede abrir, pero conserva su configuración |
| **Borrador** | Propia y todavía sin activar |
| **Suspendida** | Bloqueada por la plataforma |

- **Buscar aplicaciones** filtra por nombre a partir de 2 letras.
- Los filtros son **Estado**, **Origen** (**Del catálogo** o **Propias**), **Tipo** y **Categoría**. Los que no caben en la fila quedan en **Más filtros**.
- Los botones de la derecha cambian entre lista y cuadrícula. La elección se recuerda en ese navegador.
- **Crear aplicación** solo aparece con permiso de crear sobre **Aplicaciones**. Ver [Publicar](/aplicaciones-integradas/publicar).

El menú **⋮** de cada fila ofrece **Abrir aplicación** (si está activa) y **Ver detalles**. En las aplicaciones propias añade **Editar**, **Activar** o **Desactivar**, y **Eliminar**, que solo se puede usar con la aplicación desactivada.

## El detalle

Al pulsar una aplicación se abre su detalle. La cabecera muestra el estado, el tipo y el origen, el botón para [fijarla en la barra lateral](#fijar-en-la-barra-lateral) y las acciones: **Abrir aplicación**, y en las propias **Editar aplicación** y, en el menú **⋯**, **Activar** o **Desactivar** y **Eliminar**.

| Pestaña | Contenido | Se muestra… |
|---|---|---|
| **General** | Información general, versión y carpetas vinculadas | Siempre |
| **Permisos** | A qué recursos de la organización accede la aplicación | Siempre |
| **Conexiones** | Servicios externos con los que se comunica | Si tiene alguno, o si es propia y el rol puede crear aplicaciones |
| **Modelos de datos** | Dónde guarda sus registros y quién puede verlos | Siempre |
| **Acceso a los datos** | Qué registros ve cada usuario o rol | Si algún modelo limita sus registros y el rol puede editar aplicaciones |
| **Vistas públicas** | Pantallas que se pueden abrir sin cuenta desde un enlace. Ver [Vistas públicas](/aplicaciones-integradas/vistas-publicas) | Si es del catálogo y tiene alguna |
| **Versiones** | Versión en uso e historial | Siempre |
| **Actividad** | Qué se hizo en la aplicación y quién | Siempre |

En las aplicaciones del catálogo, los permisos, las conexiones, los modelos y las versiones los define quien la publica: se consultan, pero no se modifican. La organización sí decide los permisos de **Contactos** y **Mensajes de WhatsApp**, los datos de acceso de las conexiones y qué vistas públicas se activan.

Los modelos de datos y el acceso a los datos se explican en [Modelos y acceso a los datos](/aplicaciones-integradas/modelos-y-acceso-a-los-datos).

### General

- **Información general**: descripción, tipo, visibilidad, categorías, esquema de datos y fechas. En las propias, también la **Ruta de acceso**, que se puede copiar.
- **Instalación** (aplicaciones del catálogo): la versión instalada, la fecha y si está **Al día**. Si hay una versión nueva, **Nueva versión** con el botón **Actualizar aplicación**. Ver [Instalar, actualizar y desinstalar](/aplicaciones-integradas/instalar-y-administrar#actualizar).
- **Versión en uso** (aplicaciones propias): la última versión publicada y su fecha.
- **Carpetas vinculadas**: las carpetas del Centro de Conocimiento a las que tiene acceso. Se vinculan desde la propia carpeta.

## Permisos

Los permisos indican a qué recursos de la organización puede acceder la aplicación y con qué operaciones, no quién puede usarla.

<Screenshot src="/img/aplicaciones-integradas/aplicacion-permisos.png" alt="Pestaña Permisos de una aplicación en ConsulPoint" caption="Pestaña Permisos de una aplicación propia de ejemplo" />

La tabla muestra cada **Recurso**, su **Estado** (**Activo** o **Inactivo**), las **Operaciones permitidas** (**Lectura**, **Creación**, **Actualización**, **Eliminación**) y la fecha. En las aplicaciones propias, **Añadir permiso** abre un diálogo: se elige el recurso y después las operaciones, cada una con lo que permite hacer.

| Recurso | Operaciones posibles |
|---|---|
| **Centro de conocimiento** | Consultar, crear carpetas y subir archivos, mover y renombrar, eliminar |
| **Contactos** | Consultar personas y entidades (siempre incluida) y, por separado en **Personas** y en **Entidades**, crear y modificar. Las aplicaciones no pueden eliminar ninguna |
| **Bandeja inteligente** | Consultar reglas y extracciones, crear reglas, modificarlas y lanzar extracciones, eliminar reglas |
| **Conversaciones** | Consultar el análisis de una conversación (si no existe, se genera y consume créditos) y regenerarlo |
| **Mensajes de WhatsApp** | **Envío** de plantillas aprobadas y **Consulta de estado** de lo enviado (siempre incluida) |
| **Usuarios** | Solo consultar |

- La aplicación nunca hace más de lo que permite el rol de quien la usa, salvo en **Contactos** y **Mensajes de WhatsApp**: con esos permisos, quien use la aplicación puede consultar o modificar contactos, o enviar mensajes, desde ella aunque su rol no le dé acceso a Contactos o a Integraciones. El diálogo lo recuerda en **Alcance del permiso**.
- Para conceder **Contactos** o **Usuarios** hace falta ser administrador o tener lectura sobre ese módulo. Para **Mensajes de WhatsApp**, lectura sobre **Integraciones**.
- Los cambios de permisos se aplican al momento.

En las aplicaciones del catálogo, los permisos vienen definidos. Solo se pueden gestionar los de **Contactos** y **Mensajes de WhatsApp**: el catálogo nunca activa por defecto que una aplicación cree o modifique personas y entidades, ni que envíe mensajes. Lo decide cada organización, y actualizar la aplicación no lo cambia.

### Tipos de contacto y etiquetas

Si la aplicación tiene permiso sobre **Contactos**, la tarjeta **Tipos de contacto y etiquetas** indica cuáles puede asignar al crear o actualizar personas y entidades. Se configura con **Editar** (hasta 200 de cada uno) y requiere que el permiso de Contactos esté activo e incluya crear o modificar personas o entidades. Quienes ya tienen un tipo o una etiqueta que se quita los conservan, pero la aplicación ya no puede asignarlos ni retirarlos.

### Conexión de WhatsApp

Si la aplicación puede enviar mensajes, la tarjeta **Conexión de WhatsApp** indica desde qué línea salen. **Elegir conexión** o **Cambiar** abre la lista de conexiones disponibles.

| Situación | Qué pasa |
|---|---|
| Hay una elegida | Los mensajes salen desde ella |
| **Sin elegir**, con una sola disponible | Se usa esa |
| **Sin elegir**, con varias disponibles | La aplicación no puede enviar hasta que se elija una |
| La elegida ya no está disponible | La aplicación no puede enviar. Elegir otra o revisarla en **Conectores** |

- Para cambiarla hace falta permiso de actualizar **Aplicaciones** y lectura sobre **Integraciones**.
- La conexión necesita un agente y una persona responsable. Ver [WhatsApp](/organizacion/canales/whatsapp).
- La aplicación solo envía [plantillas aprobadas](/conversaciones/canales-y-atencion-humana#iniciar-una-conversación-por-whatsapp-o-telegram), y no a quien se haya [dado de baja](/conversaciones/canales-y-atencion-humana#baja-de-las-plantillas-de-whatsapp).
- El mensaje queda en la conversación del contacto, con el texto **Enviado desde** y el nombre de la aplicación.

## Conexiones

Las conexiones son los servicios externos con los que se comunica la aplicación, por ejemplo el sistema de pedidos de la organización.

<Screenshot src="/img/aplicaciones-integradas/aplicacion-conexiones.png" alt="Pestaña Conexiones de una aplicación en ConsulPoint" caption="Pestaña Conexiones, con servicios de ejemplo" />

Cada fila muestra el servicio, su autenticación (**Sin credenciales**, **Usuario y contraseña** o **Clave de API**) y su estado:

| Estado | Qué hacer |
|---|---|
| **Activa** | Nada. **Editar datos de acceso** permite cambiarlos |
| **Pendiente de comprobación** | Los datos están guardados, pero nadie ha comprobado que funcionen. **Probar conexión**. La aplicación ya puede usarla |
| **Sin configurar** | **Configurar conexión**: introducir los datos de acceso |
| **Revisa las credenciales** | El servicio rechazó los datos guardados. **Revisar credenciales** |
| **Confirma la dirección** | La dirección del servicio cambió. **Confirmar dirección**, después de comparar la **Dirección anterior** con la **Nueva dirección**. Si es de otro servicio, hay que introducir de nuevo los datos de acceso |

Para configurar una conexión:

1. Pulsar **Configurar conexión** en la fila.
2. Introducir el **Usuario** y la **Contraseña** o la **Clave de API** y, si el servicio lo pide, la **Dirección del servicio** (solo `https`).
3. Opcional: **Probar conexión** comprueba los datos antes de guardarlos.
4. Pulsar **Conectar**. La conexión queda **Pendiente de comprobación**.
5. Abrirla de nuevo y pulsar **Probar conexión**. Si el servicio responde bien, pasa a **Activa**. También ocurre la primera vez que la aplicación la usa con éxito.

Los datos de acceso se guardan cifrados y no se vuelven a mostrar. Al editarlos, dejar los campos vacíos conserva los guardados. **Desconectar**, en el menú **⋮**, borra los datos de acceso y la aplicación deja de poder usar el servicio.

Configurar y probar requieren permiso de actualizar sobre **Aplicaciones**; desconectar, permiso de eliminar. En las aplicaciones propias, además, **Añadir conexión** declara un servicio nuevo. Ver [Conexiones externas](/aplicaciones-integradas/desarrollar/conexiones-externas).

:::warning Cambiar la definición de una conexión
Cambiar el método de autenticación, la dirección o la cabecera de la clave de una conexión propia borra los datos de acceso guardados. El diálogo lo pide confirmar con **Guardar y eliminar datos de acceso**.
:::

## Versiones

Muestra la **Versión en uso** y el **Historial de versiones**, con su estado (**Pendiente**, **Publicando**, **Publicada** o **Fallida**) y su fecha. En las aplicaciones del catálogo, la marcada **Instalada** es la que tiene la organización; las versiones las gestiona quien la publica. En las propias, **Publicar versión** sube una nueva. Ver [Publicar](/aplicaciones-integradas/publicar).

## Actividad

El **Historial de actividad** registra las acciones hechas en la aplicación y los cambios en sus registros: **Fecha y hora**, **Usuario**, **Acción y cambios** y **Registro**. Algunas acciones las registra la propia plataforma, como **Consulta a un agente** o **Correo enviado**.

- Se puede filtrar por **Registro** (su identificador completo y exacto), por **Usuario** (nombre o correo) y por fechas (**Desde**, **Hasta**).
- Al abrir un evento, el **Detalle de actividad** muestra los **Cambios realizados**, con el valor de **Antes** y **Después** de cada campo, y los datos técnicos.
- Si la aplicación limita quién ve sus registros, el historial solo lo ve quien puede editar aplicaciones.

:::warning Borrar actividad
**Borrar actividad**, en el menú de la pestaña, elimina todo el historial de la aplicación. Requiere permiso de eliminar sobre **Aplicaciones**, no se puede usar con filtros y pide escribir el nombre de la aplicación. Se registra quién lo borró y cuándo, pero no el contenido.
:::

## Fijar en la barra lateral

El botón con la chincheta, en la cabecera del detalle, fija la aplicación en la barra lateral **del usuario** (**Fijar en mi barra lateral**) o la quita. Si la fijó la organización, muestra un candado: se cambia desde [Barra lateral](/organizacion/barra-lateral), donde los administradores fijan elementos para **Toda la organización**. Caben 10 elementos fijados en total.

## Activar, desactivar y eliminar

Solo las aplicaciones propias se activan, desactivan o eliminan desde aquí; las del catálogo se [desinstalan](/aplicaciones-integradas/instalar-y-administrar#desinstalar).

- **Desactivar** deja la aplicación sin uso sin perder su configuración.
- **Eliminar** solo se ofrece con la aplicación desactivada. Desde el detalle, permite borrar también su historial de actividad.

:::danger Eliminar una aplicación
Eliminar una aplicación propia borra sus versiones, su configuración, sus permisos y sus conexiones con los datos de acceso. No se puede deshacer.
:::
