---
title: "LeaderboardTrigger"
description: "When the engine captures and records a run's score on a leaderboard."
part: "game-files"
slug: "game-files/types/leaderboardtrigger"
order: 265
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# LeaderboardTrigger

When the engine captures and records a run's score on a leaderboard. A game with custom finish timing (per-lap, per-stage, or custom win rules) uses `on_script_submit` and writes to `game.keep("leaderboard_submit:<id>", ...)` from its own script.

One of: `on_win` (When the game's declared ending reaches a win.); `on_loss` (When the game's declared ending reaches a loss (endless/survival high scores).); `on_end` (When either a win or a loss happens.); `on_script_submit` (Whenever the game's own script writes to `game.keep("leaderboard_submit:<id>", ...)`.).
