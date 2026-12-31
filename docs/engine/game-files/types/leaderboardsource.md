---
title: "LeaderboardSource"
description: "Where a leaderboard reads a run's numeric score from deterministic game state."
part: "game-files"
slug: "game-files/types/leaderboardsource"
order: 264
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# LeaderboardSource

Where a leaderboard reads a run's numeric score from deterministic game state. A game whose scoring rule needs custom logic uses `script_submit` and writes to `game.keep("leaderboard_submit:<id>", ...)` from its own script.

One of: `ending_time` (Elapsed simulation time in seconds when the game's declared ending is won.); `state_field` (A numeric shared-state field on an object (or `"player"` for the first player object): points, coins, kills, distance, moves, or remaining health.); `tally` (A rule tally counter accumulated during the run (stars, waves, eliminations).); `pack_count` (Total item count across an object's pack slots (loot, harvest, craft runs).); `survival_time` (Elapsed simulation time in seconds survived until loss or run end.); `script_submit` (Submitted explicitly by the game's own script through `game.keep("leaderboard_submit:<id>", ...)`. The script runs again when the run is checked, so it must give the same score each time.).
