---
title: "Mood"
description: "The mood a world's light and weather say: each part left out leaves the world's own setting as it is."
part: "game-files"
slug: "game-files/types/mood"
order: 296
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Mood

The mood a world's light and weather say: each part left out leaves the world's own setting as it is.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `clouds` | number or null | no | How much of the sky clouds cover, 0 (clear) to 1 (overcast). |
| `contrast` | number or null | no | The picture's contrast, -1 (flat grey) to 1 (strong). |
| `fog` | number or null | no | How thick the fog is, 0 (none) to 1 (a street's length hidden). |
| `fog_colour` | `Colour` or null | no | The colour fog fades things into, for a stylised fog. |
| `glow` | number or null | no | How strongly lights and bright things glow, 0 to 1. |
| `grain` | number or null | no | Film grain over the picture, 0 to 1. |
| `haze` | number or null | no | How hazy the air is, 0 (crisp) to 1 (thick haze). |
| `hour` | number or null | no | The time of day in hours, 0 to 24 (the world's `clock_time`): 13 a bright afternoon, 18.75 dusk, 23 night. |
| `lit_windows` | number or null | no | The share of windows lit from inside, 0 to 1. |
| `outline` | number or null | no | Ink lines round things, 0 (none) to 1 (bold): the shape's own lines unless set. |
| `outline_colour` | `Colour` or null | no | The ink lines' colour, black unless set. |
| `rain` | number or null | no | How hard it rains, 0 (dry) to 1 (a downpour). |
| `saturation` | number or null | no | The picture's saturation, -1 (black and white) to 1 (twice as colourful). |
| `tint` | `Colour` or null | no | A colour every colour on screen is multiplied by. |
| `vignette` | number or null | no | How much the corners darken, 0 to 1. |
| `wet` | number or null | no | How wet the streets are, 0 (dry) to 1 (soaked and shining). |
