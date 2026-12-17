---
id: inicio
title: Inicio
sidebar_label: Inicio
sidebar_position: 1
description: Pantalla de Inicio de ConsulPoint. Aplicaciones, accesos rápidos, conversaciones recientes, artículos y guías de ayuda.
---

# Inicio

<PageMeta route="/dashboard" />

Pantalla principal de la plataforma. Saluda al usuario por su nombre y reúne en un solo lugar las aplicaciones y los enlaces de uso diario, las últimas conversaciones, los artículos más recientes y las guías de ayuda. Está siempre disponible en el menú lateral, sea cual sea el rol.

<Screenshot src="/img/modulos/inicio.png" alt="Pantalla de Inicio en ConsulPoint" caption="Pantalla de Inicio" />

## Qué muestra

La pantalla se divide en dos columnas: a la izquierda, lo que se usa para trabajar; a la derecha, lo que se lee. En el teléfono las columnas se apilan en ese mismo orden.

| Columna | Bloque | Contenido | Se muestra si… |
|---|---|---|---|
| Trabajo | **Mis aplicaciones** | Lanzador con las aplicaciones de la organización y, debajo, los **Accesos rápidos** del usuario | El usuario tiene acceso a las aplicaciones o a los accesos rápidos |
| Trabajo | **Conversaciones recientes** | Las 5 últimas conversaciones del usuario | El usuario tiene acceso a Conversaciones |
| Lectura | **Artículos y novedades** | Carrusel con los 3 artículos activos más recientes | El usuario tiene acceso a Artículos y novedades y hay artículos activos |
| Lectura | **Centro de ayuda** | Guías de esta documentación | Siempre |

Cada usuario ve solo los bloques de los módulos a los que tiene acceso. Si no tiene ninguno de la columna de trabajo, los artículos y la ayuda ocupan todo el ancho.

### Periodo de prueba

En las organizaciones que están en prueba, una tarjeta sobre los bloques indica los días que quedan. Los administradores ven además un botón que lleva a las suscripciones disponibles.

## Mis aplicaciones y accesos rápidos

El bloque muestra hasta 6 aplicaciones y 6 accesos rápidos. **Ver todas**, en la esquina del bloque, abre **Aplicaciones y accesos** con todos los elementos, separados en pestañas y con buscador.

Si la organización no tiene aplicaciones pero el usuario tiene accesos rápidos, el bloque se titula **Accesos rápidos** y muestra solo los enlaces.

### Aplicaciones

Son las [aplicaciones integradas](/aplicaciones-integradas) instaladas en la organización. Al pulsar una se abre en una ventana sobre el Inicio, sin salir de la pantalla.

### Accesos rápidos

Enlaces a sitios que el usuario consulta a menudo, como la intranet o un portal de soporte. Se abren en una pestaña nueva del navegador.

Los accesos rápidos son **personales**: cada usuario ve solo los suyos. Además, se guardan por separado en la organización y en cada espacio de trabajo.

Para crear uno, si el rol permite crear accesos:

1. Pulsar **Añadir acceso** junto al título **Accesos rápidos**.
2. Completar la ventana **Nuevo acceso**:

   | Campo | Descripción |
   |---|---|
   | **Nombre** | Entre 2 y 100 caracteres |
   | **Enlace** | Dirección web completa, por ejemplo `https://intranet.ejemplo.com` |
   | **Elige un icono** / **Sube una imagen personalizada** | Uno de los iconos disponibles o una imagen propia |

3. Pulsar **Guardar**.

El menú de cada acceso permite **Editar acceso** y **Eliminar acceso**, según lo que permita el rol.

:::danger Eliminar un acceso
Un acceso eliminado no se recupera; hay que volver a crearlo.
:::

## Conversaciones recientes

Lista las 5 últimas conversaciones del usuario, con el agente o el contacto, el canal y cuándo fue el último mensaje. Las conversaciones de grupo llevan la marca **Grupo** o **Grupo de Telegram**, y las de un agente que ya no responde muestran **No disponible** junto al nombre del agente.

Al pulsar una se abre en [Conversaciones](/modulos/conversaciones). **Ver todas** lleva al listado completo.

## Artículos y novedades

Carrusel con los 3 artículos activos más recientes de [Artículos y novedades](/modulos/articulos-y-novedades). Avanza solo cada 7 segundos; se detiene mientras el puntero está encima y tiene un botón para pausarlo. Al pulsar un artículo se abre completo, y **Ver todos** lleva a la sección.

## Centro de ayuda

Reúne hasta 4 guías de esta documentación: **Primeros pasos**, para todos los usuarios, y la guía de los módulos a los que el usuario tiene acceso. El enlace **Toda la documentación** abre el sitio completo.

<Screenshot src="/img/modulos/inicio-centro-de-ayuda.png" alt="Bloque Centro de ayuda en la pantalla de Inicio de ConsulPoint" caption="Centro de ayuda" />

## Cuando un bloque está vacío

Si no hay contenido, cada bloque lo indica, por ejemplo **No hay aplicaciones disponibles** o **No hay conversaciones recientes**. Si un bloque no se puede cargar, muestra un mensaje y un botón para reintentar.
