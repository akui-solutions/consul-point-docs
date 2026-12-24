---
id: instalar-y-administrar
title: Instalar, actualizar y desinstalar
sidebar_label: Instalar y actualizar
sidebar_position: 6
description: Cómo instalar, actualizar y desinstalar aplicaciones integradas del Catálogo de integraciones en ConsulPoint, con sus recursos, conexiones y acceso a los datos.
---

# Instalar, actualizar y desinstalar

<PageMeta route="/store/apps · /store/installed">crear (instalar, actualizar) o eliminar (desinstalar) sobre **Aplicaciones**</PageMeta>

Las aplicaciones del [Catálogo de integraciones](/organizacion/catalogo-de-aplicaciones) se instalan en la organización desde su tarjeta o su detalle. Antes de aplicar nada, un diálogo resume lo que va a pasar: los recursos que se crean, los servicios externos con los que se conecta la aplicación y quién verá sus datos. Después se administran desde **Configuración → Aplicaciones**. Ver [Administrar una aplicación](/aplicaciones-integradas/administrar).

Esta página no requiere conocimientos de programación.

## Instalar

1. Abrir **Catálogo de integraciones → Aplicaciones**.
2. Pulsar **Instalar** en la tarjeta o en el detalle de la aplicación.
3. Revisar el diálogo **Instalar aplicación** y confirmar.

Si la aplicación no trae recursos, el diálogo es una confirmación corta. Si los trae, muestra cada parte que corresponda:

<Screenshot src="/img/aplicaciones-integradas/instalar-aplicacion.png" alt="Diálogo Instalar aplicación del Catálogo de integraciones" caption="Instalar una aplicación de ejemplo con sus recursos" maxWidth={640} />

