---
title: "Values"
description: "A value is how a game file writes what a setting holds, such as a number, a colour or a link to another object."
part: "game-files"
slug: "game-files/values"
order: 118
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Values

A value is how a game file writes what a setting holds, such as a number, a colour or a link to another object. Each value is a small JSON object with one key that names its kind. This page lists every kind and how to write it.

A value is an object with one key naming its kind.

| Kind | Written | Meaning |
|---|---|---|
| `bool` | true or false | Yes or no. |
| `int` | whole number | A whole number. |
| `number` | number | A number with a fractional part. |
| `text` | text | One line of text. |
| `vector` | 2 × number | A 2D vector: x then y. |
| `vector3` | 3 × number | A 3D vector: x, y (up), then z. |
| `colour` | `Colour` | A colour. `color`, as three.js writes it, is read as this too. |
| `object` | `ObjectId` | A reference to another object by its stable id. |
| `asset` | `AssetId` | A reference to an asset by its stable id. |
| `material` | `MaterialId` | A reference to one of a game's materials by its stable id. |
| `particle_emitter` | `EmitterId` | A reference to a game's particle emitter recipe by its stable id. |
| `trail` | `TrailId` | A reference to one of a 3D game's trail recipes by its stable id. |
| `beam` | `BeamId` | A reference to one of a 3D game's beam recipes by its stable id. |
| `data` | `DataAssetId` | A reference to one of a game's data assets by its stable id. |
