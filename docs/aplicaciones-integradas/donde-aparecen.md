---
id: donde-aparecen
title: Dónde aparecen
sidebar_label: Dónde aparecen
sidebar_position: 3
description: Lugares de ConsulPoint donde se muestra una aplicación integrada según su tipo, y qué hay que configurar en cada uno.
---

# Dónde aparecen

Una misma aplicación puede abrirse desde varios lugares de ConsulPoint. El **tipo** de la aplicación determina en cuáles se ofrece, y cada lugar le entrega un contexto distinto.

## Tipos de aplicación

| Tipo | Pensado para | Se ofrece en |
|---|---|---|
| **Extensión** | Herramientas de trabajo de uso general | Inicio, carpetas del Centro de Conocimiento y panel lateral de Conversaciones |
| **Visualizador** | Mostrar los datos extraídos de un archivo | Vista previa de archivos del Centro de Conocimiento |
| **Filtro** | Procesar o filtrar contenido | Su página propia y la barra lateral |

Las extensiones y los filtros pueden abrirse también en su página propia y fijarse en la barra lateral. Un visualizador solo se usa desde la vista previa de los archivos.

## Lugares

| Lugar | Qué aplicaciones muestra | Qué hay que configurar |
|---|---|---|
| **Página de la aplicación** | Todas, salvo los visualizadores | Nada. Se abre con **Abrir** desde el catálogo o con **Abrir aplicación** desde **Configuración → Aplicaciones** |
| **Barra lateral** | Las que se fijen | Al instalarla desde el catálogo, con el botón de fijar de su detalle (solo para quien la fija) o en **Configuración → Barra lateral**, donde los administradores la fijan para **Toda la organización**. Máximo 10 elementos |
| **Inicio**, widget **Mis aplicaciones** | Extensiones | Nada |
| **Carpeta del Centro de Conocimiento**, panel lateral | Extensiones asignadas a la carpeta | En la carpeta, **Gestionar aplicaciones**. Hasta 7 por carpeta |
| **Vista previa de un archivo**, pestaña **Vista de la app** | El visualizador de la carpeta | En la carpeta, activar **Fast ETL** y elegir **Aplicación (opcional)**. Una por carpeta |
| **Conversaciones**, panel lateral | Extensiones activas | Nada |

:::info Pestaña Vista de la app
La pestaña solo aparece cuando el archivo ya tiene una extracción de datos. Consultar [Centro de Conocimiento](/modulos/centro-de-conocimiento).
:::

:::info Fuera de ConsulPoint
Algunas aplicaciones del catálogo tienen además [vistas públicas](/aplicaciones-integradas/vistas-publicas): pantallas que cualquier persona puede abrir desde un enlace, sin cuenta.
:::

## Qué recibe la aplicación en cada lugar

Además del idioma, el tema y su sesión, la aplicación recibe datos del lugar donde se abrió:

| Lugar | Dato adicional |
|---|---|
| Página de la aplicación y barra lateral | Ninguno |
| Inicio | Identificador de la aplicación |
| Carpeta del Centro de Conocimiento | Carpeta abierta |
| Vista previa de un archivo | Extracción del archivo en pantalla |
| Conversaciones | Conversación abierta y si las respuestas automáticas están activas |

El detalle técnico está en [Contexto que recibe](/aplicaciones-integradas/desarrollar/contexto).

## Criterio de uso

:::tip Elegir el tipo
Utilizar **Extensión** salvo que la aplicación exista solo para mostrar los datos extraídos de un archivo, en cuyo caso corresponde **Visualizador**.
:::

:::warning Una aplicación a la vez
La plataforma muestra una sola aplicación integrada al mismo tiempo. Si al abrir otra pantalla la anterior se cierra, pierde lo que no hubiera guardado. Si las dos coinciden en la misma pantalla, la segunda muestra **Hay otra aplicación abierta** y se abre sola en cuanto se cierra la primera.
:::
