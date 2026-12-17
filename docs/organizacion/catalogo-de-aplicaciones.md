---
id: catalogo-de-aplicaciones
title: Catálogo de integraciones
sidebar_label: Catálogo de integraciones
sidebar_position: 3
description: El Catálogo de integraciones de ConsulPoint. Aplicaciones, conectores, habilidades y agentes ya hechos que la organización puede instalar, actualizar y desinstalar.
---

# Catálogo de integraciones

<PageMeta route="/store">permiso sobre **Aplicaciones**, **Conectores**, **Habilidades** o **Estudio**</PageMeta>

El **Catálogo de integraciones** reúne lo que la organización puede instalar sin construirlo desde cero: [aplicaciones integradas](/aplicaciones-integradas), [conectores](/organizacion/conectores) para los agentes, [habilidades](/control/estudio/habilidades) y [agentes](/control/estudio/agentes-del-catalogo). Se abre desde **Catálogo de integraciones**, en el menú lateral.

<Screenshot src="/img/catalogo/catalogo.png" alt="Pestaña Aplicaciones del Catálogo de integraciones" caption="Catálogo de integraciones → Aplicaciones (aplicaciones de ejemplo)" />

## Pestañas

| Pestaña | Ruta | Contenido | Se ve con permiso sobre |
|---|---|---|---|
| **Aplicaciones** | `/store/apps` | Aplicaciones integradas, con búsqueda y categorías | **Aplicaciones** |
| **Conectores** | `/store/connectors` | Conectores para los agentes, con búsqueda | **Conectores** |
| **Habilidades** | `/store/skills` | Habilidades para la biblioteca del Estudio, con búsqueda | **Habilidades** |
| **Agentes** | `/store/agents` | Agentes ya hechos, con búsqueda. Ver [Agentes del catálogo](/control/estudio/agentes-del-catalogo) | **Estudio** |
| **Instaladas** | `/store/installed` | Todo lo instalado en la organización | Cualquiera de los anteriores |

`/store` abre la primera pestaña a la que se tiene acceso.

En **Aplicaciones**, las categorías se eligen con las etiquetas que hay bajo el buscador (**Todas** y una categoría a la vez); las que no caben se abren desde **… categorías más**. Cada pestaña muestra cuántos elementos hay y carga 12 cada vez, con **Cargar más**. Los destacados aparecen primero, y después los que aún no están instalados.

## Las tarjetas

Cada tarjeta muestra el icono, el nombre, una línea según el tipo y una descripción:

| Tipo | Línea bajo el nombre |
|---|---|
| Aplicación | Su tipo: **Extensión**, **Visualizador** o **Filtro**. Ver [Dónde aparecen](/aplicaciones-integradas/donde-aparecen) |
| Conector o habilidad | Sus categorías |
| Agente | Quién lo publica (**Por …**) y qué incluye (especialistas, microagentes, habilidades…) |

Los elementos destacados por ConsulPoint llevan un sello en la esquina superior derecha.

El pie de la tarjeta indica el estado y ofrece una sola acción:

