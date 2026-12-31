---
title: "check_roads"
description: "Checks a game's roads as a whole, scene by scene as they start, and lists what is wrong, with layout findings numbered as the road map marks them."
part: "plugins"
slug: "plugins/studio-calls/check-roads"
order: 14
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# check_roads

Checks a game's roads as a whole, scene by scene as they start, and lists what is wrong, with layout findings numbered as the road map marks them. It looks for ends and lanes that lead nowhere, parts of the network no car can reach or leave, bends too tight for their speed limit, stretches too steep for what uses them, roads floating above the ground or buried in it, lanes narrower than a car, roads crossing with no junction, junctions too close together, signals whose lights no lamp shows, and streets walkers use with no pavement. It names a fix for each finding and checks laid roads and hand-placed lanes. With `drive` true it also test-drives them: each kind of the scene's AI cars drives every lane cars use, in copies of the game kept nowhere, with the engine's own driver at the speed it picks, and each lane where one crawls up a hill too steep for it, runs off or rolls over in a bend, falls through or stops for good is listed too, with the grade or bend there and the fix; it takes seconds. Give `cars` with up to eight AI car IDs or exact names to drive only their kinds. Without `cars`, it drives kinds changed since the open request began first across all checked scenes. take_game_screenshot with `roads` on draws the road map and marks the numbered layout findings in red. With `drive` too, the screenshot runs its own unfiltered test drives. Changes nothing.

Needs `reaches.reads_game`. Since version 1.

Takes:

- `cars` (array or null): With `drive` true, test only the kinds of these AI cars.
- `drive` (boolean or null): Also test-drive the roads: each kind of the scene's AI cars (a car with `driver` set) is copied onto every lane cars use, in copies of the game kept nowhere, and driven there by the engine's own driver at the speed it picks, to find the hills it can't climb at speed, the bends it runs off or rolls over in, the stretches it falls through and the places it stops for good.
- `scene` (string or null): The scene, by id; every scene with roads or lanes if absent.
- `trip` (array or null): Check a trip from one car lane to another: [from, to] ids.

Answers `CheckRoadsAnswer` in each compiled helper:

- `text`: its words.
- `scenes`, a list of a road scene: Each scene with roads.
  - `scene`, text: The scene.
  - `roads`, a whole number: How many roads it has.
  - `junctions`, a whole number: How many junctions.
  - `lanes`, a whole number: How many lanes.
  - `findings`, a list of a road finding: What is wrong.
    - `n`, a whole number: Its number.
    - `kind`, text: What kind of problem it is.
    - `at`, a list of a number, not always: Where it is.
    - `along`, a list of a number, not always: Where along its road it is.
  - `more`, a whole number, not always: How many more findings there are than are listed.
  - `drive`, any JSON, not always: What driving the roads found, given `drive`.
- `read_next`, text, not always: What to ask next, in words.
