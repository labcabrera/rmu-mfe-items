# Security

This document describes how rmu-mfe-items authenticates users, limits what they can do and treats sensitive data. It is intended for developers and security reviewers.

## Overview

The project is a browser application served as static files. It exposes no API and stores nothing on a server. Every protected operation is decided by the API that receives it: what this project hides or disables in the screen is a convenience for the user, not a control.

## Inbound authentication

The container serves public static files and authenticates nobody: the bundle holds no secret and no data.

The user is signed in by the shell, with OpenID Connect against Keycloak, using the Authorization Code flow with PKCE and a public client. The remote does not sign in on its own. It reads the session of the shell through the shared OIDC context. The shell asks to sign in before it opens any path under `/items`.

## Authorization

The APIs decide. The screen follows them in these ways:

| Check | Source | Effect |
| --- | --- | --- |
| Access to an item | The `access` field the API answers for the signed-in user, or the owner and the source of the item | Shows or hides the edit, delete and change image actions, and enables saving the form. |
| Realm of a new item | The `access` field of each realm | The form offers only the realms the user can write in, and a realm is required. |
| Administrator | The `groups` claim of the token, group `rmu-admin` | May leave the realm empty, which makes a global item, and sees the field that sets the source of an item. |
| Game master | The `access` field and the owner of the campaign of a character, or the administrator group | Shows the award of a treasure to that character. Anyone else only sees what the roll gives. |

An operation the user is not allowed to do is rejected by the API with a `403`, which the page shows. The treasure tables page shows a notice instead of the tables when rmu-api-items answers `403`.

## Outbound credentials

Requests to the RMU APIs carry the access token of the user as a bearer token. When an API answers `401`, the session is renewed silently once and the request is retried. The token is kept by the OIDC client of the shell. This project does not store it.

## Secrets management

Not applicable. The project has no secrets: its runtime configuration is public and is sent to the browser.

## Sensitive data

The project handles no personal data beyond the name of the character a treasure is awarded to, read from rmu-api-strategic and shown in the page. The item list writes two preferences to the local storage of the browser, through the shared library: the view chosen for the list (cards or table) and whether the filter panel is shown. API responses are kept in memory, some of them cached by React Query, and are lost when the page is closed.

## API security profile

Frontend-to-backend: a browser application that calls the APIs with the token of the signed-in user, obtained with Authorization Code and PKCE. No exceptions are recorded.
