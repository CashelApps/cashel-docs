---
title: "replace_shader"
description: "Create a shader, or replace its source (from format 13): a surface shader shaped as three.js's ShaderMaterial fragment code, which materials name as their shader, or a screen effect shaped as ShaderToy's mainImage, which the world or a camera names as its screen_effect."
part: "game-files"
slug: "game-files/edits/replace-shader"
order: 39
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# replace_shader

Create a shader, or replace its source (from format 13): a surface shader shaped as three.js's `ShaderMaterial` fragment code, which materials name as their `shader`, or a screen effect shaped as ShaderToy's `mainImage`, which the world or a camera names as its `screen_effect`. A shader only says what colour a surface or pixel is; lighting, shadows and speed stay the engine's.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `shader` | `ShaderId` | yes | The shader, by its file name under `shaders/`. |
| `source` | text | yes | The whole new source. |
| `language` | `ShaderLanguage` | no | The language it is written in: `glsl`, the default, or `wgsl`. A GLSL shader is prepared by the Studio when it is saved (`set_shader_code`). |
