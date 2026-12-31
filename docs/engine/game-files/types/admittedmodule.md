---
title: "AdmittedModule"
description: "A script that is a WebAssembly module the Studio's checks passed: a plugin's part built in any language that compiles to WebAssembly, or a builder's own, kept as the file scripts/<id>.wasm.json."
part: "game-files"
slug: "game-files/types/admittedmodule"
order: 128
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# AdmittedModule

A script that is a WebAssembly module the Studio's checks passed: a plugin's part built in any language that compiles to WebAssembly, or a builder's own, kept as the file `scripts/<id>.wasm.json`. It has no source in the game: the module is the script. The game runs it as script `<id>` with the same limits and work budget as the game's other scripts, and checks it again as it loads, so a module that fails the checks never runs whatever its file says. A rule, an object or one of the game's own behaviours names it as it names any script.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `hash` | text | yes | `sha256:` and 64 lower-case hex digits: the hash of the module's bytes, so a file whose module was changed by hand or by a merge is caught. |
| `verdict` | `AdmitVerdict` | yes | What the Studio's checks said of the module when it took it in. |
| `wasm` | list of text | yes | The WebAssembly module, as lines of base64. |
| `from` | `PluginId` or null | no | The plugin it was copied in from, when one was: its note in `plugins/<plugin>.json` names this file. |
