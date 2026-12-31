---
title: "replace_screen_script"
description: "Create or replace a screen's script (from format 20)."
part: "game-files"
slug: "game-files/edits/replace-screen-script"
order: 31
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# replace_screen_script

Create or replace a screen's script (from format 20). The script of screen `id` is `screens/<id>.js`, or `screens/<id>.ts` in AssemblyScript, which the Studio compiles when it is saved (`set_screen_code`). The functions it exports are the screen's handlers. The shared style sheet, `theme`, has no script.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `screen` | `ScreenId` | yes | The screen it belongs to, which the game must have. |
| `source` | text | yes | The whole new source. |
| `language` | `ScreenLanguage` | no | The language it is written in: `javascript`, the default, or `assemblyscript`. A JavaScript script drops any compiled code the screen had. |
