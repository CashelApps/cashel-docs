---
title: "set_admitted_module"
description: "Keep a script that is a WebAssembly module the Studio's checks passed (from format 92), as scripts/<script>.wasm.json."
part: "game-files"
slug: "game-files/edits/set-admitted-module"
order: 37
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_admitted_module

Keep a script that is a WebAssembly module the Studio's checks passed (from format 92), as `scripts/<script>.wasm.json`. It takes the place of a Luau or AssemblyScript script of the same id. Only the Studio sends it, after the module passes its checks: a plugin's part as it is copied in, or a module file the person adds.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `module` | `AdmittedModule` | yes | The module, its hash and what the checks said of it. |
| `script` | `ScriptId` | yes | The script it is. |
