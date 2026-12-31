---
title: "read_tiles"
description: "Reads one of a 2D game's tile maps as the run has painted it so far: {map = \"ground\"} gives its size, where it lies and its whole layout, and {map = \"ground\", points = {{2.5, -3}}}, x and y places in the game's tiles, up to 4,096, the cell each is in and its tile, in place of the layout."
part: "plugins"
slug: "plugins/studio-calls/read-tiles"
order: 65
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# read_tiles

Reads one of a 2D game's tile maps as the run has painted it so far: `{map = "ground"}` gives its size, where it lies and its whole layout, and `{map = "ground", points = {{2.5, -3}}}`, x and y places in the game's tiles, up to 4,096, the cell each is in and its tile, in place of the layout.

Needs `reaches.reads_game`. Since version 20.
