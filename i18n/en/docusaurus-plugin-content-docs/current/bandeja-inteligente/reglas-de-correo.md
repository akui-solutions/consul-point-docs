---
id: reglas-de-correo
title: Email rules
sidebar_label: Email rules
sidebar_position: 4
description: How to create email rules in the ConsulPoint Smart Inbox to capture emails, analyze them with AI or archive their attachments in the Knowledge Hub.
---

# Email rules

<PageMeta route="/settings/smart-inbox/rules">the relevant one on **Smart Inbox**</PageMeta>

A rule says **which emails** from an account matter and **what to do** with them: analyze them with AI, archive their attachments in the Knowledge Hub, or just show them grouped in the inbox. For example: "emails from `distribucionesnorte.es` with 'invoice' in the subject: extract the data from the invoice and its PDF, and save it to the Received invoices folder".

Rules are managed in **Settings → Email rules**, or from the **Manage rules** gear in the Smart Inbox.

<Screenshot src="/img/en/bandeja-inteligente/reglas-de-correo.png" alt="List of email rules with the conditions, processing, priority and status of each one" caption="Email rules" />

## The rule list {#la-lista-de-reglas}

| Column | What it shows |
|---|---|
| **Rule** | The name and the email account it reads |
| **Conditions** | What is checked (**Subject**, **Sender**, **Domain**) and its values. With no conditions, **All emails** |
| **Processing** | The extractor and its result type, **Archive attachments** or **Only filters the inbox**, and the destination folder. **Processes attachments** means the extractor also reads the attachments |
| **Priority** | From **Lowest** to **Highest** |
| **Status** | **Active** or **Inactive** |

Rules are listed from highest to lowest priority. You can search them by name and filter by **Status** and, with more than one connected account, by **Account**.

Two warnings point out a rule that will not work as expected:

- **No folder**: the rule analyzes or archives, but has no destination folder. It saves nothing until you assign one.
- **Inactive extractor**: the rule's extractor was deactivated or deleted in Studio. You have to edit the rule and choose an active one.

## Create a rule {#crear-una-regla}

1. Click **Create rule**.
2. Fill in the three sections of the form: **General information**, **Email capture** and **Processing and destination**.
3. Click **Create rule** at the bottom of the form.

Next to the form, **Rule summary** shows what you chose in each section. On narrow screens it appears as a sentence at the end of the form. While something required is missing, the footer shows **Pending:** with a link to each missing field, and the save button stays disabled.

<Screenshot src="/img/en/bandeja-inteligente/regla-formulario.png" alt="Email rule form with the general information, the email capture and the rule summary beside it" caption="The form, with the rule summary beside it" />

### General information {#información-general}

| Field | Description |
|---|---|
| **Rule name** | Required, between 3 and 100 characters |
| **Priority** | **Highest**, **High**, **Medium** (default), **Low** or **Lowest** |
| **Description (optional)** | Up to 500 characters |

If an email matches several rules, the one with the highest priority applies. With the same priority, the oldest one.

### Email capture {#captura-de-correos}

| Field | Description |
|---|---|
| **Account** | Required. The email account the rule reads. It cannot be changed after the rule is created: for another account, create another rule |
| **Capture emails since (optional)** | Date from which emails are captured. Empty: no date limit |

In **Capture conditions** you choose between:

- **All emails**: the rule captures every email in the account.
- **Only emails meeting conditions**: at least one of these conditions is needed.

| Condition | Example |
|---|---|
| **Sender emails** | `facturacion@distribucionesnorte.es` |
| **Sender domains** | `distribucionesnorte.es` (includes its subdomains) |
| **Subject keywords** | `invoice`, `order` |

Add each value by pressing Enter or a comma.

- An email is captured if it meets **all** the conditions you filled in, and within each one it is enough for **one** of the values to match.
- Senders and domains count as a single condition: it is enough for one of the two to match.
- Matching is not case-sensitive. Keywords match even when they are part of another word.
- Only the sender and the subject are checked, never the body of the email.

#### See the matching emails {#ver-los-correos-que-coinciden}

**See matching emails** tests the conditions against the account's recent emails, before you save the rule. It shows up to 20 emails, read or unread, with the matches highlighted and a paperclip on the ones with attachments.

- The list updates on its own when you change the conditions.
- It does not save the rule or mark any email as read.
- If the account does not respond, you can keep editing the rule anyway.

<Screenshot src="/img/en/bandeja-inteligente/regla-captura.png" alt="Email capture section with the account, the capture conditions and the list of matching emails" caption="Email capture, with the matching emails" maxWidth={640} />

### Processing and destination {#procesamiento-y-destino}

You choose what to do with each captured email:

| Option | What it does | What it asks for |
|---|---|---|
| **Analyze with AI** | An extractor reads each email and saves the result: structured data or a summary. Uses credits | **Extractor** and **Destination folder** |
| **Archive attachments** | Saves the attachments to the folder, without analyzing them | **File types to archive** and **Destination folder** |
| **Only show in the inbox** | Groups the emails under the rule in the Smart Inbox, without processing them | Nothing else |

<Screenshot src="/img/en/bandeja-inteligente/regla-procesamiento.png" alt="Processing and destination section with Analyze with AI selected, the extractor, the attachment file types and the destination folder" caption="Analyze with AI, also reading PDF and XLSX attachments" maxWidth={640} />

#### Analyze with AI {#analizar-con-ia}

