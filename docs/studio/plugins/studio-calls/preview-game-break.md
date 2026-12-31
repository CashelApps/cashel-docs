---
title: "preview_game_break"
description: "Cuts an existing breakable 3D object in a separate copy of the scene, using the game's own material, shape and detail."
part: "plugins"
slug: "plugins/studio-calls/preview-game-break"
order: 22
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# preview_game_break

Cuts an existing breakable 3D object in a separate copy of the scene, using the game's own material, shape and detail. Give the world-space hit, force vector and seed. Shows real and rubble pieces, conserved volume, deterministic work counts; `pieces` lists every piece, where otherwise a few are named and counted. Changes no game files and does not count as a passing playtest. Counts describe the scene at its start; timings and drawing quality need frame tools.

Needs `reaches.plays_tests`. Since version 1.

Takes:

- `force` (array, required): Push [x, y, z] in newton-seconds.
- `hit` (array, required): Hit position [x, y, z] in world metres.
- `object` (string, required): The existing breakable object's id.
- `pieces` (boolean): List every piece, with its place, kind and volume; otherwise a few and how many more.
- `scene` (string or null): The scene to preview; the scene the game starts in if absent.
- `seed` (integer, required): The deterministic seed, from 0 to 4294967295.

Answers `PreviewGameBreakAnswer` in each compiled helper:

- `text`: its words.
- `object`, text: The object.
- `seed`, a whole number: The seed it broke with.
- `real_pieces`, a whole number: How many pieces fly.
- `rubble_pieces`, a whole number: How many pieces are rubble.
- `pieces`, a list of a break piece: The pieces.
  - `index`, a whole number: Its number.
  - `kind`, text: What kind of piece it is.
  - `centre`, a list of a number: Its centre.
  - `volume_mm3`, a whole number: Its volume, in cubic millimetres.
- `waves`, a list of any JSON: When the pieces come loose.
- `more_pieces`, a whole number, not always: How many more pieces there are than are listed.
