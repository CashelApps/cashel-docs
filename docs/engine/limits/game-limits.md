---
title: "Limits of a game"
description: "The most objects, players, scripts, meshes, sounds and land a Cashel game can hold, and the size of a world."
order: 1
kind: "reference"
---

A Cashel game works within these limits. When a game reaches one, the call or edit that goes past it stops with an error that names it, so nothing is lost without a word.

## Objects and players

| What | Limit |
|---|---|
| Objects in play at once | 100,000 |
| Moving objects with a solid body in a 3D game | 2,048 |
| Copies the start-up hook `on_start` may make | 65,535 |
| Players a game seats | At least 8, up to 1,008 (players past the eighth each need an object or a copy of the player template) |
| Players in one online session | 1 to 300, set by the world's `online_players` |
| Players who can use the mouse pointer and pick things | Players 1 to 8 |
| Players who take a task together (a crew) | 1 to 8 |

## Scripts

| What | Limit |
|---|---|
| Scripts and modules in a game | 500 |
| A script's share of each tick | 5% to 50% of the tick's time, set by the world's `script_share` (25% unless set) |
| One call's share of the tick's work | A quarter |
| One module | 64 KiB, with 4 MiB for all scripts and modules together |
| Attributes scripts set | 256 names in a game, and 128 shared values on one object |
| What a game saves for each player | 64 KiB in at most 1,024 keys, each value up to 16 KiB |
| Values kept with `game.keep` | Keys up to 50 bytes, 64 KiB in all |
| Data sent with an event | Up to 1,024 bytes, for that tick only |
| A player's error message | Up to 160 bytes, shown for three seconds |

See [Limits of scripts](https://docs.cashel.io/engine/limits/script-limits/) for how a script's work is counted, and [Scripting limits](https://docs.cashel.io/engine/scripting/limits/) for what scripts may do in one tick.

## Meshes and models

| What | Limit |
|---|---|
| Meshes built by scripts | 2,048 |
| Triangles across meshes built by scripts | 1,000,000 |
| One mesh built by a script | 100,000 triangles |
| A model made as code | Under 100,000 triangles, with at most 32 materials and 32 pictures |
| A model brought in as a file | 10,000,000 triangles, 256 materials and 256 pictures. A computer that can't open a model that large doesn't open the game |
| Clips in one model | 256 |
| Bones in one skeleton | 1,024, with up to 8 bones moving each point of the skin |

A world's `made_mesh_scale` raises the first two rows up to four times, for a game that builds caves or level pieces from code.

## Sound

| What | Limit |
|---|---|
| Sounds a game keeps | 4,096 |
| Sound changes in one tick | 2,048 |
| Sounds heard at once | At most 48 |

## Land and world

| What | Limit |
|---|---|
| One terrain's size | Up to 10,000 metres a side |
| One terrain's samples | At most 4,097 a side, so land wider than 4 km has them further apart |
| One place read from a map | 10 km a side |
| People in a game's populations | 100,000 in all |
| Couplings in a train | 8 |
| Moons in the sky | The world's own and seven more |
