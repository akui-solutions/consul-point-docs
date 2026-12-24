---
id: conocimiento-de-los-agentes
title: Conocimiento de los agentes
sidebar_label: Conocimiento de los agentes
sidebar_position: 4
description: Cómo un agente de ConsulPoint lee los documentos del Centro de Conocimiento, cómo comprobar que un archivo está disponible y qué hacer cuando no lo está.
---

# Conocimiento de los agentes

Un agente responde con los documentos de las carpetas que se comparten con él. Esta página explica cómo darle ese acceso, cómo comprobar que un archivo ya está disponible y qué límites tiene.

## Dar acceso a un agente

Hay dos caminos, con el mismo resultado:

- Desde el Centro de Conocimiento: **Compartir** la carpeta y añadir el agente (ver [Compartir y permisos](/centro-de-conocimiento/compartir-y-permisos)).
- Desde el [Estudio](/modulos/estudio): vincular la carpeta en la configuración del agente.

Con **Puede ver**, el agente consulta el contenido, pero no lo modifica. Con **Puede editar**, además guarda en la carpeta los [documentos que genera](/control/estudio/agentes#generar-documentos). Una carpeta se puede compartir con un máximo de 5 agentes.

## Qué lee el agente

- **Toda la carpeta**: los archivos de la carpeta compartida y de todas sus subcarpetas.
- **Los archivos nuevos**: lo que se sube después a esas carpetas se prepara automáticamente.
- **Solo los formatos que puede leer**: PDF, Word, Excel, texto y Markdown (ver [Formatos y límites](/centro-de-conocimiento/subir-documentos#formatos-y-límites)). Las imágenes sueltas no.

## Preparación

Antes de que un agente pueda leer un archivo, la plataforma lo prepara: extrae el texto (de los PDF, con el [servicio de conversión](/centro-de-conocimiento/carpetas-y-archivos#conversión-de-pdf) de la carpeta), lo divide en fragmentos y los indexa para poder buscar por significado y no solo por palabras exactas. Cómo se divide y qué recibe el agente en cada búsqueda se ajusta en [Búsqueda de los agentes](/centro-de-conocimiento/busqueda-de-los-agentes).

La preparación empieza sola al compartir la carpeta con un agente y al subir archivos a una carpeta compartida. Tarda unos minutos por archivo; con muchos archivos, más. Mientras tanto, la lista muestra junto al archivo **Preparándose para agentes…**. Si falla, la plataforma avisa con una notificación y el archivo queda marcado con **No se ha podido preparar para agentes**, con el motivo; quien puede prepararlo lo pulsa para volver a intentarlo.

### Comprobar si un archivo está disponible

Al abrir un archivo, **Disponibilidad para agentes** indica su estado:

| Estado | Significado |
|---|---|
| **Disponible** | Los agentes leen su contenido actual |
| **Disponible · Actualización pendiente** | Los agentes lo consultan, pero con su contenido o la configuración anterior de la carpeta. Debajo se indica el motivo y qué hacer. Ver [Actualizar los documentos](/centro-de-conocimiento/actualizar-los-documentos#documentos-pendientes-en-la-lista) |
| **Preparándose…** | En curso |
| **No se ha podido preparar** | La preparación falló. Debajo se indica el motivo, por ejemplo que el PDF supera el número de páginas admitido, que no se pudo leer su texto o que el agente de descripción de imágenes de la carpeta ya no está disponible. Se ofrece **Volver a preparar** |
| **No disponible todavía** | Los agentes tienen acceso a la carpeta, pero aún no pueden leer este archivo |

### Acciones manuales

Desde **Mostrar información**, en un archivo de una carpeta compartida con un agente:

| Acción | Cuándo usarla |
|---|---|
| **Preparar para agentes** | El archivo no se preparó, por ejemplo porque falló |
| **Volver a preparar** | El archivo cambió o se cambió la configuración de búsqueda de la carpeta. Los agentes lo leen de nuevo desde cero. Si cambió la conversión de PDF, antes hay que **Rehacer la versión en texto** |
| **Retirar de los agentes** | Que los agentes dejen de leer este archivo concreto. El archivo no se borra y la carpeta sigue compartida |

**Preparar para agentes** y **Volver a preparar** están disponibles para quien subió el archivo o tiene **Puede editar** sobre la carpeta. **Retirar de los agentes** requiere ser el propietario de la carpeta o tener **Puede administrar**. Preparar un archivo consume créditos de la organización.

## Cómo responde el agente

En cada pregunta, el agente busca en las carpetas a las que tiene acceso los fragmentos más relacionados y responde a partir de ellos. No lee todos los documentos enteros cada vez. Cuántos fragmentos recibe y cómo se buscan se ajusta en [Búsqueda de los agentes](/centro-de-conocimiento/busqueda-de-los-agentes#resultados-de-búsqueda).

:::info El agente respeta los permisos de quien pregunta
En [Conversaciones](/modulos/conversaciones), el agente solo busca en las carpetas compartidas con él **a las que también tiene acceso la persona que conversa**. Dos personas pueden obtener respuestas distintas del mismo agente si tienen acceso a carpetas distintas.
:::

## Buenas prácticas

:::tip Documentos que se entienden bien
- Un tema por documento y títulos claros. Ayuda a que la búsqueda encuentre el fragmento correcto.
- En PDF escaneados o con tablas complejas, usar el servicio **Avanzado** y revisar la [versión en texto](/centro-de-conocimiento/subir-documentos#versión-en-texto-de-los-pdf) antes de compartir.
- Compartir con cada agente solo las carpetas de su tema. Menos contenido irrelevante, mejores respuestas.
:::
