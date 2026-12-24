---
id: multimedia
title: Multimedia
sidebar_label: Multimedia
sidebar_position: 7
description: Carpetas multimedia del Centro de Conocimiento de ConsulPoint, para reunir vídeos y audios de YouTube y obtener su transcripción.
---

# Multimedia

Una carpeta de tipo **Multimedia** reúne vídeos y audios de YouTube. La plataforma obtiene la transcripción de cada uno y la divide en segmentos, que se pueden consultar y copiar.

Estas carpetas no admiten archivos: cada recurso es un enlace.

## Agregar un recurso

1. Crear una carpeta de tipo **Multimedia** (ver [Crear una carpeta](/centro-de-conocimiento/carpetas-y-archivos#crear-una-carpeta)).
2. Dentro de ella, pulsar **Subir audio o vídeo** (si también se pueden crear subcarpetas, está dentro del menú **Nuevo**).
3. Completar la ventana **Añadir recurso multimedia**:

   | Campo | Descripción |
   |---|---|
   | **Nombre** | Obligatorio, entre 2 y 100 caracteres |
   | **URL** | Obligatorio. Solo enlaces de YouTube (`youtube.com` o `youtu.be`). El vídeo debe ser público |
   | **Título original** | Se completa automáticamente desde YouTube |
   | **Tipo** | **Vídeo** o **Audio** |
   | **Fuente** | **YouTube** |
   | **Descripción** | Opcional |

4. Pulsar **Guardar**.

Al guardar, la plataforma empieza a obtener la transcripción del recurso. Puede tardar unos minutos.

## Transcripción y segmentos

Al abrir un recurso se ve el reproductor y, debajo, **Última extracción**, con el número de extracciones hechas (**Extracciones: N**) y dos pestañas:

- **Transcripción**: el texto completo, con **Copiar transcripción**.
- **Segmentos**: la transcripción dividida en fragmentos.

**Extraer datos** obtiene la transcripción si aún no existe, y **Volver a extraer** crea una extracción nueva, después de confirmar. Las dos consumen créditos. Al lanzarlas, la plataforma avisa con **Solicitud enviada**: el resultado puede tardar unos minutos en aparecer y, mientras tanto, el botón muestra **Extrayendo datos…**. Con la ventana abierta, el estado cambia solo:

| Mensaje | Qué significa |
|---|---|
| **En cola…** | La extracción espera su turno |
| **Ya hay una extracción en curso** | Otra persona, o la propia plataforma al añadir el recurso, ya la lanzó. El resultado aparecerá en la ventana |
| **No se han podido extraer los datos. Vuelve a intentarlo.** | Falló y no hay datos anteriores |
| **La nueva extracción ha fallado. Se muestra la anterior.** | Falló, pero se conservan los datos de la última que terminó |

Si la extracción no carga, la ventana ofrece **Reintentar**; si el recurso no tiene extracción disponible, lo indica. **Abrir original** abre el vídeo en YouTube.

## Editar y eliminar un recurso

El menú de cada recurso tiene **Editar** y **Eliminar**:

| Acción | Quién puede |
|---|---|
| **Editar** | Quien añadió el recurso, el propietario de la carpeta, o quien tiene **Puede editar** o **Puede administrar** sobre ella |
| **Eliminar** | Quien añadió el recurso, el propietario de la carpeta, o quien tiene **Puede administrar** sobre ella |
| **Extraer datos** y **Volver a extraer** (dentro del recurso) | Los mismos que pueden eliminarlo |

Además, hace falta el permiso de edición o de eliminación sobre el Centro de Conocimiento en el rol. Con **Puede ver**, el recurso se puede abrir y consultar, pero no aparece el menú. Esto vale también para las carpetas multimedia que llegan por **Compartidos conmigo**.
