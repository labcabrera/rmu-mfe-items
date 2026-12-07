# Architecture

This document describes how rmu-mfe-items is built: its architectural style, components, technology and dependencies. It is intended for developers and architects working on or reviewing the project.

## Overview

rmu-mfe-items is the part of the RMU Engine web application where the items of a game world are read and edited. It offers the item catalog kept by rmu-api-items (weapons, armor, shields, goods and magic items, with their attack modes, modifiers and features) and the treasure tables, shown next to a roll that works out a treasure and can award it to a character.

It is a micro frontend: it has no page of its own. The host application, rmu-mfe-shell, signs the user in, loads this project at runtime and mounts it under the `/items` route.

## Architectural style

The project is a Module Federation remote. Webpack builds it as the container `items`, with the entry file `items-app.js`, which exposes one module, `./ItemsApp`: the React application of `src/App.tsx`. The shell declares the remote and renders that module inside its own layout and router.

React, React DOM, React Router, MUI, Emotion, the OIDC client, i18next and React Query are shared singletons: the remote uses the copies the shell has loaded, so their versions must stay compatible with those of the shell.

Inside the remote the code is organized by feature. `src/modules/items/` holds the catalog, with three kinds of page: `list`, `view` and `form`. `src/modules/treasure-tables/` holds the treasure tables page. Every page is loaded on demand as its own chunk.

| Path | Page |
| --- | --- |
| `/items` | The catalog, loaded whole and filtered, sorted and paged in the browser. The filters are kept in the address. |
| `/items/view/:itemId` | One item, in sections. |
| `/items/create`, `/items/edit/:itemId` | The form of an item. |
| `/items/treasure-tables` | The treasure tables and the treasure roll. With `?characterId=<id>` the treasure can be awarded to that character. |

Data access, UI components, access checks and translations come from rmu-react-shared-lib. That library is not published to a registry: `package.json` takes it from the sibling checkout, and it is compiled into the bundle of this remote.

## Context

![C4 context](../diagrams/c4-context.svg)

Source: [c4-context.puml](../diagrams/c4-context.puml). The user opens RMU Engine in the shell, which loads this remote. From the browser, the remote calls the RMU APIs with the access token of the user and loads images and translations from rmu-mfe-assets.

## Components

![C4 components](../diagrams/c4-component.svg)

Source: [c4-component.puml](../diagrams/c4-component.puml).

| Component | Responsibility |
| --- | --- |
| Remote entry | Exposes the application to the shell as `items/ItemsApp`. |
| Application and routes | Maps each path under `/items` to a page and loads it on demand. |
| Item pages | List, view and form of the item catalog. |
| Treasure tables page | The treasure tables next to the treasure roll, and the award of a treasure to a character. |
| Shared library | UI components, API clients, access checks and translation helpers, bundled into the remote. |

## Technology stack

| Technology | Version | Purpose |
| --- | --- | --- |
| TypeScript | 6 | Language. |
| React | 19 | UI library. |
| MUI | 9 | Component library and theme. |
| React Router | 7 | Routes inside the remote. |
| React Query | 5 | Reading and caching API data in the browser. |
| i18next | 27 | Translations, English and Spanish. |
| Webpack | 5 | Build and Module Federation. |
| SWC | 1 | TypeScript and JSX compilation. |
| pnpm | 10 | Package manager. |
| Node.js | 24 | Build runtime. |
| nginx | 1.27 | Serves the built files in the container image. |

## External dependencies

| Dependency | Type | Purpose | Reference |
| --- | --- | --- | --- |
| rmu-mfe-shell | Host application | Signs the user in, provides the layout, the theme and the runtime configuration, and mounts the remote. | [Deployment](../deployment/deployment.md) |
| rmu-react-shared-lib | Library | UI components, API clients and access checks. | [Testing](../development/testing.md) |
| rmu-mfe-assets | Static files | Images and translations. | [Configuration](configuration.md) |
| rmu-api-items, rmu-api-core, rmu-api-strategic, rmu-api-attack-tables, rmu-api-spells, rmu-api-media | REST APIs | Items and treasure tables, realms and skills, characters and treasure, combat tables, spell lists and images. | [Integrations](integrations.md) |
| Keycloak | Identity provider | Issues the access token, through the shell. | [Security](security.md) |

## Related decisions

How the frontends of RMU Engine are split and served is described in `docs/architecture/frontends.adoc` of rmu-platform. The project has no architectural decision records of its own under `docs/adr/` yet.
