---
title: "MaterialType"
description: "How a material is lit, named as three.js names its material classes (MeshStandardMaterial is standard)."
part: "game-files"
slug: "game-files/types/materialtype"
order: 278
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# MaterialType

How a material is lit, named as three.js names its material classes (`MeshStandardMaterial` is `standard`).

One of: `standard` (Lit metal and roughness (glTF's material model).); `basic` (Not lit: light and shadow never change its colour (glTF's `KHR_materials_unlit`).); `lambert` (Matt: lit evenly from every side it faces a light, with no shine.); `phong` (Matt with a plastic shine.); `toon` (Light in steps, as cartoons draw it.); `mtoon` (The anime look of VRM models: a shade colour where light doesn't reach and a rim round the edges (three-vrm's `MToonMaterial`).); `matcap` (Coloured by a picture of a lit ball, with no lights.).
