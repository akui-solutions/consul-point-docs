---
id: actualizar-los-documentos
title: Actualizar los documentos
sidebar_label: Actualizar los documentos
sidebar_position: 6
description: Qué pasa con los documentos de una carpeta del Centro de Conocimiento de ConsulPoint cuando cambia su preparación o su conversión de PDF. Revisar la actualización, enviar los documentos, créditos y documentos pendientes.
---

# Actualizar los documentos

<PageMeta route="/knowledge-hub">editar sobre **Centro de conocimiento** y poder editar la carpeta; crear para calcular el impacto y actualizar</PageMeta>

Cuando cambia la forma en que se preparan los documentos de una carpeta, los que ya estaban preparados **no se rehacen solos**: los agentes siguen leyéndolos como antes. Así un cambio no consume créditos ni deja a los agentes sin documentos sin que nadie lo decida.

Esta página explica cómo ver qué documentos quedaron pendientes y cómo actualizarlos.

## Qué deja documentos pendientes

| Cambio | Dónde se hace |
|---|---|
| Cualquier ajuste de **Preparación de documentos**: tipo de contenido, extracción de tablas, imágenes de los PDF, opciones avanzadas | [Búsqueda de los agentes](/centro-de-conocimiento/busqueda-de-los-agentes#preparación-de-documentos) |
| Cambiar el tipo de configuración o la plantilla de la carpeta | [Búsqueda de los agentes](/centro-de-conocimiento/busqueda-de-los-agentes#tipo-de-configuración) |
| Editar la preparación de una plantilla vinculada a la carpeta | [Plantillas de búsqueda](/centro-de-conocimiento/plantillas-de-busqueda#editar-una-plantilla) |
| Cambiar el servicio de **Conversión de PDF** o el **Descriptor de imágenes** de la carpeta | [Carpetas y archivos](/centro-de-conocimiento/carpetas-y-archivos#conversión-de-pdf) |
| Rehacer o editar la versión en texto de un PDF | [Subir documentos](/centro-de-conocimiento/subir-documentos#versión-en-texto-de-los-pdf) |

Los cambios en **Resultados de búsqueda** y en el agente de búsqueda no dejan nada pendiente: se aplican desde el siguiente mensaje.

Mientras un documento está pendiente, los agentes **lo siguen consultando** con la preparación anterior. No desaparece de las respuestas.

Los documentos que se suben después del cambio ya se preparan con la configuración nueva.

## Revisar la actualización

Antes de actualizar, la ventana **Revisar actualización** calcula a qué documentos afecta. Aparece al guardar un cambio que afecta a la preparación (si hay documentos afectados) y cada vez que se pulsa **Actualizar documentos**: el cálculo se rehace siempre, para que refleje el estado actual.

<Screenshot src="/img/centro-de-conocimiento/busqueda-revisar-actualizacion.png" alt="Ventana Revisar actualización con los documentos que necesitan actualizarse" caption="Revisar actualización" maxWidth={480} />

| Dato | Significa |
|---|---|
| **Necesitan actualizarse** | El número de documentos de la carpeta y sus subcarpetas que se enviarán |
| **Pendientes de enviar** y **Ya en curso** | Si algunos ya se están actualizando, se muestran aparte y no se vuelven a enviar |
| **Páginas facturables identificadas** | Las páginas de los PDF que se convierten de nuevo con el servicio **Avanzado**. Si no se pueden calcular: **No disponible** |
| **Consumo de créditos de IA** | Aviso de que la actualización consume créditos y de que el total no se puede calcular por adelantado. Indica también si las páginas escaneadas o la descripción de imágenes suman consumo |
| **Procesamiento necesario** | Desglose plegable: cuántos documentos hay que **Volver a preparar** (con el contenido ya extraído) y cuántos PDF hay que **Convertir de nuevo a texto**, con el servicio de conversión |

Con las cifras a la vista, se elige:

| Botón | Qué hace |
|---|---|
| **Guardar y actualizar** | Guarda la configuración y envía los documentos. Al guardar un cambio |
| **Solo guardar** | Guarda la configuración. Los documentos quedan pendientes hasta que se actualicen. Al guardar un cambio |
| **Actualizar documentos** | Envía los documentos pendientes. Cuando la configuración ya estaba guardada |
| **Volver** | Cierra la revisión sin enviar nada |

Si ningún documento necesita actualizarse, la ventana lo dice (**Ningún documento necesita actualizarse.**); si todos están ya en curso, muestra **Actualización en curso**. Si no se puede calcular el impacto, ofrece **Reintentar** (y **Solo guardar**, si se estaba guardando un cambio).

Calcular el impacto y actualizar requieren permiso de crear sobre el **Centro de conocimiento**, el mismo que hace falta para subir documentos. Si el rol no lo tiene, la ventana lo indica.

## Enviar los documentos

<Screenshot src="/img/centro-de-conocimiento/busqueda-enviando.png" alt="Ventana Enviando documentos con el progreso del envío" caption="Enviando documentos" maxWidth={480} />

Al confirmar, **Enviando documentos** muestra el progreso (**Documentos enviados**, … de …). La plataforma envía los documentos por tandas hasta terminar, sin que haya que hacer nada. Si el servicio pide esperar, el progreso muestra **Esperando para continuar…** y se reanuda solo.

- **Salir del envío** detiene el envío, después de confirmar. Los documentos ya enviados siguen procesándose; los demás quedan pendientes de enviar y se continúan después desde la configuración de búsqueda (**Envío incompleto** → **Continuar actualización**).
- Al terminar, **Documentos enviados** confirma cuántos se enviaron. **Entendido** cierra la ventana. La actualización continúa en segundo plano.

Si alguien cambia la configuración entre la revisión y el envío, la plataforma no envía nada: **La configuración ha cambiado**. **Revisar de nuevo** vuelve a calcular el impacto. Así nadie paga por un cambio que no vio.

Si el envío falla, la ventana lo explica. Si se habían enviado algunos (**Envío incompleto**), ofrece **Continuar actualización**; si no se envió ninguno, **Reintentar actualización**. Los motivos posibles:

| Mensaje | Qué hacer |
|---|---|
| **No hay créditos de IA suficientes para actualizar los documentos.** | Añadir créditos. Quien administra la organización tiene el botón **Gestionar créditos de IA**. Ver [Créditos y límites](/organizacion/creditos-y-limites) |
| **No tienes permiso para actualizar los documentos de esta carpeta.** | Pedir a alguien con permiso de edición en la carpeta que actualice los documentos |
| **La carpeta ya no existe o no está disponible en este espacio.** | Comprobar que la carpeta sigue existiendo y el espacio de trabajo |
| **El servicio está recibiendo demasiadas solicitudes. Inténtalo de nuevo en unos minutos.** | Esperar y continuar |

## Actualizar los documentos pendientes

<Screenshot src="/img/centro-de-conocimiento/busqueda-pendientes.png" alt="Aviso Actualización pendiente en la ventana Configuración de búsqueda" caption="Configuración de búsqueda con documentos pendientes" maxWidth={560} />

Si se eligió **Solo guardar**, o si los documentos quedaron pendientes por otro motivo, la ventana **Configuración de búsqueda** muestra un aviso al principio, con su acción:

| Aviso | Significa | Acción |
|---|---|---|
| **Actualización pendiente** | Hay documentos que todavía usan la configuración anterior | **Actualizar documentos** |
| **Actualización parcial** | Hay documentos pendientes y otros en curso | **Actualizar pendientes** |
| **Actualización en curso** | Los documentos se están actualizando | **Comprobar estado** |
| **Envío incompleto** | Se salió del envío antes de terminar | **Continuar actualización** |
| **Documentos con errores** | Algunos documentos no se pudieron actualizar; los agentes siguen usando su versión anterior | **Revisar actualización** |

Si hay cambios sin guardar, primero hay que guardarlos. Cuando todo está al día, el aviso desaparece.

Los documentos se actualizan en segundo plano. Mientras tanto, los agentes siguen leyendo la versión anterior de cada documento y pasan a la nueva a medida que termina. La plataforma avisa con una notificación si alguno falla; de los que terminan bien no hay aviso.

:::info Envío incompleto y errores
**Envío incompleto** y **Documentos con errores** solo los ve quien hizo el envío, durante la sesión. Los documentos que fallaron vuelven a contar como pendientes, así que cualquiera que pueda editar la carpeta ve **Actualización pendiente**.
:::

## Créditos

Toda actualización consume créditos de IA: volver a preparar un documento consume créditos, y convertir de nuevo los PDF suma el coste de la conversión:

| Qué se actualiza | Consumo |
|---|---|
| Volver a preparar cualquier documento | Créditos según el tamaño del documento |
| PDF con el servicio de conversión **Esencial** | Además, las páginas escaneadas consumen créditos al reconocer su texto |
| PDF con el servicio **Avanzado** | Además, créditos por página. **Revisar actualización** muestra las páginas facturables |
| Descripción de imágenes | Además, créditos por cada imagen descrita |

Sin créditos, la plataforma no deja actualizar. Ver [Créditos y límites](/organizacion/creditos-y-limites).

## Documentos pendientes en la lista

<Screenshot src="/img/centro-de-conocimiento/busqueda-marcas.png" alt="Lista de una carpeta con documentos pendientes de actualizar marcados" caption="Documentos pendientes en la lista de una carpeta" maxWidth={1166} />

- **Carpeta**: una marca ámbar con reloj junto al nombre: **Actualización pendiente**. Quien puede editar la carpeta la pulsa para abrir la configuración. Las demás marcas de la carpeta se explican en [Búsqueda de los agentes](/centro-de-conocimiento/busqueda-de-los-agentes#dónde-se-ve-la-configuración-de-una-carpeta).
- **Documento**: un reloj junto al nombre: **Documento pendiente de actualizar**. Al pasar el ratón indica el motivo y qué hacer.

| Motivo | Qué hacer |
|---|---|
| **Necesita actualizarse para utilizar la configuración de búsqueda actual de su carpeta.** | Abrirlo y pulsar **Volver a preparar**, o actualizar toda la carpeta |
| **La conversión de PDF de su carpeta cambió.** | Abrirlo, pulsar **Rehacer la versión en texto** y, cuando termine, **Volver a preparar**. O actualizar toda la carpeta, que hace los dos pasos |
| Sin motivo (cambió su versión en texto) | Abrirlo y pulsar **Volver a preparar** |

### En la ficha del documento

<Screenshot src="/img/centro-de-conocimiento/archivo-actualizacion-pendiente.png" alt="Ficha de un documento con Disponibilidad para agentes: Disponible, actualización pendiente" caption="Ficha de un documento pendiente de actualizar" maxWidth={360} />

**Disponibilidad para agentes** indica el estado de cada documento:

| Estado | Significa |
|---|---|
| **Disponible** | Los agentes leen su contenido actual |
| **Disponible · Actualización pendiente** | Los agentes lo consultan, pero con la preparación o el contenido anterior. Debajo se explica el motivo |
| **Preparándose…** | Se está preparando |
| **No se ha podido preparar** | La preparación falló. Debajo se indica el motivo. Ver [Conocimiento de los agentes](/centro-de-conocimiento/conocimiento-de-los-agentes#comprobar-si-un-archivo-está-disponible) |
| **No disponible todavía** | Los agentes aún no pueden leerlo |

:::warning Los PDF van en dos pasos
Si la conversión de PDF de la carpeta cambió, **Volver a preparar** no basta: el documento seguiría con la versión en texto anterior. Primero hay que **Rehacer la versión en texto** (el botón que ofrece la ficha) y después **Volver a preparar**. Actualizar toda la carpeta desde **Configuración de búsqueda** hace los dos pasos solo.
:::

## Buenas prácticas

:::tip Actualizar fuera de horas de uso
En carpetas grandes, la actualización puede tardar. Los agentes siguen respondiendo, pero con una mezcla de documentos ya actualizados y pendientes hasta que termine.
:::

:::tip Revisar las páginas facturables
Antes de **Actualizar documentos** en carpetas con muchos PDF y servicio **Avanzado**, conviene mirar las páginas facturables en **Revisar actualización**.
:::
