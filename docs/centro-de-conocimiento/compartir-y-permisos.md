---
id: compartir-y-permisos
title: Compartir y permisos
sidebar_label: Compartir y permisos
sidebar_position: 5
description: Cómo compartir carpetas del Centro de Conocimiento de ConsulPoint con personas, espacios de trabajo y agentes, y qué permite cada nivel de acceso.
---

# Compartir y permisos

Las carpetas se comparten con personas, con [espacios de trabajo](/modulos/espacios-de-trabajo) y con agentes. Se comparten carpetas, no archivos sueltos: para dar acceso a un archivo, se comparte la carpeta que lo contiene.

## Compartir una carpeta

1. En el menú de la carpeta, pulsar **Compartir**.
2. En **Añadir personas, espacios de trabajo o agentes**, buscar y elegir los destinatarios. Aparecen agrupados en **Personas**, **Espacios de trabajo** y **Agentes**, y se acumulan en **Por añadir**.
3. Elegir el nivel de acceso de cada uno.
4. Pulsar **Guardar cambios**. Hasta entonces no se aplica nada.

<Screenshot src="/img/centro-de-conocimiento/compartir.png" alt="Ventana Compartir de una carpeta en el Centro de Conocimiento de ConsulPoint" caption="Compartir una carpeta" maxWidth={640} />

Una carpeta se puede compartir con un máximo de 10 personas y 5 agentes. Para compartir con un espacio de trabajo hay que ser miembro de ese espacio.

## Niveles de acceso

| Nivel | Qué permite |
|---|---|
| **Puede ver** | Abrir y descargar el contenido |
| **Puede editar** | Además, subir archivos y recursos multimedia, crear subcarpetas, editar la carpeta, cambiar el nombre de los archivos, moverlos, prepararlos para los agentes y lanzar **Extraer datos** en toda la carpeta |
| **Puede administrar** | Además, compartir, eliminar, gestionar aplicaciones y extraer o borrar los datos de un archivo concreto |

Los agentes solo pueden tener dos niveles:

| Nivel del agente | Qué permite |
|---|---|
| **Puede ver** | Usar en sus respuestas los documentos de la carpeta |
| **Puede editar** | Además, guardar en ella los documentos que genera. Ver [Generar documentos](/control/estudio/agentes#generar-documentos) |

El nivel de acceso a la carpeta se suma al rol de la persona: para editar hace falta, además, un rol con permiso de edición sobre Centro de Conocimiento, y para eliminar, uno con permiso de eliminación. Ver [Roles](/organizacion/roles).

Dos casos que dan más acceso que el nivel:

- **Lo que sube cada uno.** Quien sube un archivo o añade un recurso multimedia puede cambiarle el nombre, eliminarlo, prepararlo y extraer sus datos, aunque en la carpeta solo tenga **Puede editar**.
- **El propietario de la carpeta.** Tiene **Puede administrar** sobre todo lo que otros suben a ella, también en sus subcarpetas.

## Herencia

Compartir una carpeta da acceso a todo lo que contiene, incluidas sus subcarpetas y lo que se añada después. En la ventana **Compartir** de una subcarpeta, ese acceso aparece como **Heredado**, con la carpeta de la que viene (**Desde la carpeta "…"**), y solo se cambia desde esa carpeta.

## Quitar el acceso

En la ventana **Compartir**, pulsar **Quitar acceso** junto al destinatario y después **Guardar cambios**. Hasta guardar, **Deshacer** lo revierte.

Al quitar el acceso a un agente, deja de buscar en esa carpeta.

## Dónde se ve lo compartido

- Quien recibe una carpeta la encuentra en **Compartidos conmigo**.
- Los miembros de un espacio de trabajo encuentran las carpetas compartidas con el espacio al trabajar dentro de él.
- En **Mis documentos**, la columna **Compartido con** y **Ver detalles** (**Quién tiene acceso**) muestran con quién está compartida cada carpeta.

Un enlace a una carpeta que otra persona ha compartido se abre en **Compartidos conmigo**. Si la carpeta se ha eliminado o ya no se tiene acceso, la plataforma muestra **No se ha podido abrir esta carpeta**, con un botón para volver al inicio del espacio.
