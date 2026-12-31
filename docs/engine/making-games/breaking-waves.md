---
title: "Breaking waves"
description: "This guide shapes how waves break at a shore, run up the sand and drain back to the sea."
part: "making-games"
slug: "making-games/breaking-waves"
order: 171
kind: "guide"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Breaking waves

This guide shapes how waves break at a shore, run up the sand and drain back to the sea. Read it when a player will stand on a beach, so your game's water moves in a way of its own.

Breaking waves: `shore_wave_style` is how waves break at the shore and how the water goes back to the sea, so every game's water can move in a way of its own. Write one for any beach a player will stand on, to suit the place, its style and its mood, rather than leaving each the same. Set it on the world for all its water, or on one water object, whose own list is laid over the world's (water a terrain carries has no shore waves). It needs `shore_waves` above 0 and ground that slopes up out of the water: the water runs up that ground, so it reaches far over a flat beach and only a step up a steep one, and doesn't climb a wall. Boats, floating things and wading players feel all of it, the same on every machine. A water without it is the engine's own surf, with no sheet of water on the sand.

The list has four parts, each a moment of a wave's life, parted by semicolons: a word, a colon and fields parted by commas. Name only what you change.
`wave`, as it comes in: `height` (0.1 to 4 times `shore_waves`), `sharp` (0 a round swell to 1, a thin peak with a long flat trough; as the depth makes it unless set), `lean` (-1 to 1: 1 a steep front, -1 a steep back), `grow` (1 to 4: how much it rears up in the shallows), `set` (1 to 12 waves from one big one to the next; 1 makes every wave the same), `bend` (0 to 2: 0 keeps its line, 1 turns to face each beach as the sea does) and `shape`.
`break`, as it falls over: `at` (0.3 to 2: how high it stands against the depth when it breaks, 0.8 unless set; more brings the break closer in), `kind` (`slope` as the beach makes it, or `spill`, `plunge`, `surge` whatever the beach), `keep` (0 to 1: how much of its height it still has at the sand) and `trail` (0 to 4 times the foam it leaves behind).
`wash`, up the sand: `reach` (0 to 4: metres it climbs for each metre of wave), `rise` (0.05 to 0.9: the share of a wave's time it takes going up; less is a rush), `thick` (0 a film to 1 a wall of water), `fingers` (two numbers: how ragged its edge is, 0 to 1, and how wide its tongues are, 0.5 to 200 metres), `foam` (0 to 3, on its front), `bands` (1 to 5 lines of it, one behind another) and `edge`. `wash: on` gives the engine's own, `wash: off` none.
`return`, back to the sea: `hold` (0 to 0.8: the share of a wave it hangs at the top), `drain` (0.3 to 4: 1 leaves evenly, more hangs and then rushes out, less slips away at once), `pull` (0 to 2: how far below its still line it draws the sea back and bares the sand), `wet` (0 to 120 seconds the sand stays dark), `foam` (0 to 3, sliding back), `lines` (0 to 1: the line left where it reached highest), `streaks` (0 to 3, running down the sand) and `tug` (0 to 3: how hard it carries things).

Your own motion: `shape` and `edge` are drawn by you, 2 to 16 numbers evenly apart, joined smoothly. `wave: shape` is the wave's height from one crest to the next, any numbers, so `shape 0 1 1 0 0 0` is a flat-topped roller and `shape 0 0.2 0.5 1 0` a saw tooth. `wash: edge` is where the water's edge stands while one wave comes and goes, 0 its lowest and 1 its highest: `edge 0 0.7 1 0.9 0.5 0.2` rushes in and slides out, `edge 0 0.6 0.4 1 0.5 0.2` comes in twice, `edge 0 0.2 0.5 0.8 1 0.4` creeps in and drops away. It takes the place of `rise`, `hold` and `drain`.

Six to start from: change the numbers for the place.
A sheltered lagoon, `shore_waves` 0.3, `shore_wave_period` 5: `wave: sharp 0.1; break: kind spill, trail 0.5; wash: reach 0.4, thick 0.06, fingers 0.12 8, foam 0.5; return: drain 1.4, wet 6, streaks 0.2, lines 0.3`.
A heavy shore break on a steep beach, `shore_waves` 1.6, `shore_wave_period` 11: `wave: sharp 0.6, lean 0.5, grow 1.6; break: kind plunge, at 1.1, trail 1.5; wash: reach 0.9, rise 0.25, thick 0.35, fingers 0.5 6, foam 1.5, bands 2; return: hold 0.1, drain 2.5, pull 0.5, wet 40, foam 1.5, streaks 1.5, tug 1.5`.
Wide wet flats that mirror the sky, on sand rising one metre in forty, `shore_waves` 0.8, `shore_wave_period` 9: `break: kind spill, at 0.7, trail 2; wash: reach 1, rise 0.3, thick 0.05, fingers 0.35 14, bands 3; return: drain 2.6, pull 0.3, wet 60, lines 0.8`.
A cartoon beach, `water_look` `toon`, `shore_waves` 0.9, `shore_wave_period` 7: `wave: shape 0 1 1 0.2, set 3; break: kind plunge; wash: reach 1, thick 0.4, fingers 0.25 10, foam 2, bands 3; return: hold 0.3, drain 1, wet 20, lines 1, streaks 0`.
Slime that creeps in, clings and lets go, `shore_waves` 0.7, `shore_wave_period` 12: `wave: shape 0 0.7 1 0.9 0.5 0.1; break: kind surge, keep 1, trail 0; wash: reach 1.2, rise 0.6, thick 1, fingers 0.6 3, foam 0; return: hold 0.2, drain 3, wet 90, foam 0, lines 0, streaks 0`.
A pixel-art shore, `water_look` `pixel`, `shore_waves` 0.7, `shore_wave_period` 6: `wave: set 1; wash: reach 0.8, fingers 0.3 6, bands 1; return: hold 0.15, drain 1, wet 8, lines 1, streaks 0`.
For any other, ask what the water is made of, how heavy it is, whether it is calm or angry, and what it leaves behind: heavy water has a small `rise` and `reach`, thick water a large `thick` and `drain`, an angry sea more `pull`, `fingers` and `streaks`, a dreamlike one a long `hold`. The period sets the pace of it all: `shore_wave_period` 4 is hurried, 14 slow and grand. Spray, curling lips and the foam's colour are the `white water` guide's `water_spray` and `white_water_kinds`; `trail` and the wash's foam need no `water_spray`.

From a script: `game.set_shore_wave_style(water, "wash: reach 2; return: pull 1")` changes one water's list in play from the next tick, and `""` gives its settings' own back; `game.shore_wave_style(water)` reads it. So a tide can go out before a big wave, a sea can calm as a spell ends, or each level have its shore. `game.next_breaking_wave(water, x, z)` says when, where and how the next one breaks.

Check it: play at least two periods first, then take_game_screenshot low over the sand and look along the water's edge at a few moments half a second apart, since one picture shows one moment. A wrong field is said in the edit's problems and left out. End a water's own rectangle well inland of the highest place the wash reaches (`shore_waves` times `height` times `reach`, and up to twice that where its `fingers` are ragged), or it is cut off there.
