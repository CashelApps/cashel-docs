---
title: "Top-down movement (topdown.move)"
description: "Walks in every direction, for the player who controls it, seen from above."
part: "game-files"
slug: "game-files/behaviours/topdown-move"
order: 486
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Top-down movement (topdown.move)

Walks in every direction, for the player who controls it, seen from above. Needs a dynamic physics body with no gravity.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `acceleration` | Speeding up | number, 0 to 1000 | `40.0` | yes | How quickly it reaches full speed, in tiles a second each second. Other names: `accel`, `ground_acceleration`, `grip`. |
| `acceleration_smoothing` | Start smoothing | number, 0 to 2 | `0.0` | yes | How long its speeding up takes to close half the gap to the speed it is easing to, in seconds, so a start leans in yet reaches its top speed no later, easing into it over about this long. 0 has none. Unless set, its feel's: 0 when snappy. |
| `braking_smoothing` | Stop smoothing | number, 0 to 2 | `0.0` | yes | The same for slowing down, in seconds, so a stop coasts out. 0 has none. Unless set, its feel's: 0 when snappy. |
| `directional_acceleration` | Slide | number, 0 to 1 | `0.0` | yes | How much of its speeding up goes along the way asked rather than straight at the speed asked, from 0 to 1: 0 stops what it had sideways as it turns, 1 keeps it and slides round. Unless set, its feel's: 0 when snappy. |
| `down` | Down control | an input action's id | `"down"` |  | The control that walks down. (Needed control on a player-controlled object.) |
| `feel` | Feel | one of `world`, `snappy`, `balanced`, `weighty` | `"world"` |  | How it speeds up, slows and turns: world, as unless set, is the world's `movement_feel`; snappy answers at once with the same grip both ways; balanced leans into a start, eases to a stop and holds some speed through a bend; weighty takes longer to start and stop and coasts to rest. Each movement number it sets itself still wins. |
| `left` | Left control | an input action's id | `"left"` |  | The control that walks left. (Needed control on a player-controlled object.) |
| `right` | Right control | an input action's id | `"right"` |  | The control that walks right. (Needed control on a player-controlled object.) |
| `same_speed_diagonally` | Same speed diagonally | yes or no | `true` |  | Walks no faster diagonally than straight. |
| `speed` | Walking speed | number, 0 to 100 | `5.0` | yes | Its top speed, in tiles a second. Scripts may also change it in play as a Humanoid's `WalkSpeed`. |
| `stopping` | Slowing down | number, 0 to 1000 | `40.0` | yes | How quickly it stops when let go, in tiles a second each second. |
| `swim_speed` | Swimming speed | number, 0 to 50 | `2.0` | yes | Its top speed swimming, in tiles a second. |
| `swims` | Swims | yes or no | `true` |  | Swims in the game's water (an object whose water is set): in it, it moves at swim_speed, carried by the water's current, and wades at wade_speed through shallow water. Off, it walks through water as over the ground. |
| `turn_strength` | Turn strength | number, 0 to 100 | `0.0` | yes | How quickly the way it is going swings round to the way asked without losing speed, so it holds its speed through a bend: what is left of the swing halves every 1 ÷ this many seconds (a sixth of a second at 6). 0 never swings, so a sharp turn dips through slower speeds. Unless set, its feel's: 0 when snappy. |
| `up` | Up control | an input action's id | `"up"` |  | The control that walks up. (Needed control on a player-controlled object.) |
| `wade_speed` | Wading speed | number, 0 to 50 | `2.5` | yes | Its top speed wading through shallow water (`water_shallow` or `shallow_tiles`), in tiles a second, carried by the water's current; never more than its walking speed. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `swim.swimming` | changes it when carried | its own object | For its swim animation. |
| `facing.x` | changes it when carried | its own object | Turns it left or right the way it walks. |
| `facing.y` | changes it when carried | its own object | Turns it up or down the way it walks. |
| `progress.finished` | reads it when carried | its own object | Stops it once it has finished the game. |
| `status.move_speed` | reads it when carried | its own object | Walks, wades and swims at that share of its speeds, while a lasting effect slows or speeds it. |
| `controls.held` | reads it when carried | its own object | Its player's controls do nothing while it is held still; it is still pushed. |
| `momentum.rest_across` | changes it when carried | its own object | With a feel, remembers the speed across it last moved itself at. |
| `momentum.lag_across` | changes it when carried | its own object | With a feel, part of how it eases its speed across; saved with the game. |
| `momentum.push_across` | changes it when carried | its own object | With a feel, part of how it eases its speed across; saved with the game. |
| `momentum.rest_along` | changes it when carried | its own object | With a feel, remembers the speed along it last moved itself at. |
| `momentum.lag_along` | changes it when carried | its own object | With a feel, part of how it eases its speed along; saved with the game. |
| `momentum.push_along` | changes it when carried | its own object | With a feel, part of how it eases its speed along; saved with the game. |
