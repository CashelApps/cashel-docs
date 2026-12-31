---
title: "LeaderboardGhostConfig"
description: "How a leaderboard's ghosts are kept and drawn."
part: "game-files"
slug: "game-files/types/leaderboardghostconfig"
order: 258
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# LeaderboardGhostConfig

How a leaderboard's ghosts are kept and drawn.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `actors` | list of text | no | Objects recorded into the ghost track, up to 8; empty defaults to the first player object (`"player"`). |
| `checkpoints` | list of text | no | Optional ordered checkpoint object ids/names for live split deltas (up to 64). |
| `enabled` | true or false | no | Whether this board has ghosts to race. |
| `look` | `GhostLook` | no | Default visual style when drawing ghosts. |
| `sample_hz` | whole number from 0 | no | How many times a second the ghost's pose is kept, 5 to 30. |
| `shader` | `ShaderId` or null | no | Optional custom shader from the game's `shaders/` to draw the ghost instead of a built-in look. |
| `tint` | `Colour` or null | no | Optional ghost colour tint override. |
