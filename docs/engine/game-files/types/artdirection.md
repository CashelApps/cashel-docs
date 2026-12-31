---
title: "ArtDirection"
description: "The art-direction sheet and its locked reference set."
part: "game-files"
slug: "game-files/types/artdirection"
order: 169
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ArtDirection

The art-direction sheet and its locked reference set.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `colours` | map of `Colour` | no | The colour each part of the world takes, by role (format 36): ground, rock, water, road, pavement, wall, roof, glass, lit_window, street_light, plant and accent. A part's own colour wins. |
| `detail` | number or null | no | How much fine detail the parts keep, from 0 (bare shapes) to 1 (all of it) (format 36): the shape's own unless set. |
| `mood` | `Mood` or null | no | The world's light and weather (format 36): the hour, sky, fog, rain, wet streets, lit windows and the picture's grade, which a restyle writes to the world's own settings. |
| `palette` | list of `Colour` | no | The palette, in order. In a 3D game's pixel mode, two or more colours make every colour on the screen snap to the nearest of them (the world's `snap_to_palette` turns that off). |
| `pixel_size` | whole number from 0 or null | no | Pixel size for pixel art, as three.js's `pixelSize`: how many screen pixels make one art pixel on a 1080-line screen. In a 3D game, 2 or more draws it as pixel art at a low resolution scaled up in whole pixels without blurring (6 gives 320 by 180 on any screen); 1 or unset draws it normally. |
| `polygon_budget` | whole number from 0 or null | no | Most polygons per model, for 3D. |
| `references` | list of `AssetId` | no | The locked reference set: assets every new asset is checked against. |
| `shape` | `ArtShape` or null | no | The shape every part of the world takes (format 36): realistic, low-poly, toon, pixel, hand-drawn or voxel. Each part maps it to its own settings; a part's own setting wins. A pixel shape draws pixel art at `pixel_size`, 4 unless set. When none of them is the look, `own` (format 130) gives no part a style, and each draws as the game's own settings say. |
| `sound_mood` | text or null | no | The mood sounds and music should have. |
| `style_words` | list of text | no | Style words, such as "cosy" or "hand-drawn". |
