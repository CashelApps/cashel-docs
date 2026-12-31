---
title: "replace_script"
description: "Create a script, or replace its source."
part: "game-files"
slug: "game-files/edits/replace-script"
order: 24
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# replace_script

Create a script, or replace its source.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `script` | `ScriptId` | yes | The script. |
| `source` | text | yes | The whole new source. |
| `language` | `Language` | no | The language it is written in: `luau`, the default, or `assemblyscript` (from format 11). An AssemblyScript script runs as compiled code (`set_compiled_code`) the Studio makes from it when it is saved; a Luau one drops any compiled code it had. |
