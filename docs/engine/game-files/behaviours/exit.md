---
title: "Exit (exit)"
description: "The end of a level."
part: "game-files"
slug: "game-files/behaviours/exit"
order: 445
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Exit (exit)

The end of a level. A player who touches it scores a bonus and goes to the next level's start, or finishes the game if there is none. Touches come from physics, so give it a body: fixed (static in 3D) with sensor on, so things touch it as they pass through.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `bonus` | Bonus points | whole number, 0 to 999999 | `0` |  | Points for reaching it. |
| `everyone` | Takes everyone | yes or no | `true` |  | Takes every player along with the one who reached it, so players stay together. |
| `to` | Takes players to | an object in the scene | none |  | The object marking where the next level starts. Players land as they come back after a lost life: on a start point or beside a save point, facing its way; beside a solid flag, on top of a platform, or on the ground under a marker, turned as they were. With none, reaching it finishes the game for a player with progress state. If that object isn't in the scene, the exit does nothing. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `progress.level` | changes it when carried | the objects it acts on | Counts the levels each player has finished. |
| `progress.finished` | changes it when carried | the objects it acts on | Marks players who have finished the game. |
| `score.points` | changes it when carried | the objects it acts on | Gives the bonus. |
| `character.vx` | changes it when carried | the objects it acts on | Stops a 3D character that arrives at the next level. |
| `character.vy` | changes it when carried | the objects it acts on | Stops a 3D character that arrives at the next level. |
| `character.vz` | changes it when carried | the objects it acts on | Stops a 3D character that arrives at the next level. |
| `look.yaw` | changes it when carried | the objects it acts on | Turns a 3D character the way the next level's start point or save point faces. |
| `look.pitch` | changes it when carried | the objects it acts on | Levels a 3D character's look as it arrives at a start point. |
| `facing.x` | changes it when carried | the objects it acts on | Turns a 2D character the way the next level's start point or save point faces. |
| `respawn.at` | changes it when carried | the objects it acts on | Makes the next level's start where players come back. |
