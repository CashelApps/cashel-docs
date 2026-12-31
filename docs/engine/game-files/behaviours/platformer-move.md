---
title: "Platformer movement (platformer.move)"
description: "Runs left and right and jumps, for the player who controls it."
part: "game-files"
slug: "game-files/behaviours/platformer-move"
order: 467
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Platformer movement (platformer.move)

Runs left and right and jumps, for the player who controls it. Needs a dynamic physics body.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `acceleration` | Acceleration | number, 0 to 1000 | `80.0` | yes | How quickly it speeds up and stops on the ground, in tiles a second each second. With a feel other than snappy it is how quickly it speeds up, its feel's unless set, and `braking` is how quickly it stops. Other names: `accel`, `ground_acceleration`, `grip`. |
| `acceleration_smoothing` | Start smoothing | number, 0 to 2 | `0.0` | yes | How long its speeding up takes to close half the gap to the speed it is easing to, in seconds, so a start leans in yet reaches its top speed no later, easing into it over about this long. 0 has none. Unless set, its feel's: 0 when snappy. |
| `air_control` | Control in the air | number, 0 to 1 | `0.6` | yes | How much of its grip it keeps in the air, from 0 (none) to 1 (the same as on the ground). |
| `air_jumps` | Jumps in the air | whole number, 0 to 3 | `0` |  | Extra jumps it can make before it lands again. |
| `braking` | Braking | number, 0 to 1000 | `0.0` | yes | How quickly it slows when its control is let go or eased, in tiles a second each second. 0, as unless set, is its feel's: as quick as it speeds up when snappy. |
| `braking_smoothing` | Stop smoothing | number, 0 to 2 | `0.0` | yes | The same for slowing down, in seconds, so a stop coasts out. 0 has none. Unless set, its feel's: 0 when snappy. |
| `climb` | Climbs | yes or no | `false` |  | Falling against a ledge whose lip is within its reach, it holds on while pushing towards it and pulls up onto it with up; it climbs objects whose climb_hold is ladder (a ladder or vine) with up and down, crosses them with left and right, stops at their top to step off and lets go with jump. |
| `climb_out_height` | Highest climb out | number, 0 to 5 | `1.0` |  | Tallest bank it climbs out onto, tiles. |
| `climb_speed` | Climbing speed | number, 0 to 50 | `3.0` |  | How fast it climbs up, down and across a ladder or vine, in tiles a second. |
| `coyote_time` | Ledge grace | number, 0 to 1 | `0.1` | yes | How long after running off a ledge a jump still works, in seconds. Other names: `coyote_frames`, `ledge_grace`. Seconds: divide a count of frames by 60. |
| `down` | Dive control | an input action's id | `"down"` |  | Dives under water, and climbs down a ladder when climb is on. |
| `fall_speed` | Fastest fall | number, 0 to 200 | `20.0` | yes | The fastest it falls, in tiles a second. |
| `feel` | Feel | one of `world`, `snappy`, `balanced`, `weighty` | `"world"` |  | How it speeds up, slows: world, as unless set, is the world's `movement_feel`; snappy answers at once with the same grip both ways; balanced leans into a start and eases to a stop; weighty takes longer to start and stop and coasts to rest. Each movement number it sets itself still wins. |
| `jump` | Jump control | an input action's id | `"jump"` |  | The control that jumps. (Needed control on a player-controlled object.) |
| `jump_buffer` | Early jump | number, 0 to 1 | `0.12` | yes | How long before landing a jump press still counts, in seconds. Other names: `jump_buffer_time`, `jump_buffer_frames`. Seconds: divide a count of frames by 60. |
| `jump_height` | Jump height | number, 0 to 50 | `3.5` | yes | How high a full jump goes, in tiles. Scripts may also change it in play as a Humanoid's `JumpHeight`. |
| `left` | Left control | an input action's id | `"left"` |  | The control that runs left. (Needed control on a player-controlled object.) |
| `right` | Right control | an input action's id | `"right"` |  | The control that runs right. (Needed control on a player-controlled object.) |
| `run_speed` | Running speed | number, 0 to 100 | `8.0` | yes | Its top speed along the ground, in tiles a second. Other name: `sprint_speed`. Metres a second in 3D, tiles a second in 2D. Scripts may also change it in play as a Humanoid's `WalkSpeed`. |
| `short_hop` | Short hop | number, 0 to 1 | `0.5` | yes | How much rising speed it keeps when the jump control is let go early. Lower makes a quick tap a smaller hop. |
| `swim_speed` | Swimming speed | number, 0 to 50 | `4.0` | yes | Top swimming speed, tiles a second. |
| `swims` | Swims | yes or no | `true` |  | Swims in water (the `swimming` guide). Off, it sinks. |
| `tread_depth` | Floats at | number, 0.05 to 1 | `0.8` |  | Share of its height under water: 0.8 is shoulders. |
| `up` | Climb control | an input action's id | `"up"` |  | Climbs a ladder or pulls up onto a ledge. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `swim.swimming` | changes it when carried | its own object | For its swim animation. |
| `swim.depth` | changes it when carried | its own object | For breath. |
| `platformer.grace` | keeps it; the object must carry it | its own object | Counts down the ledge grace after it leaves the ground. |
| `platformer.waiting` | keeps it; the object must carry it | its own object | Remembers an early jump press until it lands. |
| `platformer.air_jumps` | keeps it; the object must carry it | its own object | Counts the jumps it has made in the air. |
| `platformer.ladder` | keeps it; the object must carry it | its own object | Remembers the ladder it is holding. |
| `facing.x` | changes it when carried | its own object | Turns it the way it runs. |
| `progress.finished` | reads it when carried | its own object | Stops it once it has finished the game. |
| `status.move_speed` | reads it when carried | its own object | Runs, climbs and swims at that share of its speeds, while a lasting effect slows or speeds it; its jumps and falls stay the same. |
| `controls.held` | reads it when carried | its own object | Its player's controls do nothing while it is held still; it still falls and is pushed. |
| `momentum.rest_across` | changes it when carried | its own object | With a feel, remembers the speed across it last moved itself at. |
| `momentum.lag_across` | changes it when carried | its own object | With a feel, part of how it eases its speed across; saved with the game. |
| `momentum.push_across` | changes it when carried | its own object | With a feel, part of how it eases its speed across; saved with the game. |