| Field | Description |
|---|---|
| **Extractor** | Required. A micro-agent of type [Mail reader](/control/estudio/microagentes#lector-de-correo), created in Studio. They are grouped by their result, **Structured data** or **Summary** |
| **Also process the attachments** | Includes the attachments in the analysis. When you turn it on, you choose the **File types** that are read |
| **Destination folder** | Required. One file per email is saved, in monthly subfolders (`2026-12`, `2027-01`…) |

The attachments the extractor reads are also saved to the month's subfolder, next to the result. From each email, at most 10 attachments are read, up to 25 MB and 30 pages in total. Anything beyond that limit is left out, and the analysis says so (see [AI analysis](/bandeja-inteligente/analisis-con-ia#los-adjuntos-del-análisis)).

File types are grouped into **Documents** (PDF, DOCX, TXT), **Spreadsheets** (XLSX, CSV) and **Images** (PNG, JPG/JPEG). **Check all** / **Uncheck all** changes them all at once. At least one is needed.

#### Archive attachments {#archivar-adjuntos}

Attachments of the checked types are saved directly to the **Destination folder**, without subfolders. Each attachment can be up to 25 MB.

When you create a rule of this kind, the platform asks **Archive the attachments now?**:

- **Archive now** saves the attachments of the emails that already match the rule. It runs in the background and the platform lets you know when it finishes.
- **Not now** creates the rule without processing anything.

You can repeat this later with **Archive attachments**, in the rule's menu or in its details. Emails whose attachments the rule has already archived are not repeated.

#### The destination folder {#la-carpeta-de-destino}

You choose the folder from **My folders** and **Shared with me**. With an extractor chosen, each folder shows whether it fits it:

| Indication | Meaning |
|---|---|
| **Compatible schema** | The folder has the same [data schema](/control/estudio/esquemas-de-datos) as the extractor |
| **No data schema** | The folder has no schema |
| **The extractor's schema will be replaced by this folder's** / **The extractor will use this folder's schema** | The folder's schema will be used |
| **Unavailable: Fast ETL on** | It is a [Fast ETL](/centro-de-conocimiento/fast-etl) folder |
| **Unavailable: doesn't accept summary results** | The folder has a schema and the extractor writes summaries |
| **Unavailable: uses a different schema version than the extractor** | The folder and the extractor have different versions of the schema |
| **Unavailable: another rule already saves structured data here** / **…summaries here** | A folder holds a single kind of result, and another rule already uses it with the other one |
| **Unavailable: you can only view it** | A folder shared with you without edit permission |

<Screenshot src="/img/en/bandeja-inteligente/regla-carpeta.png" alt="Destination folder selector with available folders and other unavailable ones with their reason" caption="Each folder shows whether it fits the chosen extractor" maxWidth={560} />

Extractors that do not fit the chosen folder are also shown disabled, with the reason. If you change the folder and the extractor no longer fits, the folder field explains it with **Can't save here:** and the reason, and you have to choose another folder or another extractor before saving.

### Save {#guardar}

When you create a rule, **Rule created** appears. If it analyzes with AI, you start the analysis from the Smart Inbox (see [AI analysis](/bandeja-inteligente/analisis-con-ia)).

If the rule is saved but the extractor cannot be assigned, **The rule was saved, but without the extractor** appears and the form opens at **Processing and destination** so you can choose it again.

If you leave with unsaved changes, the platform asks **Leave without saving?**: **Keep editing** takes you back to the form and **Leave without saving** discards the changes.

## A rule's details {#el-detalle-de-una-regla}

Clicking a rule in the list, or **View details** in its menu, opens its details with:

- the status, priority and description;
- **Rule summary**, a sentence with what it does;
- **Email capture**: the account, the **Capture date**, the conditions and the **Content that is read**;
- **Processing and destination**: the extractor or the action, and the **Destination folder**, with **Monthly subfolder** (analysis) or **Straight into the folder** (archiving);
- **Manual processing**, in rules that analyze: **Analyze pending** (see [Analyze many emails at once](/bandeja-inteligente/analisis-con-ia#analizar-muchos-correos-a-la-vez));
- **Archive attachments**, in rules that archive: **Archive now**.

<Screenshot src="/img/en/bandeja-inteligente/regla-detalle.png" alt="Details of an email rule with the summary, the email capture, the processing and destination and the manual processing" caption="A rule's details" />

## Manage rules {#gestionar-las-reglas}

Each rule's menu lets you:

| Action | What it does |
|---|---|
| **View details** | Opens the rule's details |
| **Edit** | Changes the rule, except the account |
| **Archive attachments** | Only in rules that archive. Saves the attachments of the emails that already match the rule. The rule must be active |
| **Deactivate** / **Activate** | A deactivated rule stops capturing and processing emails until it is activated again. It asks for confirmation |
| **Delete** | Deletes the rule. This cannot be undone |

Creating, editing, activating or deactivating, archiving and deleting rules depends on your role's permissions on the Smart Inbox. If you can only view it, you can see the rules and their details.

## Best practices {#buenas-prácticas}

:::tip Rules that work
- One rule per type of email: invoices, orders, incidents. Each one with its own folder.
- Specific conditions (sender or domain) rather than loose keywords, which capture more than they should.
- Check **See matching emails** before saving.
- A date in **Capture emails since** so you don't process years of old email.
- Read only the attachment types that provide data: each attachment read increases credit usage.
:::
