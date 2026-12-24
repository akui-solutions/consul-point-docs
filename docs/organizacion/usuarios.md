---
id: usuarios
title: Usuarios
sidebar_label: Usuarios
sidebar_position: 2
description: Invitar personas a la organización en ConsulPoint, asignarles un rol, y activarlas, desactivarlas o reenviar su invitación.
---

# Usuarios

<PageMeta route="/settings/users">administrador</PageMeta>

En **Configuración → Usuarios** se gestionan las personas que tienen acceso a la organización: se invitan, se les asigna un rol y se activan o desactivan.

<Screenshot src="/img/configuracion/usuarios.png" alt="Lista de usuarios en Configuración de ConsulPoint" caption="Configuración → Usuarios" />

## La lista

Cada persona aparece con su **Nombre**, **Correo electrónico**, **Rol**, **Estado** y **Acciones**. El campo **Buscar por nombre o correo** filtra la lista.

| Estado | Significado |
|---|---|
| Activo | Puede entrar en la organización |
| Inactivo | Desactivada: no puede entrar |
| Pendiente | Invitada; todavía no ha aceptado la invitación |
| Caducado | La invitación caducó sin aceptarse |

## Invitar a una persona

1. Pulsar **Invitar usuario**.
2. Rellenar los cuatro campos, todos obligatorios:
   - **Nombre** y **Apellidos**: entre 2 y 64 caracteres, solo letras y espacios.
   - **Correo electrónico**.
   - **Selecciona un rol**: debajo se muestra la descripción del rol elegido. Ver [Roles](/organizacion/roles).
3. Pulsar **Enviar invitación**.

<Screenshot src="/img/configuracion/invitar-usuario.png" alt="Diálogo Invitar nuevo usuario" caption="Invitar nuevo usuario" maxWidth={560} />

La persona recibe un correo con un enlace para crear su cuenta y elegir su contraseña. Hasta que lo haga, aparece como pendiente.

Si el correo ya tiene una cuenta de ConsulPoint en otra organización, la persona se añade directamente como activa y recibe un correo que le avisa de que se ha unido a una organización nueva. Entra con la contraseña que ya tenía.

Si el correo ya es de alguien de la organización, el campo lo avisa: **Este correo ya pertenece a un usuario de la organización.** Hay que buscar a esa persona en la lista y, si está inactiva, activarla.

:::info Suscripción y límite de usuarios
Para invitar hace falta que la organización tenga una suscripción activa. La suscripción fija el número máximo de usuarios activos; las invitaciones pendientes no cuentan. Al llegar al máximo, la plataforma muestra **Llegaste al tope de tu suscripción** con la opción **Mejorar suscripción**.
:::

## Acciones

Las acciones de cada persona dependen de su estado:

| Acción | Estado | Qué hace |
|---|---|---|
| **Cambiar rol** | Activo | Asigna otro rol en **Tipo de rol** y se confirma con **Guardar** |
| **Desactivar usuario** | Activo | La persona deja de poder entrar, después de confirmar en **¿Quieres desactivar este usuario?** Sus datos se conservan |
| **Activar usuario** | Inactivo | Vuelve a permitir la entrada |
| **Enviar recordatorio** | Pendiente | Vuelve a enviar el correo de invitación |
| **Reenviar invitación** | Caducado | Envía una invitación nueva |
| **Eliminar usuario** | Pendiente o caducado | Retira la invitación, tras confirmar en **¿Eliminar a este usuario?** |

Las personas que ya aceptaron la invitación no se eliminan: se desactivan.

:::note Los cambios de rol tardan unos minutos
Un cambio de rol puede tardar hasta 10 minutos en aplicarse a una persona que tenga la sesión abierta.
:::
