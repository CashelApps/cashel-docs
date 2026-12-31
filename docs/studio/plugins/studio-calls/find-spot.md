---
title: "find_spot"
description: "Finds a clear place to put something near something else, in a separate copy of the scene as it starts, and changes nothing."
part: "plugins"
slug: "plugins/studio-calls/find-spot"
order: 23
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# find_spot

Finds a clear place to put something near something else, in a separate copy of the scene as it starts, and changes nothing. Every answer stands on ground or a 2D platform, overlaps nothing solid and has a clear line from what it is `near`. A car goes on a road lane facing its traffic when the scene has lanes, a boat on water, and a dynamic body or vehicle leans with a slope, unless `road`, `floats` or `lean` says otherwise. Answers each spot's position and rotation (euler degrees, or a 2D angle) and what it stands on, or says plainly why nothing fits and what was in the way. Then write the object there with apply_game_edits; the `placing` guide says what to do when nothing fits.

Needs `reaches.plays_tests`. Since version 1.

Takes:

- `count` (integer or null): How many spots, each clear of the others: for several crates or cars.
- `facing`: Which way the thing faces: `near`'s way (`anchor`, if absent), `towards` or `away` from it, along the `road` lane it stands on, or `keep` its own.
- `floats` (boolean or null): On water, as a boat or raft.
- `gap` (number or null): Metres between them, edge to edge (tiles in 2D); 0 if absent.
- `lean` (boolean or null): Tilted to lie on sloping ground, as a car or a rock does, rather than upright on its highest point, as a building.
- `near` (object, required): What it goes near.
- `reach` (number or null): How far from the place wanted it may look, metres; 20 if absent, at most 200.
- `road` (boolean or null): On a road lane's middle, facing along it, as a car.
- `scene` (string or null): The scene, by id: the scene `near.object` is in, else the one the game starts in, if absent.
- `side`: Which side of `near`, in its own terms: `front`, `behind`, `left`, `right` or `any` (the nearest free place all round, if absent).
- `steepest` (number or null): The steepest ground it stands on, degrees; 30 if absent.
- `thing` (object, required): What goes there.
- `walkable` (boolean): Somewhere people on foot can reach, on the walking map.
- `yaw` (number or null): Degrees it is turned left from facing −Z (in 2D, from +X), in place of `facing`.

Answers `FindSpotAnswer` in each compiled helper:

- `text`: its words.
- `scene`, text: The scene.
- `short`, text, not always: Why it found fewer spots than asked for.
- `spots`, a list of a game spot: The spots.
  - `position`, a list of a number: Where it is.
  - `rotation`, any JSON: Which way it faces: three numbers in 3D, one in 2D.
  - `moved`, a number: How far it moved from where it was asked for.
