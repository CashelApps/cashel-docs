---
title: "The art-direction sheet's look"
description: "The art-direction sheet sets one look that every part of a world follows: its style of shapes, how much detail it has, its colours and its mood."
part: "game-files"
slug: "game-files/the-art-direction-sheets-look"
order: 423
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# The art-direction sheet's look

The art-direction sheet sets one look that every part of a world follows: its style of shapes, how much detail it has, its colours and its mood. The styles run from realistic to low-poly, toon, pixel, hand-drawn and voxel. This page lists every part of the look and how the parts of a world read it.

From format 36, the sheet (`edit_art_direction`) says one look every part of a world reads: `shape` (`realistic`, `low_poly`, `toon`, `pixel`, `hand_drawn`, `voxel`, `own`), `detail` from 0 (bare shapes) to 1 (all the fine detail), `colours` by role (`ground`, `rock`, `water`, `road`, `pavement`, `wall`, `roof`, `glass`, `lit_window`, `street_light`, `plant`, `accent`) and `mood` (`hour`, `clouds`, `haze`, `fog`, `rain`, `wet`, `lit_windows`, `contrast`, `saturation`, `glow`, `vignette`, `grain`, `outline`, each a number, and `fog_colour`, `tint`, `outline_colour`, each a colour). A part's own setting wins over the sheet's; a part with none takes the sheet's. A `pixel` shape draws pixel art at the sheet's `pixel_size`, 4 unless set. A game moves to format 36 when its sheet first sets one of them, in the same change, and keeps it when they are taken away. Out of range numbers are refused.
- In the text form they follow the sheet's other lines: `shape <word>`, `detail <number>`, a `colour <role> #rrggbbaa` line for each role and a `mood <part> <value>` line for each part of the mood.
- When none of the styles `shape` names is the look a game wants, `own` leaves the style to the game: no part takes one from the sheet, and each draws as its own settings say (`road_style`, `ground_surfaces`, `building_surfaces`, `material`, `outline` and the rest). `detail`, `colours`, `mood` and `pixel_size` still count. A game moves to format 130 when its sheet first says it, in the same change, and an older format refuses it.
