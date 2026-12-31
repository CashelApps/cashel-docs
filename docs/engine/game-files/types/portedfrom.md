---
title: "PortedFrom"
description: "The open-source work a plugin is a port of: what the plugin's manifest says, kept with the game that took its parts."
part: "game-files"
slug: "game-files/types/portedfrom"
order: 327
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# PortedFrom

The open-source work a plugin is a port of: what the plugin's manifest says, kept with the game that took its parts.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `authors` | text | yes | Who made the original, as they name themselves. |
| `commit` | text | yes | The exact commit ported, 40 lower-case hex digits. |
| `licence` | text | yes | The original's licence, such as `MIT` or `CC0-1.0`. |
| `repo` | text | yes | The original's public `https://` address. |
| `copyright` | list of text | no | The original's copyright lines, word for word. |
