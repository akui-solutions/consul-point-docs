---
id: reglas-de-correo
title: Reglas de correo
sidebar_label: Reglas de correo
sidebar_position: 4
description: Cómo crear reglas de correo en la Bandeja Inteligente de ConsulPoint para capturar correos, analizarlos con IA o archivar sus adjuntos en el Centro de Conocimiento.
---

# Reglas de correo

<PageMeta route="/settings/smart-inbox/rules">el que corresponda sobre **Bandeja Inteligente**</PageMeta>

Una regla dice **qué correos** de una cuenta interesan y **qué hacer** con ellos: analizarlos con IA, archivar sus adjuntos en el Centro de Conocimiento o solo mostrarlos agrupados en la bandeja. Por ejemplo: "los correos de `distribucionesnorte.es` con 'factura' en el asunto: extraer los datos de la factura y de su PDF, y guardarlos en la carpeta Facturas recibidas".

Las reglas se gestionan en **Configuración → Reglas de correo**, o desde el engranaje **Gestionar reglas** de la Bandeja Inteligente.

<Screenshot src="/img/bandeja-inteligente/reglas-de-correo.png" alt="Lista de reglas de correo con sus condiciones, el procesamiento, la prioridad y el estado de cada una" caption="Reglas de correo" />

## La lista de reglas

| Columna | Qué muestra |
|---|---|
| **Regla** | El nombre y la cuenta de correo que lee |
| **Condiciones** | Qué se mira (**Asunto**, **Remitente**, **Dominio**) y sus valores. Sin condiciones, **Todos los correos** |
| **Procesamiento** | El extractor y su tipo de resultado, **Archivar adjuntos** o **Solo filtra la bandeja**, y la carpeta de destino. **Procesa adjuntos** indica que el extractor también lee los adjuntos |
| **Prioridad** | De **Mínima** a **Máxima** |
| **Estado** | **Activa** o **Inactiva** |

Las reglas aparecen de mayor a menor prioridad. Se pueden buscar por nombre y filtrar por **Estado** y, con más de una cuenta conectada, por **Cuenta**.

Dos avisos señalan una regla que no va a funcionar como se espera:

- **Sin carpeta**: la regla analiza o archiva, pero no tiene carpeta de destino. No guarda nada hasta que se le asigne una.
- **Extractor inactivo**: el extractor de la regla se desactivó o se eliminó en el Estudio. Hay que editar la regla y elegir uno activo.

## Crear una regla

1. Pulsar **Crear regla**.
2. Completar las tres secciones del formulario: **Información general**, **Captura de correos** y **Procesamiento y destino**.
3. Pulsar **Crear regla** al pie del formulario.

Junto al formulario, **Resumen de la regla** muestra lo elegido en cada sección. En pantallas estrechas aparece como una frase al final del formulario. Mientras falte algo obligatorio, el pie indica **Pendiente:** con un enlace a cada campo que falta, y el botón de guardar sigue desactivado.

<Screenshot src="/img/bandeja-inteligente/regla-formulario.png" alt="Formulario de una regla de correo con la información general, la captura de correos y el resumen de la regla al lado" caption="El formulario, con el resumen de la regla al lado" />

### Información general

| Campo | Descripción |
|---|---|
| **Nombre de la regla** | Obligatorio, entre 3 y 100 caracteres |
| **Prioridad** | **Máxima**, **Alta**, **Media** (por defecto), **Baja** o **Mínima** |
| **Descripción (opcional)** | Hasta 500 caracteres |

Si un correo cumple varias reglas, se aplica la de mayor prioridad. Con la misma prioridad, la más antigua.

### Captura de correos

| Campo | Descripción |
|---|---|
| **Cuenta** | Obligatoria. La cuenta de correo que lee la regla. No se puede cambiar después de crear la regla: para otra cuenta, se crea otra regla |
| **Capturar correos desde (opcional)** | Fecha a partir de la cual se capturan correos. Vacía, sin límite de fecha |

En **Condiciones de captura** se elige entre:

- **Todos los correos**: la regla captura todos los correos de la cuenta.
- **Solo correos que cumplan condiciones**: hace falta al menos una de estas condiciones.

| Condición | Ejemplo |
|---|---|
| **Correos del remitente** | `facturacion@distribucionesnorte.es` |
| **Dominios del remitente** | `distribucionesnorte.es` (incluye sus subdominios) |
| **Palabras clave en el asunto** | `factura`, `pedido` |

