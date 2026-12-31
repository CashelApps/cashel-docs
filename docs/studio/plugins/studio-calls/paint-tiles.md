---
title: "paint_tiles"
description: "Paints one of a 2D game's tile maps in strokes, each on what the last one left: {map = \"ground\", strokes = {{path = {{2, -3}, {14, -8}}, width = 3, fit = \"blob\", first = 10}, {beside = 1, tile = 4}}} paints a river and its shore."
part: "plugins"
slug: "plugins/studio-calls/paint-tiles"
order: 64
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# paint_tiles

Paints one of a 2D game's tile maps in strokes, each on what the last one left: `{map = "ground", strokes = {{path = {{2, -3}, {14, -8}}, width = 3, fit = "blob", first = 10}, {beside = 1, tile = 4}}}` paints a river and its shore. Each stroke says where it goes, one of: `path`, a line of x and y places in the game's tiles, such as a pointer stroke's, `width` tiles wide and `end_width` at its end, or with `depth` filling that many tiles down from the line, as water seen from the side does; `cells`, a list of columns and rows from the map's top left, from 0; `box`, two opposite corners in columns and rows; or `beside`, every cell within that many cells of the last stroke. And what it lays: `tile`, by its number from 0 to 61 or the character `tiles` paints it with (`.` rubs out), or tiles that join, `fit` `sides` (16) or `blob` (47) with their `first` tile or, for a tile set in another order, all of them in `tiles`; those already on the map join up with it. `joins` names other tiles it runs into without an edge, `over` the only tiles it may replace, and `edge = true` gives it an edge where it leaves the map. `size` makes the map at least that many columns and rows, and `like`, another map's id, starts one with no tiles in that map's place, with its size and tile set, so water, a road or a roof has a layer of its own over the ground. Its change is held with the run's other edits as its one change. It takes a map's own tile set as it is and never adds one.

Needs `reaches.changes_game`. Since version 20.
