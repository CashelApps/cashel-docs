---
title: "Orbit camera (camera.orbit)"
description: "Circles a point or a player, turned by moving the mouse, with zoom, a gentle drift that settles and an optional slow spin."
part: "game-files"
slug: "game-files/behaviours/camera-orbit"
order: 433
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Orbit camera (camera.orbit)

Circles a point or a player, turned by moving the mouse, with zoom, a gentle drift that settles and an optional slow spin. Starts where the camera object is put. Put it on the camera object, with no body.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `auto_rotate` | Spins on its own | yes or no | `false` |  | Circles slowly by itself. |
| `auto_rotate_speed` | Spin speed | number, -100 to 100 | `2.0` | yes | How fast it spins on its own. 2 goes round once in 30 seconds. |
| `damping_factor` | Drift settling | number, 0 to 1 | `0.05` | yes | How quickly the drift settles, from 0 (never) to 1 (at once). |
| `drag` | Turn control | an input action's id | `""` |  | The control held to turn it by moving the mouse. Leave empty to turn it whenever the mouse moves. |
| `enable_damping` | Drift | yes or no | `true` |  | Keeps turning a little after the mouse stops, then settles. |
| `follows` | Circles | one of `point`, `players`, `player_1`, `player_2`, `player_3`, `player_4` | `"point"` |  | A fixed point, the middle of every player, or one player. |
| `follows_seat` | Player seat | whole number, 0 to 1008 | `0` |  | A declared player seat to follow, including seats past the eighth. 0 uses the Follows choice. |
| `max_distance` | Farthest | number, 0 to 10000 | `100.0` |  | The farthest it goes, in metres. |
| `max_polar_angle` | Lowest | number, 0 to 180 | `180.0` |  | How low it goes, as degrees down from straight above. 90 keeps it level with the point. Other names: `min_pitch`, `pitch_min`. Degrees down from straight above: write 90 minus the lowest pitch (a pitch below level is negative, so -60 becomes 150). |
| `min_distance` | Closest | number, 0 to 10000 | `1.0` |  | The closest it comes, in metres. |
| `min_polar_angle` | Highest | number, 0 to 180 | `0.0` |  | How high it goes, as degrees down from straight above. Other names: `max_pitch`, `pitch_max`. Degrees down from straight above: write 90 minus the highest pitch above level. |
| `rotate_speed` | Turning speed | number, 0 to 10 | `1.0` | yes | How fast moving the mouse turns it. 1 is the usual speed. |
| `target` | Point | x, y and z, each -100000 to 100000 | `vec3(0.0, 0.0, 0.0)` |  | The point it circles when it circles a fixed point, in metres. |
| `zoom_in` | Zoom in control | an input action's id | `"zoom_in"` |  | The control held to move in. |
| `zoom_out` | Zoom out control | an input action's id | `"zoom_out"` |  | The control held to move out. |
| `zoom_speed` | Zoom speed | number, 0 to 10 | `1.0` | yes | How fast it moves in and out. 1 is the usual speed. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `orbit.around` | keeps it; the object must carry it | its own object | Remembers how far round it is. |
| `orbit.down` | keeps it; the object must carry it | its own object | Remembers how high it is. |
| `orbit.distance` | keeps it; the object must carry it | its own object | Remembers how far away it is. |
| `orbit.drift_around` | keeps it; the object must carry it | its own object | Remembers the drift round. |
| `orbit.drift_down` | keeps it; the object must carry it | its own object | Remembers the drift up or down. |
