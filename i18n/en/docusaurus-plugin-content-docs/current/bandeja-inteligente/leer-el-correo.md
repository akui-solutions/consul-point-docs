---
id: leer-el-correo
title: Read email
sidebar_label: Read email
sidebar_position: 3
description: How to search, filter and read emails in the ConsulPoint Smart Inbox, see a rule's emails and what each mark means.
---

# Read email

<PageMeta route="/smart-inbox" />

The Smart Inbox shows the email of the chosen account as it is in the provider (Gmail, Outlook or IMAP), with added information: which rule captured each email and whether its analysis or its attachments have already been saved.

The platform does not keep a copy of the emails: it reads them from the account each time.

:::warning Opening an email marks it as read
When you open an email in the Smart Inbox, it is also marked as read in the email account (Gmail, Outlook…). Analyzing it with AI, on the other hand, does not mark it as read.
:::

<Screenshot src="/img/en/bandeja-inteligente/bandeja-inteligente.png" alt="Smart Inbox with the email list on the left, its marks next to the time, and an open email on the right" caption="The Smart Inbox with an open email" />

## The screen {#la-pantalla}

| Element | What it does |
|---|---|
| **Email account** | In the header. Changes the account shown. Only active accounts appear |
| **Refresh** | Checks the account again |
| **List view** / **Split view** | Just the list, or the list and the email side by side (default) |
| **AI analysis** | Opens the panel with the analysis of the selected email. See [AI analysis](/bandeja-inteligente/analisis-con-ia) |
| **Search inbox...** | Searches the account's emails, with suggestions as you type |
| **Emails shown** | Above the list. **All emails** or only those of a rule |
| **Manage rules** gear | Next to the selector. Opens [Email rules](/bandeja-inteligente/reglas-de-correo) |

The list shows 25 emails per page (you can change it to 10, 50 or 100). Pagination only appears when there is more than one page.

## See a rule's emails {#ver-los-correos-de-una-regla}

The Smart Inbox opens with **All emails**. The selector above the list lets you choose a rule to see only the emails it captures:

- Active rules are listed first. Inactive ones carry the **Inactive** mark.
- With 8 or more rules, you can search for one with **Search rule…**.
- The chosen rule is remembered for each account.
- With a rule chosen, the search box searches within it (**Search in "rule name"**).

If the chosen rule is deleted, the inbox goes back to **All emails** and warns you with **Rule unavailable**.

With a rule that analyzes with AI and has a folder, **Analyze pending** appears next to the selector. See [Analyze many emails at once](/bandeja-inteligente/analisis-con-ia#analizar-muchos-correos-a-la-vez).

## Filters {#filtros}

Quick-access chips below the search box:

| Filter | Gmail | Outlook | IMAP |
|---|---|---|---|
| **Unread** | Yes | Yes | Yes |
| **With attachments** | Yes | Yes | No |
| **Starred** (in Outlook, **Flagged**) | Yes | Yes | No |
| **Last 7 days** | Yes | No | No |

**Search options**, in the search box, lets you filter by **From**, **To** and **Subject**, as well as attachments, starred and unread. In Gmail, also by **Label** and **Date range**. It is not available for IMAP accounts.

**Clear filters** removes all filters at once and keeps the chosen rule.

## Marks on each email {#marcas-de-cada-correo}

Next to each email's time there are marks showing what has been done with it. Hover over them to see the details:

| Mark | Meaning |
|---|---|
| Bookmark / star | The email is **Important** or **Starred** in the account |
| **Analyzing…** | The AI analysis is in progress |
| Green check | **Analyzed and saved**, with the folder and the rule. In gray, it was saved by a rule other than the chosen one |
| Red warning | **Analysis failed**, with the reason |
| Folder | **Attachments saved in** the rule's folder, or **Failed to save the attachments** |
| Funnel | The rule that captured the email. Only with **All emails** |

The sparkles button on each row analyzes the email with AI and saves the result to the rule's folder. It appears when you hover over an email captured by a rule that analyzes and that does not have an analysis yet.

An email that no rule analyzes has no mark in the list. When you open it, its details say **No rule analyzes this email**.

## When the list is empty {#cuando-la-lista-está-vacía}

| Message | Cause | What to do |
|---|---|---|
| **No email accounts connected** | There is no active account | **Go to Settings** and [connect an account](/bandeja-inteligente/conectar-una-cuenta) |
| **This email account isn't available to you.** | The account was deleted or is private to someone else | Choose another account |
| **Could not load emails** | The connection with the account failed | **Retry** and, if it persists, check the account in Connectors |
| **This rule is inactive, so it shows no emails** | The chosen rule is deactivated | **View all emails**, or activate the rule |
| **No results match your filters** | No email meets the filters | **Clear filters** |
| **No emails match this rule** | The chosen rule captures no email | **View all emails**, or check its conditions |
| **No emails found** | The mailbox is empty | — |

## View an email {#ver-un-correo}

When you open an email, you see the subject, sender, recipients and content, with these tags:

- **Email rule**: the rule that captured it (only with **All emails**).
- The analysis status: **Analyzed and saved**, **Analyzed by "rule"** if another rule saved it, **Earlier analysis**, **Analysis failed**, **Not analyzed** or **Analyze**. **Analyze** starts the analysis and opens the panel.
- The status of the archived attachments and the provider's labels.

The **Previous email** and **Next email** arrows move through the emails on the page.

- Links in the email ask for confirmation before opening (**Open external link**).
- **Attachments** are listed with their name and size. To save them to the Knowledge Hub you need a [rule](/bandeja-inteligente/reglas-de-correo) that archives them or reads them when analyzing.

The Smart Inbox does not reply to, forward, move or delete emails.
