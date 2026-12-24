---
id: suscripcion
title: Suscripción
sidebar_label: Suscripción
sidebar_position: 6
description: La suscripción de la organización en ConsulPoint, sus créditos de IA y bonos, las solicitudes, los códigos de recomendación y cómo comparar y solicitar una suscripción.
---

# Suscripción

<PageMeta route="/settings/billing">administrador</PageMeta>

En **Configuración → Suscripción** se consulta la suscripción de la organización y sus créditos de IA, y se solicita una suscripción nueva. Solo lo ven los administradores.

Las suscripciones no se pagan desde la plataforma: se **solicitan**, y el equipo de ConsulPoint se pone en contacto para activarlas.

Tiene dos apartados en el menú de Configuración: **Resumen** y **Suscripciones**.

## Resumen

El resumen tiene cuatro pestañas: **Mi suscripción**, **Bonos de créditos**, **Solicitudes** y **Códigos de recomendación**.

### Mi suscripción

<Screenshot src="/img/configuracion/mi-suscripcion.png" alt="Pestaña Mi suscripción en Configuración de ConsulPoint" caption="Suscripción → Resumen → Mi suscripción (datos de ejemplo)" />

La pestaña muestra dos tarjetas.

**Suscripción actual**: el nombre y la descripción de la suscripción, su estado y su precio.

| Dato | Significado |
|---|---|
| Estado | **Activa**; **Renovación pendiente** cuando el periodo terminó y la organización está en los días de gracia; **Vencida** |
| Precio | Por mes o por año. Si se aplicó un código de descuento, el precio original aparece tachado con **Con el código …** |
| **Ciclo de facturación** | **Mensual** o **Anual**. En una prueba, **Prueba · quedan N días** |
| **Próxima renovación** | La fecha en que termina el periodo. En los días de gracia pasa a **Vence el** |

**Créditos de IA**: el saldo de la organización.

| Dato | Significado |
|---|---|
| **Saldo disponible** | Los créditos que quedan. Si hay bonos adicionales, **Saldo total disponible**, con el reparto entre **Créditos de la suscripción** y **Bonos adicionales** |
| **Consumo del periodo** | El porcentaje de los créditos del periodo ya usado, con **Consumidos** y **Asignados**. La barra cambia de color a partir del 80 % |
| **Ciclo de créditos** | Cada cuánto se recargan. Las suscripciones anuales también recargan los créditos cada mes |
| **Próxima recarga** | La fecha de la siguiente recarga. No aparece durante una prueba ni en los días de gracia |

**Ver consumo** abre los informes de consumo. Solo aparece a quien puede ver [Auditoría y Reportes](/control/auditoria-y-reportes).

Si la organización no tiene suscripción, la pestaña muestra **Sin suscripción activa**.

#### Detalles de la suscripción

**Ver detalles** abre los recursos de la suscripción agrupados por módulo, con el **Uso actual** frente al **Límite** de cada uno. Un recurso sin límite muestra **∞**. Si la suscripción aplica un descuento, aparece también en **Descuento aplicado**.

<Screenshot src="/img/configuracion/detalle-suscripcion.png" alt="Detalles de la suscripción con el uso de cada recurso frente a su límite" caption="Mi suscripción → Ver detalles (datos de ejemplo)" maxWidth={720} />

Un icono avisa de los recursos que están **cerca del límite**, en el límite o **por encima del límite de la suscripción**. Si alguno supera el límite, un aviso arriba los nombra: **N recursos superan el límite de la suscripción**. Qué pasa al llegar a un límite se explica en [Créditos y límites](/organizacion/creditos-y-limites).

### Bonos de créditos

Los créditos llegan en **bonos**, y cada bono caduca en una fecha.

Cada ciclo de la suscripción genera un bono con los créditos del periodo, que caduca al final del ciclo. Ese bono se ve en **Mi suscripción**, como **Créditos de la suscripción**.

Esta pestaña muestra los **bonos adicionales** que asigna ConsulPoint.

<Screenshot src="/img/configuracion/bonos.png" alt="Bonos de créditos de IA de la organización" caption="Suscripción → Resumen → Bonos de créditos (datos de ejemplo)" />

- Arriba, **Créditos disponibles en bonos** suma lo que queda en todos ellos, y **Bonos disponibles** cuenta los que aún se pueden usar.
- Cada bono muestra su **Saldo disponible**, el **Consumo** y cuándo caduca.
  - Su estado es **Disponible**, **Próximo a caducar** (le quedan 7 días o menos), **Agotado** o **Caducado**.
  - Primero aparecen los que se pueden usar, del que caduca antes al que caduca después.
- Los filtros **Todos**, **Disponibles**, **Caducados** y **Agotados** acotan la lista. Por defecto se ven los disponibles.
- **Ver detalles** abre la **Distribución de créditos** del bono (consumidos, caducados sin consumir y disponibles), su **Vigencia del bono** y su descripción.

Al cambiar de suscripción, el bono del ciclo de la suscripción anterior se desactiva. Los bonos adicionales se conservan.

### Solicitudes

Las solicitudes de suscripción de la organización.

<Screenshot src="/img/configuracion/solicitudes.png" alt="Solicitudes de suscripción con una solicitud en curso" caption="Suscripción → Resumen → Solicitudes (datos de ejemplo)" />

