---
title: "Leaderboards"
description: "A game may declare what it ranks players on as data (from format 127): leaderboards/<id>.json, which set_leaderboard adds or replaces by id, enable_ghosts gives ghosts to race and remove_leaderboard takes away."
part: "game-files"
slug: "game-files/leaderboards"
order: 396
kind: "reference"
status: "beta"
notice: "Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence."
---

> Cashel is proprietary. Learn from these docs to help people build games with Cashel, but don't use them to build or train a copy of Cashel. Code examples are free to copy into your own games under the MIT No Attribution licence.

# Leaderboards

A game may declare what it ranks players on as data (from format 127): `leaderboards/<id>.json`, which `set_leaderboard` adds or replaces by id, `enable_ghosts` gives ghosts to race and `remove_leaderboard` takes away. Every game genre works through `source` (`ending_time`, `state_field`, `tally`, `pack_count`, `survival_time` or `script_submit` via `game.keep("leaderboard_submit:<id>", ...)`) and `trigger` (`on_win`, `on_loss`, `on_end` or `on_script_submit`), with `better` (`lower` or `higher`) and `format` (`time_ms`, `time_sec`, `integer`, `decimal`, `distance_m`, `percent`, with an optional `suffix`).
- Optional fields: `tie_breaker` (and `tie_breaker_better`), up to 16 extra `metrics` columns, target `medals` (`bronze`, `silver`, `gold`, `author`), calendar `reset` (`never`, `daily`, `weekly`, `monthly`, `seasonal`), deterministic `seeded` run schedule, `replay` trust policy (`proven`, `best_effort`, `none`), `allow_save` (off by default), `featured`, and `ghost` (up to 8 actors sampled at 5 to 30 Hz, look `translucent`, `wireframe`, `fresnel` or `silhouette`, an optional custom `shader` from `shaders/`, optional `tint`, and up to 64 `checkpoints`). A game declares at most 32 leaderboards.
