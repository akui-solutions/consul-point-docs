---
id: busqueda-de-los-agentes
title: Búsqueda de los agentes
sidebar_label: Búsqueda de los agentes
sidebar_position: 5
description: Cómo ajustar la forma en que los agentes de ConsulPoint preparan y buscan los documentos de una carpeta del Centro de Conocimiento. Tipo de configuración, plantillas, cada ajuste y el agente de búsqueda.
---

# Búsqueda de los agentes

<PageMeta route="/knowledge-hub">editar sobre **Centro de conocimiento** y poder editar la carpeta</PageMeta>

Cuando un agente responde con los documentos de una carpeta, primero **busca** en ellos los fragmentos relacionados con la pregunta y después responde a partir de esos fragmentos. La **búsqueda de los agentes** permite ajustar ese proceso en cada carpeta: cómo se preparan sus documentos y qué información recibe el agente en cada búsqueda.

La configuración de la plataforma funciona bien para la mayoría de los casos. Conviene ajustarla cuando las respuestas no encuentran lo que está en los documentos: fichas muy parecidas entre sí, manuales con procedimientos largos, tablas complejas o planos con información en imágenes.

**Casos de uso:** una carpeta de fichas de productos en la que el agente confunde unas con otras; una carpeta de normativas en la que los procedimientos llegan cortados; un sector con siglas propias que el agente no reconoce.

## Cómo busca un agente

```mermaid
flowchart LR
    A["<b>Preparar</b><br/><i>convertir a texto y cortar en fragmentos</i>"] --> B["<b>Buscar</b><br/><i>los fragmentos más relacionados</i>"]
    B --> C["<b>Responder</b><br/><i>el agente usa esos fragmentos</i>"]
    P["<b>Preparación de documentos</b>"] -.-> A
    R["<b>Resultados de búsqueda</b>"] -.-> B
```

1. **Preparar.** Cuando un documento llega a una carpeta compartida con un agente, la plataforma lo convierte a texto y lo corta en **fragmentos**: trozos de texto de un tamaño parecido. Cada fragmento se guarda de forma que se pueda buscar por significado, no solo por palabras exactas.
2. **Buscar.** En cada pregunta, un **agente de búsqueda** busca los fragmentos más relacionados en las carpetas a las que tiene acceso el agente.
3. **Responder.** El agente redacta la respuesta con esos fragmentos. No lee los documentos completos.

Los ajustes se reparten en dos pestañas, una para cada momento:

| Pestaña | Qué ajusta | Cuándo se nota un cambio |
|---|---|---|
| **Preparación de documentos** | Cómo se cortan los documentos y cómo se leen sus tablas e imágenes | En los documentos que se preparen después. Los que ya estaban siguen como antes hasta que se **actualizan**. Ver [Actualizar los documentos](/centro-de-conocimiento/actualizar-los-documentos) |
| **Resultados de búsqueda** | Cuántos fragmentos recibe el agente y qué agente de búsqueda usa | Desde el siguiente mensaje, sin tener que actualizar nada |

## A qué carpetas se aplica

La configuración se define en la **carpeta que se comparte con el agente** (o la carpeta propia de un agente) y vale para ella y para todas sus subcarpetas. Si dentro hay otra carpeta compartida con un agente por separado, esa usa su propia configuración.

Por eso la opción solo aparece en las carpetas compartidas con algún agente.

Si se abre la configuración de una subcarpeta, o de una carpeta que todavía no lee ningún agente, la ventana lo avisa: lo que se guarde solo tendrá efecto cuando esa carpeta se comparta por sí sola con un agente.

## Abrir la configuración

<Screenshot src="/img/centro-de-conocimiento/busqueda-menu.png" alt="Menú de una carpeta del Centro de Conocimiento con la opción Configuración de búsqueda" caption="Menú de una carpeta compartida con un agente" maxWidth={520} />

La ventana **Configuración de búsqueda** se abre desde varios lugares:

