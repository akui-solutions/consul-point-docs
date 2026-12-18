---
id: bandeja-inteligente-overview
title: Bandeja Inteligente
sidebar_label: Resumen
sidebar_position: 1
slug: /modulos/bandeja-inteligente
description: Qué es la Bandeja Inteligente de ConsulPoint, cómo funciona con reglas, extractores con IA y el Centro de Conocimiento, y por dónde empezar.
---

# Bandeja Inteligente

<PageMeta route="/smart-inbox">el que corresponda sobre **Bandeja Inteligente**. Con los roles predeterminados, solo administradores</PageMeta>

La Bandeja Inteligente muestra el correo de las cuentas conectadas (Gmail, Outlook o cualquier cuenta IMAP) dentro de ConsulPoint. Con **reglas de correo**, separa los correos que interesan, los analiza con IA (también sus adjuntos) para obtener los datos importantes o un resumen, y guarda el resultado o los adjuntos en el [Centro de Conocimiento](/modulos/centro-de-conocimiento).

Esta sección no requiere conocimientos de programación.

<Screenshot src="/img/bandeja-inteligente/bandeja-inteligente.png" alt="Pantalla de la Bandeja Inteligente en ConsulPoint" caption="Bandeja Inteligente" />

:::info Correo, no mensajería
La Bandeja Inteligente trabaja con **correo electrónico**. Las conversaciones de WhatsApp o Telegram se gestionan desde [Conversaciones](/modulos/conversaciones). Tampoco envía ni responde correos: eso se sigue haciendo desde el programa de correo habitual.
:::

## Cómo funciona

```mermaid
flowchart LR
    A["<b>Cuenta</b><br/><i>Gmail, Outlook o IMAP</i>"] --> B["<b>Regla</b><br/><i>qué correos interesan</i>"]
    B --> D["<b>Análisis con IA</b><br/><i>un extractor</i>"]
    B --> C["<b>Archivar adjuntos</b><br/><i>sin analizar</i>"]
    C --> K[("<b>CENTRO DE<br/>CONOCIMIENTO</b>")]
    D --> K
```

1. **Se conecta una cuenta de correo** en Configuración. Ver [Conectar una cuenta](/bandeja-inteligente/conectar-una-cuenta).
2. **Se crea una regla** que dice qué correos interesan (todos, o por remitente, dominio o palabras del asunto) y qué hacer con ellos. Ver [Reglas de correo](/bandeja-inteligente/reglas-de-correo).
3. **Un extractor** analiza cada correo, y si la regla lo indica también sus adjuntos, y guarda los datos o un resumen en una carpeta del Centro de Conocimiento. Ver [Análisis con IA](/bandeja-inteligente/analisis-con-ia).
4. **O bien la regla archiva los adjuntos** en una carpeta, sin analizarlos, o solo agrupa los correos en la bandeja.

Una vez en el Centro de Conocimiento, esos documentos se pueden [compartir con agentes](/centro-de-conocimiento/conocimiento-de-los-agentes) para que respondan con ellos.

:::warning Nada se procesa solo
Analizar los correos y archivar los adjuntos se pone en marcha desde la plataforma, correo a correo o por lotes (**Analizar pendientes**, **Archivar adjuntos**). La Bandeja Inteligente no revisa el buzón por su cuenta en segundo plano.
:::

## Dónde está

En la barra superior, el icono de bandeja abre la Bandeja Inteligente. Solo aparece para quien tiene permiso sobre ella.

Las reglas se gestionan en **Configuración → Reglas de correo** (o con el engranaje **Gestionar reglas** de la bandeja), y las cuentas de correo en **Configuración → Conectores**.

La Bandeja Inteligente no está disponible dentro de un [espacio de trabajo](/modulos/espacios-de-trabajo): se usa desde la organización principal.

## Por dónde empezar

| Quiero… | Página |
|---|---|
| Conectar mi cuenta de correo | [Conectar una cuenta](/bandeja-inteligente/conectar-una-cuenta) |
| Buscar y leer correos en la plataforma | [Leer el correo](/bandeja-inteligente/leer-el-correo) |
| Archivar los adjuntos de ciertos remitentes | [Reglas de correo](/bandeja-inteligente/reglas-de-correo) |
| Obtener datos o resúmenes de los correos y sus adjuntos | [Análisis con IA](/bandeja-inteligente/analisis-con-ia) |
| Resolver un problema | [Problemas frecuentes](/bandeja-inteligente/problemas-frecuentes) |
