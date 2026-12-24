---
id: tipos-de-contacto
title: Tipos de contacto
sidebar_label: Tipos de contacto
sidebar_position: 10
description: Los tipos que clasifican a las personas y entidades de Contactos en ConsulPoint. Tipos predefinidos y propios.
---

# Tipos de contacto

<PageMeta route="/settings/contacts/types">permiso sobre **Contactos**</PageMeta>

Los tipos clasifican a las personas y entidades de [Contactos](/modulos/contactos): **Cliente**, **Proveedor**, **Socio**… Un contacto puede tener varios tipos, y en Contactos se filtra por ellos. Se gestionan en **Configuración → Tipos de contacto**.

<Screenshot src="/img/configuracion/tipos-de-contacto.png" alt="Tipos de contacto en Configuración" caption="Configuración → Tipos de contacto" />

## Predefinidos y propios

| Origen | Tipos |
|---|---|
| **Predefinido** | **Cliente**, **Cliente potencial**, **Proveedor**, **Socio** y **Colaborador**. Están siempre disponibles y no se pueden editar ni eliminar: llevan un candado en lugar del menú. Su nombre se muestra en el idioma de la plataforma |
| **Personalizado** | Los que crea la organización. Conservan el nombre que se les dio, en cualquier idioma |

## Crear un tipo

Pulsar **Nuevo tipo** y completar:

| Campo | Contenido |
|---|---|
| **Nombre** | Obligatorio, hasta 100 caracteres, sin repetir el de otro tipo |
| **Color** | Uno de la paleta o un **Color personalizado**. Identifica el tipo en los listados y las fichas |
| **Ubicación en la lista** | En **Más opciones**: **Antes de "…"** otro tipo o **Al final**. Así aparece en los selectores y en la tabla |

La **Vista previa** muestra cómo se verá el tipo. **Crear tipo** lo guarda. Los tipos propios se editan desde el menú de su fila, con los mismos campos.

La tabla muestra el **Nombre**, la **Vista previa** y el **Origen** de cada tipo.

## Eliminar un tipo

**Eliminar**, desde el menú de la fila, pide confirmación. Se puede usar aunque el tipo esté en uso: los contactos y entidades que lo tenían lo pierden y conservan sus demás tipos. Si después se crea un tipo con el mismo nombre, se recupera.

## Permisos

Crear, editar y eliminar tipos depende de los permisos del rol sobre **Contactos**, y cada botón solo aparece con el permiso correspondiente.

Las [aplicaciones integradas](/aplicaciones-integradas) con permiso sobre Contactos solo asignan los tipos que la organización les permite. Ver [Tipos de contacto y etiquetas](/aplicaciones-integradas/administrar#tipos-de-contacto-y-etiquetas).
