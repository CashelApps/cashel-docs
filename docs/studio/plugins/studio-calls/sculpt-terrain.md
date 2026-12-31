---
title: "sculpt_terrain"
description: "Sculpts a terrain of the open game in whole strokes, as the assistant's sculpt_terrain does: {terrain = \"ground\", reason = \"A river\", strokes = {{stroke = \"river\", path = {{0, 0}, {40, 10}}, width = 6}}}, with the same strokes."
part: "plugins"
slug: "plugins/studio-calls/sculpt-terrain"
order: 33
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# sculpt_terrain

Sculpts a terrain of the open game in whole strokes, as the assistant's `sculpt_terrain` does: `{terrain = "ground", reason = "A river", strokes = {{stroke = "river", path = {{0, 0}, {40, 10}}, width = 6}}}`, with the same strokes. For `elevation`, give `grid` as a table of rows of heights in metres or `picture` as a grey height map asset id. Paint can use the same picture as a mask. Give the strokes in order, up to 16, each building on the last. Its changes are held, and applied with the run's other edits as its one change, which one Undo takes back; reads during the run see the ground as it was. A run sculpts once, so give all its strokes in one call: a tool's change has room for however many edits they come to, while an import's or a build step's keeps to the 20,000 edits one change usually holds. A `road` stroke lays a road object, which the strokes after it see and go round (`needs.studio_tools` 14). If the terrain's ground changes before the run ends, the run changes nothing and says so. Where the Studio doesn't offer terrain sculpting, the call is refused, saying so. Answers what each stroke did, with `held`, how many edits they hold.

Needs `reaches.changes_game`. Since version 3.

Takes:

- `height_range` (array or null): `[low, high]`: the heights the ground may reach, metres, as the plane's `min_height` and `max_height`.
- `reason` (string, required): Why, in plain words, for the change feed.
- `record` (boolean): Keep these and later strokes as editable steps on this ground.
- `revise`: Preview or rebuild recorded steps.
- `spacing` (number or null): Metres between height samples.
- `strokes` (array): Up to 16 strokes, made in order, each its own change.
- `terrain` (string, required): The terrain: a 3D `plane` object's id.

Answers `SculptTerrainAnswer` in each compiled helper:

- `text`: its words.
- `terrain`, text: The terrain object.
- `held`, a whole number: How many edits the strokes hold for the run's one change.
- `asset`, text, not always: The asset its sculpted ground is kept in.
- `strokes`, a list of a sculpted stroke: Each stroke it made.
  - `stroke`, text: Its kind: river, lake, smooth and so on.
  - `status`, text, not always: `applied` once it is held for the run's change; missing when it changed nothing.
  - `changed`, a whole number: How many ground samples it changed.
  - `carved`, a whole number, not always: How much ground under the surface it carved or built: more for a bigger cave.
  - `kept`, true or false, not always: Whether the terrain keeps it, so erosion puts its ground back.
  - `warnings`, a list of text, not always: What may be wrong with it.
  - `elevation`, any JSON, not always: For a full elevation, the source size, ground samples, whether it was resampled and, on matching grids, the largest height error in metres.
  - `falls`, a list of any JSON, not always: Where a river's water falls: each `{top, foot}`, [x, z] metres.
  - `course`, a list of any JSON, not always: The way a river found from its spring to its mouth, [x, z] metres from the terrain's middle, as many points as a `path` takes.
  - `road`, a laid road, not always: For a `road` stroke, the road it laid.
    - `object`, text: The road's object, as edits and other calls name it.
    - `strips`, text: Its strips across, as its `road_strips` setting holds them.
    - `length`, a number, not always: How long it is, in metres.
    - `said`, a list of text: What is worth knowing of it, in words, such as a steep stretch.
    - `looped`, true or false, not always: Whether its path came back round, so it runs on in a loop.
    - `points`, a whole number, not always: With `find_way`, how many points its path holds.
    - `strays`, a number, not always: With `find_way`, how far its path strays from the way found, in metres.
    - `tightest_bend`, a number, not always: With `find_way`, its tightest bend's radius, in metres.
    - `steepest`, a number, not always: With `find_way`, its steepest slope, in degrees.
    - `speed_limit`, a number, not always: With `find_way`, the speed its bends are safe at, in metres a second.
- `stopped`, text, not always: Why a stroke changed nothing and the strokes after it weren't made.
- `samples`, a list of a whole number: Its ground's samples, along x and z.
- `spacing`, a list of a number: Metres between samples, along x and z.
- `heights`, a list of a number: The lowest and highest heights it may reach, metres.
- `kept`, a list of text: The strokes it keeps, which erosion puts back.
