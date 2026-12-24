---
id: contactos
title: Contactos
sidebar_label: Contactos
sidebar_position: 4
description: El módulo Contactos de ConsulPoint. Personas y entidades con las que se relaciona la organización, su ficha, su actividad en las conversaciones y cómo clasificarlas.
---

# Contactos

<PageMeta route="/contacts">el que corresponda sobre **Contactos**</PageMeta>

**Contactos** reúne las personas y las entidades (empresas u organizaciones) con las que se relaciona la organización: clientes, proveedores, socios… Cada contacto tiene una ficha con sus datos, sus canales de mensajería y las conversaciones que ha tenido.

<Screenshot src="/img/contactos/contactos.png" alt="Lista de personas en Contactos de ConsulPoint" caption="Contactos → Personas" />

## Personas y entidades

El módulo tiene dos pestañas:

| Pestaña | Contenido | Filtros |
|---|---|---|
| **Personas** | Nombre, correo, teléfono, entidad, tipos de contacto, etiquetas y responsable. Las personas que también son usuarios de la plataforma llevan la marca **Usuario** | Búsqueda por nombre, correo o teléfono; **Tipo de contacto**, **Entidad**, **Responsable**, **Tipo de ficha** (**Usuarios** o **Contactos**) y **Etiqueta** |
| **Entidades** | Nombre legal, CIF, número de miembros, tipos de contacto, etiquetas y responsable. El **Identificador externo** está oculto y se activa en **Columnas** | Búsqueda por nombre legal, nombre comercial, CIF o identificador externo; **Tipo de contacto**, **Responsable** y **Etiqueta** |

Si hay filtros que no caben en la barra, **Más filtros** muestra el resto. Si un filtro no encuentra nada, la tabla ofrece limpiarlos.

En cada tabla, **Columnas** elige qué columnas se ven y **Densidad** cambia entre **Cómoda** y **Compacta**. La elección se guarda en el navegador, para cada tabla. En el teléfono, las columnas se ajustan solas al tamaño de la pantalla.

Los tipos de contacto y las etiquetas se gestionan en Configuración. Ver [Tipos de contacto](/organizacion/tipos-de-contacto) y [Etiquetas](/organizacion/etiquetas).

## Crear un contacto

**Crear** ofrece tres opciones. Solo aparece con permiso para crear en **Contactos**.

- **Nuevo contacto**: una persona. Basta con el nombre o los apellidos; además se pueden añadir documento, entidades, datos de contacto (correo, teléfono, WhatsApp, Telegram…), direcciones, tipos de contacto, etiquetas, responsable y notas.
- **Contacto desde usuario**: crea la ficha a partir de un usuario de la plataforma.
- **Nueva entidad**: una empresa u organización, a la que después se vinculan personas. Solo el nombre legal es obligatorio. El **Identificador externo** es el que usa esa entidad en un ERP u otro sistema: hasta 100 caracteres y sin repetir. Si ya lo tiene otra, aparece **Otra entidad ya usa este identificador.**

Al crear un contacto, si se parece a otro ya existente, la plataforma avisa con **Es posible que ya exista**.

## La ficha

Al abrir un contacto se ven tres pestañas: **Datos**, **Actividad** e **Historial**. La cabecera muestra su nombre, **Editar contacto** y, en el menú de más acciones, **Eliminar**. Al eliminar un contacto también se borra lo que los agentes recuerdan de esa persona.

### Datos

Los datos se ordenan en tarjetas, en dos columnas:

| Columna | Tarjetas |
|---|---|
| Izquierda | **Información general** (documento, tipos de contacto, etiquetas y responsable), **Canales de mensajería** (cada canal con su número de conversaciones y su última actividad), **Entidades** a las que pertenece, con su puesto, y **Equipos**, si el contacto es un usuario de la plataforma |
| Derecha | **Datos de contacto**, **Direcciones** y **Notas** |

Cada tarjeta se edita por separado. Una tarjeta vacía lo indica en una línea y ofrece añadir lo que falta (**Añadir dato**, **Añadir dirección**, **Añadir nota**). Los campos sin valor dicen qué falta, como **Sin registrar** o **Sin asignar**. En **Entidades**, **Añadir entidad** vincula otra, y el menú de cada una ofrece **Editar relación** y **Desvincular**: ni el contacto ni la entidad se borran. Para editar hace falta permiso de edición sobre **Contactos**.

