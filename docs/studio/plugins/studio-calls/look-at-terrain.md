---
title: "look_at_terrain"
description: "Shows a terrain in one picture: shaded relief in its own colours with height lines, a slope map (green where people walk easily, through yellow and orange to red cliff, water blue), where rain runs and gathers, views from eye height and from the air, drawn as the game draws them, and, when the…"
part: "plugins"
slug: "plugins/studio-calls/look-at-terrain"
order: 30
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# look_at_terrain

Shows a terrain in one picture: shaded relief in its own colours with height lines, a slope map (green where people walk easily, through yellow and orange to red cliff, water blue), where rain runs and gathers, views from eye height and from the air, drawn as the game draws them, and, when the game places plants by rules, where they stand, a dot each coloured by kind; the `close` view shows the ground a few metres up, where its looks show; the `above` view draws the land straight down in the game's own look, like a satellite photo lined up with the maps, to judge forests, beaches, snowlines and rivers. Without camera support you still get the maps and `omitted_views` names any camera views left out. Its answer gives the heights, slopes, water, materials and plants in numbers, and which ground types draw in their plain colour for want of a look. `focus` with `radius` looks closely at one place, and `path` walks a road or river, giving the heights and slopes along it. The ground is shown as the roads laid over it carve it, and the answer says what each does to it: its cuttings, embankments, walls, tunnels, bridges and culverts. Changes nothing.

Needs `reaches.plays_tests`. Since version 1.

Takes:

- `focus` (array or null): A point `[x, z]` to look at closely, with `radius`; the whole terrain if unset.
- `path` (array or null): A line `[[x, z], ...]` to walk, such as a road or river: the answer gives the heights and slopes along it, and the eye view looks along it from its start.
- `radius` (number or null): Metres round `focus` to show; a quarter of the terrain's size if unset.
- `section`: Also answer the `caves` view's cut as numbers: what lies at each place along it and down it, and how much of it each kind of ground is.
- `terrain` (string, required): The terrain: a 3D `plane` object's id.
- `views` (array or null): Up to 15 views, in order.

Answers `LookAtTerrainAnswer` in each compiled helper:

- `text`: its words.
- `terrain`, text: The terrain object.
- `size`, a list of a number: The area's size.
- `samples`, a list of a whole number: How many samples it took each way.
- `spacing`, a list of a number: The distance between samples.
- `numbers`, any JSON: What it measured.
- `section`, any JSON, not always: The cut under it, asked for with `section`: `from` and `to`, its `length`, `top` and `bottom` in metres, `spacing`, the finest detail anything dug can have, the `surface` height at each place along it, the `materials` met (the first is the open air) and, for each place, `columns` of [material, the height it ends at] from the top down, with each material's share in `shares`.
- `kept`, a list of text: What it kept.
