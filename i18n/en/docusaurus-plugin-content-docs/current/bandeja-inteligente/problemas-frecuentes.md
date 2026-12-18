---
id: problemas-frecuentes
title: Smart Inbox common issues
sidebar_label: Common issues
sidebar_position: 6
description: Solutions to the most common issues with the ConsulPoint Smart Inbox.
---

# Common issues

## Access and accounts {#acceso-y-cuentas}

| Symptom | Cause and solution |
|---|---|
| The Smart Inbox icon does not appear | Your role has no permission on it. With the default roles, only administrators |
| **No email accounts connected** | Connect an account in **Settings → Connectors**. See [Connect an account](/bandeja-inteligente/conectar-una-cuenta) |
| An account that is connected does not appear | The account is **Private** and assigned to another user, or it is inactive |
| **Could not load emails** | The connection with the account failed. Click **Retry** and, if it persists, check the account in **Settings → Connectors** |
| **This email account isn't available to you.** | The account was deleted or is private to someone else. Choose another account in the header |
| **Rule unavailable** | The rule chosen in the inbox was deleted. The inbox goes back to **All emails** |
| An IMAP account cannot be connected | **Test connection** must return **Connection verified**. Check the server and port and, for Yahoo or iCloud, use an app password |
| The Smart Inbox does not appear inside a workspace | It is only available in the main organization |

## Rules {#reglas}

| Symptom | Cause and solution |
|---|---|
| An email does not appear when choosing a rule | It does not meet all the conditions, or it is older than **Capture emails since**. Conditions only check the sender and the subject. Test them with **See matching emails** in the rule |
| **No emails match this rule** | The rule captures no email from the account. Check its conditions, or **View all emails** |
| **This rule is inactive, so it shows no emails** | The rule is deactivated. Activate it from **Email rules** |
| The rule captures too many emails | Keywords match even when they are part of another word. Use senders or domains, or more specific words |
| A rule's account cannot be changed | It cannot be changed after the rule is created. Create another rule for the other account |
| An extractor does not appear | Only active micro-agents of type **Mail Reader** are offered. **There are no extractors yet. Create them in Studio.** means there are none |
| An extractor is shown disabled | It does not fit the destination folder: the folder has a schema and the extractor is a **Summary** one, it uses a different schema version, or the folder already holds the other kind of result. Choose another extractor or another folder |
| A folder shows as **Unavailable** | The reason appears below it: **Smart Extract on**, **you can only view it** (shared without edit permission) or it does not fit the extractor. Choose another one |
| **Can't save here:** when choosing the folder | The folder does not fit the extractor. Choose another folder or another extractor |
| The rule shows **No folder** | It analyzes or archives, but has no destination folder, so it saves nothing. Edit it and choose a folder |
| The rule shows **Inactive extractor** | Its extractor was deactivated or deleted in Studio. Edit the rule and choose an active one |
| **The rule was saved, but without the extractor** | The rule was created, but the extractor could not be assigned. Choose it again in **Processing and destination** |
| The save button stays disabled | Something required is missing. **Pending:**, at the bottom, links to each missing field |

## Archived attachments {#adjuntos-archivados}

| Symptom | Cause and solution |
|---|---|
| Attachments from new emails are not archived | They are not archived automatically. Use **Archive attachments** on the rule |
| An attachment is missing | Its type is not in the rule's **File types to archive**, or it is larger than 25 MB |
| **Failed to save the attachments** | Try again with **Archive attachments**. If it persists, check that the folder exists and the subscription's storage space |
| **The attachments could not be archived** | Try again with **Archive attachments** in the rule list |

## AI analysis {#análisis-con-ia}

| Symptom | Cause and solution |
|---|---|
| New emails have no analysis | Analysis is not automatic. Analyze them one by one or with **Analyze pending** |
| **Analyze pending** does not appear in the inbox | It only appears when you choose a rule that analyzes and has a destination folder |
| **Analyze pending** does not process all of them | It analyzes up to 50 per run, from the last 7 days or since **Capture emails since**. Click **Process again** |
| **An analysis is already running for this rule. Wait for it to finish.** | Only one run at a time is allowed per rule |
| It stopped because of a lack of credits | Check usage and available credits with **View usage** |
| **This email can't be analyzed** | The rule has no folder, the folder no longer exists or the rule is disabled. The panel takes you to the rule to fix it |
| **Incomplete result** | Some attachment was left out: by the maximum number of attachments per email, by a lack of credits or because it could not be read. **Analysis attachments** shows the reason for each one |
| An attachment shows as **Skipped** | The rule does not read that file type, it exceeds the maximum size, or it was left out by the maximum of 10 attachments per email |
| An attachment shows as **Unreadable** | It is password-protected, damaged or has no readable content |
| The extractor's response was cut off | The response was too long. Ask it for less data in its instructions; analyzing again without changing it uses credits and usually fails the same way |
| **Analyze again** does not appear | Another rule saved the analysis. Analyze it again from that rule (**See the rule that saved it**) |
| A summary shows as **Not saved yet** | It is from before the folder became required. Save it with **Save to the rule's folder** or **Save to Knowledge Hub…** |
| **Earlier analysis** next to the analysis | It was generated by another rule or an earlier attempt, and is not in this rule's folder. **Save to "folder"** saves it there |
