---
title: "ShaderCode"
description: "What the Studio prepared from one GLSL shader, saved with the game."
part: "game-files"
slug: "game-files/types/shadercode"
order: 346
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ShaderCode

What the Studio prepared from one GLSL shader, saved with the game.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `hash` | text | yes | `sha256:` and 64 lower-case hex digits: the hash of the translator and the shader's source. It no longer matches once either changes. |
| `translator` | text | yes | What prepared it, with its version, one line. |
| `wgsl` | text | yes | The prepared code, held to the same checks as a shader written in WGSL. |