| Estado | Acción |
|---|---|
| Sin instalar | **Instalar**, o **Ver detalles** si el rol no permite instalar |
| **Instalada** | **Abrir** (aplicación o agente), **Configurar** (conector), **Ver habilidad** (habilidad) o **Ver detalles** (visualizador, que no se abre por sí solo) |
| **Asignada** | Igual que instalada: ConsulPoint o la distribuidora lo activó para la organización |
| **Nueva versión** | **Actualizar**, si el rol lo permite |
| **No disponible** | Se retiró del catálogo. Ver [Elementos retirados](#elementos-retirados) |

Una habilidad que no cabe en la suscripción muestra **Instalar** desactivado, con el motivo al pasar el puntero.

## El detalle

Al pulsar una tarjeta se abre su detalle:

- **Cabecera**: el icono, el nombre, el estado y las acciones. El menú **⋯** tiene **Desinstalar**.
- **Datos**: la versión (o la **Versión instalada**, con **Nueva: …** o **Al día**), la **Fecha de instalación** y quién instaló, el número de organizaciones que lo usan (a partir de 10) y la categoría.
- **Contenido**, según el tipo:

| Tipo | Qué muestra |
|---|---|
| Aplicación sin instalar | **Qué incluye**: los recursos que crea (carpetas, microagentes, esquemas de datos, agentes, habilidades), cada uno **Obligatorio** u **Opcional** |
| Aplicación instalada | **Recursos de la aplicación**: cuáles se crearon al instalar y cuáles se reutilizaron, y si se borraron o la organización los modificó |
| Habilidad | **Vista previa de las instrucciones** y **Archivos incluidos** |
| Agente | **Para empezar** (ideas para la primera conversación) y **Qué incluye** |
| Conector | El tipo de conexión |

Si a una aplicación instalada le faltan recursos, el detalle lo indica y ofrece **Completar recursos**.

## Instalar, actualizar y desinstalar

| | Aplicación | Conector | Habilidad |
|---|---|---|---|
| **Instalar** | Un diálogo resume los recursos, las conexiones y el acceso a los datos. Ver [Instalar, actualizar y desinstalar](/aplicaciones-integradas/instalar-y-administrar) | Directo. Después se configura y se asigna a los agentes. Ver [Conectores](/organizacion/conectores) | Directo. Queda en la biblioteca del Estudio; si el nombre ya existe, se guarda con otro |
| **Actualizar** | Un diálogo muestra lo que cambia antes de aplicarlo | Directo, desde el detalle | Pide confirmación. Sustituye instrucciones y archivos; conserva nombre, estado y agentes |
| **Desinstalar** | Un diálogo indica qué se pierde y qué recursos se borran | Pide confirmación. Los activados fuera del catálogo no se pueden desinstalar | Pide confirmación. Se borra de la biblioteca y de los agentes que la usaban |

Los agentes se instalan, actualizan y desinstalan como se explica en [Agentes del catálogo](/control/estudio/agentes-del-catalogo).

Instalar, actualizar y completar recursos requieren permiso de crear sobre el módulo correspondiente (en los agentes, **Estudio**); desinstalar, permiso de eliminar. La suscripción fija cuántas carpetas, agentes y microagentes, esquemas de datos, habilidades y conectores se pueden tener: si una instalación supera algún límite, el diálogo lo indica y no deja continuar. Ver [Créditos y límites](/organizacion/creditos-y-limites#límites-de-la-suscripción).

## Instaladas

Una tabla con todo lo instalado en la organización.

| Columna | Contenido |
|---|---|
| **Nombre** | Icono, nombre y tipo. Si ConsulPoint o la distribuidora lo activó para la organización, lo indica (**Asignada a tu organización** o **Asignada por tu distribuidor**) |
| **Versión** | La versión instalada |
| **Instalación** | Fecha y quién lo instaló. Se ordena de la más reciente a la más antigua |
| **Estado** | **Al día**, **Nueva versión**, **Actualizando…**, **Instalación incompleta** o **No disponible** |
| **Acciones** | La acción de la tarjeta y el menú **⋯** con **Ver detalles**, **Completar recursos** (si la instalación está incompleta) y **Desinstalar** |

Se puede buscar y filtrar por **Tipo** y por **Estado** (**Al día**, **Nueva versión**, **Incompleta**, **No disponible**). Si hay actualizaciones pendientes, el enlace **… actualizaciones disponibles** muestra solo esas.

Una instalación queda **incompleta** cuando le falta algún recurso, por ejemplo porque se borró una carpeta que creó. **Completar recursos** abre un diálogo para crearlos de nuevo o usar uno que ya exista.

## Elementos retirados

Si quien publica un elemento lo retira del catálogo, desaparece de las pestañas de búsqueda, pero sigue en **Instaladas** con el estado **No disponible**:

| Situación | Efecto |
|---|---|
| Retirado del catálogo | Sigue instalado y funcionando. Se puede desinstalar, pero ya no se puede reinstalar ni actualizar |
| Retirado y desactivado | Una aplicación ya no se puede abrir y un agente deja de responder. El detalle ofrece **Desinstalar**; lo que creó en la organización se conserva, salvo que se elija borrarlo |

Los elementos del catálogo los publica ConsulPoint. Los agentes también los pueden publicar las distribuidoras para sus organizaciones. Ver [Publicar agentes en el catálogo](/control/estudio/publicar-agentes).
