---
title: "CharacterDescription"
description: "A character, creature or thing as its choices: a base model with its sizes, shapes, parts, colours and layers."
part: "game-files"
slug: "game-files/types/characterdescription"
order: 184
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# CharacterDescription

A character, creature or thing as its choices: a base model with its sizes, shapes, parts, colours and layers.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `base` | `AssetId` | yes | The base model asset the choices are made on. |
| `colours` | map of `RegionColour` | no | The colour of each named region (skin, hair, eyes, each cloth): one of the model's or a part's materials by name. A colour string multiplies the picture. `{"tone": "#rrggbb"}` sets the picture's average to that colour and keeps its shading. |
| `layers` | list of `DescriptionLayer` | no | Pictures laid over regions, in order: the last lies on top. |
| `parts` | map of list of `AssetId` | no | The parts in each slot the game names (a top, shoes, a hat, a scope), layered in order: the first lies nearest the body. |
| `scales` | `DescriptionScales` | no | The body's sizes. |
| `shapes` | map of `Slider` | no | The base model's own shapes by name (a nose, a jaw, a belly, muscle, age), each 0 to 1. |
