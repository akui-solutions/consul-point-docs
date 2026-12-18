---
id: barra-lateral
title: Barra lateral
sidebar_label: Barra lateral
sidebar_position: 12
description: Cómo fijar aplicaciones integradas en la barra lateral de ConsulPoint, para una persona o para toda la organización, y cómo ordenarlas y quitarlas.
---

# Barra lateral

<PageMeta route="/settings/preferences">permiso sobre **Elementos fijados** y **Aplicaciones**</PageMeta>

En **Configuración → Barra lateral** se eligen las [aplicaciones integradas](/aplicaciones-integradas) que aparecen en la sección **Fijados** del menú lateral, para abrirlas con un clic.

<Screenshot src="/img/configuracion/barra-lateral.png" alt="Elementos fijados en la configuración de la barra lateral" caption="Configuración → Barra lateral (datos de ejemplo)" />

La tarjeta **Elementos fijados** lista lo que está fijado, en el orden en que aparece en el menú. Cada fila indica para quién está fijada: **Toda la organización** o **Solo para mí**.

Cada persona ve lo fijado para toda la organización más lo suyo, **hasta 10 elementos** en total.

El engranaje de la sección **Fijados** del menú lateral abre esta misma pantalla. Ver [Navegación](/introduccion/navegacion).

## Fijar aplicaciones

1. Pulsar **Fijar elementos**.
2. Los administradores eligen primero en **Fijar para**:
   - **Solo para mí**: solo en su barra lateral. Es la única opción para quien no es administrador;
   - **Toda la organización**: en la barra lateral de toda la organización. Fijar una aplicación no cambia quién puede usarla.
3. Marcar una o varias aplicaciones en **Elementos disponibles**. El buscador filtra la lista.
4. Pulsar **Fijar N elementos**.

<Screenshot src="/img/configuracion/fijar-elementos.png" alt="Diálogo para fijar varias aplicaciones en la barra lateral" caption="Fijar elementos en la barra lateral (datos de ejemplo)" maxWidth={640} />

Solo se pueden fijar las aplicaciones activas de la organización. Si una aplicación se desactiva, desaparece de la barra lateral.

Al llegar al límite de 10, el diálogo avisa con **Has alcanzado el límite de 10 elementos fijados** y no deja marcar más. Si alguna aplicación no se puede fijar, el diálogo la nombra y la deja marcada para volver a intentarlo. Las demás quedan fijadas.

Una aplicación también se fija desde su detalle, en **Configuración → Aplicaciones**, con **Fijar en mi barra lateral**. Desde ahí siempre se fija solo para uno mismo. Si ya la fijó la organización, el detalle muestra **Fijada por tu organización**. Ver [Administrar una aplicación](/aplicaciones-integradas/administrar#fijar-en-la-barra-lateral).

## Ordenar

- En esta pantalla, **arrastrando** cada fila por su asa. Pulsar el asa abre **Mover arriba** y **Mover abajo**, y con el asa seleccionada también se mueve con las flechas del teclado.
- En el menú lateral, arrastrando o con **Alt + ↑ / ↓**.

Quien no es administrador solo mueve sus propios elementos. Los de toda la organización quedan en su sitio, y los ordena un administrador.

## Quitar

El botón **Desfijar elemento** de cada fila lo quita de la barra lateral.

- Un elemento propio se quita al momento. El aviso que aparece ofrece **Deshacer** durante unos segundos.
- Uno de toda la organización solo lo puede quitar un administrador, desde esta pantalla, y pide confirmación: **¿Desfijar para toda la organización?** La aplicación sigue disponible para quien ya tenía acceso.

## Permisos

Cada acción depende del permiso del rol sobre **Elementos fijados**:

| Acción | Permiso |
|---|---|
| Fijar | Crear |
| Ordenar | Editar |
| Quitar | Eliminar |

Sin permiso para fijar, la pantalla solo muestra lo que la organización tiene fijado. Fijar o quitar elementos para toda la organización requiere además ser administrador.
