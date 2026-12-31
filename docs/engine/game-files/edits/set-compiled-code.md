---
title: "set_compiled_code"
description: "Keep an AssemblyScript script's compiled code (from format 11)."
part: "game-files"
slug: "game-files/edits/set-compiled-code"
order: 35
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_compiled_code

Keep an AssemblyScript script's compiled code (from format 11). The Studio compiles the script and sends this with its source; its `hash` must match the script and the game's AssemblyScript modules, or the game says the script needs compiling again.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `code` | `CompiledCode` | yes | The compiled code. |
| `script` | `ScriptId` | yes | The script it was compiled from. |
