---
title: "replace_module"
description: "Create a module, or replace its source."
part: "game-files"
slug: "game-files/edits/replace-module"
order: 27
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# replace_module

Create a module, or replace its source. A Luau module is a ModuleScript: it returns one value, and scripts load it with `require(game.ReplicatedStorage.<module>)`. An AssemblyScript module exports what scripts import from `"../modules/<module>"`.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `module` | `ModuleId` | yes | The module, by the name scripts require it by. |
| `source` | text | yes | The whole new source. |
| `language` | `Language` | no | The language it is written in: `luau`, the default, or `assemblyscript` (from format 11). Changing an AssemblyScript module leaves every AssemblyScript script to compile again. |