- En el menú **⋯** de la carpeta, o en el menú del nombre de la carpeta dentro de ella: **Configuración de búsqueda**.
- En **Editar carpeta**, dentro de **Opciones avanzadas**: la fila **Configuración de búsqueda**, que indica la configuración en uso (**Predeterminada**, **Personalizada** o la plantilla) y cuántos documentos están pendientes de actualizar.
- En la información de la carpeta (**Ver detalles**), con **Revisar y actualizar**, cuando hay documentos pendientes.
- Pulsando la marca de actualización junto al nombre de la carpeta (ver [Dónde se ve la configuración](#dónde-se-ve-la-configuración-de-una-carpeta)).
- Desde la lista de carpetas de una [plantilla](/centro-de-conocimiento/plantillas-de-busqueda). En ese caso, **Volver a la plantilla** regresa a ella.

Hace falta permiso de editar sobre el **Centro de conocimiento** y poder editar la carpeta: ser quien la creó, o tener **Puede editar** o **Puede administrar** si está compartida. Quien solo puede verla consulta la configuración en la información de la carpeta.

## Tipo de configuración

Lo primero de la ventana es el **Tipo de configuración**:

| Tipo | Qué significa | Cuándo elegirlo |
|---|---|---|
| **Predeterminada** | Los ajustes generales de ConsulPoint. Se muestran para consultarlos, sin poder cambiarlos | Para la mayoría de las carpetas |
| **Personalizada** | Ajustes adaptados a esta carpeta: propios o los de una plantilla | Para una carpeta con necesidades particulares, o cuando varias carpetas comparten el mismo tipo de documentos |

Con **Personalizada** aparece **Plantilla de búsqueda**:

- **Sin plantilla**: los ajustes son exclusivos de la carpeta y se editan en las pestañas.
- **Una plantilla**: la carpeta queda vinculada y sigue los cambios de la plantilla (**Plantilla vinculada**). Sus ajustes se muestran como **Ajustes de solo lectura**. Ver [Plantillas de búsqueda](/centro-de-conocimiento/plantillas-de-busqueda).

Una plantilla se aplica entera: no se puede cambiar un solo ajuste para una carpeta. Para eso, **Copiar ajustes y personalizar** copia los valores de la plantilla a la carpeta, que pasa a **Sin plantilla** y se puede ajustar. Si ya se habían cambiado ajustes a mano y se elige una plantilla, la plataforma pregunta antes (**¿Usar esta plantilla?**), porque esos cambios se sustituyen.

Si todavía no hay plantillas, el campo lo indica: **Todavía no hay plantillas en este espacio de trabajo.**

## Preparación de documentos

<Screenshot src="/img/centro-de-conocimiento/busqueda-preparacion.png" alt="Pestaña Preparación de documentos en la ventana Configuración de búsqueda" caption="Configuración de búsqueda → Personalizada → Preparación de documentos" maxWidth={560} />

Configura cómo se preparan los documentos de la carpeta. En el móvil, la pestaña se llama **Preparación**.

:::warning Los cambios no se aplican solos
Los documentos que ya estaban preparados siguen con la configuración anterior hasta que se actualizan. Al guardar un cambio en esta pestaña, la plataforma muestra a cuántos documentos afecta y ofrece actualizarlos. Ver [Actualizar los documentos](/centro-de-conocimiento/actualizar-los-documentos).
:::

### Extracción de información

**Extracción de tablas**:

| Opción | Qué hace |
|---|---|
| **Rápida** | Prioriza la velocidad. Adecuada para tablas sencillas. Es la opción predeterminada |
| **Precisa** | Conserva mejor el detalle de tablas complejas o con celdas combinadas. Más lenta |

Se aplica a los documentos que no son PDF y a los PDF que se convierten con el servicio **Esencial** (ver [Conversión de PDF](/centro-de-conocimiento/carpetas-y-archivos#conversión-de-pdf)).

Imágenes de los PDF:

| Ajuste | Qué hace |
|---|---|
| **Describir imágenes de PDF** | La plataforma describe con IA los gráficos, fotos y diagramas, para que los agentes encuentren lo que muestran. Consume créditos |
| **Descartar imágenes irrelevantes** | Los logotipos, iconos y adornos no se describen. Solo con la anterior activada. Activado por defecto |
| **Longitud máxima de la descripción** | De 100 a 1.000 caracteres; 300 por defecto. Conviene subirla si las imágenes tienen datos, como gráficos o tablas guardadas como imagen |

Solo está disponible si la carpeta convierte los PDF con el servicio **Avanzado** conservando las imágenes. Si no, el ajuste aparece desactivado con el motivo y **Cambiar conversión de PDF**, que abre **Editar carpeta**.

### Fragmentación de documentos

**Tipo de contenido** es el tamaño de los fragmentos en que se cortan los documentos. Se elige el que más se parezca a los documentos de la carpeta:

| Opción | Para | Qué hace |
|---|---|---|
| **General (recomendado)** | La mayoría de los documentos | Fragmentos medianos. Es la opción predeterminada |
| **Fichas y registros cortos** | Muchos documentos breves: fichas, preguntas frecuentes, catálogos, directorios | Fragmentos pequeños, para que cada ficha quede en su propio fragmento y no se mezcle con la siguiente |
| **Documentos extensos** | Manuales, contratos, normativas e informes extensos | Fragmentos grandes, para que un procedimiento largo llegue entero |
| **Personalizado** | Casos que no encajan en los anteriores | Se definen los tamaños a mano |

Detalle técnico: los tamaños se miden en **tokens**, la unidad con la que los modelos cuentan el texto (100 tokens son unas 75 palabras).

| Opción | Tamaño máximo del fragmento | Solapamiento | Umbral de unión |
|---|---|---|---|
| **General** | 1.000 | 100 | 200 |
| **Fichas y registros cortos** | 400 | 0 | 80 |
| **Documentos extensos** | 1.500 | 150 | 500 |

Con **Personalizado** aparecen los tres valores, a partir de la opción que estaba elegida:

| Campo | Qué hace | Valores |
|---|---|---|
| **Tamaño máximo del fragmento** | La cantidad máxima de contenido de cada fragmento | De 200 a 1.800 tokens |
| **Solapamiento** | Texto que se repite entre fragmentos seguidos, para que una idea no quede cortada | De 0 a la cuarta parte del tamaño |
| **Umbral de unión** | Los fragmentos más cortos se unen al siguiente | De 50 al tamaño del fragmento |

### Opciones avanzadas

| Ajuste | Qué hace | Cuándo activarlo |
|---|---|---|
| **Incluir títulos de sección** | Cada fragmento se busca también por el nombre del documento y los títulos de su sección | Fichas muy parecidas entre sí: así "de 9 a 18 h" queda ligado a "Museo X > Horarios" |
| **Repetir encabezados de tablas** | Si una tabla larga se divide en varios fragmentos, cada uno repite la fila de títulos | Documentos con tablas largas |

## Resultados de búsqueda

<Screenshot src="/img/centro-de-conocimiento/busqueda-resultados.png" alt="Pestaña Resultados de búsqueda en la ventana Configuración de búsqueda" caption="Configuración de búsqueda → Personalizada → Resultados de búsqueda" maxWidth={560} />

Configura qué información recibe el agente en cada búsqueda. Los cambios se aplican desde el siguiente mensaje. En el móvil, la pestaña se llama **Búsqueda**.

| Ajuste | Qué hace | Valores | Predeterminado |
|---|---|---|---|
| **Agente de búsqueda** | El agente que busca en los documentos. Ver más abajo | Los agentes de búsqueda activos | **Agente predeterminado** |
| **Fragmentos por búsqueda** | Cuántos fragmentos recibe el agente en cada búsqueda, salvo que pida otra cantidad | De 1 al **Límite de fragmentos** | 8 |
| **Límite de fragmentos** | El máximo que puede recibir si pide más resultados | De 1 a 30 | 20 |

En **Opciones avanzadas**:

| Ajuste | Qué hace | Valores | Predeterminado |
|---|---|---|---|
| **Fragmentos de contexto** | Con cada fragmento encontrado llegan también los que lo rodean en el mismo documento. Con 2, los 2 anteriores y los 2 posteriores. La ventana muestra una vista previa | De 0 a 2 | 0 |
| **Máximo de fragmentos por documento** | Cuántos fragmentos puede aportar un mismo documento a los resultados | De 1 al **Límite de fragmentos**, o **Sin límite** | **Sin límite** |

Más fragmentos dan más contexto al agente, pero cada respuesta consume más [créditos](/organizacion/creditos-y-limites). Algunas guías:

- **Procedimientos que llegan cortados**: subir **Fragmentos de contexto** a 1.
- **Un documento muy largo acapara los resultados**: fijar un **Máximo de fragmentos por documento**, para dejar sitio a otros documentos.
- **Muchas fichas parecidas y el agente no encuentra la correcta**: subir **Fragmentos por búsqueda**.

Si un valor está fuera de rango, el campo lo indica y la pestaña queda marcada hasta corregirlo.

### Agente de búsqueda

El agente de búsqueda es quien busca en los documentos y elige los fragmentos. El **Agente predeterminado** de la plataforma sirve para la mayoría de los casos.

Un agente de búsqueda propio añade los **criterios y la terminología** de la organización: qué es relevante, sinónimos y siglas. Por ejemplo: "en contratos, *adenda* y *modificación* son lo mismo; prioriza siempre la versión vigente". Se crea en el Estudio como un microagente de tipo **Agente de búsqueda** y se asigna a carpetas, no a agentes. Ver [Microagentes](/control/estudio/microagentes#agente-de-búsqueda).

Al guardar, la plataforma comprueba que el agente elegido se puede usar: si ya no existe, está desactivado, no tiene un modelo válido o su modelo no está incluido en la suscripción, lo indica en el campo para elegir otro. Si deja de estar disponible después, los agentes siguen respondiendo con el **Agente predeterminado**.

## Guardar

**Guardar cambios** guarda la configuración. Solo cambia la búsqueda de la carpeta; el resto de la carpeta queda igual.

- Si el cambio es solo de **Resultados de búsqueda**, se guarda directamente: **Búsqueda guardada**.
- Si el cambio afecta a la **Preparación de documentos**, o cambia el tipo o la plantilla, la plataforma calcula a cuántos documentos afecta. Si hay alguno, aparece **Revisar actualización** para guardar y actualizarlos, o solo guardar. Ver [Actualizar los documentos](/centro-de-conocimiento/actualizar-los-documentos).

Si quedan documentos por actualizar, la ventana sigue abierta y muestra el aviso **Actualización pendiente**.

**Guardar como plantilla**, abajo a la izquierda, convierte los ajustes de la carpeta en una plantilla para otras carpetas. Ver [Plantillas de búsqueda](/centro-de-conocimiento/plantillas-de-busqueda#crear-una-plantilla).

Al cerrar con cambios sin guardar, la ventana pregunta si descartarlos.

## Dónde se ve la configuración de una carpeta

<Screenshot src="/img/centro-de-conocimiento/carpeta-informacion.png" alt="Información de una carpeta con la sección Procesamiento y búsqueda" caption="Información de la carpeta → Procesamiento y búsqueda" maxWidth={720} />

- **En la lista de carpetas**, una marca junto al nombre:

  <Screenshot src="/img/centro-de-conocimiento/busqueda-marcas-carpetas.png" alt="Lista del Centro de Conocimiento con las marcas de búsqueda de cada carpeta" caption="Marcas de búsqueda en la lista de carpetas" maxWidth={1166} />

  | Marca | Significa |
  |---|---|
  | Ámbar, con reloj: **Actualización pendiente** | Hay documentos que necesitan actualizarse para usar la configuración actual |
  | Ámbar, con reloj: **Actualización parcial** | Hay documentos pendientes y otros que se están actualizando |
  | Azul, con flechas: **Actualización en curso** | Los documentos se están actualizando en segundo plano |
  | Roja: **Documentos con errores** | Algunos documentos no se pudieron actualizar |
  | Gris: **Plantilla aplicada** | La carpeta usa una plantilla |
  | Gris: **Configuración personalizada** | La carpeta usa sus propios ajustes |
  | Sin marca | Usa la configuración predeterminada |

  Quien puede editar la configuración ve, en las marcas de actualización, **Abrir configuración de búsqueda**: pulsar la marca abre la ventana.

- **En la información de la carpeta** (**Ver detalles**), sección **Procesamiento y búsqueda**: la **Configuración de búsqueda** (**Predeterminada**, **Personalizada** o la plantilla), el **Agente de búsqueda** y, si los hay, los documentos pendientes de actualizar.

## Buenas prácticas

:::tip Cambiar una cosa cada vez
Conviene cambiar un ajuste, probar con las mismas preguntas en Conversaciones y comparar. Si se cambian varios a la vez, no se sabe cuál ayudó.
:::

:::tip Describir bien la carpeta
El agente de búsqueda lee la **Descripción** de la carpeta para decidir dónde buscar. Una descripción clara ("Fichas técnicas de los equipos de planta") mejora los resultados cuando el agente tiene varias carpetas.
:::

:::tip Una plantilla por tipo de documentos
Si varias carpetas tienen el mismo tipo de documentos, una [plantilla](/centro-de-conocimiento/plantillas-de-busqueda) evita repetir la configuración y la mantiene igual en todas.
:::
