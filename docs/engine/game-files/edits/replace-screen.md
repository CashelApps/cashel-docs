---
title: "replace_screen"
description: "Create a game screen, or replace its HTML."
part: "game-files"
slug: "game-files/edits/replace-screen"
order: 29
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# replace_screen

Create a game screen, or replace its HTML. The screen id `theme` holds the CSS every screen shares instead. Screens named `hud`, `start`, `pause` and `game-over` have those roles.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `screen` | `ScreenId` | yes | The screen, by its file name under `screens/`. |
| `source` | text | yes | The whole new HTML, or CSS for `theme`. |
