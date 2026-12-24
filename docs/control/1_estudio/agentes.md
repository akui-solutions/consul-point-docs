---
id: agentes
title: Agentes
sidebar_label: Agentes
sidebar_position: 3
description: Qué es un agente en ConsulPoint y cómo gestionarlo desde su detalle en el Estudio. Documentos, especialistas, conectores, acceso, edición y eliminación.
---

# Agentes

<PageMeta route="/studio/assistant/details/general/:id" />

Un **agente** conversa con las personas: en [Conversaciones](/modulos/conversaciones), en un canal conectado como WhatsApp o a través de la API. Responde con sus instrucciones, los documentos a los que tiene acceso y, si los tiene, consultando a sus [especialistas](/control/estudio/especialistas).

Para crear uno, ver [Crear un agente](/control/estudio/crear-un-agente). Para instalar uno ya hecho, ver [Agentes del catálogo](/control/estudio/agentes-del-catalogo).

**Casos de uso:** atención al cliente, soporte, consulta interna de documentación, asistencia a un equipo concreto.

## El detalle de un agente

Se abre desde la lista del Estudio con **Ver detalle**. En la cabecera, **Editar** abre el formulario, y el menú de más acciones tiene **Eliminar** (ver más abajo).

| Pestaña | Contenido |
|---|---|
| **General** | Información básica, comportamiento y personalización |
| **Capacidades** | Lo que el agente puede hacer: sus funciones integradas y sus habilidades. Ver más abajo |
| **Memoria** | Si recuerda lo relevante de cada persona entre conversaciones, y qué debe recordar. Ver [Memoria de los agentes](/control/estudio/memoria) |
| **Documentos** | Los documentos propios del agente y su estado de preparación |
| **Conectores** | Herramientas externas que el agente puede usar. Ver más abajo |
| **Especialistas** | Los especialistas que puede consultar. Ver [Especialistas](/control/estudio/especialistas#asignar-especialistas-a-un-agente) |
| **Acceso** | Quién puede usar el agente y con qué nivel |
| **Consultas por API** | Historial de las consultas hechas al agente con una [clave de API](/organizacion/claves-de-api), con filtros por estado y fechas, y el detalle de cada una |

Los especialistas tienen menos pestañas: **General**, **Capacidades**, **Documentos** y **Acceso**.

### Capacidades

Reúne lo que el agente puede hacer, en una lista de secciones a la izquierda, cada una con cuántos elementos tiene:

- **Funciones integradas**: las funciones de la plataforma activas en el agente, como **Buscar en la web** o **Adjuntar archivos**. La memoria no aparece aquí: tiene su propia pestaña. Se cambian con **Gestionar funciones** (o **Activar funciones**, si no tiene ninguna), con permiso de editar **Estudio**. La lista completa está en [Crear un agente](/control/estudio/crear-un-agente#funciones-integradas).
- **Habilidades**: los procedimientos que el agente aplica cuando los necesita. Se asignan con **Gestionar habilidades**. Ver [Habilidades](/control/estudio/habilidades#asignar-habilidades-a-un-agente).
- **Consulta de datos**: los modelos de datos de [aplicaciones integradas](/aplicaciones-integradas) que el agente puede leer para responder. Ver más abajo.
- **Escritura de datos**: los modelos en los que el agente puede guardar información de la conversación. Ver más abajo.

<Screenshot src="/img/estudio/capacidades-agente.png" alt="Pestaña Capacidades en el detalle de un agente" caption="Detalle de un agente → Capacidades" />

#### Generar documentos

Con la función **Generar documentos**, el agente crea archivos PDF, Word o Excel cuando se le piden y los entrega en la conversación (ver [Documentos que genera el agente](/conversaciones/conversar-con-un-agente#documentos-que-genera-el-agente)). También puede guardar una copia de cada uno en una carpeta del Centro de Conocimiento.

Para elegir la carpeta:

1. En la tarjeta **Generar documentos**, pulsar el engranaje (**Configurar**).
2. En **Carpeta de destino de los documentos**, elegir una carpeta propia o compartida.
3. Si el agente no tiene permiso de edición sobre la carpeta, la ventana lo avisa. **Dar permiso de edición** se lo concede en ese momento.
4. Pulsar **Guardar cambios**.

<Screenshot src="/img/estudio/generar-documentos.png" alt="Ventana Generar documentos de un agente, con la carpeta de destino" caption="Carpeta de destino de los documentos" maxWidth={560} />

La carpeta es opcional: sin ella, los documentos solo quedan en el chat. Configurarla requiere permiso de editar **Estudio** y acceso al **Centro de Conocimiento**. En los agentes del catálogo no se puede elegir.

| Lo que muestra la tarjeta | Qué significa |
|---|---|
| **Los documentos solo quedan en el chat** | No hay carpeta de destino |
| **Se guardan en "…"** | Se guarda una copia en esa carpeta |
| **La carpeta de destino ya no está disponible** | Se eliminó. Elegir otra o quitarla |
| **El agente no puede guardar en esta carpeta** | El agente perdió el permiso de edición. Dárselo de nuevo o elegir otra carpeta |

- Si el agente recibe el acceso de una carpeta superior, el permiso se cambia en esa carpeta. Si quien configura no puede compartirla, tiene que pedírselo al propietario.
- La copia es un archivo más de la carpeta: el agente no la usa en sus respuestas hasta que se [prepara para los agentes](/centro-de-conocimiento/conocimiento-de-los-agentes).
- Si una copia no se puede guardar, el documento se entrega igual en el chat y quien creó el agente recibe el aviso **Documento no guardado en la carpeta**.

:::warning El permiso también abre la carpeta al agente
Con permiso sobre la carpeta, el agente puede usar en sus respuestas los documentos preparados que contiene. Conviene una carpeta dedicada a los documentos generados.
:::

#### Consulta y escritura de datos

Un agente puede trabajar con los registros de las aplicaciones integradas de la organización: por ejemplo, consultar el estado de un pedido o guardar la dirección de entrega que da el cliente. Cada modelo de datos decide primero qué campos pueden leer o completar los agentes (ver [Datos para los agentes](/aplicaciones-integradas/modelos-y-acceso-a-los-datos#datos-para-los-agentes)); después, en estas secciones se elige qué agentes los usan.

1. En **Consulta de datos** o **Escritura de datos**, pulsar **Gestionar acceso**.
2. Buscar por modelo o aplicación. Los resultados se agrupan por aplicación; solo aparecen los modelos que permiten la consulta, o la escritura, desde agentes.
3. Añadir los modelos y pulsar **Guardar cambios**. **Retirar acceso** quita uno de la lista.

<Screenshot src="/img/estudio/datos-agente.png" alt="Sección Consulta de datos en la pestaña Capacidades de un agente" caption="Capacidades → Consulta de datos, con modelos de ejemplo" />

Cada modelo asignado muestra su aplicación, cuántos campos puede consultar o completar el agente y, en la escritura, si guarda **Un registro por conversación** o **Un registro por contacto**. Un agente puede tener hasta 50 modelos en cada sección.

| Aviso en un modelo | Qué significa |
|---|---|
| **Requiere configuración** | Algo en el modelo impide que el agente lo use, con el motivo. Se corrige en el modelo, en **Configuración → Aplicaciones** |
| **No disponible** | El modelo ya no permite la consulta o la escritura desde agentes, o se eliminó. Sigue asignado, pero el agente no puede usarlo |

Cambiar estas secciones requiere permiso de editar sobre **Estudio** y de ver y editar sobre **Aplicaciones**. Quien no lo tiene ve los modelos asignados, sin **Gestionar acceso**. Las secciones solo aparecen si el rol tiene acceso a **Aplicaciones** o si el agente ya usa algún modelo.

:::warning Lo que el agente consulta lo puede contar
El agente consulta los datos para responder a cualquier persona que hable con él, también a los contactos de los canales. No aplica las restricciones de [quién ve cada registro](/aplicaciones-integradas/modelos-y-acceso-a-los-datos#quién-ve-cada-registro). Conviene asignar solo modelos cuyos campos pueda conocer cualquiera que converse con el agente.
:::

### Documentos

Los documentos que se subieron al crear el agente, o con **Añadir documento**. Cada uno muestra si está **Vectorizado** (preparado para que el agente lo lea) o **Sin vectorizar**, y se puede volver a preparar o retirar. Mientras se prepara pasa por **Preparando…** y **Vectorizando…**; si falla, queda en **Error al vectorizar** con el motivo.

Estos documentos son solo del agente. Los documentos compartidos entre varios agentes se gestionan en el [Centro de Conocimiento](/centro-de-conocimiento/conocimiento-de-los-agentes).

### Conectores

Herramientas externas que el agente puede usar durante una conversación, conectadas por la organización. **Gestionar conectores** está reservado a administradores. Para cada conector se indica si queda **Activo al iniciar** cada conversación.

### Acceso

| Opción | Quién lo usa |
|---|---|
| **Solo yo** | Solo quien lo creó, ni siquiera los administradores |
| **Toda la organización** | Todos lo usan; los administradores lo editan |
| **Personas y roles concretos** | Solo quien se añada, con su nivel: **Puede usar**, **Puede editar** o **Puede administrar** |

Cualquiera que pueda abrir el agente ve su acceso. Solo los administradores lo cambian con **Editar acceso**, y solo quien creó el agente puede pasarlo a **Solo yo**.

Una persona solo ve en el Estudio y en Conversaciones los agentes a los que tiene acceso.

## Editar

**Editar** abre el formulario con la configuración actual, salvo el tipo, que no se puede cambiar. Requiere permiso de edición sobre el Estudio y, en el agente, el nivel **Puede editar** o superior.

## Eliminar

:::danger Eliminación permanente
Un agente eliminado no se recupera. Se borran también sus documentos propios y su imagen.
:::

- No se puede eliminar un agente que ya tiene conversaciones: el botón aparece desactivado e indica cuántas tiene.
- Tampoco uno publicado en el catálogo, hasta retirarlo. Ver [Eliminar un agente publicado](/control/estudio/publicar-agentes#eliminar-un-agente-publicado).
- Si el agente tiene documentos o especialistas asignados, hay que escribir su nombre para confirmar.
- Con los roles predeterminados, solo los administradores pueden eliminar agentes.

## Probar un agente

El Estudio no tiene un espacio de pruebas propio: los agentes se prueban en [Conversaciones](/modulos/conversaciones).

- Preguntar con las dudas reales más habituales.
- Revisar las fuentes de cada respuesta para comprobar que usa los documentos correctos.
- Probar también lo que **no** debe hacer, para ver que respeta sus límites.
