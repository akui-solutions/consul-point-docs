---
id: problemas-frecuentes
title: Problemas frecuentes del Centro de Conocimiento
sidebar_label: Problemas frecuentes
sidebar_position: 8
description: Soluciones a los problemas más habituales del Centro de Conocimiento de ConsulPoint.
---

# Problemas frecuentes

## El agente no usa un documento

| Causa | Cómo comprobarlo | Solución |
|---|---|---|
| La carpeta no está compartida con el agente | En la carpeta, **Ver detalles** → **Quién tiene acceso** | **Compartir** la carpeta con el agente |
| El archivo aún se está preparando | **Mostrar información** → **Disponibilidad para agentes**: **Preparándose…** | Esperar unos minutos |
| La preparación falló | **Disponibilidad para agentes**: **No se ha podido preparar**, con el motivo. En la lista: **No se ha podido preparar para agentes** | Corregir lo que indica el motivo y **Volver a preparar** |
| El archivo no se preparó | **Disponibilidad para agentes**: **No disponible todavía** | **Preparar para agentes** |
| El agente lee una versión anterior | **Disponibilidad para agentes**: **Disponible · Actualización pendiente** | Seguir el paso que indica. Ver [Actualizar los documentos](/centro-de-conocimiento/actualizar-los-documentos) |
| El formato no lo leen los agentes, como una imagen suelta | El tipo de archivo | Guardarlo como PDF y volver a subirlo |
| Quien conversa no tiene acceso a esa carpeta | Los permisos de la carpeta | El agente solo usa carpetas a las que también tiene acceso la persona que conversa. Ver [Conocimiento de los agentes](/centro-de-conocimiento/conocimiento-de-los-agentes#cómo-responde-el-agente) |

Si el documento está disponible y el agente sigue sin usarlo, el problema suele estar en la pregunta o en el documento: conviene preguntar con los términos que usa el documento y revisar su [versión en texto](/centro-de-conocimiento/subir-documentos#versión-en-texto-de-los-pdf).

## Búsqueda de los agentes

| Síntoma o mensaje | Causa | Solución |
|---|---|---|
| No aparece **Configuración de búsqueda** | La carpeta no está compartida con ningún agente, es una subcarpeta (usa la configuración de la carpeta compartida), es multimedia, o no se puede editar | Abrirla en la carpeta compartida con el agente. Ver [A qué carpetas se aplica](/centro-de-conocimiento/busqueda-de-los-agentes#a-qué-carpetas-se-aplica) |
| Se cambió la configuración y las respuestas no cambian | Los cambios de **Preparación de documentos** no se aplican solos | Actualizar los documentos pendientes. Ver [Actualizar los documentos](/centro-de-conocimiento/actualizar-los-documentos) |
| Marca ámbar **Actualización pendiente** en una carpeta | Cambió su preparación, su plantilla o su conversión de PDF | Pulsar la marca y **Actualizar documentos** |
| Marca roja **Documentos con errores** | Algunos documentos no se pudieron actualizar | Abrir la configuración y **Revisar actualización**. El motivo de cada documento se ve en su ficha |
| Un PDF sigue pendiente después de **Volver a preparar** | Cambió la conversión de PDF y su versión en texto es la anterior | **Rehacer la versión en texto** y después **Volver a preparar**, o actualizar toda la carpeta |
| **Todavía no hay plantillas en este espacio de trabajo.** | No hay plantillas disponibles en el espacio de trabajo | Crear una con **Guardar como plantilla**. Ver [Plantillas de búsqueda](/centro-de-conocimiento/plantillas-de-busqueda#crear-una-plantilla) |
| No aparece **Guardar como plantilla** | La configuración no es **Personalizada** con **Sin plantilla**, no se creó la carpeta o falta el permiso de crear | Elegir **Personalizada** y **Sin plantilla**. Solo quien creó la carpeta puede crear plantillas desde ella |
| No aparece el botón **Plantillas de búsqueda** | Solo está en la página principal de **Mis documentos** | Abrir la lista desde la configuración de una carpeta, con **Gestionar plantillas de búsqueda** |
| **Describir imágenes de PDF** está desactivado | La carpeta no convierte los PDF con **Avanzado** conservando las imágenes | **Cambiar conversión de PDF** |
| **Tu rol no permite calcular el impacto…** | Falta el permiso de crear sobre el **Centro de conocimiento** | Pedir a alguien con ese permiso que actualice los documentos |
| **No hay créditos de IA suficientes para actualizar los documentos.** | La organización no tiene créditos | Ver [Créditos y límites](/organizacion/creditos-y-limites) |
| **Demasiadas solicitudes seguidas** o **El servicio está recibiendo demasiadas solicitudes** | Se calcularon o enviaron actualizaciones muchas veces en poco tiempo | Esperar un minuto. Durante un envío, la plataforma espera sola (**Esperando para continuar…**) |
| **La configuración ha cambiado** | Otra persona cambió la configuración durante la revisión | **Revisar de nuevo** |
| **Esta carpeta tiene demasiadas subcarpetas…** | La carpeta tiene más de 5.000 subcarpetas | Contactar con soporte |
| **El agente elegido está desactivado** u otro aviso en **Agente de búsqueda** | El agente de búsqueda ya no se puede usar | Elegir otro o activarlo en el Estudio. Mientras tanto, se usa el **Agente predeterminado** |
| **No puedes actualizar esta carpeta desde aquí.** | En la lista de carpetas de una plantilla, una carpeta que no se puede editar | Pedir a alguien que pueda editarla que la actualice |
| **Eliminar** desactivado en una plantilla: **No disponible: … carpetas vinculadas.** | La plantilla está en uso | Pasar esas carpetas a otra opción de búsqueda y volver a eliminarla |
| **No se puede limitar la disponibilidad** | La plantilla la usan carpetas de otros espacios de trabajo | Desvincular esas carpetas, o mantenerla en todos los espacios |
| **Ya existe una plantilla con ese nombre en este espacio.** | Nombre repetido | Elegir otro nombre |
| **Solo quien creó la plantilla puede…** | No se es quien creó la plantilla | Pedírselo a esa persona |

## Al subir

| Mensaje | Causa | Solución |
|---|---|---|
| **Supera el tamaño máximo** | El archivo pasa de 150 MB | Dividirlo o comprimirlo |
| **Formato no admitido** | Tipo de archivo no aceptado | Ver [Formatos y límites](/centro-de-conocimiento/subir-documentos#formatos-y-límites) |
| No se pueden añadir más archivos a la subida | Se admiten hasta 6 por subida | Subirlos en varias tandas |
| La subida se rechaza aunque el archivo es válido | Se alcanzó el almacenamiento de la suscripción | Liberar espacio o ampliar la suscripción |

## No aparece una opción

| Síntoma | Causa |
|---|---|
| No se ve la pestaña **Mis documentos** | El rol no tiene permiso de edición sobre Centro de Conocimiento, o se está dentro de un espacio de trabajo |
| No aparece **Compartir** o **Eliminar** | Hace falta ser el propietario o tener **Puede administrar** sobre la carpeta |
| No aparece **Subir archivo** | Hace falta **Puede editar**. En una carpeta **Multimedia** la opción es **Subir audio o vídeo** |
| No se puede mover desde **Compartidos conmigo** | Mover solo está disponible en **Mis documentos** |
| No se pueden **Preparar para agentes** archivos | La carpeta no está compartida con ningún agente, o hace falta haber subido el archivo o tener **Puede editar** |

## Carpetas

| Síntoma | Causa | Solución |
|---|---|---|
| No se puede eliminar una carpeta | No está vacía | Mover o eliminar antes su contenido |
| **Ya existe un elemento con este nombre en esta ubicación** | Nombre repetido en la misma carpeta | Elegir otro nombre |
| No se puede cambiar el tipo de una carpeta | Solo una carpeta **Estándar** puede pasar a **Extracción inteligente**, desde **Editar carpeta** | Para otros cambios, crear una carpeta nueva del tipo deseado y mover el contenido |
| **No se ha podido abrir esta carpeta** | La carpeta se eliminó o ya no se tiene acceso | Volver al inicio del espacio y pedir acceso a quien la compartió |

## Extracción inteligente

| Estado o mensaje | Solución |
|---|---|
| **No se ha podido extraer** | En la vista previa del archivo, **Reintentar**, o **Extraer datos** en la carpeta. Si se repite, revisar la configuración del microagente |
| **Extraídos con avisos** | Revisar **Ver problemas** y ajustar el esquema de datos o las instrucciones del microagente |
| **Duplicado** | El contenido ya se extrajo de otro archivo de la carpeta. No requiere acción |
| Los archivos que había antes de activar la extracción no tienen datos | No se procesan solos: **Extraer datos** en el menú del nombre de la carpeta, con **Solo los pendientes** |
| **Sin documentos pendientes** | Todos tienen datos. Para repetirlos, **Todos los documentos** |
| **Sin documentos compatibles** | Subir los documentos en PDF, PNG, JPG o Markdown |
| **No hay créditos disponibles para extraer los datos.** | Ver [Créditos y límites](/organizacion/creditos-y-limites) |
| **Esta carpeta ya no tiene la extracción inteligente activa o no tiene agente.** | Revisar la configuración en **Editar carpeta** |
| **Has lanzado demasiadas extracciones seguidas.** | Esperar un minuto |
| **No tienes permiso para extraer los datos de esta carpeta.** | Hace falta **Puede editar** o **Puede administrar** sobre la carpeta |
| **Carpeta creada, falta su configuración** | La carpeta se creó, pero no se guardó la configuración de la extracción. Abrir **Editar carpeta**, revisarla y **Guardar cambios** |
