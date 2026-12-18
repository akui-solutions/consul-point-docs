---
id: etiquetas
title: Etiquetas
sidebar_label: Etiquetas
sidebar_position: 11
description: Las etiquetas de ConsulPoint, compartidas por toda la organización, para clasificar personas, entidades y habilidades.
---

# Etiquetas

<PageMeta route="/settings/tags">permiso sobre **Etiquetas**</PageMeta>

Las etiquetas son palabras compartidas por toda la organización para clasificar elementos y encontrarlos después. Se crean en **Configuración → Etiquetas**.

<Screenshot src="/img/configuracion/etiquetas.png" alt="Etiquetas en Configuración" caption="Configuración → Etiquetas (datos de ejemplo)" />

La tabla muestra el **Nombre** de cada etiqueta, quién la creó y cuándo (**Creación**) y su **Última actualización**. **Buscar por nombre** encuentra etiquetas sin importar mayúsculas ni acentos.

## Dónde se usan

| Elemento | Dónde se pone | Dónde se filtra |
|---|---|---|
| Personas y entidades de [Contactos](/modulos/contactos) | Campo **Etiquetas** de la ficha | Filtro **Etiqueta** de cada lista |
| [Habilidades](/control/estudio/habilidades) | Campo **Etiquetas** de la habilidad (hasta 20) | Búsqueda **Buscar por nombre o etiqueta** de la biblioteca |

Para ver y elegir etiquetas hace falta permiso de ver **Etiquetas**.

Las [aplicaciones integradas](/aplicaciones-integradas) con permiso sobre Contactos solo asignan las etiquetas que la organización les permite. Ver [Tipos de contacto y etiquetas](/aplicaciones-integradas/administrar#tipos-de-contacto-y-etiquetas).

## Crear, editar y eliminar

- **Nueva etiqueta**: solo pide un **Nombre**, de 2 a 30 caracteres. Si ya existe otra con ese nombre, el campo avisa con **Ya hay una etiqueta con ese nombre.**
- **Editar**, desde el menú de la fila, cambia el nombre en todo lo que la tiene asignada.
- **Eliminar**, desde el mismo menú, pide confirmación: **¿Eliminar la etiqueta?** La etiqueta se quita de los contactos, entidades y habilidades que la tienen; esos elementos no se eliminan. No se puede deshacer.

Cada acción requiere el permiso correspondiente sobre **Etiquetas**, y el menú de la fila solo muestra las permitidas. Sin una suscripción activa no se pueden crear etiquetas. La suscripción fija el número máximo de etiquetas. Ver [Créditos y límites](/organizacion/creditos-y-limites#límites-de-la-suscripción).