Cada valor se añade pulsando Enter o una coma.

- Un correo se captura si cumple **todas** las condiciones completadas, y dentro de cada una basta con que coincida **uno** de los valores.
- Los remitentes y los dominios cuentan como una sola condición: basta con que coincida uno de los dos.
- No distingue mayúsculas de minúsculas. Las palabras clave coinciden aunque formen parte de otra palabra.
- Solo se miran el remitente y el asunto, nunca el texto del correo.

#### Ver los correos que coinciden

**Ver correos que coinciden** prueba las condiciones con los correos recientes de la cuenta, antes de guardar la regla. Muestra hasta 20 correos, leídos o no, con las coincidencias resaltadas y un clip en los que traen adjuntos.

- La lista se actualiza sola al cambiar las condiciones.
- No guarda la regla ni marca ningún correo como leído.
- Si la cuenta no responde, se puede seguir editando la regla igualmente.

<Screenshot src="/img/bandeja-inteligente/regla-captura.png" alt="Sección Captura de correos con la cuenta, las condiciones de captura y la lista Correos que coinciden" caption="Captura de correos, con los correos que coinciden" maxWidth={640} />

### Procesamiento y destino

Se elige qué hacer con cada correo capturado:

| Opción | Qué hace | Qué pide |
|---|---|---|
| **Analizar con IA** | Un extractor lee cada correo y guarda el resultado: datos estructurados o un resumen. Consume créditos | **Extractor** y **Carpeta de destino** |
| **Archivar adjuntos** | Guarda los adjuntos en la carpeta, sin analizarlos | **Tipos de archivo a archivar** y **Carpeta de destino** |
| **Solo mostrar en la bandeja** | Agrupa los correos bajo la regla en la Bandeja Inteligente, sin procesarlos | Nada más |

<Screenshot src="/img/bandeja-inteligente/regla-procesamiento.png" alt="Sección Procesamiento y destino con Analizar con IA elegido, el extractor, los tipos de archivo de los adjuntos y la carpeta de destino" caption="Analizar con IA, leyendo también los adjuntos PDF y XLSX" maxWidth={640} />

#### Analizar con IA

