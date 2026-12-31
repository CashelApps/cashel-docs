---
title: "CompiledCode"
description: "The compiled form of one AssemblyScript script, saved with the game."
part: "game-files"
slug: "game-files/types/compiledcode"
order: 190
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# CompiledCode

The compiled form of one AssemblyScript script, saved with the game.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `compiler` | text | yes | The compiler and its options, one line. |
| `hash` | text | yes | `sha256:` and 64 lower-case hex digits: the hash of the compiler, the script's source and every AssemblyScript module's id and source, in id order. It no longer matches once any of them changes. |
| `wasm` | text | yes | The WebAssembly module, as base64 text. |
