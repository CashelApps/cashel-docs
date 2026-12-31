---
title: "Save point (save_point)"
description: "A checkpoint."
part: "game-files"
slug: "game-files/behaviours/save-point"
order: 476
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Save point (save_point)

A checkpoint. A player who touches it (or drives what touches it) comes back here after losing a life, facing the way it faces and standing on the ground beside it. Numbered ones go in order, as a race's gates or a course's checkpoints, and the last can count laps. A player who reaches one hears the event `checkpoint` (its note the order number), and the save point hears `reached`; finishing a round raises `lap` (its note the laps done). Touches come from physics, so give it a body: fixed (static in 3D) with sensor on, so things touch it as they pass through.

Other name: `checkpoint`. The event it sends is checkpoint.

Other name: `respawn_point`. The event it sends is checkpoint.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `ahead` | Come back ahead | number, -50 to 50 | `0.0` |  | Where a player comes back, in tiles (metres in 3D) ahead of its middle along the way it faces; negative is behind. In 3D its front is its -z, and 0 is its middle for one passed through (a gate), on top of a solid one at least as wide as it is tall (a platform) and just in front of a taller solid one (a flag, a statue), so the player is never inside it. In 2D it is along x (negative is left) and the player comes back facing that way. A save point that is also a start point that is on puts the player on top of it instead. |
| `heals` | Heals | yes or no | `true` |  | Fills the player's health when they touch it. |
| `laps` | Laps | whole number, 0 to 99 | `0` |  | On a course's last checkpoint in order (its highest number), how many rounds finish the race: reaching it ends a round, the course starts again at 1, and the last round finishes the game for that player. 0 makes the course a line that ends there. |
| `order` | Order | whole number, 0 to 999 | `0` |  | 0 counts in any order. From 1 up, only the next number counts, so a race's gates and a course's checkpoints are passed one by one; several with one number are one gate. The player needs the `checkpoint` state for order and laps; without it every one counts. |

| Shared state | Use | On | What for |
|---|---|---|---|
| `respawn.at` | changes it when carried | the objects it acts on | Remembers it as where the player comes back. |
| `health.points` | changes it when carried | the objects it acts on | Fills the player's health, if it heals. |
| `checkpoint.order` | changes it when carried | the objects it acts on | Remembers the last one in order the player passed. |
| `checkpoint.lap` | changes it when carried | the objects it acts on | Counts the player's laps. |
| `checkpoint.reached` | changes it when carried | the objects it acts on | Counts every checkpoint the player reached. |
| `progress.finished` | changes it when carried | the objects it acts on | Finishes the game for a player who ran the last lap. |
