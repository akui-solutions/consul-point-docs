---
id: bandeja-inteligente-overview
title: Smart Inbox
sidebar_label: Overview
sidebar_position: 1
slug: /modulos/bandeja-inteligente
description: What the ConsulPoint Smart Inbox is, how it works with rules, AI extractors and the Knowledge Hub, and where to start.
---

# Smart Inbox

<PageMeta route="/smart-inbox">the relevant one on **Smart Inbox**. With the default roles, only administrators</PageMeta>

The Smart Inbox shows the email from connected accounts (Gmail, Outlook or any IMAP account) inside ConsulPoint. With **email rules**, it picks out the emails that matter, analyzes them with AI (their attachments too) to get the key data or a summary, and saves the result or the attachments to the [Knowledge Hub](/modulos/centro-de-conocimiento).

This section does not require any programming knowledge.

<Screenshot src="/img/en/bandeja-inteligente/bandeja-inteligente.png" alt="Smart Inbox screen in ConsulPoint" caption="Smart Inbox" />

:::info Email, not messaging
The Smart Inbox works with **email**. WhatsApp and Telegram conversations are handled from [Conversations](/modulos/conversaciones). It also does not send or reply to emails: you keep doing that from your usual email program.
:::

## How it works {#cómo-funciona}

```mermaid
flowchart LR
    A["<b>Account</b><br/><i>Gmail, Outlook or IMAP</i>"] --> B["<b>Rule</b><br/><i>which emails matter</i>"]
    B --> D["<b>AI analysis</b><br/><i>an extractor</i>"]
    B --> C["<b>Archive attachments</b><br/><i>without analyzing</i>"]
    C --> K[("<b>KNOWLEDGE<br/>HUB</b>")]
    D --> K
```

1. **You connect an email account** in Settings. See [Connect an account](/bandeja-inteligente/conectar-una-cuenta).
2. **You create a rule** that says which emails matter (all of them, or by sender, domain or subject words) and what to do with them. See [Email rules](/bandeja-inteligente/reglas-de-correo).
3. **An extractor** analyzes each email, and its attachments too if the rule says so, and saves the data or a summary to a Knowledge Hub folder. See [AI analysis](/bandeja-inteligente/analisis-con-ia).
4. **Or the rule archives the attachments** to a folder, without analyzing them, or just groups the emails in the inbox.

Once in the Knowledge Hub, those documents can be [shared with agents](/centro-de-conocimiento/conocimiento-de-los-agentes) so they can answer with them.

:::warning Nothing is processed on its own
Analyzing emails and archiving attachments is started from the platform, one email at a time or in batches (**Analyze pending**, **Archive attachments**). The Smart Inbox does not check the mailbox on its own in the background.
:::

## Where to find it {#dónde-está}

In the top bar, the inbox icon opens the Smart Inbox. It only appears for people with permission on it.

Rules are managed in **Settings → Email rules** (or with the inbox's **Manage rules** gear), and email accounts in **Settings → Connectors**.

The Smart Inbox is not available inside a [workspace](/modulos/espacios-de-trabajo): you use it from the main organization.

## Where to start {#por-dónde-empezar}

| I want to… | Page |
|---|---|
| Connect my email account | [Connect an account](/bandeja-inteligente/conectar-una-cuenta) |
| Search and read emails in the platform | [Read email](/bandeja-inteligente/leer-el-correo) |
| Archive the attachments of certain senders | [Email rules](/bandeja-inteligente/reglas-de-correo) |
| Get data or summaries from emails and their attachments | [AI analysis](/bandeja-inteligente/analisis-con-ia) |
| Solve a problem | [Common issues](/bandeja-inteligente/problemas-frecuentes) |