| Campo | Descripción |
|---|---|
| **Extractor** | Obligatorio. Un microagente de tipo [Lector de correo](/control/estudio/microagentes#lector-de-correo), que se crea en el Estudio. Aparecen agrupados por su resultado, **Datos estructurados** o **Resumen** |
| **Procesar también los adjuntos** | Incluye los adjuntos en el análisis. Al activarlo se eligen los **Tipos de archivo** que se leen |
| **Carpeta de destino** | Obligatoria. Se guarda un archivo por correo, en subcarpetas por mes (`2026-12`, `2027-01`…) |

Los adjuntos que el extractor lee se guardan también en la subcarpeta del mes, junto al resultado. De cada correo se leen como máximo 10 adjuntos, hasta 25 MB y 30 páginas en total. Lo que pasa de ese límite queda fuera, y el análisis lo indica (ver [Análisis con IA](/bandeja-inteligente/analisis-con-ia#los-adjuntos-del-análisis)).

Los tipos de archivo se agrupan en **Documentos** (PDF, DOCX, TXT), **Hojas de cálculo** (XLSX, CSV) e **Imágenes** (PNG, JPG/JPEG). **Marcar todos** / **Desmarcar todos** cambia todos a la vez. Hace falta al menos uno.

#### Archivar adjuntos

Los adjuntos de los tipos marcados se guardan directamente en la **Carpeta de destino**, sin subcarpetas. Cada adjunto puede ocupar hasta 25 MB.

Al crear una regla de este tipo, la plataforma pregunta **¿Archivar ya los adjuntos?**:

- **Archivar ahora** guarda los adjuntos de los correos que ya cumplen la regla. Se hace en segundo plano y la plataforma avisa al terminar.
- **Ahora no** deja la regla creada sin procesar nada.

Más adelante se puede repetir con **Archivar adjuntos**, en el menú de la regla o en su detalle. Los correos cuyos adjuntos ya se archivaron con la regla no se repiten.

#### La carpeta de destino

La carpeta se elige entre **Mis carpetas** y **Compartidas conmigo**. Con un extractor elegido, cada carpeta indica si encaja con él:

| Indicación | Significado |
|---|---|
| **Esquema compatible** | La carpeta tiene el mismo [esquema de datos](/control/estudio/esquemas-de-datos) que el extractor |
| **Sin esquema de datos** | La carpeta no tiene esquema |
| **El esquema del extractor se sustituirá por el de esta carpeta** / **El extractor usará el esquema de esta carpeta** | Se usará el esquema de la carpeta |
| **No disponible: extracción inteligente activa** | Es una carpeta de [Extracción inteligente](/centro-de-conocimiento/extraccion-inteligente) |
| **No disponible: no admite resultados de tipo resumen** | La carpeta tiene un esquema y el extractor hace resúmenes |
| **No disponible: usa otra versión del esquema que el extractor** | La carpeta y el extractor tienen versiones distintas del esquema |
| **No disponible: otra regla ya guarda aquí datos estructurados** / **…resúmenes** | Una carpeta guarda un solo tipo de resultado, y otra regla ya la usa con el otro |
| **No disponible: solo puedes verla** | Carpeta compartida sin permiso de edición |

<Screenshot src="/img/bandeja-inteligente/regla-carpeta.png" alt="Selector de la carpeta de destino con carpetas disponibles y otras no disponibles con su motivo" caption="Cada carpeta indica si encaja con el extractor elegido" maxWidth={560} />

Los extractores que no encajan con la carpeta elegida también aparecen deshabilitados, con el motivo. Si se cambia la carpeta y el extractor deja de encajar, el campo de la carpeta lo explica: **No se puede guardar aquí:** el motivo, y hay que elegir otra carpeta u otro extractor antes de guardar.

### Guardar

Al crear una regla, aparece **Regla creada**. Si analiza con IA, el análisis se pone en marcha desde la Bandeja Inteligente (ver [Análisis con IA](/bandeja-inteligente/analisis-con-ia)).

Si la regla se guarda pero el extractor no se puede asignar, aparece **La regla se ha guardado, pero sin el extractor** y el formulario se abre en **Procesamiento y destino** para elegirlo de nuevo.

Al salir con cambios sin guardar, la plataforma pregunta **¿Salir sin guardar?**: **Seguir editando** vuelve al formulario y **Salir sin guardar** descarta los cambios.

## El detalle de una regla

Al pulsar una regla de la lista, o **Ver detalle** en su menú, se abre su detalle con:

- el estado, la prioridad y la descripción;
- **Resumen de la regla**, una frase con lo que hace;
- **Captura de correos**: la cuenta, la **Fecha de captura**, las condiciones y el **Contenido que se analiza**;
- **Procesamiento y destino**: el extractor o la acción, y la **Carpeta de destino**, con **Subcarpeta mensual** (análisis) o **Directo en la carpeta** (archivo);
- **Procesamiento manual**, en las reglas que analizan: **Analizar pendientes** (ver [Analizar muchos correos a la vez](/bandeja-inteligente/analisis-con-ia#analizar-muchos-correos-a-la-vez));
- **Archivar adjuntos**, en las reglas que archivan: **Archivar ahora**.

<Screenshot src="/img/bandeja-inteligente/regla-detalle.png" alt="Detalle de una regla de correo con el resumen, la captura de correos, el procesamiento y destino y el procesamiento manual" caption="Detalle de una regla" />

## Gestionar las reglas

El menú de cada regla permite:

| Acción | Qué hace |
|---|---|
| **Ver detalle** | Abre el detalle de la regla |
| **Editar** | Cambia la regla, salvo la cuenta |
| **Archivar adjuntos** | Solo en las reglas que archivan. Guarda los adjuntos de los correos que ya cumplen la regla |
| **Desactivar** / **Activar** | Una regla desactivada deja de capturar y procesar correos hasta que se vuelve a activar. Pide confirmación |
| **Eliminar** | Borra la regla. No se puede deshacer |

Crear, editar, activar o desactivar, archivar y eliminar reglas depende de los permisos del rol sobre la Bandeja Inteligente. Quien solo puede verla consulta las reglas y su detalle.

## Buenas prácticas

:::tip Reglas que funcionan
- Una regla por tipo de correo: facturas, pedidos, incidencias. Cada una con su carpeta.
- Condiciones concretas (remitente o dominio) antes que palabras clave sueltas, que capturan más de la cuenta.
- Revisar **Ver correos que coinciden** antes de guardar.
- Una fecha en **Capturar correos desde** para no procesar años de correo antiguo.
- Leer solo los tipos de adjunto que aportan datos: cada adjunto leído aumenta el consumo de créditos.
:::
