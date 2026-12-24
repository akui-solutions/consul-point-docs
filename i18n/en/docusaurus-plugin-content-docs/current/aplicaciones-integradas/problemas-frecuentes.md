---
id: problemas-frecuentes
title: Common issues with Integrated apps
sidebar_label: Common issues
sidebar_position: 8
description: Symptoms, causes and solutions for the most common issues when developing, publishing or using ConsulPoint integrated apps.
---

# Common issues

Common issues, ordered by when they appear. Each row gives the symptom, the most likely cause and the solution.

## When opening the app {#al-abrir-la-aplicación}

| Symptom | Cause | Solution |
|---|---|---|
| The frame stays blank | The package has no `index.html` at the root, or a style or code file cannot be found | Check the ZIP contents and that the references in `index.html` start with `/`, not `./`. See [Publish](/aplicaciones-integradas/publicar) |
| A call responds "Failed to fetch" and the console shows a content security warning | The app calls an undeclared external service directly | Call it through an [external connection](/aplicaciones-integradas/desarrollar/conexiones-externas). See [Content security](/aplicaciones-integradas/como-funcionan#seguridad-del-contenido) |
| When reading a file, the browser responds "Failed to fetch" without a security warning | File storage does not accept requests from the apps' domain | Contact ConsulPoint support |
| Styles, scripts or images loaded from another domain are missing | Content security doesn't allow loading them | Include them in the package |
| An app-not-available message appears | It is a draft, deactivated or has no published version | Activate it and check the **Versions** tab |
| "This application is no longer available" | The publisher removed it from the catalog | Uninstall it from **Installed** |
| "Another application is open" | There's another app on the same screen | Close it. The second one opens on its own |
| "You can't open the settings" | The app tried to open its settings and your role has no access to **Apps** | Ask an administrator |
| It opens with **Open app** but does not appear in Home or in Conversations | Its type does not match that place | See [Where they appear](/aplicaciones-integradas/donde-aparecen) |
| The **App view** tab does not appear on a file | The file has no extraction yet, or the folder has no app assigned | Check the folder's **Fast ETL** |
| Opened directly in the browser, it loads no data | Outside ConsulPoint it gets no session | Always open it from the platform |

## While it is in use {#mientras-se-usa}

| Symptom | Cause | Solution |
|---|---|---|
| After half an hour, actions stop working | The app does not renew its session | Implement the renewal. See [Calling the API](/aplicaciones-integradas/desarrollar/api-y-sesion) |
| A feature responds "no permission" | The app has not been granted that resource, or the person has no access through their role | Check the **Permissions** tab and the user's role |
| A user does not see records that another user sees | The data model limits who sees each record and the user has no access assigned | Assign it in the **Data access** tab. See [Models and data access](/aplicaciones-integradas/modelos-y-acceso-a-los-datos) |
| The app can't use an external service | The connection is **Not set up**, the service rejected the access details (**Check the credentials**) or its address hasn't been confirmed yet (**Confirm the address**) | Set it up in the **Connections** tab. See [Connections](/aplicaciones-integradas/administrar#conexiones) |
| The app can't send WhatsApp messages | It doesn't have the **WhatsApp messages** permission with **Send**, there are several connections and none chosen, or the chosen one is no longer available | Check the **Permissions** tab. See [WhatsApp connection](/aplicaciones-integradas/administrar#conexión-de-whatsapp) |
| Someone opening a link sees "This link isn't available" | The link or its view is off, for example after an update, or the link was deleted | Turn them on in the **Public views** tab. See [Public views](/aplicaciones-integradas/vistas-publicas) |
| A call to an external service ends up `FAILED` | The service responded with an error or didn't respond | Check `failureCode`. See [External connections](/aplicaciones-integradas/desarrollar/conexiones-externas#respuestas-y-fallos) |
| A link opens nothing | The app tries to open a tab on its own | Use `OPEN_URL`. See [Communicating with the platform](/aplicaciones-integradas/desarrollar/comunicacion) |
| A file cannot be read inside the app, although it can be downloaded | The link expired or was opened with headers | Request a new link and open it without headers |
| The platform does not reflect a change made in the app | The change was not announced | Send `INVALIDATE_TAGS` |
| The app restarts when the language, theme, folder or conversation changes | This is the expected behavior | Save on the platform whatever must be kept |
| Saved data disappears | It was saved in the browser, or the app was uninstalled | Save it in [data models](/aplicaciones-integradas/desarrollar/datos-propios) |

## When saving data {#al-guardar-datos}

| Symptom | Cause | Solution |
|---|---|---|
| Error saving to a model | The model does not exist yet | Create it in the **Data models** tab before using it |
| `409` with `MINI_APP_RECORD_CONFLICT` when updating or deleting | Someone else modified the record | Read it again and repeat the change |
| `409` with `MODEL_SCHEMA_UNUSABLE` when saving | The model's schema has an error | Fix the schema in the **Data models** tab |
| `400` when creating a record | The body doesn't carry the record inside `data` | Send `{ "data": { … } }` |
| `403` with `MINI_APP_RECORD_ACCESS_DENIED` | The record has access field values the person hasn't been assigned | Assign them in **Data access**, or don't offer the action |
| `422` when saving | The record does not match the schema | Check the fields the response points out |
| `400` when updating | The record version (`_rev`) is missing | Send the one you got when reading it |

## When publishing {#al-publicar}

| Symptom | Cause | Solution |
|---|---|---|
| The version ends up **Failed** | The package contains an unsupported file or exceeds a limit | Check the [package rules](/aplicaciones-integradas/publicar) |
| The new version is **Published** but you still see the previous one | The browser keeps files for a few minutes | Reload the app after 5 minutes |
| A version with a lower number replaces the current one | The latest one published by date is always used | Publish the correct version again |
| **Publish version** does not appear | The app is **From the catalog**, or permission on **Apps** is missing | The versions of an installed app are published by whoever created it |
| Organizations do not get the new catalog version | Each organization decides when to update | Click **Update** in **Installed** |

## When installing or updating from the catalog {#al-instalar-o-actualizar-desde-el-catálogo}

| Symptom | Cause | Solution |
|---|---|---|
| **This application can't be installed** or **This application can't be updated**, with a list of **Affected models** | A data model of the app has an error | Give the models to support |
| **This exceeds your subscription limit** | The resources the app creates don't fit in the subscription | Untick optional resources or use existing ones. See [Install, update and uninstall](/aplicaciones-integradas/instalar-y-administrar#recursos) |
| The installation shows as **Incomplete installation** | A resource the app created was deleted | **Complete resources** in **Installed** |
| The **Activity** tab says it's only available to those who can edit applications | The app limits who sees its records | Ask whoever manages the apps |

## When to ask for help {#cuándo-pedir-ayuda}

If the problem is not listed here, gather the following before contacting support:

- the app's name and version;
- the place it was opened from;
- what was expected and what happened;
- the approximate time, to find the case in the activity.
