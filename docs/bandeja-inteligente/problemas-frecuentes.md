---
id: problemas-frecuentes
title: Problemas frecuentes de la Bandeja Inteligente
sidebar_label: Problemas frecuentes
sidebar_position: 6
description: Soluciones a los problemas más habituales de la Bandeja Inteligente de ConsulPoint.
---

# Problemas frecuentes

## Acceso y cuentas

| Síntoma | Causa y solución |
|---|---|
| No aparece el icono de la Bandeja Inteligente | El rol no tiene permiso sobre ella. Con los roles predeterminados, solo los administradores |
| **No hay cuentas de correo conectadas** | Conectar una cuenta en **Configuración → Conectores**. Ver [Conectar una cuenta](/bandeja-inteligente/conectar-una-cuenta) |
| No aparece una cuenta que sí está conectada | La cuenta es **Privada** y está asignada a otro usuario, o está inactiva |
| **No se han podido cargar los correos** | Falló la conexión con la cuenta. Pulsar **Reintentar** y, si persiste, revisar la cuenta en **Configuración → Conectores** |
| **Esta cuenta de correo no está disponible para ti.** | La cuenta se eliminó o es privada de otra persona. Elegir otra cuenta en la cabecera |
| **Regla no disponible** | La regla elegida en la bandeja se eliminó. La bandeja vuelve a **Todos los correos** |
| No se puede conectar una cuenta IMAP | **Probar conexión** debe dar **Conexión verificada**. Revisar el servidor, el puerto y, en Yahoo o iCloud, usar una contraseña de aplicación |
| La Bandeja Inteligente no aparece dentro de un espacio de trabajo | Solo está disponible en la organización principal |

## Reglas

| Síntoma | Causa y solución |
|---|---|
| Un correo no aparece al elegir una regla | No cumple todas las condiciones, o es anterior a **Capturar correos desde**. Las condiciones solo miran el remitente y el asunto. Probarlas con **Ver correos que coinciden** en la regla |
| **Ningún correo cumple esta regla** | La regla no captura ningún correo de la cuenta. Revisar sus condiciones, o **Ver todos los correos** |
| **Esta regla está inactiva y no muestra correos** | La regla está desactivada. Activarla desde **Reglas de correo** |
| La regla captura demasiados correos | Las palabras clave coinciden aunque formen parte de otra palabra. Usar remitentes o dominios, o palabras más específicas |
| No se puede cambiar la cuenta de una regla | No se puede después de crearla. Crear otra regla para la otra cuenta |
| No aparece un extractor | Solo se ofrecen los microagentes de tipo **Lector de correo** activos. **Aún no hay extractores. Créalos en Estudio.** indica que no hay ninguno |
| Un extractor aparece deshabilitado | No encaja con la carpeta de destino: la carpeta tiene un esquema y el extractor es de **Resumen**, usa otra versión del esquema, o la carpeta ya guarda el otro tipo de resultado. Elegir otro extractor u otra carpeta |
| Una carpeta aparece como **No disponible** | El motivo aparece debajo: **extracción inteligente activa**, **solo puedes verla** (compartida sin permiso de edición) o no encaja con el extractor. Elegir otra |
| **No se puede guardar aquí:** al elegir la carpeta | La carpeta no encaja con el extractor. Elegir otra carpeta u otro extractor |
| La regla aparece con **Sin carpeta** | Analiza o archiva, pero no tiene carpeta de destino, así que no guarda nada. Editarla y elegir una carpeta |
| La regla aparece con **Extractor inactivo** | Su extractor se desactivó o se eliminó en el Estudio. Editar la regla y elegir uno activo |
| **La regla se ha guardado, pero sin el extractor** | La regla se creó, pero el extractor no se pudo asignar. Volver a elegirlo en **Procesamiento y destino** |
| El botón de guardar sigue desactivado | Falta algo obligatorio. **Pendiente:**, al pie, enlaza a cada campo que falta |

## Adjuntos archivados

| Síntoma | Causa y solución |
|---|---|
| Los adjuntos de los correos nuevos no se archivan | No se archivan solos. Usar **Archivar adjuntos** en la regla |
| Falta un adjunto | Su tipo no está en **Tipos de archivo a archivar** de la regla, o pasa de 25 MB |
| **Error al guardar los adjuntos** | Repetir con **Archivar adjuntos**. Si persiste, revisar que la carpeta exista y el espacio de almacenamiento de la suscripción |
| **No se han podido archivar los adjuntos** | Volver a intentarlo con **Archivar adjuntos** en la lista de reglas |

## Análisis con IA

| Síntoma | Causa y solución |
|---|---|
| Los correos nuevos no tienen análisis | El análisis no es automático. Analizarlos uno a uno o con **Analizar pendientes** |
| No aparece **Analizar pendientes** en la bandeja | Solo aparece al elegir una regla que analiza y tiene carpeta de destino |
| **Analizar pendientes** no procesa todos | Analiza hasta 50 por ejecución, de los últimos 7 días o desde **Capturar correos desde**. Pulsar **Procesar de nuevo** |
| **Ya hay un análisis en curso para esta regla. Espera a que termine.** | Solo puede haber una ejecución a la vez por regla |
| Se detuvo por falta de créditos | Revisar el consumo y los créditos disponibles con **Ver consumo** |
| **No se puede analizar este correo** | La regla no tiene carpeta, la carpeta ya no existe o la regla está desactivada. El panel lleva a la regla para corregirlo |
| **Resultado incompleto** | Algún adjunto se quedó fuera: por el máximo de adjuntos por correo, por falta de créditos o porque no se pudo leer. **Adjuntos del análisis** indica el motivo de cada uno |
| Un adjunto aparece como **Omitido** | La regla no lee ese tipo de archivo, supera el tamaño máximo o se quedó fuera por el máximo de 10 adjuntos por correo |
| Un adjunto aparece como **No legible** | Está protegido con contraseña, dañado o sin contenido legible |
| La respuesta del extractor quedó incompleta | La respuesta era demasiado larga. Pedirle menos datos en sus instrucciones; volver a analizar sin cambiarlo consume créditos y suele fallar igual |
| No aparece **Volver a analizar** | El análisis lo guardó otra regla. Volver a analizarlo desde esa regla (**Ver la regla que lo guardó**) |
| Un resumen aparece como **Pendiente de guardar** | Es anterior a que la carpeta fuera obligatoria. Guardarlo con **Guardar en la carpeta de la regla** o **Guardar en el Centro de conocimiento…** |
| **Análisis previo** junto al análisis | Lo generó otra regla o un intento anterior, y no está en la carpeta de esta regla. **Guardar en "carpeta"** lo guarda en ella |
