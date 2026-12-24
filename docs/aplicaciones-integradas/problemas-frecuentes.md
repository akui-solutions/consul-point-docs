---
id: problemas-frecuentes
title: Problemas frecuentes de Aplicaciones integradas
sidebar_label: Problemas frecuentes
sidebar_position: 8
description: Síntomas, causas y soluciones de los problemas más habituales al desarrollar, publicar o usar aplicaciones integradas en ConsulPoint.
---

# Problemas frecuentes

Problemas habituales, ordenados por el momento en que aparecen. Cada fila indica el síntoma, la causa más probable y la solución.

## Al abrir la aplicación

| Síntoma | Causa | Solución |
|---|---|---|
| El recuadro queda en blanco | El paquete no tiene `index.html` en la raíz, o un archivo de estilos o código no se encuentra | Revisar el contenido del ZIP y que las referencias de `index.html` empiecen por `/`, no por `./`. Ver [Publicar](/aplicaciones-integradas/publicar) |
| Una llamada responde «Failed to fetch» y la consola muestra un aviso de seguridad del contenido | La aplicación llama directamente a un servicio externo no declarado | Llamarlo a través de una [conexión externa](/aplicaciones-integradas/desarrollar/conexiones-externas). Ver [Seguridad del contenido](/aplicaciones-integradas/como-funcionan#seguridad-del-contenido) |
| Al leer un archivo, el navegador responde «Failed to fetch» sin aviso de seguridad | El almacenamiento de archivos no admite peticiones desde el dominio de las aplicaciones | Contactar con soporte de ConsulPoint |
| Faltan estilos, scripts o imágenes que se cargan desde otro dominio | La seguridad del contenido no permite cargarlos | Incluirlos en el paquete |
| Aparece un mensaje de aplicación no disponible | Está en borrador, desactivada o sin una versión publicada | Activarla y comprobar la pestaña **Versiones** |
| «Esta aplicación ya no está disponible» | Quien la publica la retiró del catálogo | Desinstalarla desde **Instaladas** |
| «Hay otra aplicación abierta» | Hay otra aplicación en la misma pantalla | Cerrarla. La segunda se abre sola |
| «No puedes abrir la configuración» | La aplicación intentó abrir su configuración y el rol no tiene acceso a **Aplicaciones** | Pedírselo a un administrador |
| Se abre con **Abrir aplicación** pero no aparece en Inicio o en Conversaciones | Su tipo no corresponde a ese lugar | Consultar [Dónde aparecen](/aplicaciones-integradas/donde-aparecen) |
| No aparece la pestaña **Vista de la app** en un archivo | El archivo aún no tiene extracción, o la carpeta no tiene aplicación asignada | Revisar **Fast ETL** en la carpeta |
| Al abrirla directamente en el navegador no carga datos | Fuera de ConsulPoint no recibe sesión | Abrirla siempre desde la plataforma |

## Mientras se usa

| Síntoma | Causa | Solución |
|---|---|---|
| Tras media hora, las acciones dejan de funcionar | La aplicación no renueva su sesión | Implementar la renovación. Consultar [Llamar a la API](/aplicaciones-integradas/desarrollar/api-y-sesion) |
| Una función responde «sin permiso» | La aplicación no tiene ese recurso concedido, o la persona no tiene acceso por su rol | Revisar la pestaña **Permisos** y el rol del usuario |
| Un usuario no ve registros que otro sí ve | El modelo de datos limita quién ve cada registro y el usuario no tiene acceso asignado | Asignarlo en la pestaña **Acceso a los datos**. Ver [Modelos y acceso a los datos](/aplicaciones-integradas/modelos-y-acceso-a-los-datos) |
| La aplicación no puede usar un servicio externo | La conexión está **Sin configurar**, el servicio rechazó los datos de acceso (**Revisa las credenciales**) o falta confirmar su dirección (**Confirma la dirección**) | Configurarla en la pestaña **Conexiones**. Ver [Conexiones](/aplicaciones-integradas/administrar#conexiones) |
| La aplicación no puede enviar mensajes de WhatsApp | No tiene el permiso **Mensajes de WhatsApp** con **Envío**, hay varias conexiones y ninguna elegida, o la elegida ya no está disponible | Revisar la pestaña **Permisos**. Ver [Conexión de WhatsApp](/aplicaciones-integradas/administrar#conexión-de-whatsapp) |
| Quien abre un enlace ve «Este enlace no está disponible» | El enlace o su vista están inactivos, por ejemplo después de una actualización, o el enlace se eliminó | Activarlos en la pestaña **Vistas públicas**. Ver [Vistas públicas](/aplicaciones-integradas/vistas-publicas) |
| Una llamada a un servicio externo queda en `FAILED` | El servicio respondió con un error o no respondió | Revisar `failureCode`. Ver [Conexiones externas](/aplicaciones-integradas/desarrollar/conexiones-externas#respuestas-y-fallos) |
| Un enlace no abre nada | La aplicación intenta abrir una pestaña por su cuenta | Usar `OPEN_URL`. Consultar [Comunicarse con la plataforma](/aplicaciones-integradas/desarrollar/comunicacion) |
| Un archivo no se puede leer dentro de la aplicación, aunque sí descargar | El enlace caducó o se abrió con cabeceras | Pedir un enlace nuevo y abrirlo sin cabeceras |
| La plataforma no refleja un cambio hecho en la aplicación | Falta avisar del cambio | Enviar `INVALIDATE_TAGS` |
| La aplicación se reinicia al cambiar de idioma, tema, carpeta o conversación | Es el comportamiento previsto | Guardar en la plataforma lo que deba conservarse |
| Los datos guardados desaparecen | Se guardaban en el navegador, o se desinstaló la aplicación | Guardar en [modelos de datos](/aplicaciones-integradas/desarrollar/datos-propios) |

## Al guardar datos

| Síntoma | Causa | Solución |
|---|---|---|
| Error al guardar en un modelo | El modelo no existe todavía | Crearlo en la pestaña **Modelos de datos** antes de usarlo |
| `409` con `MINI_APP_RECORD_CONFLICT` al actualizar o eliminar | Otra persona modificó el registro | Volver a leerlo y repetir el cambio |
| `409` con `MODEL_SCHEMA_UNUSABLE` al guardar | El esquema del modelo tiene un error | Corregir el esquema en la pestaña **Modelos de datos** |
| `400` al crear un registro | El cuerpo no lleva el registro dentro de `data` | Enviar `{ "data": { … } }` |
| `403` con `MINI_APP_RECORD_ACCESS_DENIED` | El registro tiene valores del campo de acceso que la persona no tiene asignados | Asignarlos en **Acceso a los datos**, o no ofrecer la acción |
| `422` al guardar | El registro no cumple el esquema | Revisar los campos que indica la respuesta |
| `400` al actualizar | Falta la versión del registro (`_rev`) | Enviar la que se obtuvo al leerlo |

## Al publicar

| Síntoma | Causa | Solución |
|---|---|---|
| La versión queda **Fallida** | El paquete contiene un archivo no admitido o supera un límite | Revisar las [reglas del paquete](/aplicaciones-integradas/publicar) |
| La versión nueva está **Publicada** pero se sigue viendo la anterior | El navegador conserva archivos durante unos minutos | Recargar la aplicación pasados 5 minutos |
| Una versión con número menor sustituye a la actual | Se usa siempre la última publicada por fecha | Publicar de nuevo la versión correcta |
| No aparece **Publicar versión** | La aplicación es **Del catálogo**, o falta permiso sobre **Aplicaciones** | Las versiones de una aplicación instalada las publica quien la creó |
| Las organizaciones no reciben la versión nueva del catálogo | Cada organización decide cuándo actualizar | Pulsar **Actualizar** en **Instaladas** |

## Al instalar o actualizar desde el catálogo

| Síntoma | Causa | Solución |
|---|---|---|
| **No se puede instalar** o **No se puede actualizar**, con una lista de **Modelos afectados** | Un modelo de datos de la aplicación tiene un error | Indicar los modelos a soporte |
| **Se supera el límite de tu suscripción** | Los recursos que crea la aplicación no caben en la suscripción | Desmarcar recursos opcionales o usar recursos existentes. Ver [Instalar, actualizar y desinstalar](/aplicaciones-integradas/instalar-y-administrar#recursos) |
| La instalación figura como **Instalación incompleta** | Se borró un recurso que creó la aplicación | **Completar recursos** en **Instaladas** |
| La pestaña **Actividad** dice que solo la ve quien puede editar aplicaciones | La aplicación limita quién ve sus registros | Pedirla a quien administra las aplicaciones |

## Cuándo pedir ayuda

Si el problema no figura aquí, conviene reunir antes de contactar con soporte:

- el nombre de la aplicación y su versión;
- el lugar desde el que se abrió;
- qué se esperaba y qué ocurrió;
- la hora aproximada, para localizar el caso en la actividad.
