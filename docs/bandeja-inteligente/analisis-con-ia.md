---
id: analisis-con-ia
title: Análisis con IA
sidebar_label: Análisis con IA
sidebar_position: 5
description: Cómo la Bandeja Inteligente de ConsulPoint analiza correos y sus adjuntos con un extractor, qué resultado se obtiene y dónde se guarda.
---

# Análisis con IA

El **extractor** de una [regla](/bandeja-inteligente/reglas-de-correo) lee cada correo que la regla captura y guarda el resultado en su carpeta de destino. El extractor es un microagente de tipo [Lector de correo](/control/estudio/microagentes#lector-de-correo). El análisis consume créditos.

Se analizan el remitente, los destinatarios, el asunto, la fecha y el texto del correo. Si la regla tiene activado **Procesar también los adjuntos**, el extractor lee también los adjuntos de los tipos elegidos.

## Qué se guarda

Cada extractor tiene un **Resultado**, elegido al crearlo:

| | Datos estructurados | Resumen |
|---|---|---|
| **Qué genera** | Los campos de un esquema, siempre con el mismo formato: proveedor, importe, fechas, acciones pendientes… | Un documento de texto con lo importante del correo |
| **Para qué** | Revisar y clasificar correos, seguir pedidos o facturas, llevar los datos a tablas o integraciones | Leer o buscar el contenido después, o dárselo a un agente |

En los dos casos el resultado se guarda en la **Carpeta de destino** de la regla: un archivo por correo, en una subcarpeta por mes (`2026-12`). Los adjuntos leídos se guardan en la misma subcarpeta, junto al resultado.

En el Centro de Conocimiento, el resultado muestra de qué correo salió (**Ver correo original**) y sus **Adjuntos originales**, y cada adjunto muestra el **Análisis del correo** en el que se usó.

## El panel de análisis

**Análisis IA**, en la cabecera de la Bandeja Inteligente, abre el panel del correo seleccionado. Con espacio suficiente aparece como tercera columna, junto al correo. Si no, se abre como un panel lateral sobre la bandeja.

<Screenshot src="/img/bandeja-inteligente/panel-ia.png" alt="Panel Análisis IA con la regla, el extractor, la carpeta donde se guardó, los adjuntos leídos y los datos extraídos de una factura" caption="El panel de análisis de un correo" maxWidth={360} />

El panel tiene tres partes:

- **La cabecera**, con el asunto, el menú **Más acciones del análisis** y un recuadro plegable con la regla (**Regla · nombre**) y los adjuntos leídos (**2 leídos**, **1 de 3 leídos**…). Desplegado muestra el **Extractor**, la carpeta (**Guardado en** o **Se guardará en**) y los adjuntos del análisis.
- **Resultado**: los datos extraídos, o el **Documento generado** si el extractor hace resúmenes.
- **El pie**: **Generado por IA · Puede contener errores**.

El menú **Más acciones del análisis** reúne **Volver a analizar**, **Ver regla** y **Abrir carpeta del resultado**.

## Analizar un correo

1. Abrir el correo y pulsar **Análisis IA**.
2. Pulsar **Analizar y guardar**.
3. El análisis tarda unos segundos. Se puede seguir navegando: el resultado aparece en el panel.

También se puede lanzar con el botón de chispas de la lista de correos o con la etiqueta **Analizar** del correo abierto.

Cuando un correo no se puede analizar, el panel indica por qué y lleva a lo que hay que cambiar:

| Mensaje | Qué hacer |
|---|---|
| **Este correo no coincide con ninguna regla activa con extractor.** | **Ver reglas de correo** y crear o ajustar una regla que lo analice |
| **La regla que coincide con este correo está desactivada. Actívala para analizarlo.** | Activar la regla |
| **La regla de este correo no tiene carpeta para los resultados, así que no puede analizarlo.** | **Elegir carpeta en la regla** |
| **La carpeta para los resultados de la regla ya no existe, así que no puede analizar este correo.** | **Elegir carpeta en la regla** |
| **Otra regla ya guarda el otro tipo de resultado en esta carpeta.** | **Ir a la regla** y elegir otro extractor u otra carpeta |

Si el análisis falla, el panel lo indica con **No se ha podido analizar este correo** y el motivo. **Reintentar y guardar** lo vuelve a intentar.

## Los adjuntos del análisis

En el recuadro de la cabecera, **Adjuntos del análisis** lista cada adjunto con su estado:

| Estado | Significado |
|---|---|
| **Leído** | El extractor lo leyó |
| **Omitido** | No se leyó, por ejemplo porque la regla no lee ese tipo de archivo, supera el tamaño máximo o se quedó fuera por el máximo de adjuntos por correo |
| **No legible** | Se intentó leer y no se pudo: está protegido con contraseña, dañado o sin contenido legible |

Cada adjunto leído tiene **Abrir copia guardada**, que abre la copia del Centro de Conocimiento sin salir de la bandeja y permite **Descargar**. Si la copia se borró o está en una carpeta sin acceso, se indica.

Cuando un adjunto se queda fuera por el máximo de adjuntos por correo, por falta de créditos o porque no se pudo leer, el panel avisa con **Resultado incompleto**, aunque el recuadro esté plegado. Si faltaron créditos, incluye **Ver consumo**.

## Analizar muchos correos a la vez

**Analizar pendientes** procesa en lote los correos de una regla que aún no tienen análisis. Está en el detalle de la regla (**Procesamiento manual**) y en la Bandeja Inteligente, junto al selector, cuando se eligen los correos de una regla que analiza.

- Analiza hasta 50 correos por ejecución.
- Por defecto, de los últimos 7 días, o desde la fecha **Capturar correos desde** de la regla.
- Pide confirmación, porque consume créditos. Una regla sin condiciones procesa todos los correos del buzón en ese rango.
- Al terminar, **Última ejecución** indica cuántos se analizaron, cuántos se guardaron con un análisis previo, cuántos ya estaban guardados y cuántos fallaron. Si quedan pendientes, se puede volver a lanzar con **Procesar de nuevo**.
- Se detiene si se acaban los créditos.
- No se puede lanzar con la regla desactivada o sin carpeta, ni mientras otra ejecución de la misma regla está en curso.

## Volver a analizar

**Volver a analizar** genera un análisis nuevo que sustituye al actual y, si ya estaba guardado, también al archivo de la carpeta. Pide confirmación, consume créditos de nuevo y no se puede deshacer.

Solo se ofrece desde la regla que guardó el análisis. Si lo guardó otra regla, la etiqueta del correo lo indica (**Analizado por "regla"**) y el panel lleva a esa regla.

### Análisis previos

**Análisis previo** marca un análisis que generó otra regla o un intento anterior, y que no está en la carpeta de la regla actual. **Guardar en "carpeta"** lo guarda en la carpeta de la regla. Si no lo generó el extractor de esa regla, se vuelve a analizar y consume créditos.

### Resúmenes anteriores sin guardar

Algunos resúmenes generados antes de que la carpeta fuera obligatoria aparecen como **Pendiente de guardar**. Se guardan con **Guardar en la carpeta de la regla** o con **Guardar en el Centro de conocimiento…**, en la carpeta que se elija.

## Créditos

Cada análisis consume créditos de la organización, salvo con modelos propios de la organización. Leer adjuntos aumenta el consumo. Abrir un correo o ver un análisis ya hecho no consume. Sin créditos, el panel lo indica con un enlace a **Ver consumo**.

## Buenas prácticas

:::tip Análisis útiles
- Activar el análisis solo en las reglas cuyos correos lo necesitan: cada análisis consume créditos.
- Para clasificar o hacer seguimiento, **Datos estructurados**; para leer o consultar el contenido después, **Resumen**. Los resultados quedan ordenados por mes y se pueden compartir con un agente.
- Leer solo los adjuntos que aportan datos, como facturas o pedidos en PDF.
- Probar con algunos correos uno a uno antes de usar **Analizar pendientes**.
:::
