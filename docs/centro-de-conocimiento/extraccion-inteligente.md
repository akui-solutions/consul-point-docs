---
id: extraccion-inteligente
title: Extracción inteligente
sidebar_label: Extracción inteligente
sidebar_position: 6
description: Carpetas del Centro de Conocimiento de ConsulPoint que extraen datos estructurados de cada documento, como facturas, albaranes o formularios.
---

# Extracción inteligente

Una carpeta de tipo **Extracción inteligente** saca datos de cada documento que se sube a ella y los guarda de forma estructurada: por ejemplo, el proveedor, la fecha y el importe de cada factura. La extracción la hace un agente, siguiendo un esquema que define qué datos interesan.

**Casos de uso:** facturas, albaranes, pedidos, formularios y cualquier documentación recurrente de estructura estable.

```mermaid
flowchart LR
    A["<b>Documento</b><br/><i>se sube a la carpeta</i>"] --> B["<b>Agente</b><br/><i>lee el documento</i>"]
    B --> C["<b>Datos</b><br/><i>según el esquema</i>"]
    C --> D["<b>Aplicación</b><br/><i>opcional, los muestra</i>"]
```

## Antes de empezar

Hace falta, como mínimo, un **microagente de tipo OCR** creado en el Estudio: es el agente que lee los documentos. Ver [Microagentes](/control/estudio/microagentes).

Opcionalmente:

- Un **esquema de datos**, para fijar qué datos se extraen y comprobar que se cumplen. Ver [Esquemas de datos](/control/estudio/esquemas-de-datos).
- Una **aplicación integrada** de tipo visualizador, para ver los datos con un diseño propio. Ver [Aplicaciones integradas](/aplicaciones-integradas).

## Configurar la carpeta

