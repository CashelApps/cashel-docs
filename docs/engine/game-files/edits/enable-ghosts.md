---
title: "enable_ghosts"
description: "Let players race the ghosts of runs on a leaderboard the game declares, in a new game or one already published."
part: "game-files"
slug: "game-files/edits/enable-ghosts"
order: 98
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# enable_ghosts

Let players race the ghosts of runs on a leaderboard the game declares, in a new game or one already published. Anything left off stays as the board has it, and a board that never had ghosts starts with the player's own object, 15 poses a second and a see-through look. `set_leaderboard` with `ghost.enabled` false turns them off.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `leaderboard` | `LeaderboardId` | yes | The leaderboard id. |
| `actors` | list of text or null | no | The objects a ghost shows, by id or `player`, up to 8. |
| `checkpoints` | list of text or null | no | The objects passed along the way, in order, that say how far ahead or behind the ghost a run is. |
| `look` | `GhostLook` or null | no | How it is drawn. |
| `sample_hz` | whole number from 0 or null | no | How many poses a second it keeps, 5 to 30. |
| `shader` | `ShaderId` or null | no | One of the game's own shaders to draw it with instead. |
| `tint` | `Colour` or null | no | Its colour. |