| Parte | Qué indica |
|---|---|
| **Recursos incluidos** | Las carpetas, microagentes, esquemas de datos, agentes o habilidades que la aplicación necesita. Ver [Recursos](#recursos) |
| **Conexiones** | Los servicios externos con los que se comunica la aplicación. Los marcados **Requiere configuración** necesitan datos de acceso. Ver [Conexiones](#conexiones) |
| **Esta aplicación limita quién ve sus datos** | Algunos modelos de datos solo muestran a cada usuario los registros que tiene asignados. Ver [Acceso a los datos](#acceso-a-los-datos) |
| **Acceso rápido** | **Fijar en la barra lateral**, marcado por defecto. Los administradores eligen **Solo para mí** o **Toda la organización**. Solo se ofrece para aplicaciones de tipo **Extensión** |

### Recursos

Los recursos obligatorios llevan un candado; los opcionales, una casilla para incluirlos o no (con tres o más, **Seleccionar opcionales** o **Desmarcar opcionales** los cambia todos a la vez). Bajo cada recurso se indica qué pasará: **Se creará al instalar**, **Se usará uno que ya existe**, **Se recuperará el que había** o **No se instalará**.

**Configurar** abre las opciones de un recurso:

- **Crear nuevo** o **Usar existente**, cuando en la organización ya hay uno que sirve.
- **Nombre**. Si ya existe uno igual, se propone otro que se puede cambiar.
- En las carpetas, la **Ubicación** (**Cambiar**) y **Quién la ve**.
- En los microagentes y agentes, el **Modelo de IA**. Solo lo puede elegir un administrador.

El primer recurso que necesita atención se abre solo. Nada se crea hasta confirmar la instalación.

:::info Límites de la suscripción
Los recursos que se crean cuentan para los límites de la suscripción. Si se supera alguno, el diálogo muestra **Se supera el límite de tu suscripción** con el detalle, y no deja instalar hasta desmarcar opcionales o usar recursos existentes. Agentes y microagentes comparten el mismo límite; el de carpetas se cuenta por usuario. Ver [Créditos y límites](/organizacion/creditos-y-limites#límites-de-la-suscripción).
:::

### Conexiones

Una aplicación puede comunicarse con servicios externos, por ejemplo el sistema de pedidos de la organización. Los servicios públicos no necesitan nada; los que piden usuario y contraseña o una clave de API quedan pendientes hasta que alguien con permiso para editar aplicaciones introduce los datos de acceso.

Al terminar, el aviso de instalación ofrece **Configurar conexión**, que lleva a la pestaña **Conexiones** de la aplicación. Hasta entonces, la aplicación no puede usar ese servicio. Ver [Conexiones](/aplicaciones-integradas/administrar#conexiones).

### Acceso a los datos

Si algún modelo de datos de la aplicación limita quién ve sus registros, hasta que se asignen accesos solo los verá quien puede editar aplicaciones. El aviso de instalación ofrece **Asignar accesos**, que lleva a la pestaña **Acceso a los datos**. Ver [Modelos y acceso a los datos](/aplicaciones-integradas/modelos-y-acceso-a-los-datos).

### Cuando no se puede instalar

Si un modelo de datos de la aplicación tiene un error, el diálogo muestra **No se puede instalar** con la lista de **Modelos afectados**. No hay nada que corregir en la organización: hay que indicárselo a soporte.

## Actualizar

Cuando hay una versión nueva, la tarjeta, **Instaladas** y la pestaña **General** de la aplicación muestran **Nueva versión**. Al pulsar **Actualizar**:

- Si la versión nueva solo cambia el código de la aplicación, se actualiza al momento.
- Si cambia algo más, el diálogo **Actualizar aplicación** indica **De la versión … a la …** y lo que cambia.

| Cambio | Qué se decide |
|---|---|
| Recursos **Nuevo** | Se incluyen o no. Los opcionales empiezan desmarcados |
| Recursos **Con cambios** | **Conservar actual** o **Aplicar cambios**. Si la organización modificó el recurso, se propone conservarlo |
| Recursos que la versión ya no incluye | Nada: se conservan en la organización |
| **Nuevas conexiones** | Después de actualizar hay que configurar sus datos de acceso |
| **Conexiones que cambian su forma de acceso** | Los datos de acceso guardados dejan de servir. Después de actualizar hay que configurarlas de nuevo |
| **Conexiones que se eliminarán** | Se borran con sus datos de acceso guardados |
| **Cambios en el acceso a los datos** | Para cada modelo, el campo o el acceso actual y el nuevo, y cuántas asignaciones de acceso se borrarán. Hay que marcar **Entiendo las consecuencias de los cambios en el acceso a los datos** |

Los registros que la aplicación ya guardó se conservan. Si un modelo de la versión nueva tiene un error, el diálogo muestra **No se puede actualizar** y la aplicación sigue en la versión instalada.

:::tip Después de actualizar
Si cambió el acceso a los datos, el aviso final ofrece **Revisar accesos**. Conviene revisar las asignaciones: las de los modelos que cambiaron de campo se borran.

Si la aplicación tiene [vistas públicas](/aplicaciones-integradas/vistas-publicas#al-actualizar-la-aplicación), hay que comprobar que siguen activas.
:::

## Configurar

**Configurar**, en el detalle de una aplicación instalada o en el menú **⋯** de **Instaladas**, abre su configuración: permisos, conexiones, datos y vistas públicas. Requiere permiso de lectura sobre **Aplicaciones**. Ver [Administrar una aplicación](/aplicaciones-integradas/administrar).

## Completar recursos

Si se borra un recurso que creó la aplicación, por ejemplo una carpeta, la instalación queda **Incompleta**. **Completar recursos**, en el detalle o en el menú **⋯** de **Instaladas**, abre un diálogo para crearlo de nuevo o usar uno que ya exista.

## Desinstalar

En **Instaladas** o en el detalle, abrir el menú **⋯** y pulsar **Desinstalar**. El diálogo separa lo que se pierde siempre de lo que se puede elegir:

| Qué | Al desinstalar |
|---|---|
| Registros de los modelos de datos | **Se eliminan siempre** y no se recuperan al reinstalar. Hay que marcar **Entiendo que perderé estos registros** |
| Configuración, permisos, conexiones, asignaciones de acceso y enlaces de vistas públicas | Se eliminan |
| Historial de actividad | Se conserva, salvo que se marque **Eliminar también el historial de actividad**. Si se conserva, vuelve a verse al reinstalar |
| **Recursos asociados** | Empiezan sin marcar. Solo se borran los que se marquen; si una carpeta tiene documentos, hay que confirmarlo |
| **Recursos que se conservarán** | Los que ya existían antes de instalar, los que usan otros elementos y los agentes con conversaciones |

El pie del diálogo indica cuántas confirmaciones faltan.

:::danger Datos de la aplicación
Desinstalar elimina de forma definitiva los registros que la aplicación guardó. Conviene exportarlos antes si se van a necesitar.
:::

## Buenas prácticas

:::tip Revisar antes de instalar
Conviene revisar en el detalle **Qué incluye** y, después de instalar, los permisos de la aplicación: deben corresponder a lo que promete hacer.
:::
