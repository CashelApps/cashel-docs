---
title: "Ranks (ranks)"
description: "Draws its object as a block of many figures instead of one: a regiment, a marching band, a flock, a crowd in a stand."
part: "game-files"
slug: "game-files/behaviours/ranks"
order: 472
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Ranks (ranks)

Draws its object as a block of many figures instead of one: a regiment, a marching band, a flock, a crowd in a stand. The game keeps one object, so hundreds cost what one does. Each figure looks like `figure` and finds its own place, starts and halts in its own time, closes up where one falls, and steps up to and strikes the block it fights. Move or turn the object as any other and the figures follow, keeping to the ground. Scripts change its `ranks` state: `count` left standing, `files` in a row, `shape`, `spread`, what it is `doing`, whom it is `against` and a `beat` all act on once. Looks only: hits, damage and rules stay with the object. The object draws its own shape or model too, a banner in the middle, say, unless its `visible` is off.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `act_clip` | Acting clip | one of its model's clips, by name; empty for the usual names | `""` |  | The clip a figure plays over and over in its own time while it fights or the block acts: a sword stroke, a cheer, an oar. Empty for the usual names, `attack` first. A figure with none lunges. |
| `beat_clip` | Beat clip | one of its model's clips, by name; empty for the usual names | `""` |  | The clip every figure plays once when the block's `beat` counts up: a volley, a salute, a wave round a stadium. Empty for the usual names, `fire` first. A figure with none lunges. |
| `coloured` | Wear its colour | yes or no | `false` |  | Whether the figures are tinted in this object's own `colour`, so two armies share one soldier in different coats. Scripts change it with `game.set_colour`. |
| `count` | How many | whole number, 1 to 2000 | `60` |  | How many figures there are to start with. The `ranks` state's `count` says how many are left. |
| `fall_clip` | Falling clip | one of its model's clips, by name; empty for the usual names | `""` |  | The clip a figure falls with, holding its last frame as it lies. Empty for the usual names, `death` first. A figure with none topples over. |
| `fallen_for` | Fallen lie for | number, 0 to 600 | `20.0` |  | How long the fallen lie where they fell before they sink away, in seconds. 0 lets them sink as soon as they are down. |
| `figure` | Figure | an object in the scene | none |  | The object every figure looks like, with its model, colour and size: a soldier, a sheep, a chess piece. Turn its `template` on so it isn't in play itself. Unset is this object itself, over and over. |
| `files` | How many in a row | whole number, 0 to 500 | `0` |  | How many stand side by side in each row. 0 chooses, about twice as wide as deep. |
| `own_shape` | Own shape | a picture drawn in letters, its rows split by `/`: `x` for a place and `.` for none, such as `..x../.xxx./xxxxx`; empty for none | `""` |  | A picture of a shape of the game's own for `shape` `own`, the front first: each `x` is where figures stand, `.` is empty ground and `/` starts the next row back, such as `..x../.xxx./xxxxx` for an arrowhead. It grows to hold however many there are. |
| `reach` | Rows that reach | number, 1 to 10 | `1.0` |  | How many rows deep they can strike the block they fight: 1 for swords, 3 for pikes. |
| `row_gap` | Row to row | number, 0.1 to 50 | `1.3` |  | How far each row stands behind the one ahead, in metres. |
| `run_clip` | Running clip | one of its model's clips, by name; empty for the usual names | `""` |  | The figure's clip for running. Empty for the usual names, `run` first. A figure with none hops along faster. |
| `run_speed` | Running clip's speed | number, 0.1 to 100 | `4.5` |  | How fast the running clip runs, in metres a second. A figure breaks into it between this and a walk. Other name: `sprint_speed`. Metres a second in 3D, tiles a second in 2D. |
| `shadows` | Shadows | yes or no | `true` |  | Whether the figures cast shadows. Turn it off for a block far from the player to save time. |
| `shape` | Shape | one of `block`, `wedge`, `ring`, `square`, `scatter`, `own` | `"block"` |  | How they stand: a block of rows, a wedge with its point ahead, a ring or a hollow square facing out, a loose scatter, or `own`, a shape of the game's own drawn in `own_shape`. |
| `side_gap` | Side by side | number, 0.1 to 50 | `1.0` |  | How far apart neighbours in a row stand, middle to middle, in metres: 0.8 shoulder to shoulder, 1.2 for a person at ease, 1.8 for riders. |
| `stand_clip` | Standing clip | one of its model's clips, by name; empty for the usual names | `""` |  | The figure's clip for standing. Empty for the usual name, `idle`. |
| `untidy` | Untidy | number, 0 to 1 | `0.25` |  | How far out of line they stand: 0 is drilled guards, 0.25 soldiers in the field, 1 a mob. |
| `varied` | Varied sizes | number, 0 to 1 | `0.25` |  | How much their sizes differ: 0 is all alike, 1 is a fifth smaller to a fifth bigger. |
| `walk_clip` | Walking clip | one of its model's clips, by name; empty for the usual names | `""` |  | The figure's clip for walking. Empty for the usual names, `walk` first. A figure with none hops along, as a toy soldier or a chess piece does. |
| `walk_speed` | Walking clip's speed | number, 0.1 to 50 | `1.6` |  | How fast the walking clip walks, in metres a second, so its feet keep to the ground. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `ranks.count` | keeps it; the object must carry it | its own object | How many are left standing. Lower it and that many fall, those nearest the block they fight first; raise it and more come up from behind. |
| `ranks.files` | keeps it; the object must carry it | its own object | How many stand in each row now. 0 is as `files` says. |
| `ranks.shape` | keeps it; the object must carry it | its own object | How they stand now: 0 as `shape` says, 1 block, 2 wedge, 3 ring, 4 square, 5 scatter, 6 the game's own. |
| `ranks.spread` | keeps it; the object must carry it | its own object | How far apart they stand now, against their settings, as a percentage: 60 locks shields, 200 opens them out. |
| `ranks.doing` | keeps it; the object must carry it | its own object | What they are doing: 0 standing or going in order, 1 fighting the block they are against, 2 all acting where they stand, 3 running anyhow. |
| `ranks.against` | keeps it; the object must carry it | its own object | The block they fight: that object plus one, or 0 for none. |
| `ranks.beat` | keeps it; the object must carry it | its own object | Add one and everyone plays the beat clip once, along the front from left to right. |
