---
title: "ArtShape"
description: "The shapes a world's parts take, as an artist's style is said."
part: "game-files"
slug: "game-files/types/artshape"
order: 170
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# ArtShape

The shapes a world's parts take, as an artist's style is said. When none of them is the look a game wants, `own` leaves the style to the game: no part takes one from the sheet, and each draws as its own settings say (a road's `road_style`, a terrain's `material`, the ground surfaces' `style`, the world's `outline` and the rest).

One of: `realistic` (Real shapes: round things smooth, fine noise kept, soft light.); `low_poly` (Flat facets, few sides, no fine noise, chamfered edges.); `toon` (Soft, bold shapes, smooth light in steps and ink outlines.); `pixel` (Square blocks drawn at a low resolution, colours snapped.); `hand_drawn` (Painted and inked shapes, a little loose, with outlines.); `voxel` (Everything made of cubes.); `own` (The game's own look: no part takes a style from the sheet, and each draws as the game's own settings say, or its plain look where they say nothing (from format 130).).