1. Crear una carpeta y elegir el tipo **Extracción inteligente** (ver [Crear una carpeta](/centro-de-conocimiento/carpetas-y-archivos#crear-una-carpeta)).
2. En **Configuración de la extracción**, completar:

   | Campo | Descripción |
   |---|---|
   | **Agente de extracción** | Obligatorio. El microagente OCR que extrae los datos |
   | **Esquema de datos (opcional)** | Define qué datos se guardan de cada documento |
   | **Aplicación (opcional)** | Muestra una vista previa de los datos extraídos. Aparece después de elegir el agente |

3. Pulsar **Crear carpeta**.

Si las listas de agentes o de aplicaciones no cargan, el campo lo indica con **Reintentar**.

Estas carpetas admiten PDF, imágenes PNG y JPG, y Markdown. Cada archivo que se sube se procesa y consume créditos.

### Subcarpetas

Una carpeta nueva dentro de una carpeta de extracción propone el mismo tipo y copia su configuración: **Copiada de "…": los cambios en una carpeta no afectan a la otra.** Si se elige **Estándar**, la plataforma avisa de que no se extraerán datos de sus archivos. Si el agente de la carpeta superior ya no está disponible, hay que elegir otro.

### Activar la extracción en una carpeta existente

Una carpeta **Estándar** se puede convertir en una de extracción desde **Editar carpeta**, con el interruptor **Extracción inteligente**. Al guardar, **¿Activar la extracción inteligente?** pide confirmar porque:

- No se podrá desactivar después.
- Solo se podrán subir archivos PDF, PNG, JPG y Markdown.
- Cada archivo que se suba se procesará y consumirá créditos.
- Los archivos que ya hay en la carpeta no se procesan solos: se extraen con [Extraer datos](#extraer-los-datos-de-toda-la-carpeta), en el menú del nombre de la carpeta.
- Las reglas de la [Bandeja Inteligente](/bandeja-inteligente/reglas-de-correo) que guarden resultados en esa carpeta dejarán de poder hacerlo.

Las carpetas **Multimedia** y las de **Extracción inteligente** no cambian de tipo.

### Cambiar la configuración

**Editar carpeta** permite cambiar el agente, el esquema o la aplicación. Al sustituir el agente o el esquema, **¿Cambiar la configuración de la extracción?** recuerda que los documentos ya extraídos conservan sus datos: los nuevos usarán la configuración nueva y, para actualizar los anteriores, hay que usar **Extraer datos** con **Todos los documentos**.

## Estados de la extracción

En la vista de lista, la columna **Extracción inteligente** muestra el estado de cada documento:

| Estado | Significado |
|---|---|
| **En cola** | En espera de extraer los datos |
| **Extrayendo datos** | En curso |
| **Datos extraídos** | Terminada |
| **Extraídos con avisos** | Terminada, pero los datos no cumplen el esquema de datos |
| **No se ha podido extraer** | Falló. Se puede reintentar desde la vista previa del archivo, o con **Extraer datos** en la carpeta |
| **Duplicado** | El archivo repite el contenido de otro de la carpeta ya extraído, así que no se volvió a extraer |

Cuando una extracción falla, al pasar el ratón por **No se ha podido extraer**, y en la fila **Motivo** de la vista previa, se ve la causa:

| Causa | Qué hacer |
|---|---|
| El agente de extracción no tiene instrucciones | Añadírselas en su configuración y reintentar |
| El agente de extracción no está bien configurado | Revisar su tipo y su modelo, y reintentar |
| La suscripción no incluye el modelo de IA del agente | Elegir otro modelo o mejorar la suscripción |
| El archivo es demasiado largo | Probar con uno más corto |
| No se pudo identificar la causa | Reintentar y, si sigue fallando, contactar con soporte |

Quien no tiene permiso para extraer ve la causa con la indicación de pedir ayuda a un administrador.

## Extraer los datos de toda la carpeta

**Extraer datos**, en el menú del nombre de la carpeta abierta, procesa de una vez sus documentos con el agente de la carpeta. Sirve para los archivos que había antes de activar la extracción, para reintentar los que fallaron o para volver a extraerlo todo tras cambiar la configuración.

En **Extraer datos de los documentos** se elige qué procesar:

<Screenshot src="/img/centro-de-conocimiento/extraer-datos.png" alt="Ventana Extraer datos de los documentos de una carpeta de extracción inteligente" caption="Extraer datos de los documentos" maxWidth={560} />

| Opción | Qué incluye |
|---|---|
| **Solo los pendientes** | Los documentos sin datos extraídos o cuya extracción falló. Es la opción por defecto |
| **Todos los documentos** | También los que ya tienen datos. Los datos anteriores se sustituyen por los nuevos |

No se incluyen las subcarpetas, ni los documentos que ya están en cola o extrayéndose. La extracción consume créditos.

Si todo va bien, la plataforma confirma **Extracción solicitada** con el número de documentos en cola, y su estado se actualiza en la carpeta. Si se omite algo, la ventana muestra el resultado:

| Resultado | Qué significa |
|---|---|
| **Extracción solicitada parcialmente** | Se enviaron algunos documentos y otros se omitieron. Se detalla cuántos se enviaron, cuántos ya tenían datos, cuántos estaban en curso y cuáles tienen un formato no compatible |
| **Sin documentos pendientes** | Todos los documentos compatibles ya tienen datos extraídos (o se están extrayendo). Para repetirlos, elegir **Todos los documentos** |
| **Extracción ya en curso** | Los documentos ya están en cola o extrayéndose |
| **Sin documentos compatibles** | Ningún documento tiene un formato que se pueda extraer. Hay que subirlo en un formato compatible |
| **Carpeta sin documentos** | La carpeta está vacía |

Si no se envió nada, no se consumen créditos. **Extraer datos** aparece con permiso de edición sobre el Centro de Conocimiento, en carpetas de extracción con agente, para quien es propietario de la carpeta o tiene en ella **Puede editar** o **Puede administrar**.

## Ver y gestionar los datos

Al abrir un archivo, la sección **Extracción inteligente** muestra el estado, el **Motivo** si falló, el resultado (**Ver los datos**), la fecha de la **Primera extracción** y, si cambió después, la de la **Última modificación** (también cambia al editar la nota o mover el archivo). La vista previa tiene, además, la pestaña **Datos extraídos** y, si la carpeta tiene aplicación, **Vista de la app**.

Si el archivo todavía no se ha extraído, la sección lo dice (**Este archivo aún no tiene datos extraídos.**) y, a quien no puede extraerlo, indica que puede hacerlo quien lo subió. Si los datos no cargan, ofrece **Reintentar**.

| Acción | Qué hace |
|---|---|
| **Extraer datos** / **Reintentar** | Lanza la extracción si no se hizo o falló |
| **Volver a extraer** | Extrae de nuevo y sustituye los datos actuales, después de confirmar. Consume créditos. La nota se conserva |
| **Notas** | Una nota libre sobre la extracción, de hasta 500 caracteres |
| **Eliminar extracción** | Borra los datos extraídos. El archivo no se ve afectado |

Estas acciones, y la nota, solo aparecen a quien es propietario del archivo o tiene **Puede administrar** sobre la carpeta (el propietario de la carpeta lo tiene sobre lo que otros suben a ella).

Si los datos no cumplen el esquema, la sección lo indica (**Los datos no cumplen el esquema**) y lista los problemas con **Ver problemas**. Conviene revisarlos antes de usar esos datos en otra aplicación.

## Buenas prácticas

:::tip Extracciones fiables
- Una carpeta por tipo de documento: facturas en una, albaranes en otra. Cada una con su agente y su esquema.
- Definir un esquema de datos. Sin él, la plataforma no puede avisar cuando falta un dato o tiene un formato incorrecto.
- Probar con pocos documentos reales antes de subir un lote grande, y ajustar las instrucciones del microagente si hace falta.
:::
