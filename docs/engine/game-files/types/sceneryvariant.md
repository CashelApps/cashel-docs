---
title: "SceneryVariant"
description: "One kept model of a recipe: its seed and what the Studio measured of it, so a game knows its size before it is built."
part: "game-files"
slug: "game-files/types/sceneryvariant"
order: 337
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# SceneryVariant

One kept model of a recipe: its seed and what the Studio measured of it, so a game knows its size before it is built.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `high` | 3 × number | yes | Its highest corner, in metres from its origin. |
| `low` | 3 × number | yes | Its lowest corner, in metres from its origin. |
| `meshes` | list of 2 × whole number from 0 | yes | The corners and triangles it draws with each of the recipe's materials, in the recipe's order. |
| `seed` | whole number from 0 | yes | The seed that builds it. |
| `solid` | text | yes | The print of its solid layer, what characters stand on, as 16 lower-case hex digits. |
| `file` | text or null | no | The whole model file the game carries for it, `sha256:` and 64 lower-case hex digits, when the game was packed to download its models built. Without one the player's machine builds it from the recipe. |
