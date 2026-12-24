---
id: conversar-con-un-agente
title: Conversar con un agente
sidebar_label: Conversar con un agente
sidebar_position: 2
description: Cómo iniciar una conversación con un agente en ConsulPoint, adjuntar archivos, dictar, usar la búsqueda web, ver las fuentes de cada respuesta, ver lo que recuerda el agente y probarlo.
---

# Conversar con un agente

Cómo iniciar una conversación, escribir, adjuntar archivos, usar las herramientas del agente y entender sus respuestas.

## Iniciar una conversación

Al entrar en Conversaciones, o al pulsar **Nueva conversación** en la lista, aparece la pantalla de inicio: **Hola, …** e **Inicia una nueva conversación**.

1. En **Canal de conversación**, dejar **Conversación interna**. **WhatsApp** y **Telegram** inician una conversación con un contacto externo; ver [Canales y atención humana](/conversaciones/canales-y-atencion-humana#iniciar-una-conversación-por-whatsapp-o-telegram).
2. En **¿Con qué agente quieres hablar?**, pulsar la tarjeta de un agente, con su nombre y su descripción. **Ver todos los agentes** abre **Seleccionar agente**, con un buscador y las tarjetas de todos los agentes a los que se tiene acceso.
3. Escribir la primera pregunta, o pulsar una de las **Ideas para empezar** que ofrece el agente (**Ver más ideas** muestra el resto).

Hasta enviar el primer mensaje, **Cambiar agente** vuelve a la lista de agentes. Al enviarlo, el agente queda fijado: para hablar con otro se abre una conversación nueva.

### Si el agente ya no está disponible

Un agente del [catálogo](/control/estudio/agentes-del-catalogo) deja de estar disponible cuando quien lo publica lo retira, o cuando la organización lo desinstala o lo desactiva. Sus conversaciones pasan a ser de solo lectura:

- En la lista aparecen marcadas con **No disponible** junto al agente.
- En lugar del cuadro de mensaje aparece **Conversación de solo lectura**: **El agente ya no está disponible. Puedes consultar el historial, pero no enviar mensajes.**
- **Nueva conversación** abre la pantalla de inicio para elegir otro agente.

Si un mensaje se envió justo cuando el agente dejó de estar disponible, queda marcado con **No enviado**, sin opción de reintentar, y la plataforma avisa de que **El mensaje no se ha enviado porque el agente ya no está disponible.**

## Escribir

- **Enter** envía y **Mayúsculas + Enter** hace un salto de línea.
- Un mensaje admite hasta 65.000 caracteres. Al acercarse al límite aparece un contador.
- **Dictar** convierte la voz en texto, hasta 5 minutos por grabación. Solo aparece si el agente tiene la función integrada **Voz a texto**.

### Adjuntar archivos

**Adjuntar archivos**, arrastrar o pegar. Solo aparece si el agente tiene la función integrada **Adjuntar archivos**.

| | En una conversación interna |
|---|---|
| Archivos por mensaje | Hasta 5 |
| Imágenes | JPG, PNG, WEBP, hasta 10 MB |
| Documentos | PDF, DOCX, XLS, XLSX, TXT, hasta 10 MB |

Los documentos PDF, Word y Excel de la conversación se abren al pulsarlos, en un panel junto al chat y sin descargarlos. La vista previa admite PDF de hasta 15 MB, y Word (`.docx`) y Excel de hasta 5 MB. Los más grandes, los `.doc` y los que no se pueden leer se abren con **Descargar**.

Los archivos adjuntos se envían al modelo para que los lea en esa conversación. No se guardan en el Centro de Conocimiento ni los consultan otros agentes.

### Herramientas

El menú **Herramientas** del cuadro de mensaje activa opciones para los siguientes mensajes:

| Herramienta | Qué hace | Aparece si… |
|---|---|---|
| **Búsqueda web** | El agente puede buscar información actualizada en internet | El agente tiene **Buscar en la web** |
| **Fuentes certificadas** | El agente puede consultar fuentes de información verificadas (Cala AI) | El agente tiene **Fuentes certificadas** |
| **Conectores** | Elegir qué herramientas externas del agente se usan en esta conversación | El agente tiene conectores |

Las herramientas activas se muestran como chips sobre el cuadro de mensaje y se quitan pulsándolos. Cada búsqueda web consume créditos.

## Las respuestas

Las respuestas pueden incluir texto con formato, tablas, diagramas (con **Descargar SVG** y **Ver en pantalla completa**), imágenes y figuras de los documentos del Centro de Conocimiento.

Encima de cada tabla, **Descargar** la guarda como **Excel de esta tabla** o **CSV de esta tabla**. Si la respuesta tiene varias, **Excel con todas las tablas** las reúne en un archivo, cada una en su hoja. No consume créditos. Se puede descargar cuando la respuesta termina.

Una imagen se amplía al pulsarla (**Ampliar imagen**) y se descarga con **Descargar imagen**. Las imágenes de otros sitios web no se cargan solas: aparece **Imagen externa de…** con el nombre del sitio, y se muestran al pulsar **Mostrar**.

### Documentos que genera el agente

Si el agente tiene la función **Generar documentos**, se le puede pedir un archivo: por ejemplo, "Hazme un PDF con el resumen de la reunión" o "Pásame esos datos a Excel".

| Formato | Para qué sirve |
|---|---|
| **PDF** | Leer, enviar o imprimir |
| **Word** | Seguir editando el texto |
| **Excel** | Datos en tablas. Cada tabla va en una hoja; el resto del texto no se incluye |

Mientras lo prepara se ve **Generando un documento…**, y al terminar el archivo aparece en la conversación, con su título y la fecha en el nombre. Se abre al pulsarlo, como los demás [documentos](#adjuntar-archivos), y se puede descargar. En WhatsApp y Telegram, el contacto lo recibe como un archivo.

- El agente genera hasta 3 documentos por respuesta, de hasta 100.000 caracteres y 10 MB cada uno. Para algo más largo, pedirlo en varias partes.
- Los documentos tienen títulos, párrafos, listas y tablas. No incluyen imágenes, y en los PDF no aparecen los emojis.
- Si no puede crearlo, el agente explica el motivo.

<Screenshot src="/img/conversaciones/documento-generado.png" alt="Documento PDF generado por un agente en Conversaciones de ConsulPoint" caption="Un documento generado por el agente" />

### Qué hizo el agente

Encima de cada respuesta, una línea resume lo que hizo el agente para responder: **Realizó 3 acciones**, o la acción misma si fue solo una. Mientras responde, la línea muestra en directo lo que está haciendo (**Buscando en los documentos…**), y debajo se indica la etapa: **Pensando...**, **Revisando las fuentes…** mientras lee lo que encontró, **Generando imagen...** o **Generando audio...**. Al pulsarla se ven los pasos y, en cada uno, lo que el agente pidió (**Consulta** o **Entrada**) y el **Resultado**; en las búsquedas web, las **Páginas consultadas**.

| Acción | Cuándo aparece |
|---|---|
| **Buscó en los documentos** | Consultó el Centro de Conocimiento |
| **Buscó "…" en la web** / **Leyó una página web** | Usó la búsqueda web |
| **Buscó en fuentes certificadas** | Usó las fuentes certificadas |
| **Consultó los datos extraídos de los documentos** | Consultó datos de carpetas de [Fast ETL](/centro-de-conocimiento/fast-etl) |
| **Consultó las transcripciones de audio y vídeo** | Consultó archivos multimedia |
| **Buscó imágenes en los documentos** / **Compartió imágenes de los documentos** | Usó imágenes de los documentos |
| **Generó una imagen** | Creó una imagen nueva para la respuesta |
| **Consultó "…" de "…"** | Consultó los datos de una [aplicación integrada](/control/estudio/agentes#consulta-y-escritura-de-datos). Los pasos muestran los **Datos consultados** |
| **Guardó datos en una aplicación** / **No guardó datos en la aplicación** | Intentó guardar datos en una aplicación integrada. El detalle indica qué campos guardó, o que no guardó ninguno porque una persona ya había cambiado esos valores o no se podían guardar |
| **Consultó a "…"** | Consultó a un [especialista](/control/estudio/especialistas) |
| **Usó la habilidad "…"**, **Leyó "…" de la habilidad "…"**, **Ejecutó "…" de la habilidad "…"** | Usó una [habilidad](/control/estudio/habilidades) |
| **Revisó la disponibilidad de la agenda** / **Agendó "…"** | Usó Google Calendar |
| **Guardó algo para recordar** | Actualizó su [memoria](#lo-que-recuerda-el-agente) |
| **Derivó la conversación a una persona** | Pidió atención humana (ver [Canales y atención humana](/conversaciones/canales-y-atencion-humana)) |
| **Usó una herramienta** | Usó un [conector](/organizacion/conectores) u otra herramienta |

Si una acción falla, se marca con **Falló**. La línea la ven todas las personas de la conversación.

Acciones de cada respuesta:

| Acción | Qué hace |
|---|---|
| **Copiar respuesta** | Copia el texto |
| **Generar audio** | Lee la respuesta en voz alta. Consume créditos |
| **Traducir mensaje** | Traduce la respuesta; **Ver original** vuelve al texto original |
| **Ver fuentes** | Abre las fuentes del mensaje. Solo si el agente consultó alguna |

Si un mensaje no se puede enviar, queda en la conversación marcado con **No enviado**, y **Reintentar** lo vuelve a enviar.

### Fuentes del mensaje

**Ver fuentes** abre **Fuentes consultadas**, con la información que consultó el agente para esa respuesta, agrupada por tipo. Si hay más de un tipo, unos filtros arriba (**Todas**, **Documentos**, **Carpetas**…) muestran solo uno, con el número de fuentes de cada uno.

<Screenshot src="/img/conversaciones/fuentes-del-mensaje.png" alt="Ventana Fuentes consultadas en Conversaciones de ConsulPoint" caption="Fuentes consultadas" maxWidth={560} />

| Grupo | Qué muestra |
|---|---|
| **Documentos** | Cada documento consultado, con cuántos fragmentos se usaron y la relevancia más alta. Al abrirlo se ven los fragmentos, cada uno con su relevancia; **Detalles de búsqueda** muestra **El agente buscó:**, con la búsqueda que lo encontró |
| **Carpetas** | Datos extraídos de carpetas con [Fast ETL](/centro-de-conocimiento/fast-etl), con el número de archivos |
| **Multimedia** | Transcripciones de vídeos o audios, por carpeta y recurso |
| **Datos de aplicaciones** | Datos de [aplicaciones integradas](/control/estudio/agentes#consulta-y-escritura-de-datos), con el número de registros encontrados |
| **Fuentes web** | Páginas de internet consultadas. Se abren en una pestaña nueva |
| **Fuentes certificadas de Cala AI** | Fuentes certificadas |

La **Relevancia** indica cuánto se parece el fragmento a lo que buscó el agente. No mide si la información es correcta.

Los [agentes del catálogo](/control/estudio/agentes-del-catalogo) no enseñan sus documentos: se ve el nombre del documento con **Este agente no muestra el contenido de sus documentos**.

Es la mejor forma de comprobar que el agente responde con los documentos de la organización y no con conocimiento general del modelo.

:::danger Eliminar un fragmento
**Eliminar fragmento** borra ese fragmento del conocimiento, para todas las personas y todas las conversaciones. Si viene del Centro de Conocimiento, deja de usarlo cualquier agente que consulte ese documento. No se puede deshacer. Solo debe usarse para retirar información incorrecta. El documento original no cambia.
:::

**Eliminar fragmento** está en el menú **⋮** de cada fragmento y solo aparece con permiso de edición sobre el módulo del que viene el fragmento: el **Centro de Conocimiento** para los documentos del Centro de Conocimiento, y el **Estudio** para los documentos propios del agente.

## Lo que recuerda el agente

Si el agente tiene [memoria](/control/estudio/memoria), recuerda lo relevante de cada persona de una conversación a otra. Solo en conversaciones a solas con él: en una conversación compartida no usa ni guarda nada.

Cuando guarda algo, la respuesta lo indica debajo:

| Marca | Qué significa |
|---|---|
| **Memoria actualizada** | Guardó algo para las próximas conversaciones |
| **Memoria llena** | No pudo guardarlo porque la memoria llegó a su límite. Borrar lo que ya no sirva y pedírselo de nuevo |
| **Memoria sin actualizar** | Intentó guardar algo y no pudo. Pedírselo de nuevo más tarde |

### Qué recuerda de ti

Cada persona puede ver lo que el agente guardó de ella, corregirlo o borrarlo. Se abre de tres formas:

- En el menú de la cabecera, **Memoria del agente**.
- En **Detalles de la conversación**, en **Capacidades**, **Qué recuerda de ti**.
- Pulsando la marca de memoria de una respuesta.

Si todavía no recuerda nada, **Añadir lo que debe recordar** permite escribirlo directamente.

<Screenshot src="/img/conversaciones/que-recuerda-de-ti.png" alt="Ventana Qué recuerda de ti en Conversaciones de ConsulPoint" caption="Qué recuerda de ti" maxWidth={560} />

| Acción | Qué hace |
|---|---|
| **Editar** | Corregir el texto, de hasta 8.000 caracteres. El agente usa los cambios en las próximas conversaciones |
| **Borrar memoria** | El agente olvida todo lo que guardó de esa persona y empieza de cero. No se puede deshacer |

Mientras el agente está respondiendo, **Editar** y **Borrar memoria** esperan a que termine, para no perder lo que guarde en esa respuesta. Si el agente guarda algo nuevo mientras se edita, la ventana lo avisa y ofrece **Cargar versión nueva**.

Para que olvide solo una cosa, también se le puede pedir en la conversación.

Lo que el agente recuerda de una persona no lo ve nadie más. Un administrador puede borrarlo, pero no leerlo. Ver [Quién puede ver y borrar la memoria](/control/estudio/memoria#quién-puede-ver-y-borrar-la-memoria).

## Ventana de contexto

Cada modelo puede tener en cuenta una cantidad limitada de conversación. Cuando la conversación usa el 80 % de ese espacio, aparece un indicador en el cuadro de mensaje; al 90 %, un aviso: **La ventana de contexto está casi llena**.

Al superar el límite, el modelo deja de poder responder con toda la conversación y la plataforma lo indica. En ese punto conviene abrir una conversación nueva.

:::tip Una conversación por tema
Abrir una conversación nueva al cambiar de asunto mejora la precisión de las respuestas y reduce el consumo.
:::

## Créditos

Cada respuesta consume créditos de la organización, salvo con modelos propios de la organización. Si se acaban, tras un breve periodo de gracia los agentes dejan de responder hasta que se recarguen.

## Probar un agente

Antes de abrir un agente a más personas o conectarlo a un canal, conviene probarlo aquí:

| Prueba | Comportamiento esperado |
|---|---|
| Pregunta cubierta por la documentación | Responde correctamente y **Ver fuentes** muestra los documentos esperados |
| Pregunta no cubierta | Dice que no tiene el dato, sin inventarlo |
| Pregunta fuera de su función | Deriva según sus instrucciones |
| Pregunta ambigua | Pide una aclaración |
| Pregunta para un especialista | **Qué hizo el agente** muestra **Consultó a "…"** |