Un canal de WhatsApp muestra **De baja** si la persona ya no recibe plantillas, con la fecha y el motivo. Con permiso de edición, el menú de cada canal de WhatsApp ofrece **Dar de baja de las plantillas** o **Quitar baja**. Ver [Baja de las plantillas de WhatsApp](/conversaciones/canales-y-atencion-humana#baja-de-las-plantillas-de-whatsapp).

<Screenshot src="/img/contactos/ficha.png" alt="Ficha de un contacto" caption="Ficha de un contacto → Datos" />

### Actividad

- **Conversaciones**: las del contacto en todos los canales, de 10 en 10 (**Cargar más**). Cada una muestra el icono de su canal y el nombre de la conexión (o **Interno** y **Aplicación externa**), con **· Grupo** si es un grupo de Telegram, el agente que la atendió, la fecha y el estado (**Pendiente**, **En atención** o **Resuelta**). El icono de un móvil junto a **En atención** indica que se tomó desde el móvil.
- **Memoria de agentes**, solo para administradores: los agentes con [memoria](/control/estudio/memoria) que atendieron al contacto, por canal. Cada uno indica **Con datos** o **Sin datos**, la fecha de la última actualización y, si el agente se desactivó o se retiró, **Desactivado**. Al abrir uno se ve lo que ese agente recuerda del contacto, y **Borrar memoria** lo borra después de confirmar. Lo que recuerda un agente se borra solo tras mucho tiempo sin mensajes con él.

<Screenshot src="/img/contactos/ficha-actividad.png" alt="Pestaña Actividad de la ficha de un contacto" caption="Ficha de un contacto → Actividad" />

### Historial

Los cambios que hicieron las [aplicaciones integradas](/aplicaciones-integradas) en el contacto, del más reciente al más antiguo: **Creado desde "…"** o **Actualizado desde "…"**, quién lo hizo (**Por …**), cuándo y qué cambió (nombre, datos de contacto, **Tipos de contacto añadidos** o **quitados**, **Etiquetas añadidas** o **quitadas**). Las ediciones hechas a mano en la ficha no aparecen aquí.

<Screenshot src="/img/contactos/ficha-historial.png" alt="Pestaña Historial de la ficha de un contacto" caption="Ficha de un contacto → Historial" />

En las personas, las aplicaciones solo completan los datos que estaban vacíos. Además, solo asignan los tipos de contacto y las etiquetas que la organización les permite. Ver [Tipos de contacto y etiquetas](/aplicaciones-integradas/administrar#tipos-de-contacto-y-etiquetas).

### La ficha de una entidad

Tiene tres pestañas:

- **Datos**: **Información general** a la izquierda, con el **Identificador externo**, y sus datos de contacto, direcciones y notas a la derecha.
- **Miembros**: una tabla con los contactos vinculados y su puesto, con búsqueda. El nombre de cada uno abre su ficha. Con permiso de edición, **Vincular contacto** añade uno, y el menú de cada fila ofrece **Editar puesto** y **Desvincular**: ni el contacto ni la entidad se borran.

<Screenshot src="/img/contactos/entidad-miembros.png" alt="Pestaña Miembros de la ficha de una entidad" caption="Ficha de una entidad → Miembros" />

- **Historial**: los cambios que hicieron las aplicaciones integradas, como en la ficha de una persona. A diferencia de las personas, en una entidad las aplicaciones también pueden sustituir o quitar datos que ya estaban: cada cambio muestra el valor anterior, tachado, y el nuevo.

<Screenshot src="/img/contactos/entidad-historial.png" alt="Pestaña Historial de la ficha de una entidad" caption="Ficha de una entidad → Historial" />

Al eliminar una entidad, sus personas siguen existiendo.

## Contactos y conversaciones

Cuando llega una conversación por WhatsApp, Telegram o una aplicación externa, la plataforma intenta reconocer al contacto. Si encuentra uno parecido, la conversación muestra **¿Es …?** con **Sí, es esta persona** o **Ahora no**. Desde **Más opciones**, en la cabecera de la conversación, también se puede asociar con **Asignar contacto**. Los grupos de Telegram no se asocian a ningún contacto. Ver [Canales y atención humana](/conversaciones/canales-y-atencion-humana#contactos).

## Límites

La suscripción fija el número máximo de personas y de entidades. Ver [Créditos y límites](/organizacion/creditos-y-limites#límites-de-la-suscripción).
