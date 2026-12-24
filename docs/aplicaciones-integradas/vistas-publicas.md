---
id: vistas-publicas
title: Vistas públicas
sidebar_label: Vistas públicas
sidebar_position: 8
description: Cómo compartir pantallas de una aplicación integrada con personas sin cuenta en ConsulPoint. Activar una vista, crear enlaces, avisar al equipo y seguimiento del registro.
---

# Vistas públicas

<PageMeta route="/settings/applications">lectura sobre **Aplicaciones**; activar vistas y gestionar enlaces requieren actualizar</PageMeta>

Una **vista pública** es una pantalla de una aplicación integrada que cualquier persona puede abrir desde un enlace, sin cuenta en ConsulPoint: por ejemplo, un formulario de inscripción o un catálogo de servicios. Lo que se envía desde ella se guarda en la aplicación.

Esta página no requiere conocimientos de programación.

Las vistas las define quien publica la aplicación (ver [Desarrollar una vista pública](/aplicaciones-integradas/desarrollar/vistas-publicas)). La organización decide cuáles se activan y qué enlaces se comparten. Se gestionan en **Configuración → Aplicaciones**, en la pestaña **Vistas públicas** del detalle de la aplicación. La pestaña solo aparece en las aplicaciones **Del catálogo** que tienen alguna.

<Screenshot src="/img/aplicaciones-integradas/vistas-publicas.png" alt="Pestaña Vistas públicas de una aplicación en ConsulPoint" caption="Pestaña Vistas públicas de una aplicación de ejemplo" />

## Activar una vista

Todas las vistas empiezan inactivas.

1. En la vista, revisar **Datos que usa**. **Consultar permisos** detalla los campos.
2. Activar el interruptor.
3. Revisar los **Permisos de la vista** y pulsar **Activar vista**.

| Permiso | Qué puede hacer quien visita la vista |
|---|---|
| **Ver** | Leer los campos indicados. **Registros permitidos** dice si son todos o solo algunos |
| **Contar** | Saber cuántos registros hay, sin ver su contenido. Sirve, por ejemplo, para mostrar las plazas ocupadas |
| **Crear** | Enviar registros nuevos y rellenar solo los campos indicados |

Quien visita la vista no puede modificar ni eliminar registros, ni ver nada más de la organización.

:::warning Cualquiera con el enlace puede entrar
Con la vista activa, cualquier persona que tenga un enlace activo puede abrirla sin iniciar sesión. Conviene revisar los campos visibles antes de activarla.
:::

Para cerrarla, desactivar el interruptor: sus enlaces dejan de abrirse al momento y se conservan para cuando se vuelva a activar.

## Crear un enlace

Una vista puede tener varios enlaces, por ejemplo uno por sede o por campaña. Así se sabe por dónde llegó cada registro.

1. En **Enlaces**, pulsar **Crear enlace**.
2. Escribir un **Nombre interno**. Quien visita la vista no lo ve.
3. Si la vista los tiene, rellenar los **Datos automáticos**.
4. Opcional: en **Avisos**, elegir los roles y equipos que recibirán una notificación.
5. Pulsar **Crear enlace** y, en el aviso, **Copiar enlace**.

<Screenshot src="/img/aplicaciones-integradas/crear-enlace-publico.png" alt="Diálogo Crear enlace de una vista pública" caption="Crear un enlace con datos automáticos y avisos" maxWidth={560} />

| Campo | Para qué sirve |
|---|---|
| **Nombre interno** | Reconocer el enlace en la lista y en los avisos. Hasta 100 caracteres |
| **Datos automáticos** | Valores que se guardan en cada registro creado desde el enlace, como la sede. Quien visita la vista no los puede modificar |
| **Avisos** | Roles y equipos que se enteran de cada registro. Hasta 10 roles y 10 equipos |

El enlace se puede crear y compartir con la vista inactiva, pero no se abre hasta que se activa. Cada vista admite hasta 50 enlaces.

