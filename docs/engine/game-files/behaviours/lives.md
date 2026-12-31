---
title: "Lives (lives)"
description: "Loses a life when its health runs out or it falls off the world, then comes back at its last save point with full health: in 3D facing the save point's way (or its start's), on the ground beside it."
part: "game-files"
slug: "game-files/behaviours/lives"
order: 459
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Lives (lives)

Loses a life when its health runs out or it falls off the world, then comes back at its last save point with full health: in 3D facing the save point's way (or its start's), on the ground beside it.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `fall_limit` | Lowest point | number, -100000 to 100000 | `-30.0` |  | Falling below this height loses a life, in tiles (metres in 3D). Only a world whose gravity pulls down has an edge to fall off: in a top-down game, or one with no gravity, a low place is only a place. Round a planet it is a height over the ground its `gravity_surface` sets, or a distance from the middle of one without. |
| `wait` | Wait before coming back | number, 0 to 60 | `0.0` |  | How long it stays where it fell after losing a life before it comes back, in seconds: long enough to see a ragdoll fall. |
| `when_out` | When out of lives | one of `remove`, `start_over` | `"remove"` |  | What happens when the last life is lost: it leaves play, or it starts over from the beginning with every life back. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `lives.left` | keeps it; the object must carry it | its own object | Its lives. |
| `lives.wait` | keeps it; the object must carry it | its own object | Counts down the wait before it comes back. |
| `health.points` | changes it when carried | its own object | Fills its health again after a lost life. |
| `health.safe` | changes it when carried | its own object | Keeps it safe for a moment after it comes back, from all but weapons. |
| `respawn.at` | changes it when carried | its own object | Reads where to come back; starting over forgets it. |
| `checkpoint.order` | changes it when carried | its own object | Starting over sends it back to the first checkpoint in order. |
| `checkpoint.lap` | changes it when carried | its own object | Starting over forgets its laps. |
| `look.yaw` | changes it when carried | its own object | Turns a 3D player's look the way it comes back facing. |
| `look.pitch` | changes it when carried | its own object | Levels a 3D player's look when it comes back. |
| `facing.x` | changes it when carried | its own object | Turns a 2D player the way a save point's `ahead` or a start point puts it. |
| `character.vx` | changes it when carried | its own object | Stops a 3D character when it comes back. |
| `character.vy` | changes it when carried | its own object | Stops a 3D character falling when it comes back. |
| `character.vz` | changes it when carried | its own object | Stops a 3D character when it comes back. |
| `tally.lost` | changes it when carried | its own object | Says it lost a life, for its tally to count, as it falls or runs out. |