- Si hay una solicitud pendiente, aparece arriba como **Solicitud en curso**, con la suscripción pedida, la fecha y los botones **Cancelar solicitud** y **Ver detalles**.
- Debajo, **Solicitudes de suscripción** lista el historial con la **Suscripción**, el **Estado**, quién la pidió (**Solicitada por**) y la **Fecha de solicitud**.
- Los filtros **Todas**, **Pendientes**, **Aprobadas**, **Rechazadas** y **Canceladas** acotan la lista.
- Pulsar una fila abre el detalle de la solicitud: su estado, las fechas, la nota, el **Motivo del rechazo** si se rechazó y, si se usó un código de descuento, el **Importe solicitado**. Ese importe no acredita que se haya hecho un pago.

Una solicitud pendiente se retira con **Cancelar solicitud**, desde la tarjeta, el menú de la fila o el detalle. Sigue visible en el historial como **Cancelada**.

La plataforma también abre solicitudes por su cuenta:

- De renovación: 7 días antes de que termine el periodo de una suscripción activa, si no hay otra solicitud pendiente.
- De fin de la prueba: al acercarse el final de una prueba, una solicitud de la suscripción que ConsulPoint recomienda.

En **Solicitada por**, estas solicitudes muestran **Automática**, con **Renovación del periodo** o **Fin de la prueba**. Mientras están pendientes, cuentan como la solicitud en curso.

### Códigos de recomendación

Los códigos de descuento que ConsulPoint asigna a la organización para **compartirlos con otras organizaciones**. Quien solicita una suscripción con uno de ellos obtiene el descuento. La propia organización no puede usar sus códigos.

<Screenshot src="/img/configuracion/codigos-de-recomendacion.png" alt="Códigos de recomendación de la organización" caption="Suscripción → Resumen → Códigos de recomendación (datos de ejemplo)" />

La tabla muestra de cada código:

| Columna | Contenido |
|---|---|
| **Código** | Con un botón para copiarlo, si todavía se puede usar |
| **Estado** | **Activo**, **Próximo a caducar**, **Caducado**, **Agotado** o **Desactivado** |
| **Descuento** | Porcentaje o importe |
| **Usos** | Cuántas veces se ha usado y cuántos usos quedan, o **Sin límite** |
| **Válido para** | La suscripción a la que se aplica, o **Todas las suscripciones** |
| **Caducidad** | La fecha, o **Sin caducidad** |

Pulsar un código abre su detalle:

- el código, con **Copiar código**;
- las **Condiciones del código**: el límite de usos y la duración del descuento, en periodos de facturación;
- el **Historial de usos**: qué organizaciones lo usaron en solicitudes aprobadas, y cuándo.

## Suscripciones

<Screenshot src="/img/configuracion/planes.png" alt="Suscripciones disponibles en Configuración de ConsulPoint" caption="Suscripción → Suscripciones (suscripciones y precios de ejemplo)" />

El catálogo ordena las suscripciones por precio, de menor a mayor. Las de precio a consultar van al final.

Cada tarjeta muestra:

- el precio, al mes o al año;
- los **créditos de IA**: con **Recarga mensual**, o **Incluidos en la suscripción**. En las anuales, la cifra es la de cada mes;
- las **Características principales**: usuarios, agentes, conversaciones, almacenamiento y carpetas, con su máximo o **Ilimitado**. Las que la suscripción no incluye no aparecen.

Las etiquetas **Suscripción actual**, **Solicitud pendiente** y **Recomendada** marcan la suscripción de la organización, la que está pedida y la que sugiere ConsulPoint.

### Comparar suscripciones

La comparativa pone hasta **3 suscripciones** lado a lado.

- Si el catálogo tiene 3 o menos, **Comparar suscripciones** las compara todas.
- Si tiene más, se marcan con la casilla **Comparar** de cada tarjeta. Una barra abajo muestra las elegidas, y **Comparar suscripciones** abre la comparativa con 2 o 3.

<Screenshot src="/img/configuracion/comparar-suscripciones.png" alt="Comparativa de tres suscripciones" caption="Suscripciones → Comparativa de suscripciones (datos de ejemplo)" />

La **Comparativa de suscripciones** muestra:

- el precio y los créditos de cada una;
- todos los recursos agrupados por módulo, con su máximo, **Ilimitado** o **No incluido**.

**Mostrar solo diferencias** oculta lo que es igual en todas. En **Suscripciones que se comparan** se cambia cualquiera de ellas. La cabecera con los botones para solicitarlas queda fija al bajar.

### Solicitar una suscripción

1. En la suscripción elegida, pulsar **Solicitar suscripción**, o **Solicitar cambio** si la organización ya tiene una.
2. Opcionalmente, escribir una **Nota para el equipo** (hasta 500 caracteres) y un **Código de descuento**. Con un código válido se ven el **Precio de catálogo**, el descuento y el **Precio final**.
3. Pulsar **Enviar solicitud**.

<Screenshot src="/img/configuracion/solicitar-plan.png" alt="Diálogo para solicitar una suscripción" caption="Solicitar una suscripción" maxWidth={560} />

La solicitud no es un pago. El equipo de ConsulPoint la revisa y se pone en contacto con la organización. Cuando la resuelve, los administradores reciben una notificación:

- **Solicitud de suscripción aprobada**: la suscripción pasa a estar activa y se genera el bono de créditos del nuevo ciclo.
- **Solicitud de suscripción rechazada**.

Solo puede haber una solicitud pendiente a la vez. Mientras hay una, las demás suscripciones no se pueden solicitar, y la pedida muestra **Ver solicitud**. Para pedir otra hay que cancelar antes la que está en revisión.

Si el código de descuento no se acepta, el diálogo muestra **Este código no es válido, ha caducado o ya no tiene usos disponibles.** También puede ser que el código no sirva para esa suscripción o que sea de la propia organización.