:::info Quién puede elegir los avisos
Los roles solo los ve un administrador; los equipos, quien tiene lectura sobre **Equipos**. Sin ninguno de los dos permisos, el campo **Avisos** no aparece.
:::

## Gestionar los enlaces

Cada enlace muestra su dirección, sus datos automáticos y a quién avisa. El botón de copiar está siempre a mano; el resto, en su menú **⋮**:

| Acción | Efecto |
|---|---|
| **Abrir enlace** | Abre la vista en otra pestaña, como la verá quien la visite |
| **Editar enlace** | Cambia el nombre, los datos automáticos y los avisos. La dirección no cambia. Los datos nuevos se aplican a los registros que se creen a partir de entonces |
| **Desactivar enlace** o **Activar enlace** | Cierra o abre solo ese enlace |
| **Eliminar enlace** | Deja de abrirse y su dirección no se puede recuperar |

## Qué ve quien abre el enlace

La pantalla de la aplicación, a tamaño completo y sin el menú de ConsulPoint. Los buscadores no indexan estas páginas.

| Mensaje | Qué significa |
|---|---|
| **Este enlace no está disponible** | El enlace o la vista están inactivos, el enlace se eliminó, o la aplicación o la suscripción de la organización no están activas. El mensaje no dice el motivo |
| **No se ha podido abrir la página** | Un problema temporal. **Reintentar** lo intenta de nuevo |

### Seguimiento del registro

Algunas aplicaciones dan a la persona, después del envío, un enlace de **seguimiento** para consultar cuando quiera los datos actuales de su registro, por ejemplo el estado de su solicitud. Solo muestra los campos que eligió quien publica la aplicación.

<Screenshot src="/img/aplicaciones-integradas/seguimiento-publico.png" alt="Página de seguimiento de un registro enviado desde una vista pública" caption="Página de seguimiento de un registro de ejemplo" maxWidth={640} />

- El enlace de seguimiento no caduca. Cualquiera que lo tenga ve esos datos.
- Deja de funcionar si se desactiva o elimina el enlace desde el que se envió, si se desactiva la vista o si se borra el registro. Muestra **Este seguimiento no está disponible**.

## Avisos al equipo

Cuando llega un registro, las personas de los roles y equipos elegidos reciben la notificación **Nuevo registro desde una vista pública**, con el nombre de la aplicación, de la vista y del enlace. No incluye los datos enviados.

- Cada enlace avisa de hasta 20 registros cada 10 minutos. Los siguientes se guardan igual, pero no se notifican.
- Cada aviso llega a un máximo de 100 personas.
- El aviso no da acceso a la aplicación: para ver el registro hace falta poder abrirla.

## Intentos rechazados

ConsulPoint limita los envíos para proteger los formularios. Si un enlace rechaza alguno, lo muestra con el motivo:

| Motivo | Qué pasó |
|---|---|
| **Demasiados envíos** | Una misma visita envió muchos registros seguidos |
| **Comprobación de seguridad no superada** | La visita no superó la comprobación contra envíos automáticos |
| **Envío demasiado grande** | El formulario enviado superaba el tamaño permitido |
| **Demasiadas consultas de seguimiento** | Se consultó un mismo seguimiento muchas veces seguidas |

El enlace sigue funcionando. Si los intentos crecen sin motivo, conviene crear un enlace nuevo, compartirlo y desactivar el anterior.

## Al actualizar la aplicación

- Una vista nueva empieza inactiva.
- Si la versión nueva cambia los permisos o los datos automáticos de una vista, la vista **se desactiva** y conserva sus enlaces. Hay que revisarla y volver a activarla.
- Si la versión nueva ya no incluye una vista, sus enlaces se eliminan.
- Desinstalar la aplicación elimina todos sus enlaces.

:::tip Después de cada actualización
Conviene comprobar en **Vistas públicas** que las vistas compartidas siguen activas.
:::
