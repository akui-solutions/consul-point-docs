---
id: publicar
title: Publish
sidebar_label: Publish
sidebar_position: 5
description: How to create an integrated app in ConsulPoint and publish its versions. ZIP package rules, models, permissions and catalog publishing.
---

# Publish

<PageMeta route="/settings/applications">create on **Apps** and an active subscription</PageMeta>

Publishing an app means **creating it** in ConsulPoint, **uploading its package** as a version and **granting it** the permissions and data models it needs. This page covers a **Custom** app; publishing in the catalog is explained at the end.

## Create the app {#crear-la-aplicación}

In **Settings → Apps**, click **Create application**.

<Screenshot src="/img/en/aplicaciones-integradas/crear-aplicacion.png" alt="New application form in ConsulPoint" caption="New application form, with sample data" />

| Field | Content |
|---|---|
| **App name** | Between 3 and 64 characters |
| **Description** | What it does and who it's for |
| **Application type** | **Extension**, **Viewer** or **Filter**. Determines [where it appears](/aplicaciones-integradas/donde-aparecen) |
| **Categories** | To classify it in listings |
| **Access path** | Optional. Readable identifier, lowercase with hyphens |
| **Visibility** | **Private**, **Public** or **Internal** |
| **Data schema** | Optional. The shape of the data the app exchanges |
| **Visual identity** | Icon and colors, or an image |
| **First version** | Optional. If you attach the package when creating it, it's published as `1.0.0` |

**Save as draft** creates the app without making it available to users until it's activated.

## Publish a version {#publicar-una-versión}

In the **Versions** tab, click **Publish version**.

<Screenshot src="/img/en/aplicaciones-integradas/aplicacion-versiones.png" alt="Versions tab of a custom app in ConsulPoint" caption="Versions tab of a custom app, with its first version published" />

| Field | Content |
|---|---|
| **Version** | `X.Y.Z` format, for example `1.2.0` |
| **ZIP file** | The app's package |

### Version statuses {#estados-de-una-versión}

| Status | Meaning |
|---|---|
| **Pending** · **Publishing** | The package is being deployed |
| **Published** | It's available |
| **Failed** | The package wasn't valid. The previous version stays in use |

The version in use shows as **In use**: it's always the latest **published** by date, not the highest number. Earlier versions are kept.

## Package rules {#reglas-del-paquete}

| Rule | Value |
|---|---|
| `index.html` | At the root of the ZIP and in lowercase |
| ZIP size | Up to 50 MB |
| Size per file | Up to 10 MB |
| Total uncompressed size | Up to 50 MB |
| Number of files | Up to 2,000 |
| Allowed file types | `.html` `.css` `.js` `.json` `.map` `.png` `.jpg` `.jpeg` `.gif` `.svg` `.ico` `.webp` `.woff` `.woff2` `.ttf` `.eot` `.txt` `.md` |

Hidden files, files without an extension and files of any other type, such as `.mjs`, `.wasm` or `.pdf`, are rejected. A single unsupported file makes the whole version fail.

:::warning File references
References to styles, code and images from `index.html` must use paths starting with `/`, the default in tools such as Vite (`base: '/'`). The platform adapts them each time it serves the app. **Don't use relative paths** (`./assets/…`) in `index.html`: they resolve outside the app's folder and the files don't load.

Only the `src`, `href` and `data-src` attributes of `index.html` are adapted. Paths that the code builds at runtime, or `url(/…)` inside stylesheets, aren't adapted: in those cases, use paths relative to the code or style file itself.
:::

## Models, permissions and connections {#modelos-permisos-y-conexiones}

| Tab | What for |
|---|---|
| **Data models** | Define the collections where the app saves its records and who sees each record. See [Own data](/aplicaciones-integradas/desarrollar/datos-propios) and [Models and data access](/aplicaciones-integradas/modelos-y-acceso-a-los-datos) |
| **Permissions** | Specify which organization resources it accesses and with which operations. See [Calling the API](/aplicaciones-integradas/desarrollar/api-y-sesion) |
| **Connections** | Declare the external services it communicates with. See [External connections](/aplicaciones-integradas/desarrollar/conexiones-externas) |

They must be set up before users open the app. To grant access to **Contacts** or **Users**, the person granting it must be an administrator or have read access on that module. For **WhatsApp messages**, read access on **Integrations**.

## Activate and deactivate {#activar-y-desactivar}

An app can only be opened when its status is **Active**. With **Deactivate** it stops being available without losing its configuration. **Delete** is only offered for deactivated apps.

## Publish in the catalog {#publicar-en-el-catálogo}

Publishing in the [Integrations catalog](/organizacion/catalogo-de-aplicaciones), so that other organizations can install the app, is handled by the ConsulPoint team. To do so, you provide:

- the ZIP package and its version number;
- the type, description and icon;
- the data models it uses, with their access field and what agents can look up and save, if applicable;
- the permissions it needs, with their justification;
- the external connections it uses: service, authentication and address;
- the [public views](/aplicaciones-integradas/desarrollar/vistas-publicas#declarar-la-vista), if it has screens for people without an account;
- the folders, extractors and schemas it must create when installed, if it needs them.

A new version in the catalog doesn't reach organizations on its own: each one decides when to **Update**.

## Best practices {#buenas-prácticas}

:::tip Numbering versions
Bump the last number for fixes (`1.2.0` → `1.2.1`), the middle one for new features and the first one for changes that require reviewing data or permissions.
:::

:::info Going back to an earlier version
There's no action to roll back. If a version causes problems, publish the previous package again with a higher version number.
:::
