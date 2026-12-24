---
id: permisos
title: Matriz de permisos
sidebar_label: Matriz de permisos
sidebar_position: 2
description: Los módulos que controla cada rol en ConsulPoint, con el nombre que tienen en la pantalla de roles, y las secciones que exigen ser administrador.
---

# Matriz de permisos

Qué controla cada permiso de un [rol](/organizacion/roles) y qué secciones exigen, además, ser administrador.

## Módulos

En la pantalla de permisos de un rol, cada módulo tiene cuatro permisos: **Ver**, **Crear**, **Editar** y **Eliminar**. Sin **Ver**, el módulo no aparece en el menú.

| Nombre en la pantalla de roles | Corresponde a |
|---|---|
| **Inicio** | [Inicio](/modulos/inicio) |
| **Conversaciones** | [Conversaciones](/modulos/conversaciones) |
| **Recursos** | [Artículos y novedades](/modulos/articulos-y-novedades) |
| **Centro de conocimiento** | [Centro de Conocimiento](/modulos/centro-de-conocimiento) |
| **Bandeja Inteligente** | [Bandeja Inteligente](/modulos/bandeja-inteligente) y sus [Reglas de correo](/bandeja-inteligente/reglas-de-correo) |
| **Estudio** | [Estudio](/modulos/estudio): agentes, especialistas y microagentes, y la pestaña **Agentes** del Catálogo de integraciones |
| **Biblioteca de esquemas** | [Biblioteca de esquemas](/control/estudio/esquemas-de-datos) del Estudio |
| **Habilidades** | [Habilidades](/control/estudio/habilidades) del Estudio y su pestaña en el Catálogo de integraciones |
| **Contactos** | [Contactos](/modulos/contactos) y [Tipos de contacto](/organizacion/tipos-de-contacto) |
| **Etiquetas** | [Etiquetas](/organizacion/etiquetas) |
| **Espacios de trabajo** | [Espacios de trabajo](/modulos/espacios-de-trabajo) |
| **Aplicaciones** | [Administrar una aplicación](/aplicaciones-integradas/administrar) |
| **Elementos fijados** | Las aplicaciones fijadas en el menú lateral. Ver [Barra lateral](/organizacion/barra-lateral) |
| **Atajos** | Los accesos rápidos de [Inicio](/modulos/inicio) |
| **Integraciones** | Los canales de [Integraciones y canales](/modulos/integraciones) |
| **Conectores** | Los [conectores](/organizacion/conectores): herramientas externas para los agentes |
| **Webhooks** | [Webhooks](/control/webhooks) |
| **Claves de API** | [Claves de API](/organizacion/claves-de-api) |
| **Usuarios** | [Usuarios](/organizacion/usuarios) |
| **Equipos** | [Equipos](/organizacion/equipos) |
| **Organización** | [Organización](/organizacion/datos-de-la-organizacion) |
| **Auditoría y reportes** | [Auditoría y Reportes](/control/auditoria-y-reportes) |

En el **Estudio**, algunas acciones exigen además un nivel de [acceso](/control/estudio/agentes#acceso) en el propio agente: editarlo, activar o desactivar un agente del catálogo y borrar del catálogo un agente publicado.

## Secciones solo para administradores

Estas secciones de Configuración solo las ve el rol **Administrador**, aunque otro rol tenga permisos sobre el módulo:

| Sección | Además |
|---|---|
| [Usuarios](/organizacion/usuarios) | Permiso de ver **Usuarios** |
| [Roles](/organizacion/roles) | — |
| [Equipos](/organizacion/equipos) | Permiso de ver **Equipos** |
| [Suscripción](/organizacion/suscripcion) | — |
| [Proveedores de IA](/organizacion/proveedores-de-ia) | — |

[Conectores](/modulos/integraciones) la ve cualquier rol con permiso de ver **Integraciones** o **Conectores**. Añadir, editar o eliminar una integración exige además **Crear**, **Editar** o **Eliminar** sobre **Integraciones**.

El rol **Administrador** tiene todos los permisos y no se puede editar.

:::note Disponibilidad efectiva
Un permiso solo tiene efecto si el módulo está incluido en la suscripción de la organización. Una persona con permisos sobre un módulo no contratado no lo verá en el menú.
:::

## Cuando falta un permiso

Los botones y las opciones de menú para los que el rol no tiene permiso no aparecen. Si aun así una acción llega a la plataforma sin permiso, por ejemplo desde un enlace guardado, se abre el aviso **Acceso denegado**, con el código de error y un enlace para contactar con soporte. **Regresar** lo cierra.

Algunos rechazos tienen su propio aviso en lugar de este:

| Motivo | Aviso |
|---|---|
| La organización no tiene suscripción activa | **Se necesita una suscripción activa**. Ver [Créditos y límites](/organizacion/creditos-y-limites#sin-suscripción-activa) |
| Se llegó al máximo de la suscripción | **Llegaste al tope de tu suscripción**. Ver [Créditos y límites](/organizacion/creditos-y-limites#límites-de-la-suscripción) |
| El módulo no está incluido en la suscripción | **Este módulo no está disponible** |
