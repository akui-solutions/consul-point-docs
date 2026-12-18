---
id: leer-el-correo
title: Leer el correo
sidebar_label: Leer el correo
sidebar_position: 3
description: Cómo buscar, filtrar y leer correos en la Bandeja Inteligente de ConsulPoint, ver los correos de una regla y qué indica cada marca.
---

# Leer el correo

<PageMeta route="/smart-inbox" />

La Bandeja Inteligente muestra el correo de la cuenta elegida tal como está en el proveedor (Gmail, Outlook o IMAP), con información añadida: qué regla capturó cada correo y si su análisis o sus adjuntos ya se guardaron.

La plataforma no guarda una copia de los correos: los consulta en la cuenta cada vez.

:::warning Abrir un correo lo marca como leído
Al abrir un correo en la Bandeja Inteligente, queda marcado como leído también en la cuenta de correo (Gmail, Outlook…). Analizarlo con IA, en cambio, no lo marca como leído.
:::

<Screenshot src="/img/bandeja-inteligente/bandeja-inteligente.png" alt="Bandeja Inteligente con la lista de correos a la izquierda, sus marcas junto a la hora, y un correo abierto a la derecha" caption="La Bandeja Inteligente con un correo abierto" />

## La pantalla

| Elemento | Qué hace |
|---|---|
| **Cuenta de correo** | En la cabecera. Cambia la cuenta que se muestra. Solo aparecen las cuentas activas |
| **Actualizar** | Vuelve a consultar la cuenta |
| **Vista de lista** / **Vista dividida** | Solo la lista, o la lista y el correo a la vez (por defecto) |
| **Análisis IA** | Abre el panel con el análisis del correo seleccionado. Ver [Análisis con IA](/bandeja-inteligente/analisis-con-ia) |
| **Buscar en la bandeja...** | Busca en los correos de la cuenta, con sugerencias mientras se escribe |
| **Correos que se muestran** | Encima de la lista. **Todos los correos** o solo los de una regla |
| Engranaje **Gestionar reglas** | Junto al selector. Abre [Reglas de correo](/bandeja-inteligente/reglas-de-correo) |

La lista muestra 25 correos por página (se puede cambiar a 10, 50 o 100). La paginación solo aparece cuando hay más de una página.

## Ver los correos de una regla

La Bandeja Inteligente abre con **Todos los correos**. El selector de encima de la lista permite elegir una regla para ver solo los correos que captura:

- Las reglas activas aparecen primero. Las inactivas llevan la marca **Inactiva**.
- Con 8 reglas o más, se puede buscar una con **Buscar regla…**.
- La regla elegida se recuerda para cada cuenta.
- Con una regla elegida, el buscador busca dentro de ella (**Buscar en "nombre de la regla"**).

Si la regla elegida se elimina, la bandeja vuelve a **Todos los correos** y avisa con **Regla no disponible**.

Con una regla que analiza con IA y tiene carpeta, junto al selector aparece **Analizar pendientes**. Ver [Analizar muchos correos a la vez](/bandeja-inteligente/analisis-con-ia#analizar-muchos-correos-a-la-vez).

## Filtros

Chips de acceso rápido bajo el buscador:

| Filtro | Gmail | Outlook | IMAP |
|---|---|---|---|
| **No leídos** | Sí | Sí | Sí |
| **Con adjuntos** | Sí | Sí | No |
| **Destacados** (en Outlook, **Marcados**) | Sí | Sí | No |
| **Últimos 7 días** | Sí | No | No |

**Opciones de búsqueda**, en el buscador, permite filtrar por **De**, **Para** y **Asunto**, además de adjuntos, destacados y no leídos. En Gmail también por **Etiqueta** y **Rango de fechas**. No está disponible para cuentas IMAP.

**Quitar filtros** quita todos los filtros a la vez y mantiene la regla elegida.

## Marcas de cada correo

Junto a la hora de cada correo aparecen marcas con lo que se ha hecho con él. Al pasar el ratón por encima, explican el detalle:

| Marca | Significado |
|---|---|
| Marcador / estrella | El correo es **Importante** o está **Destacado** en la cuenta |
| **Analizando…** | El análisis con IA está en curso |
| Marca verde | **Analizado y guardado**, con la carpeta y la regla. En gris, lo guardó otra regla distinta de la elegida |
| Aviso rojo | **Análisis fallido**, con el motivo |
| Carpeta | **Adjuntos guardados en** la carpeta de la regla, o **Error al guardar los adjuntos** |
| Embudo | La regla que capturó el correo. Solo con **Todos los correos** |

El botón de chispas de cada fila analiza el correo con IA y guarda el resultado en la carpeta de la regla. Aparece al pasar el ratón por un correo capturado por una regla que analiza y que todavía no tiene análisis.

Un correo que ninguna regla analiza no lleva marca en la lista. Al abrirlo, su detalle indica **Ninguna regla analiza este correo**.

## Cuando la lista está vacía

| Mensaje | Causa | Qué hacer |
|---|---|---|
| **No hay cuentas de correo conectadas** | No hay ninguna cuenta activa | **Ir a Configuración** y [conectar una cuenta](/bandeja-inteligente/conectar-una-cuenta) |
| **Esta cuenta de correo no está disponible para ti.** | La cuenta se eliminó o es privada de otra persona | Elegir otra cuenta |
| **No se han podido cargar los correos** | Falló la conexión con la cuenta | **Reintentar** y, si persiste, revisar la cuenta en Conectores |
| **Esta regla está inactiva y no muestra correos** | La regla elegida está desactivada | **Ver todos los correos**, o activar la regla |
| **No hay resultados con los filtros aplicados** | Ningún correo cumple los filtros | **Quitar filtros** |
| **Ningún correo cumple esta regla** | La regla elegida no captura ningún correo | **Ver todos los correos**, o revisar sus condiciones |
| **No se encontraron correos** | El buzón está vacío | — |

## Ver un correo

Al abrir un correo se muestran el asunto, el remitente, los destinatarios y el contenido, con estas etiquetas:

- **Regla de correo**: la regla que lo capturó (solo con **Todos los correos**).
- El estado del análisis: **Analizado y guardado**, **Analizado por "regla"** si lo guardó otra regla, **Análisis previo**, **Análisis fallido**, **Sin analizar** o **Analizar**. **Analizar** lanza el análisis y abre el panel.
- El estado de los adjuntos archivados y las etiquetas del proveedor.

Las flechas **Correo anterior** y **Correo siguiente** recorren los correos de la página.

- Los enlaces del correo piden confirmación antes de abrirse (**Abrir enlace externo**).
- Los **adjuntos** se listan con su nombre y tamaño. Para guardarlos en el Centro de Conocimiento hace falta una [regla](/bandeja-inteligente/reglas-de-correo) que los archive o que los lea al analizar.

La Bandeja Inteligente no responde, reenvía, mueve ni elimina correos.
