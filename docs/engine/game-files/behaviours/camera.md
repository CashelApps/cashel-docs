---
title: "Camera (camera)"
description: "Follows the players smoothly, with a still zone in the middle and a look ahead the way they run, kept inside the level's edges."
part: "game-files"
slug: "game-files/behaviours/camera"
order: 430
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Camera (camera)

Follows the players smoothly, with a still zone in the middle and a look ahead the way they run, kept inside the level's edges. Put it on an object with no physics body and turn on 'The camera follows it'.

| Setting | Name | Accepts | Default | Feel | What it does |
|---|---|---|---|---|---|
| `dead_zone` | Still zone | across and up, each 0 to 100 | `vec(1.5, 1.0)` |  | How far the players can move from the middle of the view, across and up, before the camera moves, in tiles. |
| `follows` | Follows | one of `players`, `player_1`, `player_2`, `player_3`, `player_4` | `"players"` |  | Every player, keeping the middle of them all in view, or one player. |
| `highest` | Right and top edges | across and up, each -100000 to 100000 | `vec(100000.0, 100000.0)` |  | How far right and up the middle of the view can go. |
| `lag` | Smoothing | number, 0 to 5 | `0.15` | yes | How long it takes to catch up, in seconds. 0 keeps it fixed on its target. |
| `look_ahead` | Look ahead | number, 0 to 50 | `2.0` | yes | How far ahead of a running player it looks, in tiles. For a player that walks by a feel, it looks all this way ahead at full speed and less as the player slows, so the view eases in with it to where it stops. |
| `lowest` | Left and bottom edges | across and up, each -100000 to 100000 | `vec(-100000.0, -100000.0)` |  | How far left and down the middle of the view can go. Keeps the view inside the level's edges. |
