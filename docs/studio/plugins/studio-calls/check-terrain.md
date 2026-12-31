---
title: "check_terrain"
description: "Read saved steps and test named sites and routes with needs."
part: "plugins"
slug: "plugins/studio-calls/check-terrain"
order: 15
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# check_terrain

Read saved steps and test named sites and routes with needs. Measures a terrain and lists what looks wrong (spikes, stair steps, round domes, too much cliff, busy ground with no big shapes, lakes dried up or spilling, roads made too steep, the terrain's own `colour` or `material` hiding the ground painted on it), each finding naming the stroke or setting that fixes it; the hollows that would pool rain, each with the height it spills at; and the ground's height at the `points` you give. It reads the ground as the roads laid over it carve it, water flowing through their culverts, and says what each road does to it. With `placement` it also surveys the points for placing props, as the game reads them as it starts: `placements` gives one per point in order, `outside` off the terrain, else its `height`, `normal`, `slope` and `ground` type in the terrain's own frame (x and z as given, heights metres above its origin) and, with `scenery_within`, the nearest scenery copy (`template`, `rule`, `cell`, `number`, `at`, straight-line `distance`), or null. Changes nothing.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `heights_only` (boolean): Read only the heights at `points`, skipping the findings and the hollows: much quicker for a tool that walks the ground, such as a plugin finding a river's way down.
- `hollows_deeper_than` (number or null): List only hollows at least this deep, metres; 0.5 if unset.
- `needs` (array): Check building sites and possible road routes on this ground.
- `placement`: Also survey `points` for placing things, as the game reads them: the answer's `placements`.
- `points` (array): Points `[x, z]` to read the ground's height at, up to 64, or 1024 with `heights_only` and no `placement`; on a terrain with a `climate`, its `warmth`, `rain` and `biome` there too.
- `terrain` (string, required): The terrain: a 3D `plane` object's id.

Answers `CheckTerrainAnswer` in each compiled helper:

- `text`: its words.
- `terrain`, text: The terrain object.
- `findings`, a list of a terrain finding: What is wrong.
  - `rule`, text: The rule it breaks.
  - `message`, text: What is wrong, in words.
  - `at`, a list of a number, not always: Where it is.
- `hollows`, a list of any JSON: Hollows water would fill.
- `more_hollows`, a whole number: How many more hollows there are than are listed.
- `heights`, a list of any JSON: The heights it was asked for, one for each point: `{at, height}`, with `for_water` where water under a road's culvert finds lower ground than the road's own, or `{at, refused}` for a point it can't read.
- `placements`, a list of any JSON, not always: Asked for with `placement`: what is at each point, with its `height`, `normal`, `slope` and the `ground` on top of it.
- `roads`, a list of text, not always: The terrain's roads.
