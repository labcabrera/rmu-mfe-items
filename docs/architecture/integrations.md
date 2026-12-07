# Integrations

This document describes the external APIs rmu-mfe-items consumes. It is intended for developers of the project and of the APIs it calls.

## Overview

The remote calls the RMU APIs from the browser, with synchronous REST requests through the gateway. Every request carries the access token of the signed-in user and the `X-RMU-Client` header, which identifies the browser tab. A `401` triggers one silent renewal of the session and one retry. An error response is turned into an error with the `code` and the message of the API, which the pages show translated.

The calls are functions of rmu-react-shared-lib (`src/api/` in that project), one file per resource. This project holds no API client of its own.

## Consumed APIs

| API | Purpose | Owner | Contract |
| --- | --- | --- | --- |
| rmu-api-items | Reads, creates, changes and deletes items. Reads the options of the item modifiers and the treasure tables. | RMU Engine | `docs/apis/provided/rmu-api-items-v1.yaml` of rmu-api-items. |
| rmu-api-core | Reads the realms an item can belong to, the skills and skill categories, and the enumerations offered in the form of an item. | RMU Engine | `docs/apis/provided/rmu-api-core-v1.yaml` of rmu-api-core. |
| rmu-api-strategic | Works out a treasure from the dice rolled in the browser. Reads a character and its campaign, and awards the treasure to that character. | RMU Engine | `docs/apis/provided/rmu-api-strategic-v1.yaml` of rmu-api-strategic. |
| rmu-api-attack-tables | Lists the attack and fumble tables offered for an attack mode of a weapon. | RMU Engine | `docs/apis/provided/rmu-api-attack-tables-v1.yaml` of rmu-api-attack-tables. |
| rmu-api-spells | Lists the spell lists, when a modifier of an item applies to a skill specialized by spell list. | RMU Engine | `docs/apis/provided/rmu-api-spells-v1.yaml` of rmu-api-spells. |
| rmu-api-media | Lists and uploads the images chosen for an item. | RMU Engine | `docs/apis/provided/rmu-api-media-v1.yaml` of rmu-api-media. |

None of these contracts is copied to `docs/apis/consumed/`. The types of the requests and responses are written by hand in rmu-react-shared-lib, not generated from the contracts.
