---
id: como-funcionan
title: Cómo funcionan
sidebar_label: Cómo funcionan
sidebar_position: 2
description: Funcionamiento de una aplicación integrada en ConsulPoint. Dónde se ejecuta, cómo recibe su sesión y qué puede y qué no puede hacer.
---

# Cómo funcionan

Una aplicación integrada se muestra dentro de ConsulPoint, pero se ejecuta **aislada** de la plataforma. Recibe solo lo necesario para trabajar y accede a los datos de la organización a través de la API, con los permisos que se le hayan concedido.

Esta página no requiere conocimientos de programación.

<Screenshot src="/img/aplicaciones-integradas/aplicacion-abierta.png" alt="Una aplicación integrada abierta dentro de ConsulPoint" caption="Una aplicación integrada de ejemplo, abierta dentro de ConsulPoint" />

## Arquitectura funcional

```mermaid
flowchart TD

    U["<b>Usuario</b><br/><i>Persona autorizada</i>"]

    P["<b>ConsulPoint</b><br/><i>Pantalla principal · Sesión del usuario</i>"]

    APP["<b>Aplicación integrada</b><br/><i>Recuadro aislado · Dominio propio</i>"]

    API["<b>API de ConsulPoint</b><br/><i>Documentos · Contactos · Conversaciones · Datos propios</i>"]

    E["<b>Control</b><br/>Permisos de la aplicación · Rol del usuario<br/>Actividad"]

    U <--> |trabaja en| P
    P --> |muestra y entrega el contexto| APP
    APP --> |consulta y guarda| API
    APP -.-> |pide acciones| P

    E -.->|gobierna| APP
    E -.->|gobierna| API
```

**ConsulPoint** muestra la aplicación en un recuadro dentro de su pantalla y le entrega el **contexto**: idioma, tema, una sesión temporal y los datos del lugar donde se abrió, como la carpeta o la conversación.

La **aplicación integrada** se carga desde un dominio distinto al de la plataforma. Por eso el navegador le impide leer la pantalla principal o la sesión del usuario.

La **API** es la única vía para leer o guardar datos de la organización. Cada petición lleva la sesión temporal de la aplicación.

La **capa de control** decide qué puede hacer: combina los permisos concedidos a la aplicación con el rol de la persona que la usa.

## La sesión de la aplicación

Al abrir una aplicación, la plataforma crea para ella una **sesión temporal**, distinta de la sesión del usuario.

| Característica | Valor |
|---|---|
| Duración | 30 minutos |
| Renovación | Automática, mientras la aplicación siga abierta |
| Alcance | Solo esa aplicación, esa organización y esa persona |
| Entrega | Después de cargar la aplicación; nunca en la dirección de la página |

## Qué puede hacer

- leer y guardar los datos para los que tenga permiso;
- guardar registros propios en sus [modelos de datos](/aplicaciones-integradas/desarrollar/datos-propios);
- pedir a la plataforma que actualice lo que muestra, abra una de sus páginas o su propia configuración, abra un enlace externo, muestre un correo, abra el formulario de nuevo contacto o escriba en la conversación abierta;
- comunicarse con servicios externos a través de sus [conexiones](/aplicaciones-integradas/desarrollar/conexiones-externas), sin conocer los datos de acceso de la organización;
- registrar en la actividad quién hizo qué.

## Qué no puede hacer

- acceder a la sesión del usuario ni a la pantalla principal de ConsulPoint;
- usar datos para los que no tenga permiso, aunque la persona sí lo tenga;
- actuar por encima del rol de la persona que la usa, con la excepción de **Contactos**, donde basta el permiso de la aplicación;
- abrir ventanas o pestañas por su cuenta;
- llamar directamente a servicios externos, salvo a los declarados como conexión sin credenciales;
- funcionar fuera de ConsulPoint: abierta directamente en el navegador no recibe sesión.

De forma conceptual:

```text
Acceso de la aplicación =
Permisos de la aplicación
∩ Rol del usuario que la usa
```

:::warning Almacenamiento del navegador
El almacenamiento del navegador sirve solo para preferencias de interfaz. Todas las aplicaciones integradas se sirven desde el mismo dominio, así que `localStorage`, `sessionStorage`, IndexedDB y las cookies son **compartidos con las demás aplicaciones**, también de otras organizaciones. Los datos que deban conservarse o protegerse se guardan en la plataforma, no en el navegador.
:::

## Seguridad del contenido

Cada aplicación se sirve con una política de seguridad que limita desde dónde puede cargar archivos y a qué direcciones puede conectarse:

| Se permite | Se bloquea o se avisa |
|---|---|
| Los archivos del propio paquete | Scripts, estilos e imágenes de otros dominios, como bibliotecas desde una CDN |
| La API de ConsulPoint y el almacenamiento de archivos de la organización | Llamadas a servicios externos no declarados |
| Google Fonts | Objetos incrustados (`<object>`, `<embed>`) |
| Los servicios declarados como conexión **Sin credenciales** con **Dirección fija** | Registrar un *service worker* |

Las cargas que no cumplen la política aparecen como avisos en la consola del navegador y pueden bloquearse. Por eso conviene incluir en el paquete todo lo que la aplicación necesita y [revisar la consola](/aplicaciones-integradas/desarrollar/probar#dentro-de-consulpoint) antes de publicar.
