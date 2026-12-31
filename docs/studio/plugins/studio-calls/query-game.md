---
title: "query_game"
description: "Ask the game before reading files."
part: "plugins"
slug: "plugins/studio-calls/query-game"
order: 4
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# query_game

Ask the game before reading files. Its index gives ids, names and file:line, grouped where alike and held to about 8 KB with a `next` and version `as_of`. read_game_file can read just those lines. `unused` gives edits for apply_game_edits with `unused_only` true. `trace` gives the lines that make, colour and move one thing, why it can't be seen and what breaks without it: ask it before a fix, a rename or a removal.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `around` (integer or null): `text`: lines of context, 0 to 3.
- `ask` (string, required): `overview` (counts, biggest groups, heaviest models: ask it first), `text` (lines of files and the plan), `objects` (matching every condition, grouped), `uses` (what uses `of` and what it uses), `unused` (unused assets, sizes and possible references), `outline` (scripts' functions, events, state and calls), `guides` (lines of the Studio's guides, by guide and section), `places` (player starts, checkpoints, exits, spawners and `marker` places: where each is and faces), `roads` (laid roads, their strips and junctions, and road networks), `lots` (a road network's building lots: outline, front and the way each faces), `parts` (the parts a road builds by name, for road_parts and road_part_edits: `name` is part of the road's id or name), `map` (a real place read_real_place kept: its map features by tag, in its frame), `buildings` (buildings made from footprints: storeys, roof, height, street, door and named parts, with the building check's findings and what stands in a road's lanes), `building_models` (map rows for Python exterior.district, exact id with `name`, or `near` or `inside` for an area), `furniture` (each copy a floor_plan_furnishing places, by its piece name: where it stands, its size and what it wears) or `trace` (of one thing, `of`).
- `behaviour` (string or null): `objects`: a behaviour type, such as `sway` or `camera.`.
- `bound` (string or null): `objects`: an asset, material, emitter, trail or beam id it uses.
- `cursor` (string or null): The last answer's `next`, with the same question.
- `fields` (array): `objects`: settings to show, or `behaviours`, `bind`, `script`, `state` (the components it carries, and how many shared values), `place`.
- `files` (array): `text`: only paths starting with these, such as ["scripts/"]; `guides`: only these guides, such as ["python"].
- `group` (boolean or null): `objects`: false lists each object alone, to change each.
- `inside`: `objects`, `lots`, `buildings`, `furniture`, `map`: inside a box (`map`: [x, z] corners).
- `is` (array): `objects`: only these kinds.
- `limit` (integer or null): 1 to 200; 25 if absent (6 guide places).
- `moment`: `trace`: when to look; the end of the last playtest if absent.
- `name` (string or null): `objects`: part of a name or id ("lantern"), or a whole one with `*` ("wildflower*").
- `near`: `objects`: within a radius, nearest first, placed through holders.
- `of` (string or null): `uses`: an id (asset, material, clip, emitter, trail, beam, script, module, control, object) or shared state as `component.field`.
- `script` (string or null): `objects`: a script id it runs.
- `scripts` (array): `outline`: script or module ids or paths; all, shortly, if absent.
- `settings` (array): `map`: tags as Overpass filters write them, all to hold, such as ["building", "building:levels>4"] or ["highway=primary"].
- `text` (string or null): `text`: words to find, case ignored; `*` is any run, such as "game.set(*lights".
- `under` (string or null): `objects`: inside this object or scene.

Answers `QueryGameAnswer` in each compiled helper:

- `text`: its words.
- `trace`, any JSON, not always: Where one thing comes from, what changed it and what needs it, for `trace`.
- `as_of`, text, not always: The game's version it read, for read_game_file's `as_of`.
- `next`, text, not always: The cursor for the next page, when there is more.
- `read_next`, text, not always: What to ask next, in words.
- `matched`, a whole number, not always: How many objects, places or lines matched.
- `matches`, a whole number, not always: How many lines or guide passages matched.
- `lines`, a list of text, not always: The matching lines, for `text`.
- `items`, a list of text, not always: What it found, one line each, for roads, lots, parts, buildings and furniture.
- `groups`, a list of text, not always: The matching objects in groups, for `objects`.
- `objects`, a list of text, not always: The matching objects one by one, for `objects` with `group` false.
- `places`, a list of text, not always: The matching places, for `places`.
- `scenes`, a list of text, not always: The game's scenes in words, for `overview`.
- `counts`, any JSON, not always: How many of each kind of thing the game has, for `overview`.
