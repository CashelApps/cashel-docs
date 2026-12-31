---
title: "set_shader_code"
description: "Keep what the Studio prepared from a GLSL shader (from format 13)."
part: "game-files"
slug: "game-files/edits/set-shader-code"
order: 41
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# set_shader_code

Keep what the Studio prepared from a GLSL shader (from format 13). The Studio prepares the shader and sends this with its source; only the Studio sends it. Its `hash` must match the shader's source, or the game reports the shader as out of date.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `code` | `ShaderCode` | yes | What the Studio prepared. |
| `shader` | `ShaderId` | yes | The shader it was prepared from. |
